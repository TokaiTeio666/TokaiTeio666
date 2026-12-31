### Hi, I'm TokaiTeio666 👋

**AI Agent & LLM Infra · 后端全栈工程 · 2028 届** · 华南师范大学 (211 / 双一流) · 人工智能学院 · 软件工程

> 关注 **生产级 Agent 系统（编排 / 权限安全 / 评测门禁）**、**LLM 推理网关与向量检索基础设施** 以及 **高并发后端工程**。
> 正在寻找 **2027 暑期 / 日常实习**：**AI Agent & FDE** / **AI Infra（推理平台与检索系统）** / **后端全栈研发**（亦关注技术型 AI 产品方向）。
> Undergraduate software engineer (Class of 2028) building production-grade AI agents, LLM serving/retrieval infrastructure, and high-concurrency backend systems.

- 🎯 关注方向：Multi-Agent 编排与安全落地 · 多租户混合检索 RAG · LLM 推理路由调度 · 高并发分布式后端
- 🔧 工程技术栈：Go · Python (FastAPI) · Java (Spring Boot / WebFlux) · C++17 · TypeScript (Next.js)
- 🗄️ 数据与云原生：PostgreSQL (`pgvector` / RLS) · Redis · Kafka · etcd · Docker / Kubernetes · Prometheus / Grafana
- 🧠 AI 工程栈：LangGraph · LangSmith · vLLM · Hybrid Search (RRF) · Claude Code / Codex Harness
- 🏆 竞赛荣誉：中国机器人及人工智能大赛 全国三等奖 / 广东省一等奖 · 全国大学生数学建模竞赛 广东省一等奖
- 🧱 工程偏好：可复现的基准压测、真实的故障注入演练、上线可查的全链路指标与确定性兜底
- 📫 联系我：**teiocurry@gmail.com**

---

## 精选项目 / Featured Projects

### 🧠 AI Agent 应用与多租户产品工程

