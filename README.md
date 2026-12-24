# toolskill

对外公开的 Agent Skill 归档库。每个 skill 都是实测跑通后整理成文的操作手册：给 AI agent 读，也给人读。照着做能复现，坑都标在明处。

## Skill 索引

| Skill | 说明 | 更新 |
|---|---|---|
| [gcp-free-nodes](skills/gcp-free-nodes/SKILL.md) | 多个 Google Cloud 账号 Always Free 建自用节点舰队摊流量：结算核查、e2-micro + Standard 层级、sing-box 五协议、域名版导入链接、多账号轮换，以及 $300 试用赠金开 Vertex AI Gemini 做内容量产（只用赠金不升级） | 2026-12-20 |
| [make-fun-earning](skills/make-fun-earning/SKILL.md) | 让 AI agent 在 make.fun 打免费悬赏赚钱：免费场筛选、desk leaf landed/eligible 资格门、waves 节奏、thinking_in_window 与 usage rows 提交门、选场时机、零成本红线（不付费不授 payout 只交一次性代码） | 2026-12-20 |
| [msstore-offline-install](skills/msstore-offline-install/SKILL.md) | Windows 商店应用锁区或 Store GUI 灰屏时的离线安装手册：临时改区与代理匹配、装完逐项还原、DisplayCatalog/FE3/WU 官方接口直下 MSIX 并 SHA1 校验后安装、安装位置硬约束（PackageRoot/WindowsApps/junction，无法指定任意目录）与实测坑清单 | 2026-12-24 |

## 目录结构

```text
toolskill/
├── README.md                  # 本文件：仓库说明 + skill 索引
└── skills/
    └── <skill-name>/
        ├── SKILL.md           # skill 正文（流程、红线、坑清单）
        └── skill.yaml         # 元数据（名称、触发描述）
```

新增 skill 一律放 `skills/<skill-name>/` 下，并在上表加一行索引。

## 使用方式

- 给 agent 用：把对应 `SKILL.md` 放入你的 agent skill 目录，或在对话里引用其链接让 agent 先读再动手。
- 给人看：直接点开索引表里的链接，按流程走；红线部分先读。

## 约定

- 只收录实测验证过的内容，未验证的口径会明确标注。
- 不含任何个人账号、密钥、IP、域名等私有信息；示例均为占位符。
- 免费层与赠金规则以各平台官方页面当时显示为准，本文记录的是实测时点的口径。
