# 专业书籍精读清单 Books Reading List（按书聚类 · 逐章排开）

BigCat 人工维护的计算机 / 软件经典书清单。**按书成簇、簇内按原书章节顺序排开**，一次把一本
书连着逐章读透。首本 DDIA，日后可在下面另起 `## 书名` 簇加新书（如 SICP、CSAPP、《TCP/IP
详解》、《数据库系统概念》……）。

> **选题 / 编号规则**
> - routine 每次从清单**顶部往下**挑第一个「slug 还没做过」的章（做没做看 `ls *-book*.html`，
>   去掉 `-bookN` 后缀按 slug 判断）。簇内顺序即优先级，从上往下逐章做即可。
> - 文件名 `book{N}` 的 **N 用写作顺序的下一个编号**（现有最大 N + 1），**与本清单的章号解耦**——
>   重排清单、插新书都不会打乱已发布文件（N 只递增）。
> - 这份清单**人工策划、routine 只读不改**（`publish.sh` 硬卡 TOPICS.md 改动）。清单全做完就发
>   PushNotification 请 BigCat 续单（加新书 / 新章）、本次不发布。
> - 要加书：在下面另起一个 `## 书名 · 作者 · 年份` 簇，簇内按原书章节顺序一行一章；别打散到别处。

> **当前优先级：先写 Alex Xu 两卷（Vol 1 → Vol 2），写完再往下走。**
> 2026-09-04 由 BigCat 指定，所以这两簇被提到清单最顶——routine 取的是「从顶往下第一个未做的 slug」，
> 之后往下面任何书簇里补章都不会插到 Xu 前面。Xu 写完后顺序自然回到 DDIA → CD → SRE → … 的原序列。

## System Design Interview Vol 1 — An Insider's Guide · Alex Xu · 2020
系统设计面试的通行底本。**与本仓其他书最大的不同：它是案例制不是概念制**——每章从需求澄清一路走到 API、数据模型、组件演进，示范的是「怎么把一道开放题做完」。精读时保留这条主线，别拆成概念清单。**全书 16 章全收。**
### Part I · 方法与基础（Ch1–3）
- **Ch1 从零到百万用户** — Scale From Zero To Millions Of Users — 单机怎么一步步长成分层集群：加缓存、加从库、加负载均衡、拆数据层，每一步解决的到底是哪个瓶颈（slug: `sdi1-ch01-scale-to-millions`）· xref: `sd:scalability-day1`, `sd:caching-day2`, `sd:sharding-day4`
- **Ch2 粗略估算** — Back-of-the-Envelope Estimation — 2 的幂、延迟数字、可用性九位数：怎么在白板上把 QPS / 存储 / 带宽算到量级正确（slug: `sdi1-ch02-back-of-envelope-estimation`）· xref: `sd:capacity-estimation-day26`, `sd:cost-capacity-engineering-day27`
- **Ch3 系统设计面试框架** — A Framework for System Design Interviews — 四步法：澄清需求 → 高层设计 → 深挖 → 收尾，以及面试官到底在评估什么（slug: `sdi1-ch03-interview-framework`）· xref: `sd:system-design-interview-day25`, `sd:capacity-estimation-day26`
### Part II · 系统案例（Ch4–15）
- **Ch4 设计限流器** — Design a Rate Limiter — 令牌桶 / 漏桶 / 滑动窗口各挡住什么，以及限流器该放在哪一层、分布式下的竞态怎么处理（slug: `sdi1-ch04-rate-limiter`）· xref: `sd:rate-limiting-day10`, `sd:api-design-day9`
- **Ch5 设计一致性哈希** — Design Consistent Hashing — 取模分片一加机器就全盘搬迁，一致性哈希用环 + 虚拟节点把搬迁量降到 1/N（slug: `sdi1-ch05-consistent-hashing`）· xref: `sd:sharding-day4`, `sd:replication-day5`
- **Ch6 设计键值存储** — Design a Key-Value Store — Dynamo 那一整套：quorum NWR、向量时钟、Merkle 树反熵、gossip 与 hinted handoff 怎么拼成一个无主存储（slug: `sdi1-ch06-key-value-store`）· xref: `sd:database-selection-day3`, `sd:consistency-day6`, `sd:storage-engine-day47`
- **Ch7 设计分布式唯一 ID** — Design a Unique ID Generator in Distributed Systems — 为什么自增主键在分布式下不成立，Snowflake 的时间戳 + 机器号 + 序列号怎么换来有序且无协调（slug: `sdi1-ch07-unique-id-generator`）· xref: `sd:unique-id-generation-day11`
- **Ch8 设计短网址服务** — Design a URL Shortener — 读多写少的极端形态：ID 编码成 base62、缓存命中率决定成本、301 与 302 的分析权衡（slug: `sdi1-ch08-url-shortener`）· xref: `sd:unique-id-generation-day11`, `sd:caching-day2`, `sd:rate-limiting-day10`
- **Ch9 设计网页爬虫** — Design a Web Crawler — URL frontier 的礼貌队列 + 优先级队列双层设计、robots.txt、内容去重与爬虫陷阱（slug: `sdi1-ch09-web-crawler`）· xref: `sd:search-system-day12`, `sd:message-queue-day8`, `sd:rate-limiting-day10`
- **Ch10 设计通知系统** — Design a Notification System — 可靠性全押在你控制不了的第三方通道（APNs / FCM / SMS）上：扇出、重试、去重与限流怎么设计（slug: `sdi1-ch10-notification-system`）· xref: `sd:message-queue-day8`, `sd:reliability-day23`, `sd:chat-system-day15`
- **Ch11 设计信息流** — Design a News Feed System — 写时扇出 vs 读时扇出，以及名人账号为什么必须走混合策略（slug: `sdi1-ch11-news-feed`）· xref: `sd:feed-system-day14`, `sd:caching-day2`
- **Ch12 设计聊天系统** — Design a Chat System — 长连接接入层、消息 ID 的有序性、已读回执与离线推送，1v1 与群聊的存储差别（slug: `sdi1-ch12-chat-system`）· xref: `sd:chat-system-day15`, `sd:realtime-systems-day34`
- **Ch13 设计搜索自动补全** — Design a Search Autocomplete System — Trie 怎么撑住每敲一个字母一次查询：前缀缓存、Top-k 预存、离线聚合与 trie 分片（slug: `sdi1-ch13-search-autocomplete`）· xref: `sd:search-system-day12`, `sd:caching-day2`, `sd:cdn-edge-day28`
- **Ch14 设计 YouTube** — Design YouTube — 转码流水线的 DAG 分解、分片上传、CDN 分层与冷热内容的成本取舍（slug: `sdi1-ch14-youtube`）· xref: `sd:video-streaming-day16`, `sd:cdn-edge-day28`, `sd:object-storage-day29`
- **Ch15 设计 Google Drive** — Design Google Drive — 文件同步这一层：块级切分与去重、增量同步、修订历史，以及多端离线后的冲突怎么收敛（slug: `sdi1-ch15-google-drive`）· xref: `sd:object-storage-day29`, `sd:collaborative-editing-day45`, `sd:consistency-day6`
- **Ch16 学习的延续** — The Learning Continues — 面试之后怎么接着长：真实系统的架构资料从哪读、怎么把一次次设计练习变成长期能力（slug: `sdi1-ch16-learning-continues`） · xref: `sd:system-design-interview-day25`

