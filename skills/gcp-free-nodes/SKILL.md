# GCP 免费节点舰队 — Always Free 建机 + sing-box + 赠金 Vertex

## Purpose

用多个 Google Cloud 账号的 Always Free 免费层，建一个自用代理节点舰队，解决单台免费机出站流量不够（超额计费）的问题；顺带把每个新账号的 $300 试用赠金用在 Vertex AI Gemini 上做内容量产。2026-12-20 实测跑通：3 台新建节点 + 3 台已有节点共 6 台，全部零付费。

核心账：Always Free 每结算账号 1 台 e2-micro（us-west1/us-central1/us-east1）+ 每月 200 GiB Standard 层级出站流量免费。单台跑满 200 GiB 后超出部分约 $0.085/GiB 计费（只计费不停机）。N 个账号 = N×200 GiB/月，轮换使用把流量摊开，账单归零。

## 触发与不触发

触发（positives）：
- 「开一台 GCP 免费机 / 免费节点」「再加几个 GCP 账号建节点」
- 「GCP 流量超了 / 账单是出站流量，怎么摊」
- 「GCP $300 赠金怎么用」「开 Vertex / 用赠金跑 Gemini」

不触发（clear negatives）：
- 付费云服务器选型、生产业务上云、K8s/GKE 部署
- 买现成 VPN/机场订阅（那是消费，不是自建）
- 挖矿、刷量、滥用免费额度转售——违规封号，不做

近似误触发（near misses）：
- Cloudflare 免费节点（edgetunnel）→ 走 cf-edgetunnel-free-nodes，不走本 skill
- Oracle Cloud 免费机 → 另一套流程，本 skill 只管 GCP
- Gemini API 免费层（AI Studio key）→ 与 Vertex 赠金是两条线；本 skill 讲 Vertex

## 红线（先读）

1. **只用免费层 + 赠金，绝不升级付费账号、绝不绑新卡、绝不预付款。** 试用状态下赠金用完/到期服务自动停，不扣卡；一旦手动升级，超额就真扣钱。
2. **每结算账号只建 1 台 e2-micro。** 第二台按量计费，不免费。
3. **网络层级必须显式选 Standard。** 默认 Premium 免费出站只剩 1 GiB/月，这是最常见的坑。
4. 账号密码/验证码由账号主人本人输入，agent 不索要、不记录；建完立即退出登录，避免共享出口 IP 挂登录态锁号。
5. 密钥文件 0600 落盘，内容永不进聊天/日志/skill。
6. 导入链接走文件级传输，禁止文本转抄（长链接转抄错一位就废，Hy2 pin 长度门实证）。

## 流程一：结算核查（建机前必做）

有结算账号 ≠ 能用。逐个账号登录 Console 核查：

- 结算账号状态必须 **active（有效）**。状态「已关闭」的账号启用 Compute Engine 会被拦，免费机也建不了（实证两次）。
- 欢迎页提示「免费试用待处理：需要预付款」= 结算没搞定，停手，不要付款。
- 正常状态：显示 $300 赠金余额 + 到期日（开户后 90 天）。
- 结算有问题由账号主人处理（重新启用/补资料），agent 不代付、不绑卡。

## 流程二：建机（每账号一台）

固定规格（Always Free 内）：

| 项 | 值 |
|---|---|
| 区域 | us-west1-a（或 us-central1/us-east1，免费区三选一） |
| 机型 | e2-micro |
| 镜像 | Ubuntu 24.04 LTS |
| 磁盘 | 30GB 标准永久磁盘 |
| 网络 | 默认 VPC、**Standard 层级显式选**、临时外网 IP |
| 标签 | http-server / https-server（勾选允许 HTTP/HTTPS 流量） |

顺序：登录 → 核结算 → 启用 Compute Engine API → 建 1 台 → 记录外网 IP → 装 sing-box → 验收 → 退出登录回读确认 → 下一个账号。一个搞完再下一个，不要并行挂多个登录态。

## 流程三：装 sing-box 五协议

浏览器 SSH 进 VM，用 sing-box-yg 路线一键装，五协议共存：

- VLESS-reality-vision（TCP）
- VMess-ws（TCP）
- Hysteria2（UDP）
- TUIC-v5（UDP）
- AnyTLS（TCP）

要点：
- 端口由脚本随机生成，以生成结果为准，不要写死旧端口。
- 证书自签带 SAN：`CN=<域名>`，SAN 含域名 + VM IP。自签长效证书不需要续期；所谓「证书自动续期」多为规划口径未落地，不要承诺。客户端 Hy2 用 pinSHA256 校验，TUIC/AnyTLS 开 allowInsecure。
- 保活：systemd 自启（is-enabled=enabled）+ 每日 01:00 cron 重启 sing-box。
- 防火墙建两条：allow-sing-box-tcp / allow-sing-box-udp，目标标记 http-server，来源 0.0.0.0/0，放行脚本生成的对应端口。
- 验收：服务 active、五端口监听、外部直连 TCP 端口通。

## 流程四：域名版链接（关键一步）

脚本生成的导入链接服务器地址是 IP。**必须换成域名再交付**：临时外网 IP 在 VM 停机/重启后会变，IP 版链接全废；域名版只需改 DNS 记录，链接不动。

