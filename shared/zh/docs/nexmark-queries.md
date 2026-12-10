# Nexmark查询对照表

Nexmark用三个事件类型模拟拍卖网站——`person`、`auction`、`bid`——以流的方式生成。SQL定义在nexmark安装目录的`queries/`下（`q0.sql`...`q23.sql`）；本地GFV UT的多数查询写入blackhole sink，datagen路径主要验证计划生成与作业完成，Kafka路径验证作业进入RUNNING后取消，不断言输出行数或作业指标。q10使用filesystem sink，q10_orc另有batch文件内容验证，不能一概而论。

查询按验证意图分组：按改动挑组，从组内第一行开始，再逐步拓宽。

### 流水线活性

| 查询 | 形状 | 被测特性 | 适合验证 |
|---|---|---|---|
| q0 | `bid`直通投影 | 最小流水线：source→project→sink | 任何构建后的端到端活性 |

### 表达式与函数

| 查询 | 形状 | 被测特性 | 适合验证 |
|---|---|---|---|
| q1 | `0.908 * price`投影 | DECIMAL算术 | 表达式求值 |
| q2 | `MOD(auction, 123) = 0`过滤 | 过滤+内建函数 | 谓词求值 |
| q10 | `DATE_FORMAT`列 | 日期/时间函数 | datetime处理 |
| q21 | channel上的`CASE`加`REGEXP_EXTRACT` | 正则+`CASE`+过滤 | 字符串函数组合 |
| q22 | `SPLIT_INDEX(url, '/', 3..5)` | 字符串拆分 | 字符串函数吞吐 |
| q14 | 价格换算、按小时`CASE`、`count_char` UDF | 标量UDF+`CASE`+时间函数 | 自定义函数接入 |

### Join

| 查询 | 形状 | 被测特性 | 适合验证 |
|---|---|---|---|
| q3 | `auction`按seller连`person`，category/state条件 | 带字符串谓词的双流join | regular join |
| q7 | tumble(10s)最高价，回联`bid` | 窗口聚合后的Join，具体类型看计划 | 窗口聚合与Join辨识 |
| q8 | `person`与`auction`的tumble(10s)窗按seller相连 | 窗口对齐的双流window join候选 | window join（以EXPLAIN确认） |
| q13 | `bid`按proctime lookup join `side_input` | 维表lookup join | processing-time lookup join |
| q20 | `bid`连`auction`且category=10 | 内join宽投影 | join吞吐 |
| q23 | `bid`连`person`连`auction` | 三流join级联 | Join节点拆解，不预设独立多路算子 |

### 窗口与聚合语义

| 查询 | 形状 | 被测特性 | 适合验证 |
|---|---|---|---|
| q17 | 按auction+天：8个聚合调用，含3个FILTER COUNT及MIN/MAX/AVG/SUM | 多聚合与FILTER | 聚合正确性 |
| q4 | 内层按auction取`MAX(price)`，外层按category取`AVG` | 嵌套两层聚合 | group聚合链 |
| q5 | hop(2s/10s)按auction计数，取每窗最大后回联 | hopping窗口聚合＋结果Join | 窗口聚合与Join计划辨识 |
| q11 | 按bidder的session(10s)计数 | legacy session窗口 | session窗口聚合 |
| q12 | 处理时间tumble(10s)计数 | 处理时间窗口 | proc-time窗口聚合 |
| q15 | 按天分组，12个COUNT/DISTINCT COUNT调用，其中9个带FILTER | 多聚合、FILTER与DISTINCT | 聚合广度 |
| q16 | q15的12个调用加channel分组及`MAX(HH:mm)`，共13个 | 更高基数分组与额外MAX | 额外分组键下的聚合 |

### 排名与去重

| 查询 | 形状 | 被测特性 | 适合验证 |
|---|---|---|---|
| q19 | 按auction价格降序取rank≤10 | Top-N排名并输出rank | Top-N算子——首选 |
| q9 | `auction`乘`bid`，每auction按复合排序取rank≤1 | Join后的Top-1 Rank | Top-1 Rank与宽投影 |
| q18 | 按(bidder, auction)取最新时间的rank≤1 | rowtime最新值去重 | Deduplicate/Rank优化辨识 |
| q6 | 每auction最高价bid后按seller取10行滑动`AVG` | 排名输入上的滑动行窗口 | 不可运行——nexmark源码标注不支持 |

场景选查一行一条：表达式工作从q1/q2起步，加q10/q21/q22，UDF接入再上q14；聚合工作从q17起步，拓宽到q15/q16/q4；算子工作取q3/q5/q8/q13/q18/q19；性能工作用q0当吞吐基线，改动涉及哪些查询就重放哪些。

算子与函数参数的分层说明见[Flink 算子参考](flink-operators/index.md)和[Flink 聚合函数参考](flink-aggregate-functions/index.md)。