## System Design Interview Vol 2 · Alex Xu & Sahn Lam · 2022
第二卷全部是案例，且比第一卷更深、更贴近真实工程——**造轮子的内部构造**（自己实现消息队列 / 对象存储）与**低延迟确定性系统**（交易所撮合）是它独有的两条线，本仓其他书都没有。
- **Ch1 设计附近服务** — Proximity Service — 把球面切成可索引的格子：geohash / 四叉树 / S2 各自的边界问题与半径查询（slug: `sdi2-ch01-proximity-service`）· xref: `sd:geo-system-day19`, `sd:sharding-day4`
- **Ch2 设计附近的好友** — Nearby Friends — 从静态兴趣点到高频移动的活人：位置流的发布订阅、Redis pub/sub 的扇出与陈旧位置的过期（slug: `sdi2-ch02-nearby-friends`）· xref: `sd:geo-system-day19`, `sd:chat-system-day15`, `sd:realtime-systems-day34`
- **Ch3 设计 Google Maps** — Google Maps — 地图瓦片的分级预渲染、路网图上的最短路与 contraction hierarchies、ETA 与实时导航重算（slug: `sdi2-ch03-google-maps`）· xref: `sd:geo-system-day19`, `sd:cdn-edge-day28`
- **Ch4 设计分布式消息队列** — Distributed Message Queue — 亲手造一个 Kafka：分段日志的磁盘布局、ISR 副本同步、消费者 rebalance 与元数据存哪（slug: `sdi2-ch04-distributed-message-queue`）· xref: `sd:message-queue-day8`, `sd:storage-engine-day47`, `sd:replication-day5`
- **Ch5 设计监控告警系统** — Metrics Monitoring and Alerting System — 时序数据的写入放大与降采样、拉 vs 推的采集模型、告警规则引擎与去重收敛（slug: `sdi2-ch05-metrics-monitoring`）· xref: `sd:observability-day21`, `sd:low-base-rate-alerting-day51`, `sd:data-processing-day20`
- **Ch6 设计广告点击聚合** — Ad Click Event Aggregation — 钱挂在聚合结果上时的流处理：点击去重、迟到数据回补、对账，以及大广告主的热点分片（slug: `sdi2-ch06-ad-click-aggregation`）· xref: `sd:data-processing-day20`, `sd:data-lakehouse-day38`, `sd:message-queue-day8`
- **Ch7 设计酒店预订系统** — Hotel Reservation System — 有限库存的并发争抢：超卖怎么防、悲观锁 vs 乐观版本号、临时占位与幂等下单（slug: `sdi2-ch07-hotel-reservation`）· xref: `sd:distributed-transactions-day7`, `sd:consistency-day6`, `sd:api-design-day9`
- **Ch8 设计分布式邮箱服务** — Distributed Email Service — 海量小对象的元数据难题：邮件正文与附件分离存储、按用户分区的收件箱索引与全文检索（slug: `sdi2-ch08-distributed-email`）· xref: `sd:object-storage-day29`, `sd:search-system-day12`, `sd:sharding-day4`
- **Ch9 设计对象存储** — S3-like Object Storage — 数据面与元数据面分离、纠删码怎么用 1.5 倍空间换 11 个 9、大对象分片上传与版本控制（slug: `sdi2-ch09-object-storage`）· xref: `sd:object-storage-day29`, `sd:replication-day5`, `sd:consistency-day6`
- **Ch10 设计实时排行榜** — Real-time Gaming Leaderboard — Redis sorted set 撑到多大就撑不住了：按分数分桶分片、查排名的近似解与精确解的代价差（slug: `sdi2-ch10-gaming-leaderboard`）· xref: `sd:database-selection-day3`, `sd:sharding-day4`, `sd:caching-day2`
- **Ch11 设计支付系统** — Payment System — 支付进出账的双向流、幂等键、与第三方 PSP 的对账，以及失败重试怎么不重复扣款（slug: `sdi2-ch11-payment-system`）· xref: `sd:payments-day17`, `sd:distributed-transactions-day7`, `sd:reliability-day23`
- **Ch12 设计数字钱包** — Digital Wallet — 从分布式事务一路推到事件溯源 + CQRS + Raft 复制状态机：让账本可重放、可审计、可恢复（slug: `sdi2-ch12-digital-wallet`）· xref: `sd:payments-day17`, `sd:consensus-coordination-day46`, `sd:distributed-transactions-day7`
- **Ch13 设计证券交易所** — Stock Exchange — 全书最反直觉的一章：订单簿 + 单线程确定性撮合 + 定序器，靠不分布式换微秒级与可重放（slug: `sdi2-ch13-stock-exchange`）· xref: `sd:realtime-systems-day34`, `sd:networking-fundamentals-day48`, `sd:observability-day21`

## Machine Learning System Design Interview · Ali Aminian & Alex Xu · 2023
Xu 系统设计三部曲的第二部，**把「设计一个系统」换成「设计一个带模型的系统」**。结构与前两卷同源：Ch1 是七步框架，Ch2–11 是十道真题。难点不在模型本身，而在模型之外——数据从哪来、特征怎么算、离线指标涨了线上为什么不涨、上线后怎么发现它悄悄变坏。**全书 11 章全收。**
### Part I · 框架（Ch1）
- **Ch1 引论与概览** — Introduction and Overview — ML 系统设计的七步框架：澄清需求 → 把业务问题翻译成 ML 问题 → 数据准备 → 特征工程 → 模型选型 → 离线/在线评估 → 部署与监控（slug: `mlsdi-ch01-introduction-and-overview`） · xref: `sd:feature-platform-day40`, `sd:system-design-interview-day25`, `aiml:evaluation-benchmarks-day15`
### Part II · 十道真题（Ch2–11）
- **Ch2 视觉搜索系统** — Visual Search System — 以图搜图：表示学习把图片压成向量、对比损失怎么训，以及十亿级图库里近似最近邻的代价（slug: `mlsdi-ch02-visual-search-system`） · xref: `sd:hybrid-search-day31`, `aiml:semantic-search-day22`, `paper:clip-paper6`
- **Ch3 Google 街景模糊化** — Google Street View Blurring System — 用目标检测做隐私合规：漏检一张人脸和误糊一块招牌的代价完全不对称，阈值该往哪边偏（slug: `mlsdi-ch03-street-view-blurring`） · xref: `sd:privacy-compliance-day43`, `aiml:cnn-vision-day18`, `paper:deep-residual-learning-paper2`
- **Ch4 YouTube 视频搜索** — YouTube Video Search — 视觉与文本双路表示：标题、字幕、画面各出一路，怎么融合成一个可排序的相关性分（slug: `mlsdi-ch04-youtube-video-search`） · xref: `sd:search-system-day12`, `aiml:multimodal-day23`, `paper:attention-is-all-you-need-paper1`
- **Ch5 有害内容检测** — Harmful Content Detection — 多模态融合与多任务学习，以及低底率下阈值怎么定、人工复审队列怎么接（slug: `mlsdi-ch05-harmful-content-detection`） · xref: `sd:low-base-rate-alerting-day51`, `sd:privacy-compliance-day43`, `aiml:fairness-bias-day51`
- **Ch6 视频推荐系统** — Video Recommendation System — 召回 + 排序两段式：协同过滤与内容式各补对方的短板，冷启动和曝光偏差怎么治（slug: `mlsdi-ch06-video-recommendation`） · xref: `sd:recommendation-system-day13`, `sd:feature-platform-day40`
- **Ch7 活动推荐系统** — Event Recommendation System — 全书特征工程最重的一章：时间、地点、社交关系怎么编码成模型吃得下的特征（slug: `mlsdi-ch07-event-recommendation`） · xref: `sd:recommendation-system-day13`, `sd:geo-system-day19`
- **Ch8 社交平台广告点击预测** — Ad Click Prediction on Social Platforms — CTR 预估：特征交叉怎么做、为什么必须在线学习，以及概率校准为什么在计费场景里是硬需求（slug: `mlsdi-ch08-ad-click-prediction`） · xref: `sd:data-processing-day20`, `sd:feature-platform-day40`, `aiml:classic-ml-day16`
- **Ch9 民宿相似房源** — Similar Listings on Vacation Rental Platforms — 用一次浏览会话里的共现关系学 embedding（Airbnb 那一套），冷启动靠属性回退（slug: `mlsdi-ch09-similar-listings`） · xref: `sd:recommendation-system-day13`, `aiml:representation-geometry-day30`, `paper:word2vec-paper4`
- **Ch10 个性化信息流** — Personalized News Feed — 多目标排序：点赞、评论、转发、停留时长各训练一个头，权重怎么定、怎么防止单一目标吃掉体验（slug: `mlsdi-ch10-personalized-news-feed`） · xref: `sd:feed-system-day14`, `sd:recommendation-system-day13`
- **Ch11 你可能认识的人** — People You May Know — 社交图上的链接预测：从共同好友的朴素启发式，一路走到图神经网络（slug: `mlsdi-ch11-people-you-may-know`） · xref: `aiml:graph-ml-day37`, `sd:recommendation-system-day13`, `paper:pregel-paper22`