- 逐条把 `@<IP>:` 换成 `@<域名>:`；VMess 是 base64 JSON，解码改 `add` 字段再编码；base64 订阅解码替换再编码。
- pinSHA256、SNI、host 本就是域名，不动。
- 校验：每条可解析、地址均为域名、无 IP 残留。
- DNS：域名在 Cloudflare（或任意 DNS 商）加 A 记录 `proxy.<域名> → VM IP`，**仅 DNS（灰云朵），不要开代理**，开了连不上。DNS 由域名主人自己配，agent 给 IP 和记录值。
- 节点不通排查顺序：①外部直连端口测 TCP（通=服务/防火墙没问题）②公共 DNS 查解析（cloudflare-dns.com / dns.google 的 DoH 接口）③本地缓存/解析生效慢（等几分钟、飞行模式刷新）④ping 超时正常，GCP 默认不回 ICMP，不作判断依据。

## 流程五：多账号轮换摊流量

- 舰队规模示例：6 台 = 6×200 GiB = 1200 GiB/月免费出站。
- 轮换口径：一个月内 N 台循环，每台约用 30/N 天（6 台≈5 天/台），客户端当期主用一台，摊开每台的 200 GiB 额度。
- 提醒：切换日前邮件提醒主人手工切换（定时任务 + 邮件），并可加流量水位提醒（150/190 GiB 两档）。
- 资源汇总页只放账号/域名/IP/状态，凭据与导入链接绝不进汇总页。

## 流程六：赠金开 Vertex AI Gemini（内容量产）

每个新账号 $300 赠金（90 天），可抵 Vertex AI 模型调用。只用赠金的关键：**不升级付费账号**，赠金用完自动停。

步骤：
1. 启用 Vertex AI API（aiplatform.googleapis.com，现显示名 Agent Platform API）。
2. 建服务账号（如 vertex-content），授 Vertex AI User 角色（roles/aiplatform.user）。
3. 下 JSON 密钥——**组织策略默认拦截**：`iam.disableServiceAccountKeyCreation` 与 `iam.managed.disableServiceAccountApiKeyCreation` 默认强制执行。解法二选一：
   - 组织管理员放宽：先给自己加 Organization Policy Administrator 角色，再把两项策略在组织层级设为关闭强制执行，然后下密钥（2026-12-20 实测跑通）。
   - 免密钥：VM 挂服务账号身份（attached service account）+ ADC，凭证不出机器，不动组织策略。
4. 调用验证（2026-12-20 实测）：服务账号 JWT 换 OAuth token → `POST https://aiplatform.googleapis.com/v1/projects/<项目>/locations/global/publishers/google/models/gemini-3-flash-preview:generateContent` 返回 200。注意模型可用性随时间变：实测 gemini-2.5-flash 在该项目 404（无访问权），gemini-3-flash-preview global 通。先试最新 flash 预览版，404 就换模型名/区域（global 与 us-central1 都试）。
5. 用途：内容量产（爆款文案、翻译改写、批量评审），量大重复的活走赠金；盯赠金余额与到期日（90 天），到期前用完或接受停服，不升级。

无 google-auth 库时的调用法：openssl 签 RS256 JWT（iss=服务账号邮箱，scope=cloud-platform，aud=oauth2.googleapis.com/token）→ curl 换 access_token → curl 调 Vertex。密钥临时文件用后即删。

## 常见坑清单

- 结算账号已关闭还硬建机 → 先核结算，关闭就停。
- 网络层级没选 Standard → 免费流量只剩 1 GiB。
- 一账号建两台 → 第二台计费。
- 导入链接 IP 版交付 → 重启换 IP 全废，必须域名版。
- DNS 开了 Cloudflare 代理云朵 → 连不上，必须仅 DNS。
- ping 不通就判节点死 → GCP 不回 ICMP，看端口和客户端延迟。
- 新 DNS 记录客户端测 -1 → 多为本地解析未生效，公共 DNS 查证后等缓存过期。
- 组织策略拦密钥 → 放宽策略或走 VM 附带身份免密钥。
- 模型名 404 → 换最新预览版/换区域，不等于赠金不能用。
- 升级付费账号「解锁」→ 赠金保护失效，超额真扣钱，绝不。

## 不适用场景

- 需要固定 IP/高可用/生产 SLA 的业务（临时 IP + 免费机不适合）。
- 大流量单点出口（>200 GiB/月/台且不愿轮换）→ 直接买付费带宽。
- 账号本身有不良记录/结算被关且主人不处理 → 建不了，不要绕。
- 把免费节点转售/共享给多人滥用 → 违规封号风险，不做。

## 来源

- 2026-12-20 实测全流程：3 台新建（结算核查、建机、sing-box 五协议、域名版链接、DNS、重启换 IP、组织策略放宽、Vertex gemini-3-flash-preview 调用成功）+ 3 台已有节点同规格。
- Always Free 规格与 200 GiB Standard 出站：Google Cloud 官方免费层文档口径，建机时控制台回读确认。
- sing-box-yg：开源一键脚本路线，五协议与自签证书为脚本默认行为，端口随机生成。
