# 图数据库 TuGraph 基本操作 实验报告

> 《区块链与数字货币》实验一
> 姓名：龚贻飞　学号：2025334016　班级：2025双培保险学（智能保险）　日期：2026-12-17

---

## 一、实验目的

1. 理解图数据库与属性图模型的基本概念，理解其与关系型数据库的差异；
2. 掌握 TuGraph 图数据库在本地环境中的安装、启动与登录方法；
3. 掌握在 TuGraph 图形化界面中完成子图创建、图建模与 CSV 数据导入的完整流程；
4. 掌握使用 Cypher 语言进行图数据的增、删、改、查操作；
5. 结合比特币场外交易信任网络（BitcoinOTC）数据集，理解区块链场景下图数据的建模方法。

## 二、实验环境

| 项目 | 配置 |
|---|---|
| 操作系统 | Windows 11 家庭版（25H2，build 26200），AMD64 |
| 容器运行环境 | Docker Desktop 4.100.1（Docker 29.9.3，WSL 2 后端，Ubuntu 发行版） |
| 图数据库镜像 | `docker.m.daocloud.io/tugraph/tugraph-runtime-ubuntu18.04:4.3.1` |
| 服务程序 | `lgraph_server -d run --enable_plugin true` |
| 访问方式 | Web 界面 `http://localhost:7070`；Bolt `localhost:7687` |
| 默认账号 | `admin` / `73@TuGraph` |
| 数据持久化 | 宿主机 `D:\wangmaoning` 挂载到容器 `/mnt` |

> 版本说明：PPT 中给出的 `4.5.0` 标签仅存在于 `tugraph-runtime-centos7` 仓库，`ubuntu18.04` 仓库的最高版本为 `4.3.1`，故本实验采用 `4.3.1`。PPT 第 11 页亦提醒应以实际拉取到的镜像版本为准。

---

## 三、实验基础知识

### 3.1 图数据库与属性图模型

关系型数据库以二维表存储数据，实体间的关联通过外键与 `JOIN` 表达。当查询只涉及一两跳关联时这种方案工作良好，但区块链交易、社交网络、知识图谱这类数据天然是"网络"而非"表格"，查询往往需要沿关系连续跳转；在关系型数据库中，每多一跳就要多一次自连接，代价随跳数快速上升，也难以表达"路径"这一概念本身。

图数据库（Graph Database）以图结构直接存储数据，把"关系"提升为一等公民：数据落地时记录的就是"谁和谁相连、怎么相连"，查询时沿关系遍历即可，多跳查询无需 `JOIN`。TuGraph 采用**属性图模型（Property Graph Model）**，由三类要素构成：

| 要素 | 含义 | 本实验中的例子 |
|---|---|---|
| 顶点（vertex / node） | 图中的一个实体，由**标签（label）**声明类型，可带若干属性 | 用户 `user` |
| 边（edge / relationship） | 顶点之间的有向连接，有类型，可带权与属性 | 信任评分 `trust` |
| 属性（property） | 键值对形式的特征描述，挂在顶点或边上 | `id`、`rating`、`time` |

属性图上还可以表达**路径（path）**，即"顶点—边—顶点"的连续序列。Cypher 中约定用圆括号 `()` 表示顶点、中括号 `[]` 表示边，如 `(a)-[r]->(b)`。需要特别注意的是：**图数据库中没有"表"的概念**，只有标签、节点、关系、路径。

建模时通常遵循"实体做点、事件或关联做边"的原则。同时对照关系型数据库：其数据模型是"表、行、列、外键"，图数据库是"顶点、边、标签、属性"；关联关系在关系型数据库里是运行期 `JOIN` 计算得出，在图数据库里则在建模时即被持久化存储，因此多跳查询的代价与局部子图规模相关而非全表规模。

### 3.2 图查询语言 Cypher