## Generative AI System Design Interview · Ali Aminian, Hao Sheng & Alex Xu · 2024
三部曲的第三部，2024 年 11 月出版，是本仓时效性最强的一本。**与上一部的根本差别：生成式系统没有标准答案**——评估要靠人或模型当裁判、成本按 token 走、失败方式是「错得流畅」而不是「报错」。Ch1 框架，Ch2–11 十道真题，从智能补全、翻译、聊天助理一路到扩散模型与文生视频。（署名：封面与 Amazon 列 Aminian & Sheng，出版方 ByteByteGo 的发布公告把 Alex Xu 一并列为作者。）**全书 11 章全收。**
### Part I · 框架（Ch1）
- **Ch1 引论与概览** — Introduction and Overview — 生成式系统设计的七步框架，以及它和判别式 ML 系统的根本差别：评估没有标准答案、成本按 token 走、失败方式是「错得流畅」（slug: `gaisdi-ch01-introduction-and-overview`） · xref: `sd:llm-serving-day32`, `sd:fail-obviously-day54`, `aiml:evaluation-benchmarks-day15`
### Part II · 十道真题（Ch2–11）
- **Ch2 Gmail 智能撰写** — Gmail Smart Compose — 实时补全：延迟预算直接把模型规模钉死，解码要在几十毫秒内出词，还不能打断打字的人（slug: `gaisdi-ch02-gmail-smart-compose`） · xref: `sd:llm-serving-day32`, `aiml:decoding-sampling-day45`, `aiml:inference-optimization-day9`
- **Ch3 Google 翻译** — Google Translate — 序列到序列的工业形态：多语言共享一个模型、低资源语言怎么办，以及 BLEU 之外怎么评（slug: `gaisdi-ch03-google-translate`） · xref: `aiml:rnn-sequence-day19`, `paper:seq2seq-paper8`, `paper:attention-is-all-you-need-paper1`
- **Ch4 ChatGPT：个人助理聊天机器人** — ChatGPT: Personal Assistant Chatbot — 预训练 → 监督微调 → RLHF 三段式，以及对话系统的记忆、工具调用与安全边界（slug: `gaisdi-ch04-chatgpt-assistant`） · xref: `sd:ai-product-backend-day33`, `aiml:agent-architectures-day5`, `paper:instructgpt-rlhf-paper14`
- **Ch5 图像描述** — Image Captioning — 视觉编码器接语言解码器：跨模态对齐怎么训，以及「描述得对不对」这件事怎么自动评（slug: `gaisdi-ch05-image-captioning`） · xref: `aiml:multimodal-day23`, `paper:clip-paper6`, `paper:vision-transformer-paper5`
- **Ch6 检索增强生成** — Retrieval-Augmented Generation — 检索质量决定回答上限：分块、混合检索、重排序，以及引用与可核验为什么是系统级需求而非产品装饰（slug: `gaisdi-ch06-retrieval-augmented-generation`） · xref: `aiml:rag-systems-day4`, `sd:ai-product-backend-day33`, `sd:hybrid-search-day31`
- **Ch7 真实人脸生成** — Realistic Face Generation — GAN 路线：生成器与判别器的博弈怎么收敛、模式崩塌是什么、FID 到底在量什么（slug: `gaisdi-ch07-realistic-face-generation`） · xref: `aiml:generative-models-day20`, `paper:generative-adversarial-networks-paper16`
- **Ch8 高分辨率图像合成** — High-Resolution Image Synthesis — 扩散模型与潜空间：为什么把去噪搬到 latent 上能把算力压下一个量级（slug: `gaisdi-ch08-high-resolution-image-synthesis`） · xref: `aiml:generative-models-day20`, `paper:ddpm-paper28`
- **Ch9 文生图** — Text-to-Image Generation — 文本条件怎么注入、无分类器引导（CFG）在调什么，以及提示词在系统层该由谁承接（slug: `gaisdi-ch09-text-to-image-generation`） · xref: `aiml:multimodal-day23`, `paper:ddpm-paper28`, `paper:clip-paper6`
- **Ch10 个性化头像生成** — Personalized Headshot Generation — 少样本个性化：整模微调 vs 适配器的取舍，以及肖像权与滥用防护怎么设计进流程（slug: `gaisdi-ch10-personalized-headshot`） · xref: `sd:privacy-compliance-day43`, `aiml:meta-learning-day39`
- **Ch11 文生视频** — Text-to-Video Generation — 时间一致性是新难点：帧间连贯怎么保、算力怎么爆炸，以及分段生成后怎么接缝（slug: `gaisdi-ch11-text-to-video-generation`） · xref: `aiml:frontier-architectures-day34`, `sd:video-streaming-day16`, `sd:cost-capacity-engineering-day27`

## DDIA — Designing Data-Intensive Applications · Martin Kleppmann · 2017

数据密集型应用设计。围绕**可靠、可扩展、可维护**三条主线，把「数据系统怎么选型、怎么权衡」讲
成一套通用心智——现代后端 / 分布式 / 数据库面试与架构决策的公认底本。三部分：基础 → 分布式数据
→ 派生数据。

### Part I. 数据系统的基石（Foundations of Data Systems）
- **Ch1 可靠、可扩展、可维护的应用** — Reliable, Scalable, and Maintainable Applications — 先立三把尺子（可靠/可扩展/可维护），教你用负载参数、响应时间百分位量化「系统好不好」（slug: `ddia-ch01-reliable-scalable-maintainable`）
- **Ch2 数据模型与查询语言** — Data Models and Query Languages — 关系 / 文档 / 图三种数据模型各擅长什么，以及声明式查询为何胜过命令式（slug: `ddia-ch02-data-models-query-languages`）
- **Ch3 存储与检索** — Storage and Retrieval — 数据库底层怎么存怎么找：日志结构 / LSM-tree vs B-tree，OLTP vs 列式 OLAP（slug: `ddia-ch03-storage-and-retrieval`）
- **Ch4 编码与演化** — Encoding and Evolution — 数据怎么序列化、schema 怎么在不停机的前提下前后兼容地演化（slug: `ddia-ch04-encoding-and-evolution`）

### Part II. 分布式数据（Distributed Data）
- **Ch5 复制** — Replication — 同一份数据放多台机器：单主 / 多主 / 无主，以及复制滞后带来的一致性坑（slug: `ddia-ch05-replication`）
- **Ch6 分区** — Partitioning — 一份数据太大切成片：按键范围还是按哈希，热点与再平衡怎么办（slug: `ddia-ch06-partitioning`）
- **Ch7 事务** — Transactions — ACID 到底保证了什么，隔离级别与并发异常（脏读 / 幻读 / 写偏斜）（slug: `ddia-ch07-transactions`）
- **Ch8 分布式系统的麻烦** — The Trouble with Distributed Systems — 部分失效、不可靠时钟、网络与进程停顿：为什么分布式这么难（slug: `ddia-ch08-trouble-with-distributed-systems`）
- **Ch9 一致性与共识** — Consistency and Consensus — 线性一致、全序广播与共识（Paxos/Raft 之魂），CAP 之后真正该知道的（slug: `ddia-ch09-consistency-and-consensus`）

### Part III. 派生数据（Derived Data）
- **Ch10 批处理** — Batch Processing — MapReduce 及其后：把海量数据当不可变输入、批量算出派生结果（slug: `ddia-ch10-batch-processing`）
- **Ch11 流处理** — Stream Processing — 把数据当**永不结束的事件流**实时处理，事件溯源与流表二象性（slug: `ddia-ch11-stream-processing`）
- **Ch12 数据系统的未来** — The Future of Data Systems — 把整本书拧成一条主张：以数据流 / unbundling 重新组织数据系统，兼顾正确性（slug: `ddia-ch12-future-of-data-systems`）

## Continuous Delivery — Reliable Software Releases through Build, Test, and Deployment Automation · Jez Humble & David Farley · 2010

持续交付的奠基之作。**核心主张：让软件随时可发布**——靠部署流水线（deployment pipeline）把构建、测试、发布全自动化，把「发布」从高风险事件变成平常事。

### Part I. 基础
- **Ch1 软件交付的难题** — The Problem of Delivering Software — 常见反模式（手工部署、发布日地狱），持续交付要解决什么（slug: `contdelivery-ch01-problem-of-delivering-software`）
- **Ch2 配置管理** — Configuration Management — 一切纳入版本控制：代码、配置、环境、依赖（slug: `contdelivery-ch02-configuration-management`）
- **Ch3 持续集成** — Continuous Integration — 频繁集成、保持主干随时可构建可测（slug: `contdelivery-ch03-continuous-integration`）
- **Ch4 测试策略** — Implementing a Testing Strategy — 测试象限与金字塔，自动化到什么程度（slug: `contdelivery-ch04-testing-strategy`）
### Part II. 部署流水线
- **Ch5 部署流水线剖析** — Anatomy of the Deployment Pipeline — 从提交到生产的自动化关卡设计（全书核心）（slug: `contdelivery-ch05-deployment-pipeline`）
- **Ch6 构建与部署脚本化** — Build and Deployment Scripting — 构建脚本本身就是生产代码：分层组织、幂等、跨环境复用，别让部署变成一堆一次性 shell（slug: `contdelivery-ch06-build-and-deployment-scripting`） · xref: `sd:deployment-release-day22`, `sd:container-orchestration-day49`
- **Ch7 提交阶段** — The Commit Stage — 快速反馈：编译、单测、静态分析（slug: `contdelivery-ch07-commit-stage`）
- **Ch8 自动化验收测试** — Automated Acceptance Testing — 面向业务的端到端自动化测试（slug: `contdelivery-ch08-automated-acceptance-testing`）
- **Ch9 非功能需求测试** — Testing Non-Functional Requirements — 容量、性能、安全这些「-ility」怎么变成流水线里能跑的自动化测试，以及压测环境的失真问题（slug: `contdelivery-ch09-testing-nonfunctional-requirements`） · xref: `sd:capacity-estimation-day26`, `sd:reliability-day23`
- **Ch10 部署与发布** — Deploying and Releasing Applications — 蓝绿 / 金丝雀、回滚、发布与部署解耦（slug: `contdelivery-ch10-deploying-and-releasing`）
### Part III. 交付生态
- **Ch11 管理基础设施与环境** — Managing Infrastructure and Environments — 基础设施即代码的雏形，环境一致性（slug: `contdelivery-ch11-managing-infrastructure`）
- **Ch12 管理数据** — Managing Data — 数据库迁移与 schema 演化如何纳入流水线（slug: `contdelivery-ch12-managing-data`）
- **Ch13 组件与依赖** — Managing Components and Dependencies — 依赖管理与组件化构建（slug: `contdelivery-ch13-components-and-dependencies`）
- **Ch14 高级版本控制** — Advanced Version Control — 分支模型的真实代价：为什么主干开发 + 特性开关胜过长期分支，以及分布式版本控制怎么改变协作（slug: `contdelivery-ch14-advanced-version-control`） · xref: `sd:deployment-release-day22`
- **Ch15 管理持续交付** — Managing Continuous Delivery — 成熟度模型、风险与合规：怎么把持续交付推销进一个组织，并让它的收益可度量（slug: `contdelivery-ch15-managing-continuous-delivery`） · xref: `sd:cost-capacity-engineering-day27`

## SRE — Site Reliability Engineering: How Google Runs Production Systems · Google（Beyer/Jones/Petoff/Murphy 编）· 2016

