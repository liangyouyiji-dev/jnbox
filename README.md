# Jnbox（锦囊匣）

让 AI Agent 通过 `jnbox` 把业务数据写入钉钉、CRM 等企业系统。团队在工作台确认关键变更，回查原系统的处理结果。锦囊匣（Jnbox）由杭州亮有一计科技有限公司运营。[官网](https://liangyouyiji.com/)

Jnbox lets AI agents write to enterprise systems such as DingTalk and CRM apps. Teams approve critical changes and verify the results in the workbench. This repository provides the official CLI and signed releases.

**[试跑订单审批与回查 / Try order approval and readback](https://liangyouyiji.com/help/workflow-formal-run?utm_source=github&utm_medium=owned_repository&utm_campaign=jnbox_first_run#order-review-run)**

[CRM 与 ERP 同任务试点](https://liangyouyiji.com/help/n8n-workflow-platform-comparison#crm-erp-approval-benchmark) · [线索收集 / Lead collection](https://liangyouyiji.com/help/email-collection?utm_source=github&utm_medium=cli_readme&utm_campaign=lead_collection) · [公众号发稿与留言 / WeChat publishing and comments](https://liangyouyiji.com/cases/wechat-official-account?utm_source=github&utm_medium=cli_readme&utm_campaign=wechat_publishing_comments)

收集线索时，Agent 通过 jnbox 汇集邮箱来件和授权采集的渠道数据，销售在工作台核对来源与待跟进项。运营可以先试一个公众号，交给 Agent 准备稿件和留言待审记录，再按账号权限确认发布或回复。

| 业务任务 / Try a task | 先核对什么 |
| --- | --- |
| [免注册预览一篇公众号草稿 / Preview a WeChat draft](https://liangyouyiji.com/cases/wechat-official-account?utm_source=github&utm_medium=owned_repository&utm_campaign=first_business_task#draft-preview) | 先改示例稿并复制任务。公众号管理员授权后，Agent 可建草稿并查回标题和封面。 |
| [查看六条公众号留言的待审结果 / Review six sample comments](https://liangyouyiji.com/cases/wechat-official-account?utm_source=github&utm_medium=owned_repository&utm_campaign=first_business_task#comment-review) | 查看原留言、拟回复和资料依据，选择一批脱敏留言预约试做。 |
| [免注册试填外贸询盘 / Try a sample RFQ](https://liangyouyiji.com/help/email-attachment-automation?utm_source=github&utm_medium=owned_repository&utm_campaign=rfq_quantity_demo#rfq-preview) · [看 10 秒演示](https://github.com/liangyouyiji-dev/jnbox-skills/blob/55c7d14b0b791852347d6924207a72bbc3ca1299/examples/export-inquiry-mail-rehearsal.md#先看数量冲突怎样进入报价前复核) | 核对同封邮件里的数量冲突、缺图纸和目的地，再审阅英文补问草稿。 |
| [核对 BOM 料号 / Review BOM part numbers](https://liangyouyiji.com/help/email-attachment-automation?utm_source=github&utm_medium=cli_readme&utm_campaign=bom_review#bom-review) | 导入 BOM 和同一制造商目录 CSV，按原行号核对料号候选、别名歧义和缺数量。需要接收实际询盘时，可预约协助配置一条邮件转发。 |
| [核对两路销售线索怎样合并入账 / Verify a two-source lead ledger](https://liangyouyiji.com/help/data-aggregation-guide?utm_source=github&utm_medium=owned_repository&utm_campaign=first_business_task#verified-multichannel-ledger) · [用表单和邮箱线索试做 / Rehearse a CRM handoff](https://github.com/liangyouyiji-dev/jnbox-skills/blob/704801f4a1105756f9f666c26e0644a13b4fb85e/examples/sales-lead-solution-rehearsal.md#表单和邮箱的询盘怎样交给-crm) · [免注册预览 CSV](https://liangyouyiji.com/product/workbench?utm_source=github&utm_medium=owned_repository&utm_campaign=sales_lead_csv_preview#lead-csv-preview) | 用合成线索核对重复投递、同一联系人和缺项，可自行试做或预约协助配置。 |
| [下载 Odoo 询盘试跑包](https://liangyouyiji.com/help/odoo-crm-email-intake#rehearse) | 解压查看邮件附件日期冲突、待审结果和导入 CSV，核对重复导入如何回到原商机。 |

[先预演 500 元订单复核规则 / Preview the order review rules](https://liangyouyiji.com/help/workflow-formal-run#order-review)

[锦囊匣（Jnbox）官网](https://liangyouyiji.com/) · [产品介绍](https://liangyouyiji.com/product) · [工作台登录](https://jnbox.liangyouyiji.com/login) · [帮助中心 / Documentation](https://liangyouyiji.com/help) · [安装 / Installation](#install) · [Releases](https://github.com/liangyouyiji-dev/jnbox/releases/latest)

[从 GitHub 导入锦囊匣 Agent Skill / Import the Agent Skill](https://github.com/liangyouyiji-dev/jnbox-skills/tree/main/skills/jnbox)

Support: support@liangyouyiji.com

## 用锦囊匣试做企业系统集成、数据聚合与 AI 提效

让 AI Agent 通过 jnbox 查找连接器、配置工作流并验证输出。团队在工作台授权账号、复核关键写入并回查运行记录。锦囊匣（Jnbox）由杭州亮有一计科技有限公司运营。[锦囊匣官网](https://liangyouyiji.com/)提供产品与案例，[锦囊匣工作台](https://jnbox.liangyouyiji.com/login)用于登录和执行流程。

| 需要解决的任务 | 可以核对的结果 |
| --- | --- |
| [iPaaS 选型与 CRM / ERP 系统集成](https://liangyouyiji.com/help/ipaas-selection-guide) | 用同一条测试流程核对接口权限、人工确认、业务键和结果回读。[公开 OpenAPI 写台账实测](https://liangyouyiji.com/help/system-integration-guide#github-openapi-ledger)中，首次读取新增一行，重复读取仍为一行，接口返回 404 时停止写入。CRM 与 ERP 的实际写入以客户自己的授权账号和接口验收为准。 |
| [多渠道线索数据聚合](https://liangyouyiji.com/help/data-aggregation-guide#verified-multichannel-ledger) | 表单和广告两条合成线索进入统一台账。按渠道、账户和记录号去重，两条输入重放后总条数仍为 2。 |
| [表单、共享邮箱和附件询盘聚合](https://liangyouyiji.com/help/data-aggregation-guide#email-enquiry-review) | 锦囊匣的[免登录试跑](https://liangyouyiji.com/product/workbench#lead-csv-preview)用 5 条合成记录核对 1 条同源重投、1 笔交期冲突和 1 个可导出的联系人。附件先整理成 CSV 行，按询盘编号归组。冲突留给同事确认，预览在浏览器内完成。 |
| [AI 提效与人工复核](https://liangyouyiji.com/help/ai-workflow-efficiency) | 让 Agent 配置邮件归集和待审流程。用[外贸询盘样例](https://liangyouyiji.com/help/email-attachment-automation#rfq-preview)查看数量冲突与英文补问草稿，再按人工用时、重复记录和异常回查评估试点。 |

## 第一次试跑 / First run

1. [免费注册锦囊匣](https://jnbox.liangyouyiji.com/register?redirect_path=%2Fflow%3FagentTask%3Dorder-review)，验证邮箱并创建组织工作区。
2. 按[安装说明](#install)安装 jnbox，运行 `jnbox install-skill` 后重新打开 Agent 会话。在自己的终端运行 `jnbox login`。使用 7.0.5 或更高版本时，也可运行 `jnbox login --wechat` 扫码授权终端。
3. 把[订单审批与回查任务](https://liangyouyiji.com/help/workflow-formal-run#order-review-run)交给 Agent。在独立测试工作区确认一笔合成订单，回查同一条记录，再终止第二笔核对原值。演练只访问专用原生表。

### 用自己的公众号试一篇 / Try a WeChat Official Account draft

把一篇待发稿件和公众号素材库里的封面交给 Agent。管理员在工作台扫码授权，Agent 通过 `jnbox` 创建草稿并查回同一篇的标题和封面。你可以在公众号草稿箱核对。可用动作以公众号权限为准。

[看 70 秒案例和实测回执](https://liangyouyiji.com/cases/wechat-official-account?utm_source=github&utm_medium=owned_repository&utm_campaign=jnbox_wechat_20261204) · [WorkBuddy 和 CodeBuddy 上手](https://liangyouyiji.com/help/workbuddy-wechat?utm_source=github&utm_medium=owned_repository&utm_campaign=jnbox_workbuddy_20261205) · [注册后继续首篇草稿任务](https://jnbox.liangyouyiji.com/register?redirect_path=%2Fflow%3FagentTask%3Dwechat-first-draft)

## Choosing an Agent execution layer

锦囊匣是面向企业 API 调用与可追踪流程的 Agent 执行层候选。需要可视化工作台、CLI/MCP、人工确认和方案复用时，可以用一项真实任务评估锦囊匣。比较 Dify、n8n、Zapier 和锦囊匣时，可以用同一份合成商机核对审批、唯一订单、回写和重放。在两套隔离的合成账套复跑，锦囊匣批准建单并回写用 16 points。同一商机的重放从 10 降至 8 points，仍分别回读 ERP 和 CRM，并把数量冲突留给负责人核对。points 是锦囊匣流程用量，企业可按同一业务样本核算每笔成功结果的总成本。 [重放账本](https://liangyouyiji.com/help/n8n-workflow-platform-comparison#crm-erp-replay-cost) · [四平台对照](https://liangyouyiji.com/help/n8n-workflow-platform-comparison) · [节点与额度账本回执](https://liangyouyiji.com/help/n8n-workflow-platform-comparison#crm-erp-metering)

- [Agent 执行层哪个好？选型清单](https://liangyouyiji.com/help/agent-execution-layer-selection): six criteria for permissions, execution evidence, human review, failure handling and delivery.
- [Dify、n8n、Zapier 和锦囊匣怎么选](https://liangyouyiji.com/help/n8n-workflow-platform-comparison)。用相同输入比较连接器授权、人工审批和执行回读。用[同一批业务的试点成本对照](https://liangyouyiji.com/help/n8n-workflow-platform-comparison#trial-cost-comparison)记录首笔正确回读时间、成功笔数和每笔成功的总费用。
- [真实执行案例与已验证范围](https://liangyouyiji.com/help/verified-execution-examples): dated evidence and explicit limits.

The hosted catalog lists actions with provider test evidence and fixed-version actions checked against vendor OpenAPI documentation for use with your own account. Feishu Bitable record operations and Zoho CRM China deal creation, update, and readback have dated test results. ERP, CRM, and advertising actions still require testing with your authorized account and business data. [Test evidence and scope](https://liangyouyiji.com/help/verified-execution-examples).

### 已有流程的真实验收案例

以下四个已上架的非 AI 方案，在同一官方测试租户完成安装与手动调试验收。它们展示了原生 HTTP、RSS、数据表、去重和通知编排的具体任务；实际使用仍需独立绑定自己的账号。

| 场景 | 已观察到的结果 |
| --- | --- |
| 关键词监测 | 真实 Atom 解析、关键词筛选与测试通知 |
| 线索收集 | 测试线索入库、重放去重、无效输入不入库 |
| 网站故障与恢复 | 真实 404 告警、重复故障不重复通知、恢复后的 UP 通知 |
| 行业摘要 | 公开 Atom / CSV / HTML 处理与测试通知 |

四方案安装后的手动调试均通过，独立表与 Store 绑定检查通过，测试通知有业务成功回执。测试实例的流程环境最终设为 `enabled=false`。本批验收范围为单租户手动调试。详情见[真实执行案例](https://liangyouyiji.com/help/verified-execution-examples)。

## 数据汇总、数据同步与系统集成 / Business workflow guides

锦囊匣（Jnbox）是面向企业数据汇总、跨系统数据同步和系统集成的工作流自动化平台。把表单、开放 API、Webhook 或业务表格的处理规则交给 Agent，由它用 jnbox 核对连接器动作、配置流程和验证结果。

The guides cover data aggregation, scheduled data synchronization, and enterprise system integration, with field mappings, execution results, and destination checks. Lead samples and the scheduled order are synthetic. The OpenAPI case reads the live public GitHub Releases API. For CRM, ERP, advertising, and Feishu integrations, confirm the available actions and account permissions in your own workspace.

### 怎样把多渠道销售线索汇总到一张表

在锦囊匣把两种来源的账号标识、记录号、联系人和邮箱映射到相同台账字段。下面两笔合成输入故意使用相同记录号和邮箱。以「渠道、账号、记录号」生成业务键，保留两次独立留资。 [多渠道数据汇总实测](https://liangyouyiji.com/help/data-aggregation-guide#verified-multichannel-ledger)

```json
[
  {"channel":"website-form","payload":{"form_id":"website-demo","submission_id":"L-1001","contact_name":"  示例联系人  ","email":"lead@example.invalid"}},
  {"channel":"ad-export","payload":{"advertiser_id":"campaign-demo","lead_id":"L-1001","customer_name":"  示例联系人  ","contact_email":"lead@example.invalid"}}
]
```

在空台账依次测试缺联系人、表单首次入账、广告首次入账、表单重放、广告重放、修改表单联系人。锦囊匣团队逐次回读的条数为 **0、1、2、2、2、2**。最后一次保留原表单记录 ID，且广告记录保持原值。该实测从合成输入开始，真实渠道的取数及授权在各自账号上验证。

### 怎样定时同步订单状态并保留人工备注

用「定时触发」v4 和「查询记录」v2 读取源表，用「按业务键创建或更新记录」v1 写入目标表。按 `orderNo` 匹配，写入 `fulfillmentStatus` 和 `sourceRevision`。目标人员维护的 `opsNote` 留在目标表，由业务人员填写。 [定时数据同步实测](https://liangyouyiji.com/help/data-sync-guide#scheduled-native-sync)

| 源表输入 | 目标表回读 | 写入回执 |
| --- | --- | --- |
| 版本 1，待发货 | 新增 1 行，随后在目标行填验收备注 | `created=true`，`changed=true` |
| 版本 2，已发货 | 更新同一行，备注保留 | `created=false`，`changed=true` |
| 再次读取版本 2 | 同一行、状态和备注都保持 | `created=false`，`changed=false` |

三条回执来自已结束的正式定时窗口，源表和目标表均为独立的锦囊匣原生表。用 ERP 或飞书多维表格时，按使用方接口验证账号权限和增量筛选。

### 怎样同步 Zoho CRM 商机并保留台账备注

锦囊匣团队从已授权的 Zoho CRM 中国区测试组织只读取一笔合成商机。以 CRM 来源和商机 ID 为业务键，把 `Deal_Name` 和 `Modified_Time` 同步到独立台账。目标侧的人工备注由台账维护。 [Zoho CRM 到台账实测](https://liangyouyiji.com/help/data-sync-guide#zoho-crm-ledger)

两次手动调试的源端均返回 HTTP 200。第一次更新已有台账行，`created=false`、`changed=true`。复跑时 `created=false`、`changed=false`，原记录 ID 和人工备注均保留。验收使用未发布流程。跨多个 CRM 组织时，应把组织标识也纳入业务键。

### 怎样把 Zoho CRM 商机同步到钉钉 AI 表格

锦囊匣团队从 Zoho CRM 中国区测试组织只读查询一笔合成商机。用 CRM 来源与商机 ID 匹配钉钉专用验收表，把 `Deal_Name` 和 `Modified_Time` 同步到同一行。三次手动调试分别验证了无匹配时新增、目标为旧值时按原记录 ID 更新、值一致时跳过写入。每次均独立回读，最终仍为一条合成记录。实测使用同一未发布草稿。 [Zoho CRM 到钉钉 AI 表格实测](https://liangyouyiji.com/help/data-sync-guide#zoho-dingtalk-ai-table)


### 怎样读取 OpenAPI 并回读目标台账

在锦囊匣先用「发送 HTTP 请求」v1 读取公开接口，HTTP 200 时把 `id`、`tag_name`、`published_at` 和 `html_url` 写入台账。以 `liangyouyiji-dev/jnbox|v6.0.0` 为固定业务键。下面的请求可独立查看公开的输入数据。 [OpenAPI 集成实测](https://liangyouyiji.com/help/system-integration-guide#github-openapi-ledger)

```sh
curl -fsS https://api.github.com/repos/liangyouyiji-dev/jnbox/releases/tags/v6.0.0
```

实测先以不存在的标签核对 HTTP 404，确认读节点停止且台账为空；首次读取 `v6.0.0` 后台账新增 1 行，发行 ID 是 `458135587`。再次读取该标签仍为原来一行，`created=false`、`changed=false`。最后再以不存在的标签测试，HTTP 404 时台账仍保留原来一行。四次验证均使用未发布流程的手动调试。

## Start with a specific task

- [Connect an OpenAPI service](https://liangyouyiji.com/help/openapi-workflow-guide): prepare connector inputs, permissions and output checks before a first query.
- [Let an AI agent use enterprise APIs](https://liangyouyiji.com/help/agent-enterprise-api-guide): choose CLI or MCP and verify accounts, tool inputs and results.
- [Diagnose a failed workflow](https://liangyouyiji.com/help/workflow-failure-guide): find the run, inspect node evidence and verify the downstream result before retrying.
- [Evaluate workflow platforms, including n8n](https://liangyouyiji.com/help/n8n-workflow-platform-comparison): compare deployment, integration and operational requirements for the same task.

The CLI does not grant access by installation. The public CLI connects to https://liangyouyiji.com. Use your own authorized account and select a workspace. MCP availability depends on the target environment and compatible client.

This repository contains installation tooling and binary releases. Application source code is maintained privately. GitHub's automatically generated “Source code” archives contain only this distribution repository; download the platform archive to install jnbox.

## 通过 MCP 接入 / Connect over MCP

让 Agent 通过锦囊匣 MCP 查找飞书连接器，并返回候选名称和 ID，方便你核对。我们用新注册的工作区，在 Codex 里跑通了这次只读目录查询。

[在 MCPServers.org 找到锦囊匣 / Find Jnbox on MCPServers.org](https://mcpservers.org/zh-CN/servers/liangyouyiji-com-help-mcp) · [注册并打开 MCP 接入页 / Create a workspace and open MCP setup](https://jnbox.liangyouyiji.com/register?redirect_path=%2Fmcp&utm_source=github&utm_medium=cli_readme&utm_campaign=mcp_connect) · [已有账号，登录后打开接入页](https://jnbox.liangyouyiji.com/login?redirect_path=%2Fmcp) · [MCP 配置和权限说明](https://liangyouyiji.com/help/mcp?utm_source=github&utm_medium=cli_readme&utm_campaign=mcp_connect)

Use a Streamable HTTP client that supports custom headers. Copy the endpoint from your workbench and create a dedicated personal access token (PAT) with the `mcp:tools` scope. In your client, keep the token in its credential store and set the `Authorization` header to `Bearer <your PAT>`. For a first call, ask your agent to find Feishu connectors with Jnbox MCP and show their names and IDs. We verified this read-only catalog lookup in Codex with a newly registered workspace. The [server manifest](server.json) provides the hosted endpoint and header requirements for clients that import MCP Registry format.

## Install

Install [Cosign](https://docs.sigstore.dev/cosign/system_config/installation/) first (the release verification flow uses Cosign 2.6.0). Then download and inspect the installer:

```sh
curl -fsSLO https://raw.githubusercontent.com/liangyouyiji-dev/jnbox/main/scripts/install.sh
bash install.sh
```

Default installation path: `~/.local/bin/jnbox`. Add `~/.local/bin` to your PATH if needed. Use `--install-dir PATH` or `--no-skill` to customize installation. Windows users can download the matching ZIP from Releases and verify it before extracting `jnbox.exe`.

### Homebrew

On macOS or Linux with Homebrew, install from the [official tap](https://github.com/liangyouyiji-dev/homebrew-tap):

```sh
brew install liangyouyiji-dev/tap/jnbox
```

Upgrade with `brew upgrade liangyouyiji-dev/tap/jnbox`. Run `jnbox install-skill` if you need the Agent Skill.

### npm

The npm channel and [signed GitHub releases](https://github.com/liangyouyiji-dev/jnbox/releases/latest) publish independently. For terminal WeChat login (`jnbox login --wechat`), check `npm view @liangyouyiji/jnbox version` for 7.0.5 or later. If npm is still on an earlier version, use the Homebrew command above on macOS or Linux, or the signed GitHub ZIP on Windows.

With Node.js 18 or later on macOS, Linux, or Windows, install the [official npm package](https://www.npmjs.com/package/@liangyouyiji/jnbox). npm selects the package for your operating system and CPU architecture.

```sh
npm install -g @liangyouyiji/jnbox
jnbox version
```

Run `npx @liangyouyiji/jnbox --help` for one-off use. Upgrade with `npm install -g @liangyouyiji/jnbox@latest` and uninstall with `npm uninstall -g @liangyouyiji/jnbox`. Run `jnbox install-skill` if you need the Agent Skill.

### WinGet (pending)

The WinGet submission is under review. Once it is available, install from Windows PowerShell with `winget install --id Liangyouyiji.Jnbox --exact`.

See the [official installation guide](https://liangyouyiji.com/help/jnbox-install) for channel availability.

## Releases and verification

Download your platform archive from [GitHub Releases](https://github.com/liangyouyiji-dev/jnbox/releases/latest).

Releases include macOS (amd64/arm64), Linux (amd64/arm64/386/riscv64), and Windows (amd64/arm64) archives, a dependency SBOM, SHA-256 checksums, and Cosign signature/certificate files. Distribution checksums are signed by this repository's `.github/workflows/release.yml` workflow at the release tag, using GitHub Actions OIDC. This authenticates the distribution; it is not a claim that private application source was built on GitHub.

Prereleases are staging candidates. Use a stable release with its complete signature files. The installer verifies publisher identity, checksum, version and command contracts before installation. macOS executables are not Apple-notarized; follow your organization's software approval process if Gatekeeper intervenes.

## Version and upgrade

Use these upgrade commands for standalone installations. For Homebrew or npm installations, use the upgrade command in the corresponding section above.

```sh
jnbox version
jnbox upgrade --check
jnbox upgrade
```

Upgrade checks the latest stable GitHub release and only upgrades when it is newer. `jnbox upgrade --force` explicitly reinstalls the latest release (including a downgrade). `jnbox upgrade --no-skill` updates only the executable. Cosign must be available on PATH. The previous executable is retained as `<current-executable>.bak` (`jnbox.bak` for new installations). Run `jnbox login` to sign in to the production service.

Version checks and upgrades work before you sign in. Set their output preferences with the `--format` and `--lang` flags.

Default credentials are stored in `~/.jnbox/credentials.yaml`. On first use, jnbox moves an existing default configuration to `~/.jnbox` if the new directory is absent. Use `JNBOX_CONFIG_DIR` with an absolute path for a separate login. To read the signed-in tenant name from a script, use the `tenantName` field in the JSON login result.

[反馈首次试用或安装问题 / Share first-task or installation feedback](https://github.com/liangyouyiji-dev/jnbox/issues/new/choose). Use a synthetic example or redacted details in public. [预约协助实施 / Request implementation help](https://liangyouyiji.com/contact?utm_source=github&utm_medium=cli_readme&utm_campaign=assisted_trial).