Cypher 是一种**声明式**图查询语言：使用者只描述"要什么"，不描述"怎么遍历"，由数据库引擎决定执行方式，这与 SQL 的定位相同。其核心是 `MATCH` 与 `RETURN` 的配对——`MATCH` 负责匹配满足条件的模式（类似 SQL 的 `SELECT`），`RETURN` 负责返回结果，两者必须同时使用。

本次实验中反复用到的语法约定：

- 关键字（`MATCH`、`RETURN`、`WHERE` 等）**不区分大小写**，但标签名、关系类型、属性名和属性值**区分大小写**；
- `()` 为匿名节点，匹配任意节点；`(n:user)` 给节点绑定变量并限定标签；
- `--` 表示无方向关系，`-->` 表示有方向关系，`-[r:trust]->` 同时给关系绑定变量并限定类型；
- 没有显式的 `GROUP BY`，分组行为由聚合函数隐式触发；需要多阶段聚合或过滤时用 `WITH` 把中间结果传递到下一阶段。

### 3.3 TuGraph 简介

TuGraph 是**蚂蚁集团与清华大学联合研发**的高性能图数据库，已在蚂蚁内部经历 50 万核规模的图计算集群与 300 余个实际业务场景的检验，并在国际图数据库基准测试中多次取得性能第一。其官方定位是支持大数据容量、低延迟查找与快速图分析的图数据库，技术体系覆盖**图存储、图计算、图学习、图研发平台**四个层次（官网：https://tugraph.tech/?lang=zh-CN ；社区：https://github.com/TuGraph-family/tugraph-db ）。

本实验选用 TuGraph 的原因有三：其一，它提供**图形化管理界面**，建子图、定义点边类型、导入 CSV、执行查询都可在浏览器内完成；其二，它提供 **Bolt 协议**接口，兼容 Neo4j 的 Bolt 协议，可直接复用 Neo4j 官方多语言驱动；其三，它使用 **Cypher** 作为查询语言，学习资料丰富。

本实验采用单机 Docker 镜像部署，容器对外暴露三个端口：**7070** 为 Web 管理界面与 RESTful API；**7687** 为 Bolt 协议端口；**9090** 为监控与 gRPC 端口。数据库文件默认存放在容器内 `/mnt`，因此通过 `-v` 把宿主机目录挂载到 `/mnt` 即可实现数据持久化。

### 3.4 数据集准备

按作业要求，本次选用 **BitcoinOTC** 数据集（作业二将使用 Elliptic++ Transactions 数据集，以避免重复）。

**数据集来源与含义**：BitcoinOTC 是 Stanford SNAP 发布的 *Bitcoin OTC trust weighted signed network*（https://snap.stanford.edu/data/soc-sign-bitcoin-otc.html ），记录的是用户在比特币场外交易平台上对其他用户给出的信任评分。由于比特币用户匿名，平台需要维护用户信誉以规避欺诈与高风险交易。数据格式为四列：

```
SOURCE, TARGET, RATING, TIME
```

其中 SOURCE 为评分方、TARGET 为被评分方、RATING 为评分值、TIME 为 Unix 时间戳（秒）。经下载核对，数据共 **35,592 条评分边、5,881 个用户节点**，RATING 范围 **−10 至 +10**（正向约 90%），时间覆盖 2010-11-08 至 2016-01-25，无重复边，节点 ID 为纯数字。

**选用理由**：该数据集来源于比特币场外交易的真实业务记录，与课程主题直接相关；数据体量适中，便于在实验环境内完成全量导入；结构清晰（四列），便于建图建模并自行设计查询语句。

**数据准备流程**：原始数据仅提供边表，节点 ID 出现在 SOURCE / TARGET 两列中，因此需要先对两列做并集去重，生成独立的点表。处理步骤为：① 下载并解压（UTF-8）；② 从边表两列去重得到 5,881 个唯一 ID，生成点表 `users.csv`（表头 `id`）；③ 保留 `source, target, rating, time` 四列生成边表 `trust.csv`；④ 检查无重复边、无缺失值；⑤ 对照官方统计核对行数。两个 CSV 均采用 UTF-8 编码、带表头。