Google 怎么用软件工程的方法跑生产系统。**核心是把「可靠性」变成可量化、可预算的工程目标**（SLO + error budget），而不是靠英雄主义救火——云上大规模服务的运维底本。（精读技术/原则核心章，略去纯管理与组织章。）

- **Ch1 引论** — Introduction — SRE 是什么：用软件工程手段做运维，与传统 ops 的根本区别（slug: `sre-ch01-introduction`）
- **Ch2 Google 的生产环境（SRE 视角）** — The Production Environment at Google, from the Viewpoint of an SRE — Borg、GFS/Colossus、Chubby、Stubby 拼成的那台「机器」长什么样——后面所有实践的物理前提（slug: `sre-ch02-production-environment-at-google`） · xref: `sd:container-orchestration-day49`, `sd:scalability-day1`
- **Ch3 拥抱风险** — Embracing Risk — 100% 可靠既不现实也不划算，如何用错误预算（error budget）给可靠性定价（slug: `sre-ch03-embracing-risk`）
- **Ch4 服务质量目标** — Service Level Objectives — SLI / SLO / SLA 到底怎么定、怎么用来做决策（slug: `sre-ch04-service-level-objectives`）
- **Ch5 消除琐务** — Eliminating Toil — 什么是 toil、为什么要自动化掉、上限该设多少（slug: `sre-ch05-eliminating-toil`）
- **Ch6 监控分布式系统** — Monitoring Distributed Systems — 四个黄金信号（延迟/流量/错误/饱和度），告警基于症状还是原因（slug: `sre-ch06-monitoring-distributed-systems`）
- **Ch7 Google 自动化的演进** — The Evolution of Automation at Google — 自动化的层级阶梯与它的代价：自动化把人从操作里移出去，也把人从理解里移出去（slug: `sre-ch07-evolution-of-automation`） · xref: `sd:guardrails-before-scale-day41`, `sd:container-orchestration-day49`
- **Ch8 发布工程** — Release Engineering — 可复现、自动化、一致的构建与发布：Google 的 CI/CD 观（slug: `sre-ch08-release-engineering`）
- **Ch9 简单性** — Simplicity — 可靠性的敌人是复杂度，如何主动做减法（slug: `sre-ch09-simplicity`）
- **Ch10 实用告警：从时序数据出发** — Practical Alerting from Time-Series Data — Borgmon 的时序模型：把告警建立在可聚合的指标规则上，而不是逐台机器的阈值（slug: `sre-ch10-practical-alerting`） · xref: `sd:observability-day21`, `sd:low-base-rate-alerting-day51`
- **Ch12 有效排障** — Effective Troubleshooting — 系统化定位故障的方法论，而非拍脑袋猜（slug: `sre-ch12-effective-troubleshooting`）
- **Ch15 事后复盘文化** — Postmortem Culture: Learning from Failure — 无指责（blameless）复盘：从失败里学习、不追人（slug: `sre-ch15-postmortem-culture`）
- **Ch17 为可靠性做测试** — Testing for Reliability — 从单测一路到生产探针与灾难演练：测试的层级怎么对应可靠性的层级（slug: `sre-ch17-testing-for-reliability`） · xref: `sd:chaos-engineering-day44`, `sd:chaos-correctness-oracle-day52`
- **Ch18 SRE 中的软件工程** — Software Engineering in SRE — SRE 自己写产品级软件：以容量规划工具 Auxon 为例，说明为什么运维团队需要工程产出（slug: `sre-ch18-software-engineering-in-sre`） · xref: `sd:cost-capacity-engineering-day27`, `sd:capacity-estimation-day26`
- **Ch19 前端负载均衡** — Load Balancing at the Frontend — DNS、任播（anycast）与 Maglev：流量在进入数据中心之前是怎么被分派的（slug: `sre-ch19-load-balancing-frontend`） · xref: `sd:cdn-edge-day28`, `sd:networking-fundamentals-day48`
- **Ch20 数据中心内的负载均衡** — Load Balancing in the Datacenter — 子集化、加权轮询与「跛脚鸭」状态：为什么最少连接数在真实后端上会失效（slug: `sre-ch20-load-balancing-datacenter`） · xref: `sd:scalability-day1`, `sd:networking-fundamentals-day48`
- **Ch21 处理过载** — Handling Overload — 优雅降级、负载脱落（load shedding）、客户端节流（slug: `sre-ch21-handling-overload`）
- **Ch22 应对级联失效** — Addressing Cascading Failures — 一个组件拖垮全局的机理与防线（slug: `sre-ch22-addressing-cascading-failures`）
- **Ch23 管理关键状态** — Managing Critical State: Distributed Consensus for Reliability — 用分布式共识做可靠的状态复制（slug: `sre-ch23-managing-critical-state`）
- **Ch24 分布式周期任务调度** — Distributed Periodic Scheduling with Cron — 把 cron 做成分布式服务：跨机器不重复不漏跑，靠 Paxos 存状态与「宁可漏跑不可重跑」的取舍（slug: `sre-ch24-distributed-cron`） · xref: `sd:workflow-engine-day39`, `sd:consensus-coordination-day46`
- **Ch25 数据处理管线** — Data Processing Pipelines — 批 / 流管线的可靠性设计（slug: `sre-ch25-data-processing-pipelines`）
- **Ch26 数据完整性** — Data Integrity: What You Read Is What You Wrote — 「读到的就是写进的」：备份、恢复与静默损坏防护（slug: `sre-ch26-data-integrity`）
- **Ch27 大规模可靠的产品发布** — Reliable Product Launches at Scale — 发布协调工程（LCE）与发布检查单：怎么让一次面向上亿用户的上线不变成事故（slug: `sre-ch27-reliable-product-launches`） · xref: `sd:deployment-release-day22`, `sd:guardrails-before-scale-day41`
- **Ch33 从其他行业学到的教训** — Lessons Learned from Other Industries — 核电、航空、医疗怎么做可靠性：准备度演练、事故指挥体系、对人为失误的态度——哪些能搬进软件，哪些搬不了（slug: `sre-ch33-lessons-from-other-industries`） · xref: `sd:guardrails-before-scale-day41`, `sd:fat-tailed-risk-day53`, `sd:fail-obviously-day54`
- **Ch34 结语** — Conclusion — 把全书拧成一句：可靠性是可以工程化、可以预算、可以度量的，不是靠英雄主义救火换来的（slug: `sre-ch34-conclusion`） · xref: `sd:reliability-day23`
### 合辑（把多章浓缩成一篇）
- **合辑 · 值班与事故响应** — On-Call and Incident Response — 覆盖 Ch11, 13, 14, 16。把 Ch11/13/14/16 合起来看：值班健康度、事故指挥体系（IC/OL/通讯）、故障追踪——SRE 里唯一无法自动化的那部分（slug: `sre-digest01-oncall-and-incident-response`） · xref: `sd:observability-day21`, `sd:low-base-rate-alerting-day51`, `sd:fail-obviously-day54`
- **合辑 · SRE 的组织与协作** — SRE as an Organization — 覆盖 Part IV · Ch28–32。把 Part IV（Ch28–32）合起来看：新人如何被带到能值班、中断怎么管、运维过载怎么救、SRE 与开发的接洽模型怎么演化（slug: `sre-digest02-organization-and-collaboration`） · xref: `sd:guardrails-before-scale-day41`

## Accelerate — The Science of Lean Software and DevOps · Nicole Forsgren, Jez Humble, Gene Kim · 2018

用**科学方法**证明：软件交付效能能被测量、且能预测组织绩效。DORA 四大指标（部署频率/变更前置时间/变更失败率/恢复时间）的出处。（精读 Part I 研究发现，略去 Part II 统计方法论与 Part III 案例。）

- **Ch1 加速** — Accelerate — 为什么交付效能是竞争力，研究怎么做的（slug: `accelerate-ch01-accelerate`）
- **Ch2 测量效能** — Measuring Performance — 四大关键指标怎么定义、为什么是这四个（slug: `accelerate-ch02-measuring-performance`）
- **Ch3 测量并改变文化** — Measuring and Changing Culture — Westrum 组织文化模型与它为何影响绩效（slug: `accelerate-ch03-measuring-culture`）
- **Ch4 技术实践** — Technical Practices — 持续交付的哪些实践真正驱动效能（slug: `accelerate-ch04-technical-practices`）
- **Ch5 架构** — Architecture — 松耦合架构与团队自治如何解放交付速度（slug: `accelerate-ch05-architecture`）
- **Ch6 把安全融入交付** — Integrating Infosec into the Delivery Lifecycle — 左移安全（shift-left），别让安全成为最后的瓶颈（slug: `accelerate-ch06-integrating-infosec`）
- **Ch7 软件的管理实践** — Management Practices for Software — 精益管理的四要素（限制在制品、可视化、监控反馈、授权变更）如何被证明预测交付效能（slug: `accelerate-ch07-management-practices`） · xref: `sd:cost-capacity-engineering-day27`
- **Ch8 产品开发** — Product Development — 精益产品开发：小批量、可见的客户价值流、团队自主试验——技术实践与产品实践互为因果（slug: `accelerate-ch08-product-development`） · xref: `sd:deployment-release-day22`
- **Ch9 让工作可持续** — Making Work Sustainable — 减少部署痛苦与倦怠（burnout）（slug: `accelerate-ch09-making-work-sustainable`）
- **Ch10 员工满意度、认同与投入** — Employee Satisfaction, Identity, and Engagement — eNPS 与倦怠不是软指标：技术实践改善工作体验，工作体验又反过来预测组织绩效（slug: `accelerate-ch10-employee-satisfaction`） · xref: `sd:fail-obviously-day54`
- **Ch11 领导者与管理者** — Leaders and Managers — 变革型领导如何放大技术实践的效果（slug: `accelerate-ch11-leaders-and-managers`）
- **Ch16 高绩效的领导与管理** — High-Performance Leadership and Management — 以 ING 的转型为案例，把 Part I 的统计发现落成一套可执行的改进循环（slug: `accelerate-ch16-high-performance-leadership`） · xref: `sd:guardrails-before-scale-day41`
### 合辑（把多章浓缩成一篇）
- **合辑 · 研究方法篇** — The Research — 覆盖 Part II · Ch12–15。把 Part II（Ch12–15）合起来看：这本书的结论凭什么可信——潜变量、心理测量学、为什么用问卷、样本怎么取（slug: `accelerate-digest01-the-research`） · xref: `sd:low-base-rate-alerting-day51`, `sd:fat-tailed-risk-day53`