| 项目 | 简介与核心亮点 |
| --- | --- |
| **[mylife](https://github.com/TokaiTeio666/mylife)**<br/><sub>Python · FastAPI · Next.js 15 · PostgreSQL · pgvector · Redis</sub> | **多租户个人知识库与智能复盘 SaaS（MVP 全量闭环）**。支持 Obsidian Vault ZIP / Git 双哈希增量同步，`jieba + tsvector + pgvector` HNSW 三路 **RRF 混合检索**与在线蓝绿无感切换 Embedding 维度；基于可重放游标 SSE 构建 `ToolGateway` 流式对话状态机，强制校验 `[n]` **引用闭包防幻觉**与 8 类提示注入拦截；日/月/年复盘采用「LLM 语义提炼 + **G0–G9 确定性代码门禁** + 无模型自动降级」；全库 39 张业务表强制开启 PostgreSQL **`FORCE RLS`** 行级多租户隔离，附 306 项自动化测试与双轨 Eval。<br/><sub><i>Multi-tenant AI knowledge-base SaaS with 3-way RRF hybrid search, zero-downtime embedding migration, citation-enforced streaming agent, G0–G9 deterministic validation gates, and PostgreSQL FORCE RLS isolation.</i></sub> |
| **[codepilot-agent](https://github.com/TokaiTeio666/codepilot-agent)**<br/><sub>Python · FastAPI · LangGraph · Redis Stream · Docker</sub> | **异步软件工程 Coding Agent 平台**（基于 Open SWE 深度二开）。实现 GitHub App 三层内存态凭据链（RS256 JWT → 仓库级最小权限 Token）与 Webhook HMAC-SHA256 验签 + `<delivery>:<handler>` 幂等占坑；构建 **Redis Stream 可靠事件队列**（`WATCH+MULTI` 全局并发上限、`XAUTOCLAIM` 崩溃自愈、指数退避抖动重试与死信流）；硬化沙箱执行回路：**两阶段原子 `apply_patch`**（预校验 Unified Diff 零部分写入）、破坏性命令 **LangGraph `interrupt()` 人工审批恢复**、以及连续报错/空转粘性升级的**规则驱动模型路由**。架构详见 [GITHUB_PIPELINE.md](https://github.com/TokaiTeio666/codepilot-agent/blob/main/docs/GITHUB_PIPELINE.md) 与 [AGENT_TOOLING.md](https://github.com/TokaiTeio666/codepilot-agent/blob/main/docs/AGENT_TOOLING.md)。<br/><sub><i>Async software-engineering agent with GitHub App auth, durable Redis Stream ingress, two-phase atomic unified-diff patching, human-in-the-loop command approval interrupts, and sticky model escalation.</i></sub> |
| **[SemaLink](https://github.com/TokaiTeio666/SemaLink)**<br/><sub>ArkTS · HarmonyOS · DSK/SoftBus · MindSpore Lite</sub> | **面向 HarmonyOS 的多设备语义自适应通信中间件**。针对跨端协同“全量传文件耗带宽且暴露隐私”痛点，设计设备画像语义路由、**`L0–L3` 四级隐私渐进披露**、64KiB 预算内边际效用调度与**任务充分性反馈**（`ENOUGH / NEED_MORE / ABORT` 够用即停）；已完成双真机软总线端到端联调与三设备断连/冲突模拟矩阵验证。<br/><sub><i>HarmonyOS cross-device semantic middleware featuring device routing, L0–L3 privacy-tiered evidence delivery, and task-sufficiency feedback verified on physical devices.</i></sub> |

### ⚡ AI Infra（LLM 推理调度平台与底层向量检索）

| 项目 | 简介与核心亮点 |
| --- | --- |
| **[InferMesh](https://github.com/TokaiTeio666/InferMesh)**<br/><sub>Java 21 · Spring WebFlux · Redis · PostgreSQL · vLLM · Python</sub> | **云原生大模型推理路由与分布式调度平台**。控制面与数据面分离：网关兼容 OpenAI 流式接口，实时抓取 vLLM 排队深度与 **GPU KV Cache 占用率**执行 `Filter–Score–Pick` 动态路由（异构慢节点压测较 Round Robin **平均 TTFT 降 68.3%、吞吐升 40.4%**）；单 Lua 脚本实现 **Tenant→Model→Worker 三级原子并发租约**，配合 `P0–P3` 全局优先级队列、`L0–L3` 过载卸荷、三态熔断与 `DRAINING` 优雅缩容；在 RTX 4070 双副本真实 vLLM 下达 **753.7 tok/s**（持续 4 倍过载零泄漏），附 37 单测 + 68 端到端校验。<br/><sub><i>Cloud-native LLM serving gateway & control plane with KV-cache/queue-aware routing, hierarchical Redis concurrency leases, P0–P3 priority scheduling, graceful draining, and real dual-replica vLLM benchmarks.</i></sub> |
| **[llm-serving-lab](https://github.com/TokaiTeio666/llm-serving-lab)**<br/><sub>Python · FastAPI · vLLM · Docker · Prometheus · Grafana</sub> | **LLM Serving 网关治理与混沌压测实验台**。支持租户级 RPM/TPM 双维限流、`temperature=0` 精确缓存、有界队列并发门控、首 Token 前主备模型降级（Qwen2.5-1.5B → 0.5B）与流中 SSE 错误帧；内置 6 类上游故障注入与自研开环/闭环 **TTFT-TPOT 压测工具**（网关与引擎侧 TPOT 误差 < 0.5%），主模 100% 故障注入下 580 请求 0 报错切换，配 13 面板 Grafana。<br/><sub><i>LLM gateway testbed with chaos fault injection, primary-to-fallback vLLM routing, open/closed-loop TTFT/TPOT load harness, and 13-panel Grafana observability.</i></sub> |
| **[agent-aware](https://github.com/TokaiTeio666/agent-aware)**<br/><sub>C++17 · CMake · Vamana · Product Quantization · LSM</sub> | **面向 Agent 长期记忆的 SSD 磁盘向量检索引擎**（全国大学生系统能力大赛 OS 赛作品）。面向 10%~20% 内存预算受限场景，按 BFS 将 Vamana 图节点紧凑打包为 **4KiB 页对齐磁盘布局**，在线执行「内存 PQ ADC 粗排 + 页缓存全精度 L2 精排」并支持自适应拓扑预取；写入路径采用 **WAL 组提交 + MemTable + 64 分片版本索引 + SSTable Compaction**；100k×128 实测单线程 **878.5 QPS**、平均延迟 **1.14ms**、Recall@10 **0.877**，4 读 1 写混合压测 **1,175 Read QPS** 且崩溃重启零丢数。<br/><sub><i>SSD-resident Vamana + PQ vector search engine in C++17 with 4KiB page packing, adaptive prefetching, and LSM-style group-commit writes (878.5 QPS at 1.14 ms avg latency, 0.877 Recall@10).</i></sub> |

### 🏗️ 高并发后端与分布式系统

| 项目 | 简介与核心亮点 |
| --- | --- |
| **[sun-life](https://github.com/TokaiTeio666/sun_life)**<br/><sub>Go 1.23 · Next.js 15 · PostgreSQL 16 · Redis 7 · Kafka · OpenTelemetry</sub> | **本地生活点评与秒杀平台全栈重构**（由早期 Java / Spring Boot / MySQL 版本演进至 Go 微服务 + Next.js）。落地「Redis BitMap 布隆过滤器 + 本地 LRU + Redis + PG」多级缓存防穿透/击穿/雪崩；秒杀链路采用单 Lua 原子校验扣减 + **Kafka 异步削峰与批量落库**（零超卖、零重复下单），Go 版商铺详情压测达 **~24k QPS**（P99 21ms）、秒杀 **18k~22k QPS**；BitMap 点赞内存缩减至约 1/500，配套主从哨兵高可用演练与 Prometheus / Grafana / Jaeger 全链路监控。<br/><sub><i>Full-stack local-lifestyle & flash-sale platform (evolved from Spring Boot/MySQL to Go microservices + Next.js + PostgreSQL), sustaining ~24k read QPS and ~20k async seckill QPS with zero overselling.</i></sub> |
| **[tick-scheduler](https://github.com/TokaiTeio666/tick-scheduler)**<br/><sub>Go · etcd · gRPC · PostgreSQL · Kubernetes · Argo CD</sub> | **高可用分布式定时任务调度系统**。基于 etcd Session + Campaign 租约选主与 Worker 5s 自注册；用 PostgreSQL 部分唯一索引与单调 **Fencing Token** 下沉 `at-least-once` 安全不变量，单条 `FOR UPDATE SKIP LOCKED` CTE 收敛超时回收与退避重试；5 万到期任务物化达 **2,076 executions/s**（P99 5.2ms），附 Scheduler 切主（1.06s 接管）、Worker 强杀、etcd 选主失效、PG 主从切换四类自动化故障演练与 GitOps 门禁。<br/><sub><i>Distributed cron/once job scheduler in Go using etcd leases, gRPC streaming workers, PostgreSQL fencing tokens, and automated 4-scenario chaos failover drills.</i></sub> |

---

## 技术栈 / Tech Stack

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_/_pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)

## 其他工具与趣味项目 / More

- **[ZSLIB-Newspaper-Archiver](https://github.com/TokaiTeio666/ZSLIB-Newspaper-Archiver)** — 数字图书馆历史报纸批量采集与归档：自动翻页、按原图比例高清裁剪、解析报刊名/日期/版次并生成 Word 文档（Python · Selenium · Pillow）
- **[pixeltown](https://github.com/TokaiTeio666/pixeltown)** — 漂在桌面上的像素小镇：世界自动演进，支持鼠标穿透、窗口位置记忆与优雅退出存档（Python · 桌面悬浮窗）
- **[Genshin_Server_Switcher](https://github.com/TokaiTeio666/Genshin_Server_Switcher)** — 原神官服 / B 服一键切换，修改 `config.ini` 复用同一套游戏资源（Windows 批处理）
- **[surf](https://github.com/TokaiTeio666/surf)** — 仿 Edge 离线冲浪小游戏（C++ 数据结构课程作业）

---

<sub>所有压测数据、故障注入脚本、复现命令与统计口径均记录在各仓库的 `README.md` 与 `docs/` 中。</sub>