---

## 四、启动 TuGraph 平台

### 4.1 环境准备

先在 Windows 上安装 Docker Desktop（Per-user 安装、WSL 2 后端），并执行 `wsl --install` 安装 WSL 2 与 Ubuntu 发行版，重启后 Docker Desktop 显示 `Engine running` 即就绪。

### 4.2 拉取镜像

由于当前网络环境下 Docker Hub 无法访问（`registry-1.docker.io` 域名解析被污染，443 端口无法连接），改用国内镜像源拉取：

```powershell
docker pull docker.m.daocloud.io/tugraph/tugraph-runtime-ubuntu18.04:4.3.1
```

镜像约 5 GB、13 层，拉取成功。

### 4.3 启动容器

```powershell
docker run -d --name tugraph_demo -v D:\wangmaoning:/mnt -p 7070:7070 -p 7687:7687 `
  docker.m.daocloud.io/tugraph/tugraph-runtime-ubuntu18.04:4.3.1 `
  lgraph_server -d run --enable_plugin true
```

参数说明：`-d` 后台运行；`-v` 将宿主机 `D:\wangmaoning` 挂载到容器 `/mnt`，实现数据持久化；`-p` 映射 Web 界面（7070）与 Bolt（7687）端口；`lgraph_server -d run --enable_plugin true` 为容器内执行的服务命令。容器随后设置重启策略 `docker update --restart unless-stopped tugraph_demo`，避免电脑重启后需手动启动。

### 4.4 登录

浏览器访问 `http://localhost:7070`，使用默认账号 `admin`、密码 `73@TuGraph` 登录，进入图数据库工作台（图 1）。

> **图 1** 登录成功后的 TuGraph 主界面（地址栏 localhost:7070）
>
> ![图 1 登录成功后主界面](01-login-success.png)

**遇到的问题及解决**：

| 问题 | 原因 | 解决 |
|---|---|---|
| `docker pull` 报 `not found` | 拉取的是 `4.5.0` 标签，该标签仅存在于 centos7 仓库，ubuntu18.04 仓库最高为 4.3.1 | 改用 `4.3.1` 标签 |
| 直连 Docker Hub 卡住 / 失败 | 网络环境无法访问 Docker Hub（DNS 污染） | 改用国内镜像源 `docker.m.daocloud.io` |
| 第二次启动时报 `index value already exists` | 同一 `id` 已存在（主键唯一索引冲突），重复执行了 CREATE | 先 MATCH 确认节点是否已存在，避免重复创建 |
| 电脑重启后容器未自动运行 | 未设置重启策略 | `docker update --restart unless-stopped` |

---

## 五、图建模

在 TuGraph 的「建模」页面中新建子图并定义标签。

### 5.1 新建子图

点击顶部「新建子图」，填写子图名称 `bitcoin_otc`、描述 `BitcoinOTC trust network`，`max_size_GB` 设为 20（子图容量上限，本实验数据量远小于该值），异步开关保持 `true`，点击创建。

### 5.2 顶点标签

在「顶点标签」页签点击「+ 顶点标签」，创建：

- 标签名：`user`
- 属性：`id`，类型 `INT64`，不可为空，设为**主键**

`id` 是用户节点在原始数据中的唯一编号，设为主键后由 TuGraph 自动建立唯一索引。

### 5.3 关系标签

在「关系标签」页签点击「+ 关系标签」，创建：

- 标签名：`trust`
- 起始标签：起点 `user`、终点 `user`
- 属性：`rating`（`INT32`，不可为空）、`time`（`INT64`，不可为空）

> **图 2** 建模完成后的模型视图（user 节点与 trust 自环）
>
> ![图 2 建模界面](02-model.png)