## Database Internals — A Deep Dive into How Distributed Data Systems Work · Alex Petrov · 2019

DDIA 的自然续集，往下钻一层：数据库**存储引擎**与**分布式系统**到底怎么实现。BigQuery / 列存 / 查询执行的底层机理都能在这里找到根。

### Part I. 存储引擎（Storage Engines）
- **Ch1 引论与概览** — Introduction and Overview — DBMS 架构、行存 vs 列存、内存 vs 磁盘（slug: `dbinternals-ch01-introduction-and-overview`）
- **Ch2 B-Tree 基础** — B-Tree Basics — 为什么磁盘数据库偏爱 B-Tree（slug: `dbinternals-ch02-btree-basics`）
- **Ch3 文件格式** — File Formats — 页、cell、slotted page：数据在磁盘上怎么摆（slug: `dbinternals-ch03-file-formats`）
- **Ch4 实现 B-Tree** — Implementing B-Trees — 分裂/合并、并发、页管理的工程细节（slug: `dbinternals-ch04-implementing-btrees`）
- **Ch5 事务处理与恢复** — Transaction Processing and Recovery — WAL、页缓存、ARIES 恢复（slug: `dbinternals-ch05-transaction-processing-and-recovery`）
- **Ch6 B-Tree 变体** — B-Tree Variants — Copy-on-Write、惰性 B-Tree、FD-Tree、Bw-Tree（slug: `dbinternals-ch06-btree-variants`）
- **Ch7 日志结构存储** — Log-Structured Storage — LSM-Tree：写优化存储怎么工作（BigTable/Cassandra 系）（slug: `dbinternals-ch07-log-structured-storage`）
### Part II. 分布式系统（Distributed Systems）
- **Ch8 引论与概览** — Introduction and Overview — 分布式系统的基本难题与抽象（slug: `dbinternals-ch08-distributed-introduction`）
- **Ch9 故障检测** — Failure Detection — 怎么判断一个节点挂了（心跳、φ-accrual）（slug: `dbinternals-ch09-failure-detection`）
- **Ch10 领导者选举** — Leader Election — 选主算法与脑裂防护（slug: `dbinternals-ch10-leader-election`）
- **Ch11 复制与一致性** — Replication and Consistency — 一致性模型谱系、quorum、CRDT（slug: `dbinternals-ch11-replication-and-consistency`）
- **Ch12 反熵与传播** — Anti-Entropy and Dissemination — gossip、Merkle 树、读修复（slug: `dbinternals-ch12-anti-entropy-and-dissemination`）
- **Ch13 分布式事务** — Distributed Transactions — 2PC/3PC、Percolator、Calvin（slug: `dbinternals-ch13-distributed-transactions`）
- **Ch14 共识** — Consensus — Paxos、Raft、Zab、拜占庭共识（slug: `dbinternals-ch14-consensus`）

## Chaos Engineering — System Resiliency in Practice · Casey Rosenthal & Nora Jones · 2020
混沌工程的正典，由创立这门学科的 Netflix 团队与同代实践者合写。**核心主张：可靠性不能靠「别出错」，只能靠主动制造故障去证伪你对系统的假设。** 前三章立原则，中间五章是 Slack / Google / 微软 / LinkedIn / Capital One 的一手实践，后半转向人的因素、投资回报与演进方向（持续验证、信息物理系统、安全混沌）。**全书 21 章全收，一章不跳。**
### Part I · 铺垫（Ch1–3）
- **Ch1 遭遇复杂系统** — Encountering Complex Systems — 复杂系统为什么不能靠拆开来理解：没有哪个工程师完整装得下它，故障来自组件之间而非组件本身（slug: `chaoseng-ch01-encountering-complex-systems`）· xref: `sd:chaos-engineering-day44`, `paper:no-silver-bullet-paper48`, `paper:tail-at-scale-paper27`
- **Ch2 在复杂系统里导航** — Navigating Complex Systems — 动态安全模型：经济、工作量、安全三条边界互相挤压，系统总在向失效边界漂移（slug: `chaoseng-ch02-navigating-complex-systems`）· xref: `sd:guardrails-before-scale-day41`, `sd:reliability-day23`, `paper:harvest-yield-paper56`
- **Ch3 原则总览** — Overview of Principles — 五条高级原则：建稳态假设、多样化真实事件、在生产跑、自动化持续跑、最小化爆炸半径（slug: `chaoseng-ch03-overview-of-principles`）· xref: `sd:chaos-engineering-day44`, `sd:chaos-correctness-oracle-day52`
### Part II · 原则的实战（Ch4–8）
- **Ch4 Slack 的灾难剧场** — Slack's Disasterpiece Theater — 给存量系统做混沌：先写设计文档、定预案、人在回路地演一场，而不是直接往生产扔猴子（slug: `chaoseng-ch04-slack-disasterpiece-theater`）· xref: `sd:chaos-engineering-day44`, `sd:deployment-release-day22`
- **Ch5 Google 灾难恢复演练 DiRT** — Google DiRT: Disaster Recovery Testing — 把演练做到公司规模：不只摇技术组件，也摇人员、流程、供应链——包括「关键工程师联系不上」（slug: `chaoseng-ch05-google-dirt`）· xref: `sd:chaos-engineering-day44`, `sd:reliability-day23`
- **Ch6 微软：实验的变化与优先级** — Microsoft Variation and Prioritization of Experiments — 故障空间是无穷的，所以真问题不是「怎么注入」而是「先注入哪个」——怎么排优先级（slug: `chaoseng-ch06-microsoft-variation-prioritization`）· xref: `sd:chaos-engineering-day44`, `sd:fat-tailed-risk-day53`
- **Ch7 LinkedIn：对真实用户负责** — LinkedIn Being Mindful of Members — 生产实验的伦理与工程：把爆炸半径限制到少数真人身上，并在伤害扩大前自动叫停（slug: `chaoseng-ch07-linkedin-mindful-of-members`）· xref: `sd:guardrails-before-scale-day41`, `sd:chaos-engineering-day44`
- **Ch8 Capital One：在强监管行业落地** — Capital One Adoption and Evolution of Chaos Engineering — 合规约束下怎么做混沌：从非生产环境起步、拿审计要的证据、再一步步走到生产（slug: `chaoseng-ch08-capital-one-adoption`）· xref: `sd:privacy-compliance-day43`, `sd:chaos-engineering-day44`
### Part III · 人的因素（Ch9–12）
- **Ch9 创造前瞻** — Creating Foresight — 从事后复盘转向事前想象：怎么在故障发生前把工程师心智模型里的盲区挖出来（slug: `chaoseng-ch09-creating-foresight`）· xref: `sd:observability-day21`, `sd:fail-obviously-day54`
- **Ch10 人性化的混沌** — Humanistic Chaos — 把混沌工程的方法搬到人类组织上：往团队、角色与流程里注入扰动，观察组织怎么恢复（slug: `chaoseng-ch10-humanistic-chaos`）· xref: `sd:guardrails-before-scale-day41`, `sd:fail-obviously-day54`
- **Ch11 人在回路** — People in the Loop — 什么时候该让人介入、什么时候人本身就是瓶颈：自动化与人类判断怎么分工（slug: `chaoseng-ch11-people-in-the-loop`）· xref: `sd:guardrails-before-scale-day41`, `sd:fail-obviously-day54`
- **Ch12 实验选择问题（及一个解法）** — The Experiment Selection Problem (and a Solution) — 从随机注入走向血缘驱动的故障注入（LDFI）：用数据依赖关系算出「该注入哪里」而不是靠猜（slug: `chaoseng-ch12-experiment-selection-problem`）· xref: `sd:chaos-correctness-oracle-day52`, `sd:chaos-engineering-day44`
### Part IV · 商业因素（Ch13–15）
- **Ch13 混沌工程的投资回报** — ROI of Chaos Engineering — 怎么向业务证明「什么都没发生」的价值——用 Kirkpatrick 模型把预防性工作变成可度量的东西（slug: `chaoseng-ch13-roi-of-chaos-engineering`）· xref: `sd:cost-capacity-engineering-day27`, `sd:fat-tailed-risk-day53`
- **Ch14 开放心态、开放科学与开放混沌** — Open Minds, Open Science, and Open Chaos — 混沌实验的结果为什么该像科学成果一样公开：可复现、可同行评议，以及围绕它的开源工具生态（slug: `chaoseng-ch14-open-minds-open-science`）· xref: `sd:chaos-engineering-day44`
- **Ch15 混沌成熟度模型** — Chaos Maturity Model — 用采用度 × 精细度两个维度定位团队现在在哪一格、下一步该补什么（slug: `chaoseng-ch15-chaos-maturity-model`）· xref: `sd:chaos-engineering-day44`
### Part V · 演进与结语（Ch16–21）
- **Ch16 持续验证** — Continuous Verification — 从 CI/CD 推到 CV：Netflix 的 ChAP 怎么自动选实验、自动分流、自动判定，把混沌变成流水线的一道关（slug: `chaoseng-ch16-continuous-verification`）· xref: `sd:chaos-correctness-oracle-day52`, `sd:deployment-release-day22`, `paper:tail-at-scale-paper27`
- **Ch17 走向信息物理系统** — Let's Get Cyber-Physical — 当故障会伤到人：FMEA、功能安全与软件那套「在生产里试」在物理世界的边界在哪（slug: `chaoseng-ch17-lets-get-cyber-physical`）· xref: `sd:iot-edge-day35`, `sd:fat-tailed-risk-day53`
- **Ch18 HOP 与混沌工程** — HOP Meets Chaos Engineering — 人与组织绩效的五条原则：出错是常态、责备无助于学习，以及这如何改变你设计实验的方式（slug: `chaoseng-ch18-hop-meets-chaos-engineering`）· xref: `sd:fail-obviously-day54`, `sd:guardrails-before-scale-day41`
- **Ch19 在数据库上做混沌** — Chaos Engineering on a Database — 分布式数据库怎么被系统性地摇：网络分区、时钟漂移、节点失联，以及故障下的一致性怎么验（slug: `chaoseng-ch19-chaos-engineering-on-a-database`）· xref: `sd:chaos-correctness-oracle-day52`, `paper:time-clocks-ordering-paper31`, `paper:raft-paper50`
- **Ch20 安全混沌工程** — The Case for Security Chaos Engineering — 把安全事件当成可注入的故障：验的是检测与响应管不管用，而不是再做一次渗透测试（slug: `chaoseng-ch20-security-chaos-engineering`）· xref: `sd:security-day24`, `sd:chaos-engineering-day44`
- **Ch21 结语** — Conclusion — 把全书拧成一条主张：在没人装得下整个系统的时代，经验主义地制造故障是唯一诚实的可靠性方法（slug: `chaoseng-ch21-conclusion`）· xref: `sd:chaos-engineering-day44`

