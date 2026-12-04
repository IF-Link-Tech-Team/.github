<div align="center">

# IF.Link

### *Link the IFs, Connect the Dots.*

从东南大学起步的 AI 创客和科技交流社区

[官网 iflink.tech](https://iflink.tech/)

</div>

---

### 关于我们

在人人追逐技术的今天,我们坚持「**以人为本,守护连接**」。

社区名称中的 **IF**,代表每一个尚未发生的可能性 —— 每个人「眼里的那道光」;
而 **Link**,则是将「可能性」连接成具体行动的动词。

在这里,我们 **连接人 · 连接资源 · 连接场景**,愿景是超越技术本身,
成为一个 **创造者乌托邦**。

### 品牌矩阵

| | |
|---|---|
| **IF.Link** | 主社区 — Link the IFs, Connect the Dots |
| **IF.Land** | 沉浸式 AI 黑客松 — Where Ideas Land, Where Souls Grow |
| **IF.Learn** | Workshop 系列 — 让 AI 实践属于每一个人 |
| **IF.Launch** · **IF.Lookback** · **IF.Ls** | 筹备中 |

### 一些数字

```
1000+    社区成员
 400+    Workshop 参与者
   72    IF.Land S01 建设者
   22    校内参与学院
   14    校外参与城市
   11    核心团队  ·  40 贡献者
```

---

### 仓库导航索引（重构期对照）

> 当前正处于基础设施与社区主站重构收口期。下表按层级列出活跃仓库职责与后续拟统一命名方向，方便成员与 AI Agent 快速定位对应底座，避免跨仓重复开发。

#### 上层社区与业务入口

| 仓库 | 拟定新名 | 一句话职责 | 状态 |
| --- | --- | --- | --- |
| `IF.Base` | `IF.Base`（待确认） | 社区主站 v3：拼车组队、校园名片、论坛、月榜赛、活动聚合 | 活跃 |
| `iflink-accounts` | `IF.Account` | 社区账户中心与花名册：用户 UUID、权威角色、Bento DIY 个人主页与徽章 | 活跃 |
| `seu-wiki-v2` | — | SEU Wiki v2 知识与广场主站 | 活跃 |
| `FutureMap` | — | FutureMap 校园规划与信息平台 | 活跃 |
| `seu-wiki-forum` | — | SEU Wiki 配套社区论坛 | 活跃 |
| `new-api` | — | 词来 Token 前端与上游网关（核心无头内核逐步收敛至 `IF.Lumen-Core`） | 活跃 |

#### 平台总装与核心基础设施（`IF.*` 体系）

| 仓库 | 拟定新名 | 一句话职责 | 状态 |
| --- | --- | --- | --- |
| `IF.Platform` | `IF.Platform`（保留） | 总装车间：统一 API、管理控制台、SDK、CLI 与边缘装配 | 活跃 |
| `IF.Kernel` | `IF.Kernel`（保留） | 零依赖基础原语：ID 生成、时间、密码/加密基础库与错误定义 | 活跃 |
| `IF.Login` | `IF.Auth` | 身份认证与会话：Logto / 飞书 SSO 与服务账号 | 活跃 |
| `IF.Locus` | `IF.Org`（备选 `IF.Access`） | 组织与权限：工作区、项目、成员、RBAC 与项目 ACL | 活跃 |
| `IF.Lock` | `IF.Vault` | 加密密钥库：AES-256-GCM 凭据托管、个人保险箱与任务短凭据 | 活跃 |
| `IF.Lumen` / `IF.Lumen-Core` | `IF.LLM` / `IF.LLM-Core` | 统一模型网关（`/v1` 多协议转换与过滤）与无头渠道内核 | 活跃 |
| `IF.Ledger` | `IF.Billing` | 财务账本与熔断：整数分账本、余额、预扣冻结与预算硬停止 | 活跃 |
| `IF.Lookout` | `IF.Observe` | 可观测性与审计：审计日志、Trace、用量入账与健康巡检 | 活跃 |
| `IF.Library` | `IF.Knowledge` | 知识库与检索：文档切块、BM25/语义重排、记忆与 Skill 索引 | 活跃 |
| `IF.Loom` | `IF.Agent` | 组织 Agent 引擎：Team Agent v2 编排与多 Harness 沙箱执行 | 活跃 |
| `IF.Lake` | `IF.Data` | 共享数据底座：共享 PostgreSQL、对象存储、备份与恢复演练 | 活跃 |
| `IF.Lane` | `IF.Pay` | 统一收银台：多应用收款、微信/支付宝验签与幂等收据 | 活跃 |
| `IF.Ledge` | `IF.Edge` | 泛域名边缘入口：`*.iflink.tech` 分流与域名归属验证 | 活跃 |
| `IF.Launch` | `IF.Release` | 平台发布台：确定性制品打包、软链原子切换与进程回滚 | 活跃 |
| `IF.Lathe` | `IF.CI`（或保留） | 自托管跨平台 CI 工厂：一次性 VM 执行与 AI 代码审查 | 活跃 |
| `IF.Poteto` | `IF.Poteto`（保留） | 成员应用一键发布平台（CLI / Agent HTTPS 预览与生产托管） | 活跃 |
| `IF.List-Agent` | `IF.List-Agent`（保留） | Plane 任务看板与飞书确认卡同步机器人 | 活跃 |

#### 第三方自托管部署与运维

| 仓库 | 拟定新名 | 一句话职责 | 状态 |
| --- | --- | --- | --- |
| `iflink-logto` | 保留 `iflink-*` | Logto 统一身份认证自托管部署与配置 | 活跃 |
| `iflink-plane` | 保留 `iflink-*` | Plane 项目管理看板自托管部署与配置 | 活跃 |
| `iflink-ops` | `IF.Ops`（可选） | 生产健康告警（`iflink-alerts`）与运维 Runbook | 活跃 |

#### 过渡 / 待归档历史仓库

- `iflab-forum`：新 UI 开发已冻结，接口与新功能收口至 `IF.Base`（线下预览已切至 `IF.Base`）。
- `iflink-website`：现有官网与公开活动/教程数据接口，后续入口归属待团队拍板。
- `iflink-postgres` / `iflink-token-platform`：逐步由 `IF.Lake` 与 `IF.Lumen` / `IF.Lumen-Core` 承接，完成切换后归档。
- `seu-wiki`：v1 静态旧站，已归档（Archived）。

---

<div align="center">

**[iflink.tech](https://iflink.tech/)**

<sub>Link the IFs, Connect the Dots.</sub>

</div>