最终模型：一张由用户组成的信任网络，边带评分值与时间戳，与原始数据的 `SOURCE, TARGET, RATING, TIME` 一一对应。

---

## 六、数据导入

进入「导入」页面，选择子图 `bitcoin_otc`，编码格式保持 `UTF-8`，分两次导入。

### 6.1 导入点表 users.csv

1. 点击「选择文件」→ 选择 `users.csv`；
2. 在文件行中点击「开始映射」；将「从第 1 行开始导入」改为 **2**（跳过 CSV 表头）；
3. 在列映射下拉框中选中 `id`，点击「映射」，状态变为「已映射」；
4. 点击「导入」，进度 100%（图 3）。

> **图 3** 点表 users.csv 导入成功
>
> ![图 3 点表导入成功](03-users-import.png)

### 6.2 导入边表 trust.csv

1. 点击「选择文件」→ 选择 `trust.csv`；
2. 该行的「选择标签」改为 **边** + `trust`；
3. 点击「开始映射」：「从第 1 行开始导入」改为 **2**（跳过表头 `source,target,rating,time`）；
4. 映射四列：`source`→起点 `user`、`target`→终点 `user`、`rating`→`rating`、`time`→`time`，点击「映射」；
5. 点击「导入」，进度 100%（图 4）。

> **图 4** 边表 trust.csv 导入成功
>
> ![图 4 边表导入成功](04-trust-import.png)

### 6.3 导入结果验证

在「查询」页中统计点数与边数：

```cypher
MATCH (u:user) RETURN count(u) AS userCount
```
返回 **5881**，与原始数据的 5,881 个用户一致。

```cypher
MATCH ()-[r:trust]->() RETURN count(r) AS trustCount
```
返回 **35592**，与原始数据的 35,592 条评分边一致（图 5）。

> **图 5** 导入后点数与边数验证
>
> ![图 5 数量验证](05-count.png)

数据导入完整，建模与导入阶段完成。

---

## 七、Cypher 语句示例

### 7.1 基础查询（1 例）

查询用户 1 给出评分最高的 10 条记录：

```cypher
MATCH (u:user {id: 1})-[r:trust]->(v:user)
RETURN v.id AS target, r.rating AS rating
ORDER BY r.rating DESC
LIMIT 10
```

结果：用户 1 给 4 号用户打了 10 分（最高），给 7、1615、17 号各打 9 分，其后是多位 8 分用户（图 6）。

> **图 6** 基础查询结果
>
> ![图 6 基础查询结果](06-basic-query.png)

### 7.2 复杂查询（1 例）

使用 `WITH` 做两阶段聚合：先统计每个用户被评分次数与平均分，再筛选被评分次数不少于 20 的用户，按次数降序取前 10：

```cypher
MATCH (u:user)-[r:trust]->(v:user)
WITH v, count(r) AS times, avg(r.rating) AS avgRating
WHERE times >= 20
RETURN v.id AS userId, times, avgRating
ORDER BY times DESC
LIMIT 10
```

该查询包含聚合函数（COUNT、AVG）、`WITH` 中间结果传递、`WHERE` 过滤、排序与 `LIMIT`，属于复杂查询（图 7）。结果前几行如下：

| userId | times（被评次数） | avgRating（平均评分） |
|---|---|---|
| 35 | 535 | 1.899 |
| 2642 | 412 | 2.527 |
| 1810 | 311 | 0.740 |
| 2028 | 279 | 0.724 |
| 905 | 264 | 0.609 |
| 1 | 226 | 3.544 |

> **图 7** 复杂查询结果
>
> ![图 7 复杂查询结果](07-complex-query.png)

可见 35 号用户被评分次数最多（535 次），但其平均评分并不高（1.90），说明"被评价得多"并不等于"口碑好"。

### 7.3 增删改查（CRUD）示例