## Fundamentals of Data Engineering — Plan and Build Robust Data Systems · Joe Reis & Matt Housley · 2022

现代、云优先的数据工程全景。**把上面几本串成一条完整的数据栈**：采集→存储→转换→服务，warehouse/lakehouse/批流全覆盖——数据工程师的第一本系统读物。

### Part I. 基础与构件
- **Ch1 何谓数据工程** — Data Engineering Described — 数据工程师到底做什么，与数据科学的边界（slug: `dataeng-ch01-data-engineering-described`）
- **Ch2 数据工程生命周期** — The Data Engineering Lifecycle — 采集/存储/转换/服务 + 底层横切关注点（slug: `dataeng-ch02-data-engineering-lifecycle`）
- **Ch3 设计好的数据架构** — Designing Good Data Architecture — 架构原则与权衡，lakehouse/warehouse 之争（slug: `dataeng-ch03-designing-good-data-architecture`）
- **Ch4 全生命周期选型** — Choosing Technologies Across the Lifecycle — 自建 vs 托管、开源 vs 云、成本（slug: `dataeng-ch04-choosing-technologies`）
### Part II. 生命周期详解
- **Ch5 源系统数据生成** — Data Generation in Source Systems — 数据从哪来：数据库、API、CDC（slug: `dataeng-ch05-data-generation`）
- **Ch6 存储** — Storage — 对象存储、列式格式、warehouse/lakehouse 存储层（slug: `dataeng-ch06-storage`）
- **Ch7 采集** — Ingestion — 批 vs 流采集、ETL vs ELT（slug: `dataeng-ch07-ingestion`）
- **Ch8 查询、建模与转换** — Queries, Modeling, and Transformation — SQL / 查询引擎、数据建模、dbt 式转换（slug: `dataeng-ch08-queries-modeling-transformation`）
- **Ch9 为分析与 ML 服务数据** — Serving Data for Analytics, Machine Learning, and Reverse ETL — BI、分析、特征供给（slug: `dataeng-ch09-serving-data`）
### Part III. 安全与未来
- **Ch10 安全与隐私** — Security and Privacy — 数据工程师的安全责任（slug: `dataeng-ch10-security-and-privacy`）
- **Ch11 数据工程的未来** — The Future of Data Engineering — 生命周期不会消失但工具会：简化、云化，以及「数据栈再往上抽象一层」意味着什么（slug: `dataeng-ch11-future-of-data-engineering`） · xref: `sd:data-lakehouse-day38`, `sd:feature-platform-day40`

## A Philosophy of Software Design · John Ousterhout · 2nd ed 2021

短小精深的**软件设计品味**课。一条主线：**复杂度是敌人**，而复杂度来自依赖与晦涩；对策是「深模块」——简单接口包住复杂实现。全书每章一个可直接上手的判据。（全书 22 章全收；第 2 版新增 Ch21「Decide What Matters」、Ch22「Conclusion」，目录顺序已核实。）

- **Ch1 引论：一切都是复杂度** — Introduction: It's All About Complexity — 软件设计的根本目标就是压住复杂度（slug: `aposd-ch01-its-all-about-complexity`）
- **Ch2 复杂度的本质** — The Nature of Complexity — 复杂度的三种症状：变更放大、认知负担、未知的未知（slug: `aposd-ch02-nature-of-complexity`）
- **Ch3 光能跑还不够** — Working Code Isn't Enough — 战术编程 vs 战略编程：为什么「先能跑」会复利式还债（slug: `aposd-ch03-working-code-isnt-enough`）
- **Ch4 模块要「深」** — Modules Should Be Deep — 全书最核心的比喻：接口要小、实现可以厚，浅模块是复杂度之源（slug: `aposd-ch04-modules-should-be-deep`）
- **Ch5 信息隐藏与泄漏** — Information Hiding and Leakage — 什么该藏、什么算泄漏，为什么「时序分解」是常见陷阱（slug: `aposd-ch05-information-hiding`）
- **Ch6 通用模块更深** — General-Purpose Modules are Deeper — 略微通用的接口反而更简单、更好用（slug: `aposd-ch06-general-purpose-modules`）
- **Ch7 不同层，不同抽象** — Different Layer, Different Abstraction — 直通方法（pass-through）与装饰器泛滥是层次设计失败的信号（slug: `aposd-ch07-different-layer-different-abstraction`）
- **Ch8 把复杂度向下沉** — Pull Complexity Downward — 宁可模块内部难写，也别让调用方难用（slug: `aposd-ch08-pull-complexity-downward`）
- **Ch9 合还是分** — Better Together or Better Apart? — 何时该合并、何时该拆分：判据不是行数（slug: `aposd-ch09-better-together-or-apart`）
- **Ch10 把错误定义掉** — Define Errors Out of Existence — 最反直觉的一招：让异常情况在语义上不存在，而不是到处 try/catch（slug: `aposd-ch10-define-errors-out-of-existence`）
- **Ch11 设计两次** — Design it Twice — 第一版方案几乎从不是最好的，逼自己出第二套（slug: `aposd-ch11-design-it-twice`）
- **Ch12 为什么要写注释？四个借口** — Why Write Comments? The Four Excuses — 拆穿「好代码自解释」「没时间」「注释会过期」「读过的注释都没用」这四条借口（slug: `aposd-ch12-why-write-comments`）
- **Ch13 注释写「不明显」的东西** — Comments Should Describe Things That Aren't Obvious — 好注释补充代码说不出的信息，而非复述代码（slug: `aposd-ch13-comments-non-obvious`）
- **Ch14 命名** — Choosing Names — 名字是最小单位的抽象，含糊的名字预示设计有问题（slug: `aposd-ch14-choosing-names`）
- **Ch15 先写注释** — Write The Comments First — 把写注释提到写代码之前，让它变成设计工具——接口注释难写，往往说明接口本身有问题（slug: `aposd-ch15-write-comments-first`）
- **Ch16 修改已有代码** — Modifying Existing Code — 每次改动都问「如果一开始就知道这个需求，系统会长什么样」——战略式改动 vs 战术式打补丁（slug: `aposd-ch16-modifying-existing-code`）
- **Ch17 一致性** — Consistency — 一致性本身是一种抽象：「我有更好的想法」不足以构成打破既有约定的理由（slug: `aposd-ch17-consistency`）
- **Ch18 代码应当一目了然** — Code Should be Obvious — 「显而易见」是读者判定的，不是作者（slug: `aposd-ch18-code-should-be-obvious`）
- **Ch19 软件趋势** — Software Trends — 用「复杂度」这把尺子重新评估敏捷、TDD、设计模式、getter/setter——哪些真的降低了复杂度（slug: `aposd-ch19-software-trends`）
- **Ch20 为性能而设计** — Designing for Performance — 简洁与快通常同向；何时才该为性能牺牲清晰（slug: `aposd-ch20-designing-for-performance`）
- **Ch21 分清什么重要** — Decide What Matters — 第 2 版新增章：好设计的本质是把重要的和不重要的分开，然后让重要的那部分显眼（slug: `aposd-ch21-decide-what-matters`）
- **Ch22 结语** — Conclusion — 把全书收成一条判据：每次改动都问「这让系统更简单了还是更复杂了」（slug: `aposd-ch22-conclusion`）

