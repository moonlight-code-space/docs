# Faro API 文档维护

本仓库只含公开使用文档，与 Faro 生产应用、客户数据库、Open Study 产品及其文档独立。不要在这里存放真实密钥、客户截图或生产配置。

## 内容约定

- 只讲点哪里、填什么、成功后看什么。删除测试计费、重复解释和非必要提醒；重要的密钥安全及重复付款提醒简短保留。
- CC Switch 和 Codex++ 是仅有的两个 API 管理器入口；按填地址/密钥、获取模型、对照模型广场选择、保存使用写。官方 Claude Code / Codex 手动方法及编程教程只作内部归档，不出现在新手文档。
- 地址默认填通用 `https://faroapi.com/`，适用于常规配置，不只用于 Claude Code。仅配置 Codex（GPT）时，按管理器要求使用 `https://faroapi.com/v1`；不要把 CC Switch 这个管理器名称与固定后缀绑定。具体教程提供已核对的填法，不展示完整接口路径表。
- 模型用精确 ID；动态价格、客户端限制和可用性回到当前模型广场，不做静态可用性保证。
- 示例仅使用占位符，不自动执行付费探测。通过语法检查不等于真实模型或工具链验证。
- 真实截图写软件版本；教学示意图必须标明示意，不冒充实测截图。发布前逐图检查敏感信息。

## 视觉约定

以现有 Open Study 的 Mintlify 文档布局为主参考。沿用 Faro Route F 标记，不重做品牌。

- Palette: Faro Blue #155EEF, Ink #111827, Paper #FFFFFF, Line #E4E7EC, Tint #F5F8FF；深色高亮 #70A5FF。
- Type: 系统字体 / PingFang SC / Microsoft YaHei；代码使用文档引擎等宽字体，不额外下载字体。
- Layout: 左侧按用户任务分组，中间正文，右侧本页目录。入口先给 Faro 一键配置器，保留 CC Switch / Codex++，不以接口名堆满首页。
- Signature: 地址、密钥、模型三格填写提示。内页保持原生 Steps/Tabs/Table/Code 的交互，不画假输入框误导用户。
- Depth: 细边框和轻底色，避免大面积渐变、营销标语、过多警告卡和所有卡片一模一样。
- Spacing: 以 4 / 8 像素递进；手机三格纵排。明暗主题保持正文对比度和同一信息层级。

## 本地验收

Node 22 或更新版本；安装锁定依赖后运行：

```sh
npm ci
npm run check
npm run validate
npm run links
npm run dev
```

本地端口 3240。浏览器验收包括全部页面、站内导航、代码复制、标签页、搜索、明暗切换、手机目录和横向溢出。公开发布后需重新检查搜索索引、页面 HTML、资源与 Faro 文档导航跳转。

`npm run dev` 的本地预览适配只绑定 127.0.0.1，并为导航中的公开页面提供 `.md` 正文和 `/llms.txt`，方便本机整页复制。内部维护文件不会暴露；它不代替公开站的 Markdown/索引验收。

Mintlify 搜索和内置云助手依赖站点服务，不会自动为未推送的新稿建立索引。需要登录测试时，记录原 `mint config get subdomain`，临时选择 `faro-api-guide`；**不要选 `faro-api`，后者是 Open Study 文档**。启动完成后恢复原配置（原来未设置则 `mint config clear subdomain`），避免影响别的项目。没有索引时用左侧目录阅读，不能将空结果记为搜索通过。

2026-09-10 锁定开发工具 mint 4.2.882。npm audit 仍有 17 项开发依赖告警（3 moderate、14 high），omit-dev 为 0；不要部署本地开发服务器到公网，也不要为清除数字盲目执行 `audit fix --force`。

## 核对来源（2026-09-10）

- Faro 已有小白教程及当前经典前端的路由名称；只借用公开说明，不复制旧截图里的账号数据。
- CC Switch 官方用户手册，最新 release 检查为 v3.20.2；本机为 v3.20.0。
- Codex++ 是 BigPizzaV3/CodexPlusPlus 桌面管理工具，核对发布版 v1.2.56。B 站下载页指向该项目，不采用同名 yuguorui 命令行分支教程。Base URL 以实际 Responses 路径构造为依据，不拿模型列表自动补路径行为推断配置正确。
- 官方 Codex / Claude Code / Cline / OpenAI SDK 说明，链接在各页。第三方线路能力需独立确认，不将官方功能支持直接等同于 Faro 所有模型支持。

## 客户端文档更新

- 下载与系统支持以客户端官网为准。按钮和流程对照客户端工作台、配置弹窗及诊断页。当前示例取自 0.7.9 内置演示环境，账号和分组均为模拟数据。
- 启动与配置步骤在 `start/one-click.mdx`，模型更新在 `start/models.mdx`，账号恢复在 `start/recovery.mdx`。价格与监控分别指向主站广场和独立监控站。
- 更新一键配置器时，按两个工具分别检查安装、登录、保存、重启和恢复。截图使用演示状态，保留浅色和深色两套。已有地址保持可达。

## 发布边界

已于 2026-09-10 经用户授权发布至 `https://faro-api-guide.mintlify.site/`，主站文档入口已切换。`main` 推送会自动发布，只有明确授权的文档更新才能推送。不升级 Faro 主程序，不改模型、渠道、余额、支付、联盟或监控；文档内容更新不需要再次修改 DocsLink。