为演示写操作且不污染原始数据，使用临时用户 `id = 99999`，操作完成后清理。

**（1）增：创建临时用户节点**

```cypher
CREATE (u:user {id: 99999}) RETURN u
```

**（2）增：创建从用户 1 指向临时用户的评分边**

```cypher
MATCH (a:user {id: 1}), (b:user {id: 99999})
CREATE (a)-[r:trust {rating: 3, time: 1500000000}]->(b)
RETURN r
```

> **图 8** 新增节点与边（图为 2 个 user 节点、1 条 trust 边）
>
> ![图 8 新增节点与边](08-create-edge.png)

**（3）改：将评分由 3 改为 9**

```cypher
MATCH (a:user {id: 1})-[r:trust]->(b:user {id: 99999})
SET r.rating = 9
RETURN r.rating AS rating
```
返回 `rating = 9`（图 9）。

**（4）查：确认修改后的值**

```cypher
MATCH (a:user {id: 1})-[r:trust]->(b:user {id: 99999})
RETURN a.id AS source, b.id AS target, r.rating AS rating, r.time AS time
```
返回 `1 | 99999 | 9 | 1500000000`。

**（5）删：先删边，再删点**

```cypher
MATCH (a:user {id: 1})-[r:trust]->(b:user {id: 99999})
DELETE r
```
```cypher
MATCH (b:user {id: 99999})
DELETE b
```

**（6）验证清理结果**

```cypher
MATCH (b:user {id: 99999}) RETURN count(b) AS left
```
返回 `0`。

```cypher
MATCH (u:user) RETURN count(u) AS userCount
```
返回 **5881**，图恢复到导入后的初始状态。

> **图 9** 修改 rating 为 9
>
> ![图 9 修改结果](09-update-rating.png)

> 说明：`DELETE` 用于删除节点和关系，`REMOVE` 用于删除属性或标签；删除节点前需先删除其关联的边（或使用 `DETACH DELETE`），否则会报错。

---

## 八、实验总结

本次实验完成了 TuGraph 图数据库从环境搭建、镜像拉取、容器启动、登录，到图建模、数据导入、Cypher 查询与增删改查的完整流程，并以 BitcoinOTC 比特币场外交易信任评分数据完成了一次真实的图数据建模实践。

主要收获：

1. **理解了图数据库的"关系即一等公民"**。本实验中"某个用户被谁评分、评分多少、这些人还评过谁"这类多跳问题，用 `MATCH (a)-[r1]->(b)-[r2]->(c)` 一条语句即可表达；若用关系型数据库需要多层自连接。
2. **掌握了属性图建模的取舍**。本数据只有"评分"一种关系，且方向明确（评分方→被评分方）；选择 `user` 作点、`trust` 作边后，评分值与时间戳自然落在边属性上，与原始 CSV 的 SOURCE / TARGET / RATING / TIME 完全对应。
3. **掌握了 TuGraph 的可视化建模与导入流程**。包括子图创建、顶点/关系标签定义、主键设置、CSV 编码与表头处理、列到属性的映射、起点列/终点列指定等细节。表头跳过（从第 2 行开始导入）是本次实操中容易出错的点。
4. **认识到"主键唯一索引"的约束**。重复执行 CREATE 同一 id 会报 `index value already exists`，这是主键唯一性的体现。

遇到的困难与解决：一是 Docker Hub 在国内网络无法访问，通过国内镜像源解决；二是 PPT 给出的 `4.5.0` 标签在 `ubuntu18.04` 仓库不存在，通过检索仓库标签改用实际可用的 `4.3.1`；三是 WSL 2 未预先安装，通过 `wsl --install` 补齐。这些问题都加深了对 Docker、镜像仓库与 TuGraph 版本管理的理解。

---

## 九、报告提交

本报告以公开仓库形式发布于 GitHub，并已按课程要求在对应作业中提交了仓库链接。