## Software Engineering at Google · Titus Winters, Tom Manshreck, Hyrum Wright · 2020

Google 二十年工程实践的公开总结。**核心命题：软件工程 = 编程 × 时间 × 规模**——代码要活很多年、被很多人改，一切实践（测试、评审、依赖、大规模变更）都是为这个命题服务。（精读技术与流程核心章，略去纯文化 / 管理章。）

### Part I. 论题
- **Ch1 何谓软件工程** — What Is Software Engineering? — 编程是写代码，工程是让代码在时间与规模下仍然可维护；Hyrum 定律（slug: `swegoogle-ch01-what-is-software-engineering`）
### Part III. 流程
- **Ch8 风格指南与规则** — Style Guides and Rules — 规则为什么存在、怎么定、怎么自动执行（slug: `swegoogle-ch08-style-guides-and-rules`）
- **Ch9 代码评审** — Code Review — Google 的评审流程与它真正带来的收益（不只是找 bug）（slug: `swegoogle-ch09-code-review`）
- **Ch10 文档** — Documentation — 把文档当代码来维护（slug: `swegoogle-ch10-documentation`）
- **Ch11 测试总览** — Testing Overview — 为什么写测试、测试规模分类与收益模型（slug: `swegoogle-ch11-testing-overview`）
- **Ch12 单元测试** — Unit Testing — 可维护的单测：测行为不测实现（slug: `swegoogle-ch12-unit-testing`）
- **Ch13 测试替身** — Test Doubles — mock / stub / fake 的取舍与滥用代价（slug: `swegoogle-ch13-test-doubles`）
- **Ch14 更大范围的测试** — Larger Testing — 集成 / 端到端测试怎么做才不脆（slug: `swegoogle-ch14-larger-testing`）
- **Ch15 废弃** — Deprecation — 怎么体面地下线一个被广泛依赖的系统（slug: `swegoogle-ch15-deprecation`）
### Part IV. 工具
- **Ch16 版本控制与分支管理** — Version Control and Branch Management — 为什么 Google 选单体仓 + 主干开发（slug: `swegoogle-ch16-version-control`）
- **Ch17 代码搜索** — Code Search — 在几十亿行单体仓里做秒级搜索：它为什么是 Google 工程师最高频的工具，以及索引怎么建（slug: `swegoogle-ch17-code-search`） · xref: `sd:search-system-day12`
- **Ch18 构建系统与构建哲学** — Build Systems and Build Philosophy — 基于制品的构建、可复现与远端缓存（Bazel 之道）（slug: `swegoogle-ch18-build-systems`）
- **Ch19 Critique：Google 的代码评审工具** — Critique: Google's Code Review Tool — 把评审流程固化进工具：差异呈现、分析结果内联、LGTM 与所有权的权限模型（slug: `swegoogle-ch19-critique-code-review-tool`） · xref: `sd:code-review-signal-detection-day50`
- **Ch20 静态分析** — Static Analysis — 让静态分析在开发流里真正被接受的条件（slug: `swegoogle-ch20-static-analysis`）
- **Ch21 依赖管理** — Dependency Management — 菱形依赖、语义化版本的局限、活在 HEAD（slug: `swegoogle-ch21-dependency-management`）
- **Ch22 大规模变更** — Large-Scale Changes — 怎么在几百万文件上安全地做一次全局改动（slug: `swegoogle-ch22-large-scale-changes`）
- **Ch23 持续集成** — Continuous Integration — CI 在超大规模下的形态与取舍（slug: `swegoogle-ch23-continuous-integration`）
- **Ch24 持续交付** — Continuous Delivery — 小步、频繁、可回滚：把发布做成非事件（slug: `swegoogle-ch24-continuous-delivery`）
- **Ch25 计算即服务** — Compute as a Service — 从 Borg 到托管计算：把机器当抽象资源（slug: `swegoogle-ch25-compute-as-a-service`）
- **Ch26 后记** — Afterword — 把全书拧成一句：软件工程是编程乘以时间再乘以规模，三者缺一都不是这门学科（slug: `swegoogle-ch26-afterword`）
### 合辑（把多章浓缩成一篇）
- **合辑 · 文化篇** — Culture — 覆盖 Ch2–7。把 Part 2（Ch2–7）合起来看：谦逊/尊重/信任三支柱、知识共享、公平性工程、带团队与规模化领导、工程效能怎么度量（slug: `swegoogle-digest01-culture`） · xref: `sd:code-review-signal-detection-day50`

## Fundamentals of Software Architecture · Mark Richards & Neal Ford · 2020

架构师的系统性入门。**核心：架构没有最佳实践，只有权衡**——先把「架构特征」（可扩展 / 可用 / 弹性…）定义清楚、可度量，再据此挑架构风格。（精读基础与架构风格核心章，略去纯职业软技能章。）

- **Ch1 引论** — Introduction — 架构到底是什么、架构师做什么，为什么没有标准定义（slug: `fosa-ch01-introduction`）
### Part I. 基础
- **Ch2 架构思维** — Architectural Thinking — 架构与设计的边界、广度胜过深度、权衡思维（slug: `fosa-ch02-architectural-thinking`）
- **Ch3 模块化** — Modularity — 内聚与耦合怎么量：连接度、抽象度、与主序列的距离（slug: `fosa-ch03-modularity`）
- **Ch4 架构特征定义** — Architecture Characteristics Defined — 「-ility」们到底指什么，隐式 vs 显式特征（slug: `fosa-ch04-architecture-characteristics-defined`）
- **Ch5 识别架构特征** — Identifying Architectural Characteristics — 从领域关切与需求里把关键特征挖出来（最多挑几个）（slug: `fosa-ch05-identifying-characteristics`）
- **Ch6 度量与治理架构特征** — Measuring and Governing Architecture Characteristics — 让特征可测量、用适应度函数持续守护（slug: `fosa-ch06-measuring-and-governing`）
- **Ch7 架构特征的作用域** — Scope of Architecture Characteristics — 架构量子：特征的边界不等于整个系统（slug: `fosa-ch07-scope-of-characteristics`）
- **Ch8 组件化思维** — Component-Based Thinking — 组件怎么划分、粒度多大、与领域怎么对齐（slug: `fosa-ch08-component-based-thinking`）
- **Ch9 架构风格的基础** — Foundations — 所有风格的共同底座：大泥球、单体 vs 分布式的根本分野，以及分布式计算的八个谬误（slug: `fosa-ch09-foundations`） · xref: `sd:scalability-day1`, `sd:reliability-day23`
### Part II. 架构风格
- **Ch10 分层架构** — Layered Architecture Style — 最常见的单体分层：优点、隔离层与「污水池」反模式（slug: `fosa-ch10-layered-architecture`）
- **Ch11 管道架构** — Pipeline Architecture Style — 管道与过滤器：ETL 与数据处理的经典骨架（slug: `fosa-ch11-pipeline-architecture`）
- **Ch12 微内核架构** — Microkernel Architecture Style — 核心系统 + 插件：产品型软件的常用形态（slug: `fosa-ch12-microkernel-architecture`）
- **Ch13 基于服务的架构** — Service-Based Architecture Style — 粗粒度服务 + 共享库：微服务的务实折中（slug: `fosa-ch13-service-based-architecture`）
- **Ch14 事件驱动架构** — Event-Driven Architecture Style — 中介 vs 代理拓扑、异步的威力与代价（slug: `fosa-ch14-event-driven-architecture`）
- **Ch15 空间架构** — Space-Based Architecture Style — 用内存网格去掉数据库瓶颈，应对极端并发（slug: `fosa-ch15-space-based-architecture`）
- **Ch16 编排驱动的面向服务架构** — Orchestration-Driven Service-Oriented Architecture — 被时代淘汰的那一种 SOA：ESB 与「重用至上」怎么把耦合推到了不可维护的极点（slug: `fosa-ch16-orchestration-driven-soa`） · xref: `sd:workflow-engine-day39`
- **Ch17 微服务架构** — Microservices Architecture — 边界上下文、粒度陷阱、数据隔离与通信（slug: `fosa-ch17-microservices-architecture`）
- **Ch18 如何选择架构风格** — Choosing the Appropriate Architecture Style — 按架构特征反推风格的决策路径（slug: `fosa-ch18-choosing-architecture-style`）
### Part III. 技术
- **Ch19 架构决策** — Architecture Decisions — ADR：把决策与理由固化下来，反模式「掩耳盗铃」（slug: `fosa-ch19-architecture-decisions`）
- **Ch20 分析架构风险** — Analyzing Architecture Risk — 风险矩阵、风险风暴与持续评估（slug: `fosa-ch20-analyzing-architecture-risk`）
### 合辑（把多章浓缩成一篇）
- **合辑 · 架构师的表达与职业** — The Architect's Craft and Career — 覆盖 Ch21–24。把 Ch21–24 合起来看：画图与讲架构、让团队高效、谈判与影响力、职业路径的 20 分钟法则（slug: `fosa-digest01-architect-soft-skills`）

## AI Engineering — Building Applications with Foundation Models · Chip Huyen · 2025

基础模型时代生产级 AI 应用工程的系统底本（O'Reilly，2025 年 1 月出版）。**与 *Generative AI System Design Interview*（面试案例制）的核心分野**：本书不按面试题组织，而是把「如何用现成基础模型搭出可靠、可评测、可控成本的生产系统」拆成完整工程方法论——评测方法论、AI 当裁判、提示、RAG 与 Agent、微调边界、数据集工程、推理优化与线上反馈闭环。**全书 10 章全收。**

- **Ch1 基础模型应用导论** — Introduction to Building AI Applications with Foundation Models — 从传统 ML 工程转向 AI 工程：为什么重点从「自己训模型」变成「用基础模型搭系统」，以及新 AI 技术栈的分层与适用边界（slug: `aieng-ch01-intro-ai-applications`） · xref: `sd:ai-product-backend-day33`, `aiml:llm-basics-day1`, `si:anti-patterns-day45`
- **Ch2 理解基础模型** — Understanding Foundation Models — 训练数据、模型架构、后训练与采样解码：温度、top-p 与结构化输出背后的概率机理，以及模型为什么必然会幻觉与不一致（slug: `aieng-ch02-understanding-foundation-models`） · xref: `aiml:pretraining-finetuning-day2`, `aiml:decoding-sampling-day45`, `aiml:hallucination-calibration-day48`
- **Ch3 评测方法论** — Evaluation Methodology — 没有标准答案时怎么评测：语言模型指标的局限、精确评测与开放式评测，以及 AI 当裁判（AI-as-a-Judge）的系统性偏差与成对排名陷阱（slug: `aieng-ch03-evaluation-methodology`） · xref: `aiml:evaluation-benchmarks-day15`, `aiml:llm-as-judge-day54`, `si:eval-eng-day6`
- **Ch4 评测 AI 系统** — Evaluate AI Systems — 从模型跑分落到生产验收：定义业务评测准则、自建 vs API 模型选型、构建贴近真实分布的评测流水线与持续回归门禁（slug: `aieng-ch04-evaluate-ai-systems`） · xref: `si:real-world-eval-day29`, `si:eval-eng-day6`, `aiml:model-versioning-day56`
- **Ch5 提示工程** — Prompt Engineering — 系统化做提示工程：上下文组织、少样本与思维链、防御提示注入攻击，以及把 Prompt 当成可版本化、可评测的工程制品（slug: `aieng-ch05-prompt-engineering`） · xref: `aiml:prompt-engineering-day3`, `si:prompt-as-code-day35`, `si:prompt-injection-day24`
- **Ch6 RAG 与智能体** — RAG and Agents — 用外部知识与工具把模型接进现实：分块/混合检索/重排、长上下文 vs RAG 的权衡，以及 Agent 规划、工具调用与多步失败模式（slug: `aieng-ch06-rag-and-agents`） · xref: `aiml:rag-systems-day4`, `aiml:agent-architectures-day5`, `sd:hybrid-search-day31`
- **Ch7 微调** — Finetuning — 什么时候真该微调、什么时候绝别碰：微调 vs 提示/RAG 的决策边界、显存瓶颈、参数高效微调（LoRA/QLoRA）与模型合并（slug: `aieng-ch07-finetuning`） · xref: `si:fine-tuning-day12`, `aiml:pretraining-finetuning-day2`, `aiml:model-compression-day31`
- **Ch8 数据集工程** — Dataset Engineering — 数据质量决定模型定制的上限：数据策展、去重清洗、指令与偏好数据构造，以及合成数据的真实收益与退化边界（slug: `aieng-ch08-dataset-engineering`） · xref: `aiml:data-engineering-day29`, `si:synthetic-data-day27`, `si:data-pipeline-day40`
- **Ch9 推理优化** — Inference Optimization — 把延迟和算力账单压下来：Prefill 计算瓶颈 vs Decode 显存带宽瓶颈、KV Cache、量化、投机解码与连续批处理（slug: `aieng-ch09-inference-optimization`） · xref: `sd:llm-serving-day32`, `aiml:inference-optimization-day9`, `si:cost-eng-day16`
- **Ch10 AI 工程架构与用户反馈** — AI Engineering Architecture and User Feedback — 端到端生产系统拼图：上下文增强、护栏、模型路由、语义缓存、可观测性，以及把隐式/显式用户反馈做成持续改进飞轮（slug: `aieng-ch10-architecture-and-user-feedback`） · xref: `sd:ai-product-backend-day33`, `si:guardrails-sandbox-day50`, `si:semantic-cache-day57`

## CSAPP — Computer Systems: A Programmer's Perspective (3rd ed) · Randal E. Bryant & David R. O'Hallaron · 2015

深入理解计算机系统（CMU 15-213 底本）。**把分布式系统与数据库之下的硬件/操作系统黑盒彻底掀开**：从比特表示、汇编、CPU 流水线、缓存局部性，一路走到链接、进程与信号、虚拟内存、系统 I/O、网络编程与并发。**全书 12 章全收。**

### Part I. 程序结构与执行（Program Structure and Execution）
- **Ch1 计算机系统漫游** — A Tour of Computer Systems — 一行 `hello.c` 从文本变成屏幕像素的全程：比特加语境、编译链路、存储层级、OS 抽象与网络通信（slug: `csapp-ch01-tour-of-computer-systems`）
- **Ch2 信息的表示和处理** — Representing and Manipulating Information — 补码、字节序、整数溢出与 IEEE 754 浮点数：为什么有限位宽下的计算机算术既不是实数也不满足结合律（slug: `csapp-ch02-representing-information`）
- **Ch3 程序的机器级表示** — Machine-Level Representation of Programs — C 代码在 x86-64 上的真身：寄存器、栈帧、调用约定、控制流与缓冲区溢出漏洞的底层根源（slug: `csapp-ch03-machine-level-representation`） · xref: `sd:security-day24`
- **Ch4 处理器体系结构** — Processor Architecture — 用 Y86-64 拆解 CPU 内部：指令执行阶段、流水线并行、数据冒险与控制冒险如何限制单核吞吐（slug: `csapp-ch04-processor-architecture`）
- **Ch5 优化程序性能** — Optimizing Program Performance — 编译器能做什么、不能做什么（内存别名与副作用），以及循环展开、多路累积与分支预测如何榨出指令级并行（slug: `csapp-ch05-optimizing-performance`）
- **Ch6 存储器层次结构** — The Memory Hierarchy — 从寄存器、L1/L2/L3 缓存到 DRAM 与磁盘：时间与空间局部性为何能让同复杂度代码快出一个数量级（slug: `csapp-ch06-memory-hierarchy`） · xref: `sd:caching-day2`, `sd:storage-engine-day47`
### Part II. 在系统上运行程序（Running Programs on a System）
- **Ch7 链接** — Linking — ELF 目标文件、符号解析、重定位与共享库位置无关代码（PIC）：静态链接与动态链接的权衡，以及诡异链接报错的真相（slug: `csapp-ch07-linking`）
- **Ch8 异常控制流** — Exceptional Control Flow — 硬件中断、陷阱（系统调用）、进程切换与 Unix 信号：操作系统如何在单套硬件上造出独占机器的幻觉（slug: `csapp-ch08-exceptional-control-flow`） · xref: `paper:unix-time-sharing-paper33`
- **Ch9 虚拟内存** — Virtual Memory — 页表、TLB、缺页异常、写时复制与 `mmap`：虚拟内存如何同时承担缓存、内存管理与进程隔离，以及 `malloc` 分配器权衡（slug: `csapp-ch09-virtual-memory`） · xref: `sd:storage-engine-day47`
### Part III. 程序间的交互和通信（Interaction and Communication Between Programs）
- **Ch10 系统级 I/O** — System-Level I/O — 文件描述符、内核打开文件表、I/O 重定向与带缓冲读写：为什么高吞吐服务必须直面内核态/用户态切换开销（slug: `csapp-ch10-system-level-io`） · xref: `sd:storage-engine-day47`, `paper:unix-time-sharing-paper33`
- **Ch11 网络编程** — Network Programming — 从客户端-服务器模型、IP/DNS 到套接字接口：亲手拼出最小 HTTP 服务器，看懂请求在内核网络栈的真实路径（slug: `csapp-ch11-network-programming`） · xref: `sd:networking-fundamentals-day48`, `paper:end-to-end-arguments-paper39`
- **Ch12 并发编程** — Concurrent Programming — 进程、I/O 多路复用与线程三条并发路线：竞态条件、信号量、死锁与线程安全如何决定高并发服务的天花板（slug: `csapp-ch12-concurrent-programming`） · xref: `sd:scalability-day1`, `sd:realtime-systems-day34`

<!-- 下一本书从这里另起：## 书名 · 作者 · 年份 —— routine 只读不改本文件 -->
