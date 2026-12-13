# Changelog

## 2026-12-12: 修复新版 Codex（0.142+）启动报 8 项 "unrecognized configuration settings"

### 修复
- 背景：新版 Codex（实测 0.142）启动时警告并忽略 8 个配置键：顶层 `disable_response_storage` / `preferred_auth_method` / `requires_openai_auth` / `enableRouteSelection`（已从 Codex 配置体系移除）、`model_providers.<id>.stream_retry_backoff`（从来不是合法键）、以及 3 个 `mcp_servers.<id>.headers`（静态请求头键名已改为 `http_headers`）——全部为本代理历史写入。其中 `headers` 被忽略还导致 GLM 等 HTTP MCP 以无鉴权方式连接（bigmodel 端点实测返回 1001/401）。
- 修复：`writeCodexConfig` 不再写上述废弃键；`requires_openai_auth = true` 移入 `[model_providers.aicodeswitch]` 段内（唯一合法位置，恢复「Codex 以 auth.json 的 API Key 作 Bearer 访问本代理」的设计语义）；`writeMCPConfig` 的 Codex http/sse 分支改写 `http_headers`；新增 `stripDeprecatedCodexKeys`（config-merge.ts），写入与恢复链路解析现场后统一清除残留废弃键（写入即自愈存量文件，服务启动的 `allowOverwriteRefresh` 刷新必经此路径）；`config-managed-fields.ts` 与 CLI 侧 `bin/utils/managed-fields.js` 同步移除 4 个顶层托管键。
- 验证：`scripts/verify-codex-toml-heal.ts` 新增 1d/1e 断言（废弃键清除 + `requires_openai_auth` 落位 provider 段），上游与客户端移植副本两套模块共 26 项断言全过。
- 客户端移植副本 `client/src/switch/server/`（config-merge.ts / main.ts / config-managed-fields.ts）同步本修复（无新增定制点）。

## 2026-10-03: 修复 GPT-5.6 等新模型拒绝 role:'system' 导致上游 400

### 修复
- 背景：GPT-5+/o系列模型（GPT-5.6、o1/o3/o4、codex* 等）不再接受 `role:'system'` 系统消息，必须使用 `role:'developer'`，否则上游报 `Invalid value: 'system'. Value must be 'developer'`。
- 根因（两条触发路径，均经真实转换管线复现）：① Claude Code→openai-chat 上游——claude-completions 转换把顶层 `system` 字段产出为 messages 头部 `role:'system'` 消息；② Codex→第三方 Responses 上游——降级兼容 `downgradeResponsesRequest`（为火山方舟等老 Lite 提供商设计）把 Codex 原生 `developer` 角色改写成 `system`，新模型随即拒绝。
- 修复：`proxy-server.ts` 新增 `applyDeveloperRoleCompat`，在两条转发路径（`proxyRequest` 标准 `/v1` 路径 + `proxyRequestForApiPath` API path 路径）的最终请求体上：按目标模型名（`rule.targetModel || body.model`，正则命中 `gpt-5*` / id 起始或 `/` 分段的独立 o 系列 / `codex*`）把 `messages`（completions 载体）与 `input`（responses 载体）中的 system 角色消息改写为 developer。门控保证不影响其他场景：gpt-4o/deepseek 等旧模型与国产模型保持 system 不动（这些上游只认 system），`kimi-o3`、`hunyuan-o1` 等带前缀命名不误伤，claude（system 为顶层字段）/gemini（systemInstruction）格式天然无此角色。
- 客户端移植副本 `client/src/switch/server/proxy-server.ts` 同步本修复（无新增定制点）。

### 新增
- `scripts/verify-developer-role-compat.ts`：用真实转换管线（`aitoken-conversions` `transformRequest`）复现两条根因路径并断言修复与门控边界（模型名正反例、非对象请求体、claude 格式顶层 system 不动等），`npx tsx scripts/verify-developer-role-compat.ts` 运行，12 项断言全过。

## 2026-08-23: 智能故障切换配置迁移至路由页「规则配置」并改为即时保存

### 变更
- 「启用智能故障切换」「故障自动恢复时间（秒）」两个配置项从设置页移入路由管理页下方「规则配置」卡片（与「超时时间（秒）」同区块）。
- 改为实时保存：开关点击即保存（`handleToggleFailover`），恢复时间输入失焦后自动保存（`handleUpdateFailoverRecoverySeconds`，非法值兜底为默认 10 秒），不再需要「保存配置」按钮。
- 「💡 智能故障切换机制」提示框从规则列表下方移入「规则配置」卡片（跟随故障自动恢复时间设置之后），框内指引改为指向上方设置项，且不再依赖「已选路由且有规则」的显示条件。
- 「📌 如何配置规则（推荐）」提示框改为常显：不再依赖「已选路由且有规则」条件，规则列表为空或未选路由（空状态）时也展示在规则列表卡片底部；规则列表卡片改为纵向 flex 布局，空状态区域 flex-1 撑满剩余空间（文字居中），使提示框在空状态下贴近卡片底边。
- 移除设置页的「应用配置」卡片及其相关状态/保存逻辑。

## 2026-08-23: 修复新版 Codex Responses Lite 协议请求被代理破坏导致上游 400

### 修复
- 背景：新版 Codex（GPT-5.6 起）对 Responses 上游启用内部 Lite 协议：请求携带 `x-openai-internal-codex-responses-lite` 头，协议要求请求体 `parallel_tool_calls` 必须为 `false`（官方已知限制：Lite 模式禁用顶层并行工具调用）。
- 根因：代理把该头部原样转发，但 responses→responses 降级兼容（`sanitizeBody`，为火山方舟等第三方 Responses 提供商剥离非标准顶层字段）会删掉 `parallel_tool_calls`——头还在、字段没了，上游校验报 `X-OpenAI-Internal-Codex-Responses-Lite requires parallel_tool_calls to be false`。
- 修复：`proxy-server.ts` 新增 `applyResponsesLiteCompat`，在两条转发路径（`proxyRequest` 标准 `/v1` 路径 + `proxyRequestForApiPath` API path 路径）的最终请求体上：检测到 lite 头且目标格式为 Responses 时补回 `parallel_tool_calls: false`（Lite 模式下 Codex 本就发送 false，属剥离后的还原兜底；异常 true 亦纠正）。门控保证不影响其他场景：无 lite 头不注入、非 Responses 目标（如 Claude 上游）不注入未知字段。
- 客户端移植副本 `client/src/switch/server/proxy-server.ts` 同步本修复（无新增定制点）。

### 新增
- `scripts/verify-responses-lite-compat.ts`：用真实转换管线（`aitoken-conversions` `transformRequest`）复现「剥离 → 补回」全链路并断言门控边界，`npx tsx scripts/verify-responses-lite-compat.ts` 运行，8 项断言全过。

## 2026-08-23: 修复 Codex config.toml 数组字段被写成数字键 table 导致 Codex 报错

### 修复
- 根因：2026-06-13 之前的旧版 `deepSet`（`config-merge.ts`）在重建合并结构时无条件创建普通对象，把 Codex 数组字段（如新版 Codex 的 `notify = [程序, "turn-ended"]`）逐元素写入对象，序列化后变成 `[notify] 0=.. 1=..` 数字键 table。`ce824a6` 修复了成因，但未做自愈——文件一旦成为坏结构，后续 parse→merge→stringify 会永远原样保留，导致 Codex 报 `invalid type: map, expected a sequence in notify` 拒绝启动/更新模型设置。
- 修复：`parseToml`（`src/server/config-merge.ts`）与 CLI 侧 `parseToml`（`bin/utils/config-helpers.js`）在解析后自愈——把「键全为从 0 开始的连续整数」的对象递归还原为数组（嵌套结构同样处理），使下一次任何配置写入自动把文件修复为 Codex 期望的数组形式。正常命名 table、非 0 起始/不连续数字键的对象不受影响。
- 写入链路审计收口：全部 5 条 config.toml 写入链路（服务端 `writeCodexConfig` / `restoreCodexConfig` / `writeMCPConfig` / `removeMCPConfig` + CLI `aicos restore`）均经自愈 `parseToml` 解析；唯一旁路 `original-config-reader.ts` 的私有 `parseToml`（只读兜底，不写文件）改为复用 `config-merge` 的自愈实现，消灭第二个解析入口。
- 客户端移植副本 `client/src/switch/server/` 同步本修复（`config-merge.ts` 自愈 + `original-config-reader.ts` 统一），与上游一致、无新增定制点。

### 新增
- `scripts/verify-codex-toml-heal.ts`：用真实模块（上游 + 客户端副本）对 4 条写入链路做端到端断言（坏结构修复 / 正常数组不破坏 / 命名 table 不误伤 / MCP 增删），`npx tsx scripts/verify-codex-toml-heal.ts` 运行，20 项断言全过。

## 2026-08-20: conversions 引擎外置为 aitoken-conversions 包依赖

### 变更
- 移除内置的 `src/server/conversions/`（57 个 TS 文件），格式转换引擎改为依赖独立 npm 包 `aitoken-conversions`（`^0.1.0`，由 AITokenBus monorepo 维护，GPL-3.0，双格式 ESM/CJS 发布）。
- 消费方导入改写为包形式：`proxy-server.ts`（`aitoken-conversions` / `.../types` / `.../stream-converter-adapter` / `.../compact`）、`source-type-mapping.ts` 与 `coding-plan.ts`（`.../types`）、`utils.ts`（`.../compact`）。
- 引擎后续维护与迭代在 AITokenBus 仓库的 `packages/conversions` 进行。

## 2026-07-20: 修复新版 body-parser 启动崩溃

### 修复
- `main.ts` 中 `express.json` / `express.urlencoded` 的 `limit` 由字符串 `'Infinity'` 改为数值 `Infinity`。新版 body-parser 内部仅在 `limit` 非 number 时调用 `bytes.parse()`，而 `bytes.parse('Infinity')` 返回 `null` 会抛出 `TypeError: option limit "Infinity" is invalid`，导致服务启动即崩溃。改用数值 `Infinity` 可跳过 `bytes.parse` 直接生效。

## 2026-07-20: 新增日志体积统计与按日期清理功能

### 新增
- 「日志」页右上角显示日志占用空间并提供「清理」按钮：点击后弹出 `CleanupLogsModal`，用 recharts 柱状图按日/按周展示占用分布，选截止日后图表联动高亮（红色 = 将被清理），二次确认后清理选中日期（含当天）及之前的所有日志分片，释放磁盘。
- 清理范围覆盖所有 namespace：`global` 主日志 + 全部 AccessKey `key:*` 日志。
- 后端 `LogStore` 新增 `getStats()`（零扫盘，直接读内存 `ShardMeta.size/count/date` 聚合）与 `cleanupBeforeDate(beforeDate)`（参照 `retain()` 整文件删除模式，遍历所有 namespace 删 `shard.date <= beforeDate` 的分片并同步 sessionRefs/timeline + flushNow）。
- 新增 API：`GET /api/logs/disk-usage`（返回 `{ totalBytes, totalCount, daily, namespaces }`）、`POST /api/logs/cleanup-before`（body `{ beforeDate }`，校验 `YYYY-MM-DD`，返回 `{ deletedFiles, deletedBytes, deletedCount }`）。
- 新增前端工具 `src/ui/utils/format.ts` 的 `formatBytes`。

### 变更
- 移除日志自动清理：删除 6 小时定时 `logStore.retain('global', 30)` + `KeyLogger.cleanupOldLogs()`、启动期 `dbManager.deferredMaintenance()`、常量 `LOG_RETENTION_DAYS`（`fs-database.ts` 与 `key-logger.ts`）。日志不再自动删除，可保留任意时长，由用户在「日志」页手动按日期清理。`LogStore.retain()` 方法保留为底层工具，仅不再被自动调用。

## 2026-07-07: CI 修复 macOS 卡构建 + 新增 Windows ia32

### 修复
- `build-electron.yaml` 中 `macos-13`（Intel x64）矩阵项永远卡在 "Waiting for a runner to pick up this job"：GitHub 已于 2025-12 正式退役 `macos-13` runner 镜像，标签不再匹配任何 runner。改为在 `macos-14`（arm64）上用 `--x64` 交叉编译生成 Intel 包。

### 新增
- Windows 补充 ia32（32位）构建矩阵项：`windows-latest` + `--win nsis --ia32`，产物 `AI-Code-Switch-{version}-Windows-ia32.exe`，覆盖老旧 32 位 Windows 系统。
- Linux 补充 `.rpm` 包：CI 矩阵 `args` 由 `--linux AppImage deb` 改为 `--linux AppImage deb rpm`，归一化脚本与 Release 说明同步新增 `.rpm` 分支（适用于 Fedora / RHEL / openSUSE 等 RPM 系发行版）。

## 2026-07-07: Windows 桌面端只构建 NSIS (.exe)，移除 MSI 目标

### 修复
- Windows 构建移除 `msi` 目标，仅保留 `nsis`（`.exe`），规避 electron-builder WiX 链接器报 `LGHT0094: The identifier 'Icon:AICodeSwitchIcon.exe' could not be found` 导致 CI 失败（已知 electron-builder #5744 / #7892，MSI/WiX 工具链对 PNG 自动转 ICO 的支持有缺陷）。
- `package.json` 的 `build.win.target` 由 `["nsis","msi"]` 改为 `["nsis"]`；CI 矩阵 `args` 由 `--win nsis msi` 改为 `--win nsis`，并同步清理产物归一化脚本与 Release 说明中的 `.msi` 相关分支。

## 2026-07-07: 修复 Linux .deb 构建缺少 maintainer email

### 修复
- `package.json` 的 `author` 字段补充 `email`（`mail@tangshuang.net`），解决 electron-builder 在 ubuntu 上打 `.deb` 包时报 `Please specify author 'email' in the application package.json` 导致 CI 失败。

## 2026-07-06: 桌面端从 Tauri 迁移到 Electron

- 桌面端整体从 Tauri (Rust + 外部 Node.js 子进程) 迁移到 Electron，后端以进程内嵌（in-process）方式运行：`electron/main.js` 通过 `require('dist/server/main.js')` 调用其导出的 `start()` / `gracefulShutdown()`，设置 `AIC_IN_PROCESS=1`
- 移除整个 `tauri/` 目录（含 `Cargo.toml`、`tauri.conf.json`、`main.rs` 及版本同步脚本），不再需要 Rust 工具链；新增 `electron/main.js`、`electron/preload.js`、`electron/loading.html`
- 打包改用 electron-builder（配置写在 `package.json` 的 `build` 字段，输出到 `release/`，`asar: false`）；新增脚本 `electron:dev` / `electron:start` / `electron:build` / `electron:icon`；CI 工作流 `build-tauri.yaml` → `build-electron.yaml`

## 2026-06-29: 三个编程工具最大重试次数改为可配置（默认 5）

### 新增
- Claude Code / Codex / OpenCode 三个工具的「最大重试次数」从硬编码改为全局可配置，各自独立、默认 5 次。
- `AppConfig` 新增 `claudeMaxRetries` / `codexMaxRetries` / `opencodeMaxRetries`（正整数 1-20，留空走默认 5）。
- 写入字段：Claude Code → `~/.claude/settings.json` 的 `env.CLAUDE_CODE_MAX_RETRIES`；Codex → `~/.codex/config.toml` 的 `model_providers.aicodeswitch.stream_max_retries`；OpenCode → `~/.config/opencode/opencode.json` 的 `provider.aicodeswitch.options.maxRetries`。
- 路由管理页三张工具配置卡片各新增「最大重试次数」输入框，onBlur 保存，复用通用 `PUT /api/config`，由 `syncConfigsOnGlobalConfigUpdate` 自动重写工具配置文件。

## 2026-06-26: 修复 GLM 等第三方 Claude 端点报 `Unsupported content type: server_tool_use`

### 修复
- Claude Code 使用 Anthropic 内置 Web Search / Web Fetch 等服务端工具后，history 里会带回 `server_tool_use` / `web_search_tool_result` / `server_tool_result` / `advisor_tool_result` 等 Anthropic 专有内容块，GLM、MiniMax 等第三方 Claude 兼容端点不识别，报 `Unsupported content type: server_tool_use`。
- 扩展 `conversions/server-tool/mapper.ts`（`sanitizeServerToolArtifacts`）：转发到非 Anthropic 原生端点前，把 `server_tool_use` 改名为 `tool_use`、把各类服务端结果块降级为标准 `tool_result`（保持 id 配对）、并从 `tools` 数组剔除服务端工具定义（`web_search_*` / `computer_*` / `bash_*` / `text_editor_*` / `code_execution_*` 等）。
- 修复 `conversions/index.ts` `transformRequest` 未把 `serverToolConfig` 透传给 `buildTargetBody` 的接线 Bug，使 `getServerToolSupport` 的 provider 判定真实生效（Anthropic 原生端点保留原块，其余端点命中清理）。
## 2026-06-24: Windows 桌面版卡在启动页的错误兜底与 CLI 降级

### 修复
- 关闭桌面版启动页的静默卡死分支：`main.rs` 中 `window.navigate()` 失败原先只写日志、不报错，导致启动页停在「服务已就绪，正在加载…」后冻结；现在改为经 `build_failure_report` 生成诊断后 `emit("startup-error")`，让用户能看到错误。窗口获取失败的提前返回分支也改为 `emit("startup-error")`，避免无限转圈。

### 新增
- 启动页前端 `tauri/screens/index.html` 增强（构建时同步到 `resources/screens/`）：
  - **看门狗超时兜底**：45s 内既未收到 `startup-error` 也未成功跳转时，主动展示错误面板 + CLI 兜底，覆盖导航失败被吞、async 任务 panic 等静默卡死场景（成功跳转会卸载页面，定时器天然失效）。
  - 错误面板新增**反馈渠道**（GitHub Issues 链接 + 一键复制）。
  - 错误面板新增**改用命令行（CLI）版本**区块：展示 `npm i -g aicodeswitch` / `aicos ui` 命令与 Node.js 18+ 前置条件，附一键复制按钮。

## 2026-06-24: 任务雷达会话标题与会话列表对齐

### 修复
- 任务雷达（AgentMap）不再用本机会话文件（Claude `ai-title` / Codex `thread_name`）覆盖会话标题，改为统一沿用 proxy 抽取的标题，确保「任务雷达」与「会话列表」两边标题一致。`agent-map-service.ts` 的 `enrichSession` / `getSessionMeta` 去掉 `meta.title` 覆盖逻辑（仍保留项目路径 `projectPath` 的解析回填）。

## 2026-06-24: Skills 支持 OpenCode + 加宽 skill 卡片

### 新增
- **Skills 支持 OpenCode**：OpenCode 无 skills 目录/symlink 机制，故把启用到 opencode 的 Skill 转写为全局 command 写入 `~/.config/opencode/commands/<skillId>.md`（frontmatter `description`+`agent: build`，正文取自 `SKILL.md` body）。`createSkillSymlink`/`removeSkillSymlink`/`isSkillSymlinkExists` 增加 opencode 分支（普通文件而非 symlink）；`getInstalledSkills` 与删 Skill 的 forEach、enable/disable 端点的 target 校验、tool-bindings activate/deactivate 校验均含 opencode。
- SkillsPage UI：安装弹窗、创建表单、已安装卡片均新增 OpenCode 目标勾选/Switch；`SkillSwitch` 与 toast 文案三态显示。
- 语义差异（已知）：OpenCode command 是 `/skill-id` 显式触发的提示词模板，非 Claude Skill 的按需能力包；含多文件/脚本的复杂 Skill 仅同步提示词部分。

### 调整
- Skills 管理页单个 skill 卡片加宽：`.skills-grid` 列最小宽度 360px → 460px。

## 2026-06-24: 新增 OpenCode 作为第三个目标工具（与 Claude Code / Codex 平级）

### 新增
- 将 `ToolType`/`ToolName` 判别轴从二元扩展为 `claude-code | codex | opencode`，OpenCode 客户端经 `@ai-sdk/openai-compatible` 用 **OpenAI Chat Completions** 格式直连代理 `/opencode/v1/*`（baseURL `http://127.0.0.1:{PORT}/opencode/v1`）。
- **代理路由**：`proxy-server.ts` 新增 `/opencode/*` 固定路由、路径识别、前缀剥离、错误格式（OpenAI 风格）、跨格式 URL 规则（opencode→claude 源走 `/v1/messages`、→responses 源走 `/v1/responses`）；抽取 `clientFormatForTool()` 统一 tool→Format 映射（opencode→`completions`），替换 4 处散落 ternary，并修复「未知工具静默回落 claude-code」隐患。
- **配置生命周期**：新增 `writeOpencodeConfig`/`restoreOpencodeConfig`（写入 `~/.config/opencode/opencode.json` 的 `provider.aicodeswitch` 段，复用 `mergeJsonConfig`）；`config-managed-fields`/`config-metadata`/`original-config-reader` 扩展 `'opencode'` configType（含 `isOpencodeProxyConfig` 检测、`checkOpencodeConfigStatus`、`readOpencodeOriginalConfig`）；接入启动/全局配置更新/关闭三处生命周期与 4 个 API 端点；CLI `aicos restore opencode`。
- **会话/统计/Agent Map**：opencode 会话标识提取（header 兜底）、`detectTurnEnd` 新增 OpenAI Chat 完成态识别、`AgentIcon` 新增 `OpenCodeIcon`、`activity-extractor`/`session-migration` agent 类型扩展。
- **Coding Plan**：`coding-plan.ts` 新增 OpenCode User-Agent 识别（completions 格式 body 检测本已覆盖）。
- **MCP**：`writeMCPConfig`/`removeMCPFromConfig` 新增 opencode 分支，按 OpenCode 的 `mcp` 段格式（`local`/`remote` + `enabled`）写入；MCPPage UI 新增 OpenCode 目标勾选。
- **UI**：`TARGET_TYPE` 加 opencode、RoutesPage 新增「OpenCode 全局配置」绑定卡 + 路由绑定图标 + 默认模型输入、`badge-opencode` 样式、API client `writeOpencodeConfig`/`restoreOpencodeConfig`。
- 转换引擎无需改动（format-driven，`completions` 转换对已现成）。
- 待办（次要）：Skills 同步暂未覆盖 OpenCode（其用 `.opencode/commands/` markdown，机制不同于 symlink）。

## 2026-06-24: 修复任务地图「结束提醒」在长响应/思考过程中误弹通知

### 修复
- **根因**：`agent-map-service.ts` 的 `inferStatus` 判断流式是否停滞时，静默时长以「首个 chunk 时刻」(`streamFirstChunkAt`) 为基准，而该字段只在首个 chunk 设置一次、之后永不更新。导致任何总时长超过 30s 的流式响应（思考类超过 3min）即使 chunk 持续到达，也会被 15s sweep 误判为 `stream stalled` → 清零在途计数 → 弹出「任务已结束」通知，体感为「思考/对话过程中反复弹通知」。
- **修复**：将流式静默基准改为「最近一次活动时刻」(`lastActivityAt`，每个下游 chunk 经 `heartbeat` 刷新)，语义修正为「距上一个 chunk 超过 30s/3min 才算停滞」。chunk 持续到达即保持 active，只有真实静默间隙才落 idle。
- **加固**：`considerEndNotify` 增加 `thinkingInFlight > 0` 时抑制结束通知，避免思考计数未归零的边角场景误弹。
- 文件：`src/server/agent-map/agent-map-service.ts`。

## 2026-06-23: 移除 Claude Code / Codex 安装检查功能

- 删除启动时检测工具是否安装及一键安装的全部逻辑：后端 `tools-service.ts`、`websocket-service.ts`、`/api/tools/status`、`/api/tools/install`（WS），前端 `ToolsInstallModal.tsx`、`NotificationBar.tsx`、`Terminal.tsx`，以及 App.tsx 的启动检查与 api/client.ts、types 的相关代码。
- 一并移除 RoutesPage 的 Agent Teams 版本门控（不再校验 Claude Code ≥ 2.1.32），开关始终可用。

## 2026-06-23: 修复 Ctrl+C 后卡很久才打印 "Server stopped."

### 修复
- **根因**：shutdown 流程里 `server.close()` 的回调要等所有现存连接关闭才触发，但浏览器长连的 SSE（agent-map stream、rules-status 广播等）永不自行关闭 → 必须等满 `Promise.race` 的 5s 超时，表现为 Ctrl+C 后阻塞很久才打印 `Server stopped.`。
- **修复**：在 `server.close()` 之后调用 `server.closeAllConnections()`（Node ≥18.2）强制销毁所有现存 socket，close 回调几乎瞬时完成。dev.js 的整组退出阻塞逻辑本身正确，无需改动。
- 文件：`src/server/main.ts`。

## 2026-06-23: reasoning_content 上游流式 usage 丢失修复（按供应商决定是否保留 stream_options）

### 修复
- **根因**：`conversions/index.ts` 对所有 `outputFormat === 'reasoning_content'` 的上游无条件 `delete stream_options`，导致 DeepSeek 等（实际支持 `stream_options.include_usage`）的流式响应不再回传最终 usage chunk → 会话/日志的输入/输出/总计 token 全为 0。
- **修复**：在 `thinking` 模块新增按供应商的 `streamOptions` 三态配置（`supported` / `unsupported` / `auto`）。DeepSeek、Moonshot、Qwen、Zhipu、SiliconFlow 标 `supported`（保留 stream_options，拿回真实 usage）；mimo、agnes 标 `auto`；未命中供应商走 `auto` 兜底（维持历史 reasoning_content 剥离行为，避免潜在 400）。`conversions/index.ts` 的剥离改为按该字段决策。
- 文件：`src/server/conversions/types.ts`、`src/server/conversions/thinking/providers.ts`、`src/server/conversions/index.ts`。

## 2026-06-23: 修复任务雷达 requestCount / model / token 不更新（onFinalized 被安全网误跳过）

### 修复
- **根因**：`proxyRequest` 的 `res.on('close')` 安全网与 `finalizeLog` 共用同一个标记 `_agentMapRecorded`。流式响应里 `res 'close'` 常先于 `finalizeLog` 的采集块触发并把标记置位 → `finalizeLog` 里 `if (!_agentMapRecorded)` 为假，整块跳过 `onFinalized`。而 `requestCount / lastModel / token` 只在 `onFinalized` 里更新（`status` 走安全网的 `reevaluate` 仍会变）→ 表现为「状态会变，但轮次/模型/Token 一直不更新」。
- **修复**：拆成两个独立标记 —— `_agentMapEnded`（保证 `endRequest` 只跑一次，安全网与 finalizeLog 共享）和 `_agentMapFinalized`（保证 `onFinalized` 只跑一次，仅 finalizeLog 持有）。二者解耦后，即便安全网已先 `endRequest`，`finalizeLog` 仍会执行 `onFinalized`，requestCount/model/token 正常更新并通过 SSE 推送。
- 文件：`src/server/proxy-server.ts`（安全网 + `finalizeLog` 采集块）。

## 2026-06-23: 任务雷达 3D 连线分段两色修复（输入/输出不同色）

### 修复
- **根因**：输入段与输出段共用同一个材质 → 两段同色，看着只有一种颜色。
- **修复**：`split` 仅在输入、输出都 >0 时计算（`agentMapGeometry`）。场景连线拆为三种几何：完整累计连线（bg）、输入段（segIn）、输出段（segOut），各用独立材质（输入=`accent-secondary`、输出=`accent-primary`、累计=`accent-primary`）。
  - 输入+输出都有 → 只显示输入段+输出段（两色），隐藏累计全程线。
  - 输入或输出任一为 0 → 只显示完整累计连线（单色、不断）。
- `LinkHandle` 改为 `segInMat`/`segOutMat` 分离；`createLink`/`updateLink` 按 `p.split` 切换 `bg/segIn/segOut` 显隐；`refreshTheme`/`resize`/`disposeLink` 同步更新两个段材质。


## 2026-06-23: 任务雷达 Token 流式实时推送（节点随 token 增长实时上移）

### 新增
- **背景**：此前 Token 仅在请求结束（`onFinalized`）时更新一次，流式过程中前端一直看不到 Token 变化，节点位置（3D 高度由 totalTokens 驱动）也不动。
- **实时推送**：流式 pipeline 的下游 chunk 心跳回调里，从 `eventCollector.extractUsage()` 取当前请求的累计 usage（input/output），随 `heartbeat` 一并推给前端。`RuntimeState` 新增 `runningInputTokens/runningOutputTokens`（在途请求的实时累计），`toMapItem` 展示值 = 已落盘累计 + 在途实时累计 → 节点在流式过程中随 token 增长实时上移。
- **防双算**：请求结束时 `endRequest` 把 running 清零，`onFinalized` 把最终 usage 并入落盘累计。因展示口径 = 累计 + running，而 finalize 时累计已含最终值且 running 清零，前后值连续无跳变。
- `src/server/agent-map/agent-map-service.ts`：`RuntimeState` 新增 running 字段（三处初始化补 0）；`heartbeat(sessionId, usage?)` 写 running + `emitSession`；`endRequest` 在 inFlight→0 时清零 running；`toMapItem` 返回 累计+running。
- `src/server/proxy-server.ts`：流式下游 chunk 回调取 `eventCollector.extractUsage()` 并传入 `heartbeat`（沿用 ChunkCollector 5s 节流）。

## 2026-06-23: 任务雷达 3D 连线开关 + 标签样式 + 中心点改为底面圆

### 新增 / 优化
- **「连线」开关**：3D 模式右下角「标签」按钮左侧新增「连线」按钮（默认开）。关 → 隐藏中心点到各节点的 Token 连线；**选中节点的连线始终显示**（即便开关关闭）。`AgentMap3DScene` 新增 `showLinks`/`setLinksVisible`/`linkVisible`（showLinks || selected），`applySelection` 切换时刷新前后节点的连线可见性。
- **标签样式**：移除节点标签的文字阴影；新增 hover 背景高亮（`pointer-events` 开启时可触发）以凸显文字。「连线」按钮 hover 不改背景（新增 `.am-view-btn--link` 规则）。
- **中心点改为底面圆**：原点由小球改为地面上的小圆（`CircleGeometry`，平贴 y=0），尺寸调小（半径 0.7），颜色与时间线同心圆一致（`palette.completed`），不再与节点色混淆。

## 2026-06-23: 任务雷达历史会话 Token 拆分按日志回填（legacy 会话补出输入/输出）

### 新增
- **背景**：上一轮把输入/输出拆分持久化到 `Session`，但修复前累积的 legacy 会话拆分从未存过，仍恒为 0。
- **回填**：点开 legacy 会话详情（`getSessionMeta`）时，从该会话**全部请求日志**现算 `usage.inputTokens/outputTokens` 之和，写回 `RuntimeState` + DB（绝对值），之后新请求在回填基线上照常累加。每会话只回填一次（`tokenSplitBackfilled` 标记防重入，失败回滚允许重试）。
- **触发点**：懒触发（点开详情才回填），避免启动时为数百会话全量读日志的 I/O 峰值。
- `src/server/agent-map/agent-map-service.ts`：`RuntimeState` 新增 `tokenSplitBackfilled`；新增私有 `backfillTokenSplit(st)`；`getSessionMeta` 的 global 分支触发回填并 `emitSession` 推送刷新。
- `src/server/fs-database.ts`：`updateSession` 的 updates 类型补 `inputTokens?/outputTokens?`（`Object.assign` 绝对写入）。
- 限制：仅覆盖 global 会话；access-key 会话有独立存储（`key-session-tracker` 仅 totalTokens），不在本次回填范围。

## 2026-06-23: dev 脚本 Ctrl+C 阻塞到服务真正停止（修复「Server stopped. 延迟回显」）

### 修复
- **根因**：`tsx` 会 fork——`serverChild`（`node_modules/.bin/tsx`）只是个启动器，真正运行 `src/server/main.ts` 的 node 进程是它的孙进程。Ctrl+C 的 SIGINT 打到整个前台进程组后，启动器几乎立刻退出，dev 父进程原本只 `await` 启动器的 `exit`/`close`，于是瞬间退出；而真正的服务进程仍在做数秒优雅关闭（恢复配置 + `server.close`），最终在终端提示符回显之后才打印 `Server stopped.`，成为孤儿输出。
- **修复**：`scripts/dev.js` 改用进程组语义——子进程以 `detached: true` 启动（POSIX `setsid`，`child.pid == pgid`），停止时用 `process.kill(-pid, sig)` 给整组（启动器 + 真正服务 + esbuild）发信号，并以 `groupAlive(-pid)` 轮询整组存活。只要组内还有任何进程（真正的 node 服务）就阻塞，等整组清空才退出，等价于「等到 `Server stopped.` 出现并 `process.exit`」。超时（15s）兜底用整组 `SIGKILL`。POSIX 下同时去掉 `shell: true` 避免 `/bin/sh` 抢先退出。
- 文件：`scripts/dev.js`。

## 2026-06-23: 任务结束防抖应用到展示状态（修复「闪一下空闲再恢复进行中」）

### 修复
- **根因**：上一轮的防抖只作用在「OS 通知弹窗」，**展示状态**仍在每次请求结束时立即转 idle，下一个请求一来又回 active → 节点「闪一下空闲再恢复进行中」。防抖未覆盖状态展示。
- **修复**：把防抖（`NOTIFY_DEBOUNCE_MS`，默认 8s）同时应用到**展示状态**——`inferStatus` 在「结束」（end_turn / 未知）情形下先保持 `active` 满 8s，期满且无新请求才落实 `idle`。期间发起新主请求会刷新 `lastActivityAt`，继续保持 `active`、不闪、不弹通知。
- **架构调整**：通知触发从「状态迁移（active→idle）」改为「结束检测」（`onFinalized` 检测到 `inFlight==0` 且非 `tool_use` 即调度）。因为状态被防抖保持 active，迁移会延迟，旧的「迁移触发」会双重延迟；改为检测触发后，由 `fireNotify` 在防抖期满时把状态落实为 `idle`，二者经 `NOTIFY_DEBOUNCE_MS` 对齐。
- `maybeNotifyTurnEnd` 移除，新增 `considerEndNotify`（基于结束检测 + `notifiedForTurn` 去重 + 499 跳过）；`fireNotify` 在弹通知时同步落实 `idle`（仅 `inFlight==0`，不覆盖后台请求进行中的 active）；`onFinalized`/`sweep`/`reevaluate` 三处改为调 `considerEndNotify`；`NOTIFY_DEBOUNCE_MS` 由 5s 调到 8s（用户反馈时长不够）。
- 文件：`src/server/agent-map/agent-map-service.ts`。

## 2026-06-23: 任务雷达 3D 非进行中节点去光晕 + 选中节点加旋转土星环

### 改动
- **非进行中节点去掉光晕**：脉冲发光圈（glow）改为仅 `active` 显示；idle/completed/error 不再有光晕。
- **选中节点加同色土星环**：用旋转的 `Torus` 环替换原来的脉冲描边光环（outline）。环颜色随节点状态（同色），尺寸随半径（×1.8），绕世界 Y 轴持续旋转（pivot + 倾斜环），跟随选中节点位置。`createNode`/`updateNode`/`applySelection`/`refreshTheme` 全部改用 `ringPivot`/`ringMesh`/`ringMat`，渲染循环每帧跟随节点 + 旋转。

## 2026-06-23: 任务雷达 3D 标签不挡鼠标 + 选中节点透明度细化

### 优化
- **标签不挡鼠标**：节点标签 `pointer-events` 跟随「标签」开关——开→`auto`（可点选节点）、关→`none`（即便选中节点的标签仍可见，也不拦截鼠标，避免挡住轨道/拾取操作）。`setLabelsVisible` 与 `createNode` 同步切换 pointer-events 与 cursor。
- **选中透明度细化**：选中的 active / idle / error 节点保持**不透明**（opacity 1）；仅 completed 选中为半透明（0.85）。`applyNodeAppearance` 选中分支按 `status==='completed'` 决定透明度。

## 2026-06-23: 任务雷达 3D 选中「非进行中」节点移除呼吸、改为静态半透明实心

### 优化
- 之前选中的非进行中节点带脉冲描边光环（呼吸）。现按状态区分：
  - **进行中(active) 选中**：保留不透明实心 + 脉冲描边光环（表示进行中）。
  - **非进行中(idle/completed/error) 选中**：隐藏描边光环、发光圈冻结为恒定（去掉呼吸），仅呈现**静态半透明实心**（opacity 0.85、去线框、置顶不被遮挡）。
- `applyNodeAppearance`：选中态按 `active` 分流（active→opacity 1；非 active→0.85 半透明）。
- `applySelection` / `updateNode`：描边光环仅当选中节点为 `active` 时显示。
- 渲染循环：发光圈对「选中且非 active」节点冻结为恒定（不再 sin 脉冲）。

## 2026-06-23: 任务雷达选中节点强制不透明 + 置顶（失焦恢复）

### 优化
- **3D**：新增 `applyNodeAppearance(h)` 统一刷新节点外观。选中节点 → 球体强制 `opacity=1`、去线框（实心）、logo 贴片全亮，并 `depthTest=false` + `renderOrder=999`（球/光晕/贴片）、外描边 `renderOrder=998` + `depthTest=false` → **不被其它球遮挡**。失焦（取消选中）→ 恢复按状态（completed 半透明线框、logo 减淡）+ `depthTest=true`/`renderOrder=0`。`createNode`/`updateNode`(状态变)/`applySelection`(选/切) 三处统一调用该方法。
- **2D**：节点排序优先级改为「选中(2) > active/error(1) > 其余(0)」，选中节点画在最上层（SVG 后绘制即置顶），失焦自动恢复。CSS `.am-node--selected { opacity: 1 }`（含 3D SVG 回退变体）覆盖 completed 的 0.55。

## 2026-06-23: 任务结束通知增加防抖（避免每轮结束都弹）

### 改动
- **防抖延迟**：检测到任务结束时不再立即弹通知，而是挂一个 `NOTIFY_DEBOUNCE_MS`（默认 5s）的定时器；若期间发起新的**主请求**（`startRequest` 非 background），说明会话马上又进入下一轮、用户并未真正离开 → 取消本次通知。只有持续静默满防抖窗口才真正弹。解决「请求结束后马上进入下一个」导致每轮结束都弹的打扰，同时兜底吸收 `end_turn` 的偶发误判（误判后紧跟的真实请求会取消它）。
- 仅**主请求**取消挂起通知（`startRequest(background=false)` 调 `cancelNotifyTimer` + 重置 `notifiedForTurn`）；后台类请求（count_tokens / compact）不取消，保证主任务真实结束仍能通知。
- `RuntimeState` 新增 `notifyTimer`；`maybeNotifyTurnEnd` 改为「标记 + 调度」而非立即弹；新增 `scheduleNotify`/`cancelNotifyTimer`/`fireNotify`（`fireNotify` 复检 `notifyEnabled`，防抖期间关开关则不弹；过 60s 冷却兜底）；`destroy()` 清理所有挂起定时器；定时器 `unref()` 不阻止进程退出。
- 文件：`src/server/agent-map/agent-map-service.ts`。

## 2026-06-23: 任务雷达节点详情从浮动 popover 迁到右侧侧栏（根治闪现/自动关闭）

### 重构
- **根因**：节点详情原为 `position: fixed` 浮动 popover，位置由「画布上报节点屏幕坐标 → useLayoutEffect 定位」驱动；实时刷新（SSE + 10s tick）下选中数据/屏幕坐标瞬时为空，导致 popover 闪现后自动关闭（2D 必现）。
- **改为侧栏常驻**：点击节点 → 右侧「全局活动流」侧栏直接替换为该节点详情面板（元信息 + 活动路径 + 刷新/会话详情按钮）；取消选中（头部 × / 点空白）→ 恢复全局活动流。2D/3D 通用，详情不再依赖屏幕坐标，闪现/关闭从根上消除。
- 选中数据「粘性」：`selectedStickyRef` 在 session 瞬时缺失时沿用上次数据，避免侧栏在 详情↔活动流 间闪跳。点击节点自动展开侧栏（`handleSelect`）。
- **删除整条坐标上报链路**：`onSelectedScreen` / `selectedScreen` / `detailStyle` / `detailPlacement` / `detailRef` / `recomputeTick` 及相关 `useLayoutEffect`、滚动-resize 监听；`AgentMapCanvas2D` 去掉 `onSelectedScreen`+`resizeTick`；`AgentMapCanvas3D` 去掉 `onSelectedScreen`+`followThrottle`；`AgentMap3DScene` 去掉 `onSelectedScreenUpdate` 回调、每帧 `projectToScreen` 上报与该方法。
- 样式：`.am-detail--popover`（fixed/阴影）→ `.am-detail--sidebar`（width:100%、flex 列、body 内滚动，适配 280px 侧栏）。

## 2026-06-23: 修复任务雷达误报通知（本地工具执行 & Thinking 长耗时）

### 修复
- **本地工具执行（tool_use）误弹通知**。Agentic 一轮任务由「请求 → 上游返回 `tool_use` → 客户端本地执行工具（无代理流量）→ `tool_result` 再请求」多个周期组成。上一轮通知重构丢弃了 `detectTurnEnd` 对状态的区分，导致上游返回 `tool_use` 时 SSE 流关闭、`inFlight→0`，`inferStatus` 直接判 idle → 误弹通知（每个工具调用都会弹一次）。现恢复「轮次语义」判定：末响应为 `tool_use`（`lastTurnEnd===false`）→ 保持「进行中」（客户端正在本地执行工具），**永不弹通知**；末响应为 `end_turn` 才转 idle 并弹一次。
- **Thinking 长静默误判停滞**。思考类模型在首 Token 后、正式内容前常有 >30s 静默思考期（部分上游不流式下发 thinking token），被「SSE 30s 静默即停滞」误判为 idle → 误报。现复用路由同款 Thinking 识别（`rule.contentType==='thinking'` 或 `hasThinkingSignal(req.body)`），思考请求期间静默上限由 30s 提升到 `THINKING_SILENCE_MS`（3min），思考期间保持「进行中」不弹通知。
- **通知资格与展示状态解耦**。`inferStatus` 新增返回 `notifyEligible`：仅「`inFlight==0` 且 `lastTurnEnd===false`」（本地工具执行）为 `false`，其余均可通知。`maybeNotifyTurnEnd` 据此跳过——sweep 把长期无后续的 tool_use 节点转为 idle/completed（仅雷达展示诚实）时不会弹通知。用户已确认：tool_use 长时间无后续始终静默，仅在明确结束（end_turn / 上游停滞 / 报错）时弹。

### 改动
- `src/server/agent-map/agent-map-service.ts`：新增常量 `THINKING_SILENCE_MS`、`RuntimeState.thinkingInFlight`；`startRequest`/`endRequest` 新增 `thinking` opt；重写 `inferStatus`（在途分支按 thinking 选静默上限；`inFlight==0` 分支按 `lastTurnEnd` 分流并产出 `notifyEligible`）；`maybeNotifyTurnEnd(prev, st, notifyEligible)` 与 `onFinalized`/`sweep`/`reevaluate`/`seedFromDb` 四处调用点对齐新签名。
- `src/server/proxy-server.ts`（`proxyRequest`）：计算 `_isThinking = rule.contentType==='thinking' || this.hasThinkingSignal(req.body)`，记入 `res.locals._agentMapThinking`；`startRequest` 传 `thinking`；`finalizeLog` 与 `res.on('close')` 安全网的 `endRequest` 均传 `thinking`。

## 2026-06-23: 任务雷达 Token 输入/输出拆分持久化（修复重启后拆分归零）

### 修复
- **根因**：任务雷达节点的累计 Token 能正确显示（来自 DB `Session.totalTokens`），但输入/输出拆分恒为 0。原因是 `Session` 只持久化了 `totalTokens`，输入/输出仅存于内存 `RuntimeState`，`seedFromDb` 重启种子化时硬编码为 0。
- **修复**：把输入/输出拆分按 `totalTokens` 同口径持久化。
- `src/types/index.ts`：`Session` 新增 `inputTokens` / `outputTokens`。
- `src/server/fs-database.ts`：`upsertSession` 累加输入/输出；`getOrCreateSession` 初始化为 0。
- `src/server/proxy-server.ts`：`upsertSession` 调用传入 `usageForLog.inputTokens/outputTokens`。
- `src/server/agent-map/agent-map-service.ts`：`seedFromDb` 改为从 `s.inputTokens/s.outputTokens` 恢复。
- 说明：历史会话（本次修复前累积的）拆分不可回填（此前从未存储），仅累计可恢复；修复后的新流量三项均正确。

## 2026-06-23: 任务雷达详情弹窗常驻展示 Token 输入/输出/累计三项

### 改动
- `src/ui/pages/AgentMapPage.tsx`：节点详情 Popover 的 Token 区由「累计 + 条件隐藏的输入/输出拆分」改为**始终以普通信息行展示**（输入 Token / 输出 Token / 累计 Token），便于核对采集到的数值是否为 0。

## 2026-06-23: 重构会话级任务通知系统（修复「永远卡在进行中」+ 通知随机/不触发）

### 重构
- **根因修复：节点 5 小时前最后活动却仍显示「进行中」**。旧状态机 `inferStatus` 把 `inFlight > 0` 直接判为 active，而 `startRequest` 一旦因早退（编程套餐拒绝、配额拦截、异常等导致 `finalizeLog` 未被调用）未配对 `endRequest`，在途计数就永久泄漏 → 节点永远 active。新版**在途陈旧度清扫**：SSE 流已开始产出后 30s 无新 chunk、或同步请求 5min 未返回（首 Token 前按 5min 等待，兼容思考类模型长 TTFT），即判为停滞并**清零泄漏的在途计数器**，最长 5min 必然脱离「进行中」。
- **通知随机/不触发的根因修复**。旧逻辑依赖 `detectTurnEnd` 正则匹配下游响应的 `stop_reason`/`response.completed`，流式分包或非 Anthropic 格式时常返回 null → 回退到 `lastRequestAt` 的 60s 窗口；而请求刚结束时 `lastRequestAt≈now`，状态被强行保持 active 60s，期间任何后台续发请求（count_tokens/compact）再次刷新时间 → active→idle 永不发生或随机命中。新版改用**真实活动时钟** `lastActivityAt`：由请求开始、**每个 SSE 下游 chunk（heartbeat）**、请求结束共同刷新；`active` 严格意味着「确有在途请求且存活」。请求一结束（inFlight→0）`onFinalized` 立即把状态转 idle → 即时弹通知，不再依赖正则或 60s 窗口。
- **在途泄漏兜底**：`proxyRequest` 在 `startRequest` 时挂 `res.on('close')` 安全网，确保即便 `finalizeLog` 被跳过，`endRequest` 也必触发一次，从源头杜绝泄漏。
- **通知精度**：新增 `notifiedForTurn` 标记，每个主任务轮只弹一次；后台类请求（`background`/`compact`/`count_tokens`）不重置该标记，故主任务结束后的续发请求不会重复弹通知（另保留 60s 冷却兜底）。
- **异常也通知**：`active → error`（上游 5xx）也触发一次通知（⚠️ 标识），便于及时感知失败；用户主动取消（499）不弹。

### 改动
- `src/server/agent-map/agent-map-service.ts`：`RuntimeState` 新增 `lastActivityAt`/`streamingInFlight`/`streamFirstChunkAt`/`inFlightSince`/`notifiedForTurn`；新增 `markStreaming`/`heartbeat`/`reevaluate`；重写 `inferStatus`（在途 + 陈旧度判定，移除 `turnEnd`/60s 窗口作为主信号）；`sweep` 增加泄漏计数器清零；`maybeNotifyTurnEnd` 改为基于 `notifiedForTurn`。
- `src/server/proxy-server.ts`（`proxyRequest`）：`startRequest` 增加 `background` 标记；新增 `res.on('close')` 安全网；流式 pipeline 注入 `markStreaming` + `ChunkCollectorTransform` 回调里调 `heartbeat`；`endRequest` 传 `isStream`。
- `src/ui/pages/AgentMapPage.tsx`：通知开关 tooltip 更新为新语义（任务结束/流结束/停滞超阈值即弹，每轮一次）。

## 2026-06-23: 任务雷达 3D 视图改用 Three.js + 2D/3D 画布拆分为独立组件

### 重构
- **3D 视图改用真正的 Three.js（WebGL）**：替换原 SVG 伪 3D 侧视锥。新增 `three` 依赖；`view3D` 时挂载 Three 场景，支持 OrbitControls 自由轨道（旋转/缩放/平移）、raycaster 拾取、CSS2DRenderer 文字叠层、按帧 lerp 平滑过渡 SSE 更新。**倒置结构**：中心点位于底部平面正中心（与同心圆地面齐平），节点 Token 越多越往上生长，相机俯瞰——便于观察中间正在执行的节点运动。**Token 量尺**：中心点垂直向上的纵轴标注阶梯临界点（10k / 100k / 1M / 10M / 100M / 1B）；节点高度采用**向上生长**的分段映射——每跨一个临界点下一段高度比前一段更长、放大倍率封顶 2×（底部加 10k 档避免小 session 堆地；BASE=4.5、GROW=2：0–10k→4.5→100k→13.5→1M→31.5→10M→67.5→100M→139.5→1B→283，超过 1B 饱和），整体约为早期 3 倍。**时间维度**改为同款分段 ≤2× 增长（0–1d→4→5d→12→10d→28→30d→60），地面圆盘与同心圆（标注 1/5/10 天）按此定位。相机/雾化/光照同步放大取景范围（高度上界约 280）。**透明背景**：canvas 透出页面 `--bg-primary` 渐变（该变量是 linear-gradient，必须真透明才能匹配），故不使用会合成成不透明黑底的后处理；自发光感由 emissive 材质 + 加法混合光晕（active/error 脉冲）提供，雾化淡入到 `--bg-primary-solid`。节点颜色/尺寸与 2D 一致（状态强调色 + req/100 线性尺寸），已完成节点为浅绿线框（不遮挡视野）。每个球面贴客户端 logo：球体保持状态色（实心；已完成为浅绿线框），logo 作为**与球面同弧度的曲面贴片**贴在上半球偏前——以分块 PlaneGeometry 把顶点投到球面上构造（弧度与球面完全一致、UV 干净不变形），并挂为球体的子节点，随球体「呼吸」脉冲一起缩放、紧贴球面（不再被吃掉）。已完成（网状）球的 logo 降低明度与透明度（opacity 0.32、灰色 tint），不凸显。256 纹理 + mipmap + 各向异性 8 抗锯齿，`claudecode-color.svg` / `codex-color.svg` 运行时光栅化（512 源降采样），按 agent 缓存；贴片几何按半径桶共享。复位按钮只复位相机、不锁定视角（用户开始拖拽即取消自动过渡）。
- **2D / 3D 画布拆为两个完全独立的组件**（`AgentMapCanvas2D` / `AgentMapCanvas3D`）：各自自持交互与生命周期，互不干扰。修复了切到 3D 再切回 2D 后滚轮缩放失效的问题（wheel 监听随 2D 组件挂载/卸载重建）。共享几何/常量抽到 `agent-map-shared.tsx`。
- 3D 新增「标签」「复位」分段按钮（与 2D/3D 切换同款样式）：标签默认仅选中节点显示（避免密集遮挡），可一键展开全部（修了切换无效的 bug——CSS2DRenderer 每帧按 `label.visible` 覆写 display，改用 visible 控制）；标签按钮 hover 不改背景。WebGL 不可用时自动回退 2D（3D 按钮禁用）。

## 2026-06-23: 修复 Codex（OpenAI Responses 流式）token 恒为 0

### 修复
- **任务雷达/服务性能里几乎所有 Codex 会话 token 为 0**：Codex 默认走 OpenAI Responses API 流式，usage 在最终 `response.completed` 事件的 `data.response.usage` 下；而 `chunk-collector.extractUsage` 只解析了 `data.message.usage` / `data.usage` / `data.choices[].usage` / `data.usageMetadata` / 顶级裸字段，漏了 `data.response.usage`，导致流式 `extractUsage()` 恒返回 null → `usageForLog = undefined` → `_tokensDelta = 0`。Claude Code 因 Anthropic usage 在 `data.message.usage`/`data.usage` 而正常。
- `chunk-collector.ts extractUsage` 新增 `data.response.usage` 分支，读取 `input_tokens`/`output_tokens`/`total_tokens` 与 `input_tokens_details.cached_tokens`。该 collector 同时服务于 Agent Map 与服务性能统计，故 Codex 的「服务性能·Token量」面板一并修复。
- 防御：`proxy-server.ts extractTokenUsageFromResponse` 的 `completions/responses` 非流式分支改为 `responseData?.usage ?? responseData?.response?.usage` 兜底，并补 `input_tokens_details.cached_tokens`，覆盖个别把 usage 嵌在 `response.usage` 下的上游。

## 2026-06-23: 恢复任务雷达 2D 节点呼吸圈的 transform: scale 效果

- `@keyframes am-pulse`（2D 视图 `.am-node-glow` 外围呼吸圈 + busy 节点圆心）重新加入 `transform: scale(1 → 1.12)`，与 `opacity` 叠加呼吸；圆环以 (0,0) 为圆心绘制，scale 默认以 0 0 为原点即圆心，无需额外 `transform-origin`。覆盖上一条「去掉 scale 改纯 opacity」的合规改动（用户显式要求恢复）。

## 2026-06-23: 任务雷达新增 3D 视图（Token 下沉锥体 + 两段式连线 + 土星环节点）

### 新增
- **任务雷达 2D/3D 视图切换**：右下角浮动控件组（缩放按钮左侧）新增「2D / 3D」分段切换，默认 2D（省性能）。3D 视图以纯 SVG 伪 3D 实现，0 新依赖、不引入 WebGL。
- **3D 几何**：2D 中心点变为锥体顶点（最高/最近），节点水平位置（角度=sessionId 哈希、半径=会话年龄）与 2D 完全一致，**Token 总量只驱动垂直下沉**（对数缩放，避免大数值飞出屏幕）；同心圆按倾角压扁为椭圆地面。
- **三层叠加连线**：顶点→节点连线始终先画一根中性背景线，再叠输入段（靠顶点）与输出段（靠节点）两根彩色线，按 input/output 占比切分；无 input/output 数据（如冷启动归零）时遮罩线不画，自然退化为一根背景线。
- **土星环球体节点**：3D 下节点从脉冲圆点改为带倾斜椭圆环的球体（左上高光营造体积），状态着色复用现有配色，并按深度做 painter's algorithm 排序。
- **顺带合规**：`am-pulse` 动画去掉 `transform: scale()`，改为纯 `opacity`（项目规范禁止 GPU 密集 CSS），2D 视觉语义不变。

### 后端
- **透传 input/output token 到 Agent Map 节点**：`SessionMapItem` / `RuntimeState` / `FinalizeContext` 新增 `inputTokens` / `outputTokens`（及 delta）；`proxy-server.ts` 折叠点在原 `tokensDelta` 之外，把已规范化的 `usageForLog.inputTokens` / `outputTokens` 单独传入 `agentMapService.onFinalized`；`agent-map-service` 累加并经 `toMapItem` 暴露。input/output 为运行时累加（重启归零），Z 轴深度仍用已持久化的 `totalTokens` 保证稳定。详情 popover 展示输入/输出/总量三个值。

## 2026-06-23: 修复 Token量 指标中「输入/总量」恒为空

### 修复
- **输入 Token 与总 Token 始终为空**：两处独立 bug 叠加。
  - **数据兼容（主因）**：旧 `service-performance.json` 桶缺少新增的 `sumInputTokens`/`sumTotalTokens` 字段，加载后 `undefined += N` 得到 **NaN**，污染 `derive`/`trendFrom`，前端 `formatNum(NaN)` 回退为「-」。`totalOutputTokens` 因是旧字段未受影响，故只有输出有值。`ServicePerformanceTracker.initialize` 新增 `migrateBuckets`/`normalizeBucket`，加载时把所有 precise/estimated/hourly 桶的缺失字段补 0。
  - **流式 input 丢失**：`chunk-collector.extractUsage` 旧实现在 `message_delta` 上提前返回，而该事件只带 `output_tokens`；真正的 `input_tokens` 在更早的 `message_start.message.usage` 里被跳过。重写为遍历**全部**事件并合并 Anthropic message_start(message.usage)+message_delta(usage)，同时统一 OpenAI(`prompt_tokens`/`completion_tokens`/`total_tokens`，含 `choices[].usage`) 与 Gemini(`usageMetadata`) 字段，返回归一化 `{input_tokens,output_tokens,total_tokens,cache_read_input_tokens}`。
  - 流式消费点（标准路由 + AccessKey 两条 `finalizeLog`）改用新增的 `tokenUsageFromCollected` 直接映射归一化结果，移除原先字段名假设有误（只读 `input_tokens`/`output_tokens`）的 `extractUsage` 闭包分支与对流式扁平对象不兼容的 `extractTokenUsageFromResponse` 回退。非流式路径 `extractTokenUsageFromResponse` 本就正确，未动。

## 2026-06-23: Fallback 透传流量纳入服务性能统计

### 修复
- **回退原始配置（Fallback）的透传流量补采**：此前未匹配规则时回退到原始上游的请求，因临时服务无 vendorId 被 `recordPerformance` 的三元组校验静默丢弃，导致这部分流量在测速面板完全不统计、模型不展示。现给 Fallback 临时服务挂上虚拟供应商 `fallback-vendor`（展示名「原始配置 / 直连」），并在 `emitPerformance` 补全虚拟供应商名，Fallback 流量作为独立虚拟供应商在服务性能面板呈现，与真实供应商区分开。

## 2026-06-23: 服务性能面板新增「Token量」指标 + 下钻来源列 + 指标/维度按层级显隐

### 新增
- **服务性能新增「Token量」指标**：含 输入/输出/总量 三个口径。`PerformanceMetrics` / `PerfBucket` / `PerfDerived` / `PerfTrendPoint` 扩展 token 字段；`emitPerformance` 采集点传入 `inputTokens` 与 `totalTokens`（上游 `totalTokens` 优先，否则 input+output）。tracker 把 token 累加从 `timingAccuracy==='precise'` 门控中解耦——非流式样本的 token 也计入小时走势桶与派生总量（`derive` 改为跨 precise+estimated 求和），避免 token 时间序列只覆盖流式请求。
- **切到「Token量」指标时**：对比表展示「输入Token / 输出Token / 总Token」3 列（其余指标仍为 平均首Token / 平均TPM）；走势图改用 `ComposedChart` 画 3 个系列——总量为面积阴影（渐变 Area），输入/输出为两条 Line，并附图例。

### 优化
- **下钻表格补来源列**：供应商层（行=API服务）补「供应商」列、服务层（行=模型）补「供应商」「API 服务」列，下钻后不再丢失来源；loading/空行 colSpan 按实际列数动态计算。
- **指标/维度按层级显隐**：总览层只显示「维度」筛选器，下钻后只显示「指标」筛选器（二者作用域互斥，避免无效操作）。

## 2026-06-23: 请求日志/会话列表加载提速 + 筛选后端化 + 搜索框位置调整

### 优化
- **请求日志列表加载提速**：新增「时间线索引」——为每个 namespace 维护常驻内存的轻量描述符数组（含 `targetType/vendorId/targetServiceId/targetModel` 筛选字段），持久化为 `timeline-index.json` sidecar，重启不必全量重扫。`getRecent` 退化为「数组切片 → 仅 hydrate 当前页」，深翻页不再随 offset 线性增长（此前需逐行 `JSON.parse` 最新分片直到凑够 `offset+limit` 条）。冷启动 sidecar 缺失/过期时后台一次性重建，期间回退扫描。
- **请求日志筛选后端化**：此前 4 个筛选下拉框为纯前端、只过滤当前页（后页命中项永远看不到）。新增统一查询入口 `LogStore.query`：无关键词时走时间线索引（零扫描）、有关键词时回退扫描；`GET /api/logs` 支持 `targetType/vendorId/serviceId/model/routeId/keyword` 参数并随响应返回 `total`，前端删除客户端 `filterRequestLogs` 与冗余的 count 调用。
- **请求日志新增「路由」筛选**：`RequestLog` 新增 `routeId` 字段，在 `proxyRequest` / `proxyRequestForApiPath` 各日志写入点填充 `route?.id`；时间线索引描述符同步携带 `routeId`，支持按路由筛选。
- **会话列表筛选后端化 + 补齐筛选器**：`getSessions/getSessionsCount` 扩展为支持 `targetType/keyword/vendorId/serviceId/model/routeId` 字段筛选；会话页新增「供应商/API服务/模型/路由」下拉框，与日志页对齐，全部走后端。
- **错误日志筛选/搜索同步**：`ErrorLog` 新增 `routeId` 字段（错误日志写入处填充）；新增 `queryErrorLogs` 内存查询（字段筛选 + 关键词 + total）；`GET /api/error-logs` 支持 `targetType/vendorId/serviceId/model/routeId/keyword` 并返回 `{logs, total}`；错误日志 tab 复用请求日志的同款筛选下拉框与搜索交互。

### 调整
- 请求日志/会话的「搜索」改为**点击「搜索」按钮/回车才发起请求**（不再输入实时请求）；搜索框与筛选项置于同一 flex 容器，跟在「清除筛选」之后自然换行；新增「清空」按钮一键清空搜索词。
- 统一两个页面「清除筛选」按钮样式（danger 红色）。
- 日志页 tab 角标总数与分页 total 拆分：角标显示未过滤总数（独立拉取，初始即有值，不再为 0），分页 total 为过滤后的命中数。
- 每次列表请求合并返回 `total`，省去前端额外一次 count 往返；前端对旧版服务（返回裸数组）做了兼容，会自动补 count 以保证分页正确。

## 2026-06-22: 任务雷达 popover 新增「会话详情」入口 + 限高 80vh

### 新增
- 任务雷达页点击节点弹出的 popover 底部新增「会话详情」按钮（与「刷新活动」同款 ghost 文字按钮），点击后复用「会话」模块的 `SessionDetailModal` 打开会话详情弹窗（日志/对话双视图）。
- 点击即时打开弹窗：直接用 `SessionMapItem` 构造 session 信息渲染弹窗（内置 loading 态），日志后台按来源分流加载（global → `/api/sessions/:id/logs`，access-key → `/api/access-keys/:keyId/sessions/:id/logs`），避免点击后的等待。

### 调整
- `.am-detail--popover` 最大高度由 `calc(100vh - 24px)` 收紧为 `80vh`，避免高分屏下 popover 撑满整屏。
- popover 底部改为 flex 布局容纳多按钮；新增 `.am-btn:disabled` 禁用态（access-key 节点缺 keyId 时按钮禁用）。

## 2026-06-22: 重设计稳健的日志迁移逻辑（logId 去重 + 内容感知 gate）

### 修复
- 上版迁移在「用户删了 `log-store/global/*.ndjson` 数据文件但留下 `.legacy-migrated` 标记」时直接跳过迁移，导致重启后日志全没——标记只证明「曾经迁移过」，不证明「store 现在还有数据」。
- `LogStore.migrateLegacy` 重写为**幂等 + 非破坏性 + 内容感知**：
  - **gate 看真实数据**：仅当 `标记缺失 OR storeHasData()=false` 才迁移。`storeHasData` 扫实际 `*.ndjson` 文件（不信 shards-index.json 元数据，防「索引在、文件没了」）。正常重启（标记在 + 数据在）跳过，不扫源。
  - **logId 去重取代破坏性 wipe**：进入迁移时为每个有数据的 namespace 用 `collectIds` 建已存在 idSet，迁移时 `idSet.has(id)` 则跳过。「部分残留/中断续跑/标记过期重跑」均不产生重复。
  - **stale 索引清理**：store 无数据文件时，先删掉残留的 `shards-index.json`/`session-index.json`/`tombstones.json` + 清内存态，避免幽灵索引。
  - 标记改名 `.log-store-migration`（兼容删除旧 `.legacy-migrated`），内容记录 `{version, finishedAt, sources}` 便于排查；仍需 `storeHasData()` 为真才在下次跳过。
  - 不碰源头 `logs/`、`key-logs/`（始终只读）。
- 状态矩阵全覆盖（有/无数据 × 有/无标记 × 部分/完全），任意状态结果一致、无重复、无丢失。

## 2026-06-22: 任务地图修复 499（主动放弃）状态不一致

### 修复
- 点击「放弃停止任务」产生 499（客户端主动断开）时，任务地图节点不变化、全局活动流却冒出 ⚠️「请求失败 (499)」的矛盾：根因是节点状态引擎仅把 `>= 500` 视为 error，而活动流对任意 `>= 400` 都发 error 事件，499 恰好落在两者之间
- 现将 499 统一视为「已取消」（与 proxy 既有的 `markRuleIdle` 约定一致）：活动流改发中性 `cancelled` 事件（🚫「已取消 (499)」，灰色，不计入 errorSessions），节点状态立即从 active 停止脉冲转为 idle、过 idleWindow 再 completed
- 499 引发的 active→idle 迁移不弹 OS 系统通知（`maybeNotifyTurnEnd` 在 `lastStatusCode===499` 时跳过），避免用户主动放弃任务却被「任务已暂停」通知打扰
- 改动文件：`src/types/index.ts`（`ActivityEvent.kind` 新增 `cancelled`）、`src/server/agent-map/activity-extractor.ts`（499 分支）、`src/server/agent-map/agent-map-service.ts`（`inferStatus` 新增 499 分支 + `maybeNotifyTurnEnd` 跳过 499）、`src/ui/pages/AgentMapPage.tsx`（渲染 cancelled 图标）、`src/ui/styles/App.css`（中性样式）


## 2026-06-22: dev 模式 server 就绪后再启动 UI

### 改进
- `scripts/dev.js` 改为顺序启动：先启动 server 子进程，轮询 `/health`（127.0.0.1:4567，每 300ms 一次、最长等 30s）确认可用后再启动 UI，避免 UI 起来时代理目标尚未就绪
- server 在健康检查未通过前退出或超时仍未就绪时，放弃启动 UI 并走正常停止流程，避免半挂状态
- 信号处理与 server 退出级联提前注册，确保等待健康期间 Ctrl+C 也能正确清理

## 2026-06-22: 优化 Ctrl+C 退出与重启的端口冲突问题

### 改进
- shutdown 序列中把 `server.close()` 提到最前：收到 SIGINT/SIGTERM 后**立即关闭监听句柄释放端口**，配置恢复、AccessKey、性能统计、dbManager、logStore 等耗时清理与之并行进行，端口不再被漫长清理流程拖住
- 进程在清理全部完成、打印 "Server stopped." 后才 `process.exit(0)`，实现 Ctrl+C 阻塞到完全停止，避免"停止前重启"
- 启动时端口探测改为轮询等待：若端口被占用（典型为上一个进程仍在退出过程中），每 300ms 探测一次、最多等 10s，超时仍未释放才报错退出，重启不再立即撞 EADDRINUSE

## 2026-06-22: 修复 LogStore 迁移重复 + AccessKey 目录命名

### 修复
- 会话详情拉不到日志/对话记录：根因是旧→NDJSON 迁移在重启时**重复执行**——`.legacy-migrated` 标记缺失 + 旧分片归档条件过严（`written === arr.length`，任一坏数据就永不归档），导致每次启动都把旧日志重新追加一遍，`log-store/global/` 累积成 432 个 ~50MB 文件（约 21GB 重复数据），session 索引随之错乱。
- `LogStore.migrateLegacy` 改为：① 标记缺失时**自愈清空**已有 namespace 目录后从源头（`logs/`、`key-logs/` 仍完整未动）重新迁移，保证幂等无重复；② 迁移改在 **main.ts 服务 listen 之前**执行，避免「清空重迁」与实时写入竞争；③ **不移动/删除旧文件**——`~/.aicodeswitch/fs-db/logs` 原地保留，由用户确认新存储正常后手动删除（见 UPGRADE.md）。
- AccessKey 日志 namespace 目录改名：`key-key_<id>` → `key_<id>`（keyId 本身已带 `key_` 前缀，去掉冗余的 `key-`）。`nsDirName` 与 `init` 扫描逻辑同步调整。

### 影响
- 升级后首次启动会自动清空并重建 `log-store/`（从旧 `logs/`、`key-logs/` 重迁一次即完成并写入 `.legacy-migrated` 标记），之后会话详情恢复正常。
- 旧 `logs/`、`key-logs/` 目录**原地保留**；运行一段时间确认正常后，可手动删除以释放空间。

## 2026-06-22: 服务监听地址改为 AUTH 驱动；本地工具/UI 地址统一 127.0.0.1

### 改进
- 服务监听地址不再由 `process.env.HOST` 决定，改为由 AUTH 模式强制：AUTH 开启→监听 `0.0.0.0`（允许远端 AccessKey 客户端连接），AUTH 关闭→监听 `127.0.0.1`（仅本机，默认最安全）。`aicodeswitch.conf` 里的 `HOST` 不再生效
- `clientHost` 恒为 `127.0.0.1`：写入 Codex `config.toml` 的 `base_url`、Claude `settings.json` 的 `ANTHROPIC_BASE_URL`，以及 `app.listen` 启动日志、工具安装 WebSocket 日志统一使用回环地址；AUTH 开启绑定全网卡时启动日志追加 `(listening on all interfaces)` 说明
- CLI 侧 `bin/utils/get-server.js` `getServerInfo()` 不再读 `HOST`，始终返回 `127.0.0.1`（+ 配置端口）；`aicos status` / `aicos ui` / `aicos start` 展示与自动打开的 URL 统一为 `http://127.0.0.1:<port>`，即便 conf 残留旧 `HOST=0.0.0.0` 也不会再回显
- AccessKey `connect-config` 端点保留 `req.hostname` 上下文相关逻辑（远端 AccessKey 客户端复制 env 时需要 LAN IP），是有意保留的唯一例外
- 文档同步：README 删除 `HOST` 配置项并补充 AUTH 驱动说明；CLAUDE.md / AGENTS.md 配置文件说明更新

## 2026-06-22: 日志存储层重构（独立 LogStore，追加写 NDJSON）

### 重构
- 日志存取从「分片 JSON 数组 read-modify-write」改为独立的 `LogStore` 模块（`src/server/log-store/`），采用**追加写 NDJSON + 字节偏移索引**：写日志从 O(分片大小) 降为 O(单条)，查询改为流式逐行读，内存只持单行 + 当前页。
- `sessionLogIndex` 由「分片内数组绝对下标」改为 `{file, offset, length, timestamp, logId}` 字节偏移引用——追加写下偏移永远稳定，按会话取日志变成按字节范围随机读，删除会话日志/保留清理无需修正引用。
- 主库（`global`）与 AccessKey（`key:{keyId}`）日志**并入同一个 LogStore**（namespace 区分），消除 key-logger.ts 与 fs-database.ts 的两套并行实现；顺带补齐 AccessKey 日志的 session 倒排、定时清理（此前 `cleanupOldLogs` 为死代码）、统一 ISO 日期与紧凑序列化。
- 会话级删除改用 tombstone（按 logId），追加写无需重写分片文件，消除原「重写分片 + 修正全局下标」的高成本路径。
- 启动一次性迁移：`LogStore.migrateLegacy` 自动把旧 `logs-*.json` / `logs.json` / `key-logs/<id>/*.json` 流式转写为 NDJSON，**条目数对账通过后**才把旧文件归档到 `log-store/legacy-backup/`（不立即删除，留回滚窗口），并用 `.legacy-migrated` 标记保证只跑一次。
- `fs-database.ts` 退化为薄委托层：`addLog`/`getLogs`/`getLogsCount`/`searchLogs(Count)`/`getLogsBySessionId`/`getRecentLogsBySessions`/`clearLogs`/`deleteLogsBySessionIds` 等全部委托 LogStore；删除死代码 `getClientClosedLogs*` 及一整套旧的分片读写/索引构建方法。统计 `updateStatistics` 写时增量保持现状（未改）。
- `main.ts` 启动时创建并 `init` LogStore 注入 dbManager 与 AccessKeyModule；新增每 6 小时定时保留清理（主库 30 天 + 所有 AccessKey）；shutdown 时 `logStore.close()` 落盘索引。

### 不变
- 存储字段不变：每条日志的完整 `streamChunks`/`body`/`responseBody` 等仍完整落盘，日志详情页可见性不受影响。
- 统计、导入导出（不含日志）、service-performance 维持现状。

## 2026-06-22: 修复代理服务 OOM（收紧日志加载 + 全扫描查询内存加固）

### 修复
- 代理服务长时间运行后堆内存持续增长至 4GB 触发 `JavaScript heap out of memory` 崩溃。根因：启动时 Agent Map `rebuildRecentEvents` 为最近 100 个会话各回填最多 200 条完整日志，且同一日志分片被不同会话重复 `JSON.parse` 多达 100 次（每条日志带完整 `streamChunks`）；叠加 `searchLogs` / `getClientClosedLogs` 全扫描时把所有匹配正文累积进内存。
- `agent-map-service.ts`：启动重建改为仅回填最近 1 小时内有活动的 global 会话、每会话上限 30 条；点节点按需重建取最近 24h；提取 `buildEventsFromLogs()` 复用。新增常量 `REBUILD_SINCE_MS`(1h) / `REBUILD_EVENTS_PER_SESSION`(30) / `ONDEMAND_SINCE_MS`(24h)。
- `fs-database.ts`：`getLogsBySessionId` 新增 `since` 参数，时间过滤下推到索引层（`sessionLogIndex` ref 已带 timestamp，老分片完全不读）；新增 `getRecentLogsBySessions()` 批量跨会话回填（每分片只加载一次）；新增 `hydrateLogsFromRefs()` 复用 helper。
- `fs-database.ts`：`searchLogs` / `getClientClosedLogs` 两阶段化——扫描阶段只持 `{filename,index,timestamp}` 轻量描述符，切页后仅对当前页回填完整正文，匹配正文不再同时驻留内存。
- 存储格式不变：每条日志的完整 `streamChunks` 仍照常落盘，日志详情页可见性不受影响。

## 2026-06-22: 优化任务雷达「活动路径」重复消息

### 改进
- 任务地图节点详情「活动路径」此前会出现较多重复消息：同一句 prompt 在工具循环/客户端重试/末条 user 同时含 text+tool_result 时反复出现；连续相同的工具调用（如多次 `Read`/`Grep`）各占一行。
- 后端 `agent-map-service.ts`：`RuntimeState` 新增 `lastPromptSummary`，`onFinalized` 改为跨轮次 prompt 去重——只要本轮 prompt 文本与该会话「最近一次真正写入的 prompt」相同即丢弃，不再受「上一条事件必须是 prompt」限制。
- 前端 `AgentMapPage.tsx` `ActivityPathGraph`：对相邻同 kind+toolName+summary 的事件做游程折叠，合并为单行并显示「×N」徽标（纯静态展示，无展开交互）；连续相同的 `tool_use`/`response`/`prompt` 均受益。同时移除原有点击行展开 `tool_use` 详情的逻辑，活动路径/活动流不再展开任何内容。
- 新增样式 `.am-path-count`（`App.css`），未使用 GPU 相关属性。

## 2026-06-22: Agent Map 一轮结束精确识别（响应 turn-end 信号）+ 通知权限「禁止」兜底

### 改进
- 新增 `activity-extractor.ts` `detectTurnEnd`：从代理转发的下游响应里读取官方 SDK 判定「一轮完成」所用的字段——Claude 的 `stop_reason`（`tool_use`=继续，其余如 `end_turn`/`max_tokens`=结束）、Codex 的 `function_call`(继续)/`response.completed`(结束)。替代纯「60 秒无活动」启发式作为主信号。
- `agent-map-service` 状态引擎：本轮响应判定为「结束」时**立即** `active → idle`，节点**停止脉冲**（此前已结束的节点会继续脉冲约 60s）；任务结束浏览器通知随之**即时触发**而非等 60s；`tool_use` 续轮保持 active，60s 时间窗仍作未知/兜底。
- 新增 `RuntimeState.lastTurnEnd`；`inferStatus` / `onFinalized` / 15s 清扫均接入该信号。

### 新增
- 通知开关权限「禁止」路径兜底：`AgentNotificationsProvider.toggle` 按 `requestPermission` 结果 toast 反馈（开启成功 / 被禁止 / 未授权可重试 / 不支持）；「任务地图」topbar 在权限被禁止时常驻「⚠ 已被禁止 · 如何开启？」链接，弹出帮助 Popover 给出 Chrome/Edge/Safari/Firefox 站点设置放行步骤 +「切回本页开关自动恢复」提示。

## 2026-06-22: 修复 Agent Map「最近模型」显示为编程工具提交的模型名

### 修复
- 任务地图节点详情「最近模型」原先取 `rule.targetModel || req.body.model`（预测值），当规则未配置 `targetModel` 时会回退成编程工具提交的 `req.body.model`，而非真正转发给上游供应商的模型名
- `server/proxy-server.ts` 将 Agent Map、服务性能统计（`emitPerformance`）、请求日志 `targetModel`、Session/KeySession 持久化等约 17 处模型字段统一改为采用转换+覆盖后真正发往上游的 `requestBody.model`（与日志 `upstreamRequest.body.model` 一致），仅保留错误重试路径（`lastFailedRule`）与原始配置兜底路径（`fallbackTargetModel`）不变

## 2026-06-22: 修复写入 Codex/Claude Code 配置时 base_url 为 0.0.0.0 导致客户端无法连接

### 修复
- 服务端默认监听 `0.0.0.0`（监听所有网卡，监听语义正确），但同一 `host` 被原样拼进写入客户端工具配置文件的 `base_url`（Codex `config.toml` 的 `base_url`、Claude Code `settings.json` 的 `env.ANTHROPIC_BASE_URL`）。`0.0.0.0` 不是有效连接目标，Windows 等系统的 HTTP 客户端无法 connect，导致 Codex 桌面端报 `stream disconnected before completion: error sending request for url (http://0.0.0.0:4567/codex/responses)`
- `server/main.ts` 新增 `clientHost` 常量，将通配监听地址（`0.0.0.0` / `::`）归一化为可连接的回环地址 `127.0.0.1`；两处写配置点改用 `clientHost`，`app.listen` 仍用 `host` 保持「监听所有网卡」能力
- 顺手将 Codex `base_url` 中重复的 `process.env.PORT` 三元判断替换为已有的 `port` 变量

## 2026-06-22: 开发环境 Ctrl+C 同步阻塞优化

### 改进
- 新增 `scripts/dev.js` 开发模式启动器（替代 `concurrently`）：直接 spawn `tsx`（服务）与 `vite`（UI），接管 `SIGINT`/`SIGTERM`，在服务子进程真正 `exit`（等价于 `Server stopped.` 出现）之后才退出父进程，避免终端提示符过早返回、端口未释放导致快速重启 `EADDRINUSE` 冲突
- `package.json` `dev` 脚本改为 `node scripts/dev.js`；`dev:server` / `dev:ui` 子脚本保持不变
- 日志按行加 `[server]` / `[ui]` 前缀（替代 concurrently 彩色前缀），任一子进程自行退出时级联停止另一个，15s 硬超时兜底强退

## 2026-06-22: Agent Map 支持项目路径展示与原始会话标题

### 新增
- 新增 `server/agent-map/session-meta.ts`：从本机 Claude Code / Codex 会话存储读取每个会话的「项目路径」与「原始标题」
  - Claude：`~/.claude/projects/*/sessions-index.json` 取 projectPath，回退遍历各项目目录定位 `<sessionId>.jsonl`，优先取行内 `type:"ai-title"` 的 `aiTitle` 作为标题
  - Codex：构建一次 sessionId→文件 索引（`~/.codex/sessions/**` + `archived_sessions`），读首行 `session_meta.payload.cwd`；标题优先 `session_index.jsonl` 的 thread_name，回退首条用户消息（剥 `<environment_context>`）
  - 结果按 sessionId 内存缓存，避免重复扫盘
- 仅对非 AccessKey（global）会话解析：Claude Code/Codex 运行在本机时磁盘文件可读；AccessKey 流量来自远端，无法解析
- 详情 popover 新增「项目路径」行：global 会话展示真实路径，access-key 会话提示「接入密钥会话，无法读取本地项目信息」
- 新增 API：`GET /api/agent-map/sessions/:id/meta`（按需解析，含 source 标记）

### 改进
- `SessionMapItem` / `RuntimeState` 新增 `projectPath?` 字段
- `agent-map-service` 在 `onFinalized` 异步富化项目路径与原始标题（命中即覆盖日志截取的标题），并暴露 `getSessionMeta`
- 修复 `proxy-server.ts` `onFinalized` 未传 `title` 的缺口（节点标题此前仅靠种子化，新会话首现无标题）
- 节点标题改用磁盘原始标题（Claude aiTitle / Codex thread_name），展示更标准

## 2026-06-22: 新增 Agent Map 任务可视化节点地图

### 新增
- 新增「任务地图」页面（菜单"任务地图"，默认首页 `/` 重定向至此）：把每个 Claude Code / Codex Session 画成 SVG 节点，状态（进行中/空闲/已完成/异常）由活跃度自动推断并经 SSE 实时刷新，节点支持拖拽布局（localStorage 持久化）
- 点开节点查看活动路径子图（提问 → 工具调用链 → 响应），底部全局活动流实时滚动所有 Session 的细粒度事件
- 纯观测功能：数据全部复用代理已有流量，不驱动 Agent、不涉及未实现的 ATO 编排
- 新增 `server/agent-map/` 模块（`agent-map-service.ts` 单例：在途注册表 + 活跃度状态推断引擎 + 活动事件环形缓冲 + EventEmitter 广播 + 15s 状态清扫；`activity-extractor.ts` 服务端活动解析；`routes.ts`）
- 新增 4 个 API：`GET /api/agent-map/stream`（SSE 实时流）、`/sessions`、`/sessions/:id/events?since=`、`/stats`
- 采集接入点：`proxy-server.ts` `proxyRequest` 入口 `startRequest`、`finalizeLog` 内 `endRequest`+`onFinalized`（独立于 enableLogging，覆盖普通路由 + AccessKey 两条分支）

### 改进
- `Session` 类型扩展 `status`/`lastActivitySummary`/`lastToolName`/`lastStatusCode`（可选，兼容旧数据）；新增 `ActivityEvent`/`SessionMapItem`/`AgentMapStats`/`AgentMapStreamEvent` 共享类型
- 移除 `App.tsx` 中指向不存在 `HomePage.tsx` 的 ATO 遗留菜单/路由（构建曾因此失败），默认首页改为 `/agent-map`
- 文档：新增 `docs/PRD/agent-map.md`；`CLAUDE.md` 补充 5.8 Agent Map Module 章节

## 2026-06-17: Tauri 构建流水线新增 macOS 与 Linux 产物

### 新增
- `build-tauri.yaml` 构建矩阵扩展：新增 macOS Intel（`macos-13`，`x86_64-apple-darwin`）与 Apple Silicon（`macos-14`，`aarch64-apple-darwin`），产出 `.dmg` + `.app`（`.zip`）
- 新增 Linux 桌面构建（`ubuntu-22.04`，`x86_64-unknown-linux-gnu`），产出 `.deb` / `.rpm` / `.AppImage`
- Linux job 新增 WebKitGTK、libayatana-appindicator 等系统依赖安装步骤
- 新增各平台产物重命名（`AI-Code-Switch-<ver>-<OS>-<arch>`）与分组上传步骤
- Release 说明补充 macOS（Intel/ARM 区分、Gatekeeper 提示）与 Linux（deb/rpm/AppImage 用法）下载指引

## 2026-06-17: 新增服务性能测速与吞吐统计（被动流量，全局）

### 新增
- 新增全局服务性能统计：以「供应商 → 服务 → 模型」三级聚合两个指标——首 Token 返回时间（TTFT）与吞吐 TPM（生成阶段每分钟吐出 token 数），走势按小时桶
- 被动采集：在代理转发真实请求时自动打点，与 AUTH 模式无关（普通路由 + AccessKey 路由统一计入），零额外上游开销
- 新增 `StreamTimingTransform` 流式打点（记录首/末 SSE 事件时间），注入两条转发路径（标准 `/v1/*` 与 API path `/claude-code/`、`/codex/`）；非流式按端到端估算（`estimated`），失败请求计入错误率
- 新增 `ServicePerformanceTracker` 全局聚合模块（`~/.aicodeswitch/data/service-performance.json`，内存增量 + 5s debounce flush + 原子写），加权聚合（sum+count）保证三级上卷数学自洽
- 数据统计页新增「服务性能 / 测速统计」面板：指标（TTFT/TPM）× 维度（供应商/服务/模型）× 时段（24h/7d/30d）筛选，对比表 + 小时走势折线 + 模型级极值
- 新增 4 个 API：`GET /api/performance/vendors`、`/vendors/:id`、`/services/:id`、`/services/:id/models/:model`
- `RequestLog` 扩展 `ttftMs` / `generationMs` / `tokensPerSecond` / `timingAccuracy` 字段

## 2026-06-16: 修复 thinking 过程中路由"使用中"状态丢失

### 修复
- thinking hold（思考计算阶段）期间上游仅发 `ping`/keep-alive，而 SSE 转换器会丢弃 ping，导致无下游 chunk 触发刷新、不活动定时器在 10s 后提前触发，经 `status/stream` 推送了一条错误的 `idle` update，路由页 badge 在思考期间变空闲
- `refreshRuleInUse` 此前只清 `ruleTimeout` 未清 pending 的 `idle debounce`，即便刷新也无法拦住已触发的 idle；且 `idle` 一旦 emit 后刷新早退、永远无法经 SSE 恢复"使用中"

### 改进
- 不活动定时器 `INACTIVITY_TIMEOUT` 由 10s 提升到 120s（兜底安全网，正常结束仍由 `finalizeLog` 立即清状态），从源头避免长静默期间误判空闲
- `refreshRuleInUse` 重构：`in_use` 时同时清除 pending idle debounce；`idle` 时重新 `markRuleInUse` 恢复"使用中"（经 SSE 自愈）；仅 `error`/`suspended` 终态早退

## 2026-06-15: 修复 Codex Responses 流 usage 缺字段断连 + 转换层 usage 兼容

### 修复
- Codex 经 Chat Completions / Claude / Gemini 上游时，`response.completed` 此前吐空 `usage:{}`，导致 Codex 报 `missing field input_tokens` 流断连；改为上游无 usage 时省略 `usage` 字段
- Claude → Responses 流式转换器此前从未读取 `message_start` 的 `usage.input_tokens`，导致 `input_tokens` 恒为 0

### 改进
- 新增 Responses 转换层 usage 兼容入口 `toResponsesUsage`：上游有 usage 带真实值（`input_tokens ?? prompt_tokens`、`output_tokens ?? completion_tokens`、`total_tokens` 归一），上游无任何 token 字段时省略 `usage`（不伪造 0）
- 统一 completions / claude / gemini 三条上游 → Responses 路径（流式 finalize/flush + 非流式）的 usage 输出语义
- 统计/日志读取层已天然防御（可选链 + `|| 0` + 返回 null/undefined），无 usage 上游下不报错
- 影响文件：`src/server/conversions/utils/usage.ts`、`src/server/conversions/pairs/responses-completions/streaming.ts`、`src/server/conversions/pairs/responses-completions/response.ts`、`src/server/conversions/pairs/responses-claude/streaming.ts`、`src/server/conversions/pairs/responses-claude/response.ts`

## 2026-06-15: Tauri 后端启动健壮性与诊断增强

### 改进
- Tauri 启动 Node 后端前主动检测 Node（`node --version` + Windows `where node`），未安装 / 不在 PATH / 版本过低时秒级报错，不再干等超时
- 启动失败时收集结构化诊断（Node 路径/版本、入口文件存在性、子进程状态、端口占用、启动日志尾部 40 行），展示在启动屏并支持一键复制、根因速判
- 健康检查超时由 15s 提升到 30s，可用环境变量 `AIC_STARTUP_TIMEOUT`（秒）覆盖；失败后强制清理残留子进程，避免占用端口

### 修复
- Node 端 `checkPortUsable` 无超时，网络栈异常时可能永久卡死启动流程；新增 1.5s 兜底
- `app.listen` 的 `EADDRINUSE` 等错误此前被全局 `uncaughtException` 静默吞掉（进程在但不 listen），改为明确报错并退出；启动阶段未捕获异常同样退出
- 影响：解决 Windows 首次安装后启动弹「服务器启动失败」却无法判断根因的问题
- 影响文件：`tauri/src/main.rs`、`tauri/screens/index.html`、`src/server/utils.ts`、`src/server/main.ts`

## 2026-06-15: 修复 Windows 上检测工具时的命令行闪窗

### 修复
- 路由管理界面检测 Claude Code / Codex 安装状态时，`checkToolInstalled` 的 `spawn` 新增 `windowsHide: true`，消除 Windows 上每次进入页面 cmd 窗口闪两次的问题
- `session-launcher.ts` 中 `which()` 的 `execSync('where ...')` 同步新增 `windowsHide: true`，消除启动会话检测命令存在性时的 cmd 闪窗
- 与同文件 `installTool` 已有的 `windowsHide: true` 约定对齐；macOS/Linux 上为 no-op，行为不变
- 影响文件：`src/server/tools-service.ts`、`src/server/session-launcher.ts`

## 2026-06-14: 新增 aicos status 命令

### 新增
- 新增 `aicos status` CLI 命令，用于查看服务运行状态及监听地址
- 综合检测：优先读取 `~/.aicodeswitch/server.pid` 判断进程存活，并以端口检测（lsof/netstat）兜底，兼容 PID 文件丢失但服务仍在监听的情况
- 运行中：展示绿色状态框，含 Status / Host / Port / URL / PID / 进程名 / 日志路径
- 未运行：展示灰色状态框，含配置的 Host / Port / URL（标注 not listening），并提示 `aicos start`
- 影响文件：`bin/status.js`（新增）、`bin/cli.js`（注册命令 + 帮助文案）

## 2026-06-13: 将 sourceTypeToFormat 迁出 conversions 模块

### 重构
- `sourceTypeToFormat` 是系统适配逻辑（产品专有 SourceType 词表 → 通用 Format），非通用转换，将其从 `src/server/conversions/detector.ts` 迁出到独立的 `src/server/source-type-mapping.ts`
- `conversions/` 桶导出 (`index.ts`) 不再导出该函数；唯一消费者 `proxy-server.ts` 改为从新模块导入（函数名/签名/行为不变）
- 同步清理 `conversions/README.md` 中相关文档
- 影响文件：`src/server/source-type-mapping.ts`（新增）、`src/server/conversions/detector.ts`、`src/server/conversions/index.ts`、`src/server/proxy-server.ts`、`src/server/conversions/README.md`

## 2026-06-13: 新增 Tauri 构建版本号自动同步机制

### 新增
- 新增 `tauri/sync-version.js`：以 `package.json` 的 version 为唯一真相源，自动同步到 `tauri/tauri.conf.json`（顶层 version）与 `tauri/Cargo.toml`（`[package]` version）
- 集成进 `tauri/prepare-resources.js`（`tauri:build` 的 beforeBuildCommand），cargo 编译前自动完成同步——本地 `npm run tauri:build` 不再产出错误版本号的安装包（避免 Windows 因版本号不升反降拒绝覆盖升级）
- 新增 `npm run version:sync` 供手动触发
- 采用正则精确替换，仅当值变化时才写入，不产生格式 / git diff 噪音；Cargo.toml 仅匹配行首 `version =`，不误伤依赖项 `{ version = "x" }`
- 影响文件：`tauri/sync-version.js`（新增）、`tauri/prepare-resources.js`、`package.json`

## 2026-06-13: 同步 Tauri 应用版本号至 5.2.0

### 修复
- `tauri/tauri.conf.json` 与 `tauri/Cargo.toml` 的版本号此前停留在 `2.1.0`，与 `package.json`（`5.2.0`）严重不同步
- 本地 `npm run tauri:build` 生成的安装包版本号取自 `tauri.conf.json`，过低会导致 Windows 拒绝覆盖升级已安装的更高版本（表现为"安装后没更新"）
- 统一同步为 `5.2.0`（CI 构建本就会从 package.json 同步，本次让本地构建也一致）
- 影响文件：`tauri/tauri.conf.json`、`tauri/Cargo.toml`

## 2026-06-13: vendors.ts 顶级字段统一为 apiBaseUrl

### 重构
- 将 `vendors.ts` 中供应商**顶级** `apiUrl` 字段统一重命名为 `apiBaseUrl`，与数据模型 `Vendor.apiBaseUrl` 对齐；服务级字段保持 `apiUrl`（与 `APIService.apiUrl` 一致）
- 同步更新一键配置消费代码：`vendorConfig.apiUrl` → `vendorConfig.apiBaseUrl`
- 两层字段各自对齐各自数据模型，消除顶级字段名与模型字段名不一致带来的映射
- 影响文件：`src/ui/constants/vendors.ts`、`src/ui/components/QuickSetupModal.tsx`、`src/ui/pages/VendorsPage.tsx`

## 2026-06-13: 一键配置供应商时使用预设的 API Base URL

### 优化
- 一键配置创建供应商时，读取 `vendors.ts` 中各供应商顶级的 `apiUrl`，存在时作为供应商的 `apiBaseUrl` 字段写入（仅当该值存在时设置，缺省则不影响）
- 注意：预设字段名为 `apiUrl`，供应商数据模型对应字段为 `apiBaseUrl`，二者已做映射
- 影响文件：`src/ui/components/QuickSetupModal.tsx`、`src/ui/pages/VendorsPage.tsx`

## 2026-06-13: 一键配置供应商时使用预设的认证方式

### 优化
- 一键配置创建供应商时，读取 `vendors.ts` 中各供应商顶级的 `authType` 作为供应商认证方式（`authorization` / `x-api-key` / `x-goog-api-key`），不再统一硬编码为 `AUTH_TOKEN`
- 例如：Anthropic 走 `x-api-key`、Google AI 走 `x-goog-api-key`、其余默认 `authorization`
- 字段缺省时回退到 `AUTH_TOKEN`，保证兼容
- 影响文件：`src/ui/components/QuickSetupModal.tsx`、`src/ui/pages/VendorsPage.tsx`

## 2026-06-13: 修复供应商「一键配置」点击确认报「请填写完整信息」

### 修复
- 供应商「一键配置」提交时通过 `FormData` 读取 `vendorKey`，但供应商选择器为自定义组件 `<VendorSelector>`，其值不会写入 `FormData`，导致 `vendorKey` 恒为空、校验永远失败并弹出「请填写完整信息」
- 改为直接读取已存在的受控 state（`quickSetupVendorKey` / `quickSetupApiKey`），不再依赖 `FormData`
- 影响文件：`src/ui/pages/VendorsPage.tsx`

## 2026-06-13: 对齐 Claude Code 官方 Modes 文案，调整权限模式提示

### 优化
- 路由页「默认权限模式」下拉项的描述文案对齐 Claude Code 官方 Modes 面板表述：
  - `default`：每次编辑前都会请求批准
  - `acceptEdits`：自动编辑选中文本或整个文件（保留文件系统命令补充说明）
  - `plan`：先探索代码并给出方案，确认后再编辑（补充"给出方案"语义）
  - `auto`：自动为每个任务选择最佳权限模式（强调自动选择，而非仅"免询问"）
  - `bypassPermissions`：运行潜在危险命令前不请求批准（对齐官方危险命令表述）
- `dontAsk` 模式官方 Modes 面板未展示，保留原描述不变
- 影响文件：`src/ui/pages/RoutesPage.tsx`

## 2026-06-13: 侧边栏收起状态下隐藏深色/浅色模式切换按钮

### 优化
- 左侧菜单栏收起状态下不再展示深色/浅色模式切换按钮，避免与收起/展开按钮拥挤重叠
- 给主题切换按钮新增独立 class `theme-mode-btn`（区别于侧边栏收起按钮 `sidebar-toggle-btn`），在 `.sidebar.collapsed` 状态下统一隐藏
- 影响文件：`src/ui/App.tsx`、`src/ui/styles/App.css`

## 2026-06-13: 新增 Claude Code 默认权限模式配置项 `permissions.defaultMode`

### 新增
- 新增全局配置 `claudePermissionsDefaultMode`，支持 6 种模式（`default`/`acceptEdits`/`plan`/`auto`/`dontAsk`/`bypassPermissions`），默认 `default`，写入 `~/.claude/settings.json` 的 `permissions.defaultMode`
- 保留 `enableBypassPermissionsSupport` 作为门控：仅当其开启时，下拉框才显示并允许选择 `bypassPermissions`；关闭门控时若当前模式为 `bypassPermissions`，自动同步写回 `default`
- 后端写入兜底：`bypassPermissions` 仅在门控开启时才允许写出，否则强制降级为 `default`；该模式额外写入 `skipDangerousModePermissionPrompt: true`
- 管理字段由整对象 `permissions` 收窄为叶子 `permissions.defaultMode`，保留用户自配的 `permissions.allow/deny/ask` 规则（`src/server/config-managed-fields.ts` 与 `bin/utils/managed-fields.js` 同步）
- 修复配置合并器 `deepSet` 的潜在缺陷：还原数组结构时不再错误地转为数字键对象（`src/server/config-merge.ts` 与 `bin/utils/config-helpers.js` 同步），使被保留的数组型非管理字段（如 `permissions.allow`）正确还原
- 兼容迁移：旧配置缺失新字段时按 `enableBypassPermissionsSupport` 推导（true→`bypassPermissions`，否则 `default`）
- UI：权限模式下拉由原生 `<select>` 改为内部通用 `Select` 组件（`src/ui/components/Select.tsx`），每项在列表内展示标题 + 用法说明，便于用户选择时直观对比各模式
- 影响文件：`src/types/index.ts`、`src/server/fs-database.ts`、`src/server/main.ts`、`src/server/config-managed-fields.ts`、`src/server/config-merge.ts`、`bin/utils/managed-fields.js`、`bin/utils/config-helpers.js`、`src/ui/api/client.ts`、`src/ui/components/Select.tsx`、`src/ui/pages/RoutesPage.tsx`

## 2026-06-11: 路由「绑定会话」弹窗新增会话解绑功能

### 新增
- 路由列表页「绑定会话」弹窗的每个会话行新增「解绑」按钮，点击即可解除该会话与当前路由的绑定，无需再跳转「会话」页逐条解绑
- 复用已有 `DELETE /api/sessions/:id/bind-route` 接口与 `api.unbindSessionRoute()`，未新增后端逻辑
- 交互：解绑前弹出二次确认（沿用删除路由/规则的 `useConfirm` 约定），成功后乐观移除该行并使路由卡片徽标计数 -1；按行 loading 态防止重复点击
- 布局：会话条目改为「去背景·分隔线列表」样式，标题/指标硬顶左边、「解绑」按钮硬顶右边，行间用 `var(--border-color)` 细分隔线区分（末行无分隔线）
- 修复：绑定会话较多时列表溢出无滚动条 —— 弹窗补上 `modal--sticky-layout` 类（header/footer 固定、body 区滚动，复用 SessionDetailModal 同款布局），并移除 body 内联 `padding: '20px'` 让滚动条槽位正常生效
- 调整：滚动列表区最大高度限制为 `460px`，避免大屏下列表区过高
- 影响文件：`src/ui/pages/RoutesPage.tsx`

## 2026-06-11: 修复 Codex 经第三方 Responses API 报 `unknown tool type: custom`

### 修复
- 修复 Codex 经「Responses 标准接口」转发至第三方提供商（火山方舟/豆包等）时，上游返回 400 `unknown tool type: custom` 的问题
- 根因：`downgradeResponsesRequest`（responses→responses 降级兼容，负责剥离 OpenAI 私有工具与非标准字段）被 `if (sanitizeBody)` 门控，而 `proxy-server.ts` 两处请求转换入口（`transformRequestToUpstream` / `transformRequestByFormat`）从未传入 `sanitizeBody`，导致整个降级路径为死代码，`apply_patch`(`type:custom`)、MCP(`type:namespace`)、`tool_search`、`web_search` 等私有工具被原样转发
- 现在仅在 responses→responses 直连「非 OpenAI 官方端点」时开启降级（新增 `isOfficialOpenAiApi` 判定 `api.openai.com` / `*.openai.azure.com`），避免误伤直连官方 OpenAI 的场景
- 工具过滤由黑名单改为 `function` 白名单，与原注释「仅保留 function 类型」一致，顺带覆盖此前遗漏的 `namespace` 类型

## 2026-06-11: 优化清空日志与清除会话功能

### 新增
- 会话页右上角新增「清除会话」按钮，点击打开弹窗，支持按「最后请求时间」清理过期会话
  - 可选择清理 1-15 天以前的会话（以 `lastRequestAt` 为基准）
  - 可选「仅清空日志」开关：开启后保留会话记录，仅删除关联日志；关闭则同时删除会话及其关联日志
  - 新增 `POST /api/sessions/cleanup` 端点
- 后端新增 `cleanupSessionsByAge` / `deleteLogsBySessionIds`：按分片重写并维护 `sessionLogIndex`、`logShardsIndex` 一致性，与 `addLog` 共享分片写入锁避免并发竞争

### 变更
- 日志页「清空全部日志」按钮改由 `src/ui/config/index.ts` 的 `IS_CLEAR_LOGS_VISIBLE` 控制显隐

## 2026-06-11: 修复关闭 AUTH 后日志/会话不再写入的问题

### 修复
- 修复当未配置 AUTH（`AUTH` 环境变量为空）时，代理请求日志和会话不再写入「日志」「会话」页面的问题
- 根因：`AccessKeyModule` 在服务启动时被无条件初始化并注入 `ProxyServer`，导致 4 处 `sk_` 前缀识别条件（`/v1/models`、`/v1/*` 标准路径、`/claude-code/`+`/codex/` 动态路径、`createFixedRouteHandler`）仅依赖 `apiKeyValue.startsWith('sk_') && this.accessKeyModule` 即判定为 AccessKey 请求
- 当用户曾开启 AUTH 并通过「写入本地」把 AccessKey 写入编程工具配置（如 `~/.claude/settings.json` 的 `ANTHROPIC_AUTH_TOKEN`），关闭 AUTH 后该 `sk_` 凭据仍残留在配置中，编程工具继续携带它发请求；代理将这些请求误判为 AccessKey，日志写入密钥独立日志空间（`key-logs/{keyId}/`）并在 `finalizeLog` 中 `return` 跳过 `dbManager.addLog`，导致关闭 AUTH 后本应可见的「日志」「会话」始终为空
- 修复：上述 4 处识别条件统一追加 `&& isAuthEnabled()` 守卫，明确语义——未配置 AUTH 时完全不进入任何 API Key 相关逻辑，即使请求携带 `sk_` 凭据也直接忽略并走普通放行+普通日志路径
- 影响文件：`src/server/proxy-server.ts`

## 2026-06-23: 流式模式下智能故障切换修复

### 修复
- 修复流式（SSE）模式下智能故障切换几乎完全失效的问题
- 根因：原实现在流管道建立前就发送了响应头（`res.status()` + `copyResponseHeaders()`），导致 `res.headersSent=true`，而所有故障切换判断条件都要求响应未提交，因此流式场景下无法切换到下一个候选服务
- 新增 `preflightStream()` 方法：在提交响应头前预读第一个 SSE 事件，若首事件为 `response.failed`/`error` 或超时/提前关闭，则不提交响应头，直接抛出 `FailoverProxyError` 触发故障切换
- 新增 `createPreflightCombinedStream()` 方法：预检通过后用组合流（缓冲字节 + 上游剩余流）无缝衔接后续 SSE 管道，原有所有 Transform 无需改动
- 同步覆盖 `proxyRequest()` 与 `proxyRequestForApiPath()` 两条流式处理路径
- 预检阶段保留原始字节（非解析后事件），避免二次解析，最大兼容现有转换器

## 2026-06-22: 密钥详情页新增"会话"Tab

### 新增
- 密钥详情页新增"会话"Tab，支持按密钥查看独立会话列表
- 每密钥独立会话存储（`key-sessions/<keyId>/sessions.json`），与全局会话系统完全隔离
- 会话列表支持搜索（标题/ID）、客户端类型过滤、分页、自动刷新
- 会话详情弹窗支持双模式切换：日志模式（表格查看）和对话模式（聊天视图）
- 会话日志/对话数据导出（JSON 格式）
- 代理请求处理中自动追踪密钥级会话（两处 finalizeLog 覆盖全部代理路径）
- 新增 `KeySessionTracker` 模块（`src/server/access-keys/key-session-tracker.ts`）
- 新增 `KeyLogger.getLogsBySessionId()` 方法，按 sessionId 过滤密钥日志
- 提取共享聊天工具函数到 `session-chat-utils.tsx`，供 SessionsPage 和 AccessKeyDetailPage 共用
- 新增 6 个 API 端点：`GET/DELETE /api/access-keys/:id/sessions`、`GET /api/access-keys/:id/sessions/count`、`GET /api/access-keys/:id/sessions/:sessionId`、`GET /api/access-keys/:id/sessions/:sessionId/logs`、`DELETE /api/access-keys/:id/sessions/:sessionId`

## 2026-06-21: 写入本地记录持久化与自动恢复

### 新增
- 写入本地记录持久化：记录哪个 AccessKey 写入了哪些工具配置文件
- 服务启动后自动恢复已写入的 AccessKey 到 Claude Code / Codex 配置文件
- 全局配置更新、手动写入配置后自动恢复 AccessKey，防止被占位符覆盖
- 密钥删除/批量删除时自动清理写入本地记录
- 密钥重新生成时自动重写到已绑定的工具配置文件
- 密钥列表页面显示写入本地 tag 标注（Claude Code / Codex）
- 新增 `GET /api/write-local-records` 端点

## 2026-06-21: 代理响应 model 字段回写

### 新增
- 代理层统一将响应中的 `model` 字段回写为客户端请求时的原始模型名，解决 Claude Code / Codex 等工具因读取上游模型名而导致模型映射规则失效的问题
- 新增 `ModelRewriteTransform` 流式 SSE 文本 model 回写 Transform
- 新增 `rewriteResponseModel` 非流式响应 model 回写函数
- 覆盖全部 4 条代理路径（proxyRequest / proxyRequestForApiPath 的流式与非流式）

## 2026-06-11: 修复配置文件写入时认证字段丢失

### 修复
- 修复代理写入 Claude Code 配置时 `ANTHROPIC_API_KEY` 被置空的问题
- 修复恢复配置时空值覆盖 backup 中原始 API Key 的问题
- CLI `aicos restore` 管理字段列表与 Server 端同步，补全 8 个缺失字段
- 提取 CLI 共享管理字段模块，避免未来不同步

## 2026-06-20: 局域网配置同步

### 新增
- 设置页面新增"局域网同步"卡片，支持开启/关闭"允许局域网拉取配置"开关
- 路由管理页面新增"同步配置"按钮，打开局域网同步弹窗
- 5 步同步流程：扫描发现 → 选择 Skills → 选择 MCP → 供应商配置 → 预览确认
- Skills 同步含 SKILL.md 内容，MCP 同步含完整配置（command/args/env/url 等）
- 重名检测：本地已存在的 Skills/MCP 自动禁用，橙色提醒"本地已存在，无法重复同步"
- 可选将远端节点作为本地供应商（选填 API Key）
- 后端新增 `GET /api/lan/discover`（免鉴权，由开关控制）、`GET /api/lan/scan`、`POST /api/lan/sync`

## 2026-06-20: API认证方式支持继承供应商全局配置

### 新增
- API 服务新增"使用供应商全局配置的API认证方式"复选框，与 API 地址、API 密钥采用同一继承模式
- 新建服务时若供应商已配置 authType 则默认勾选继承
- 代理请求时自动解析继承的 authType（`resolveEffectiveAuthType`）

## 2026-06-10: 策略路由支持"按系统默认" + 配置重试次数

### 新增
- 策略路由绑定新增"按系统默认"选项（`routeId: 'system'`），作为默认值
  - 选择后 AccessKey 请求使用系统路由管理中配置的默认路由规则
  - 支持所有 3 个代理入口（标准 API 路径、动态代理中间件、固定路由处理器）
- Claude Code 配置写入增加 `env.CLAUDE_CODE_MAX_RETRIES: 3`
- Codex 配置写入增加 `stream_max_retries = 3` 和 `stream_retry_backoff = "fixed"`

### 变更
- 策略编辑表单路由默认选项从"选择路由..."改为"按系统默认"
- 策略卡片和密钥详情页展示"系统默认"标签（蓝色）

## 2026-06-10: 修复 AUTH 错误导致 Claude Code 挂起

### 修复
- 修复 AUTH 启用后，Claude Code 收到 401 错误但持续请求不停止的问题
  - 根因：`sendAuthError` 对流式请求返回 SSE 格式的 401 响应，违反 Anthropic API 规范
  - 按 Anthropic 文档，4xx 错误应始终以标准 HTTP JSON 返回，SSE error event 仅用于 200 已发送后的流中错误
  - 现所有 401 错误统一返回标准 HTTP JSON + `request-id` header + `connection: close`
- 修复 `sendAccessKeyError` 仅返回 OpenAI 格式的问题，现根据客户端格式自动返回 Claude 或 OpenAI 格式
- 所有 AccessKey 错误响应统一添加 `request-id` 和 `connection: close` header

## 2026-06-10: 认证体系简化与密钥详情页 Tabs 改造

### 新增
- AccessKey 请求现在会同步更新全局统计数据（`syncStatisticsFromAccessKey`），确保"数据统计"页面在 AUTH 启用后仍能展示完整的使用情况
  - 仅更新统计，不写入全局日志（AccessKey 日志仍独立存储）
  - 覆盖 `/claude-code/`、`/codex/` 和 API 路径（`/v1/*`）所有代理入口

### 修复
- 修复 AUTH 启用后，动态代理中间件未执行认证检查的漏洞（`proxy-server.ts` 的 Dynamic proxy middleware 分支）
  - 该中间件先于 `createFixedRouteHandler` 注册，会先拦截 `/claude-code/` 和 `/codex/` 路径的请求
  - 现已补充完整的 AccessKey 鉴权 + 配额检查 + 策略路由解析逻辑

### 变更
- 移除全局 `config.apiKey` 认证机制，简化为 AUTH 驱动的 AccessKey-only 认证
- AUTH 未配置时：不展示"接入密钥"菜单，所有代理请求无需认证直接通过
- AUTH 已配置时：展示"接入密钥"菜单，隐藏"会话""日志"菜单，所有代理请求必须通过 AccessKey (`sk_` 前缀) 认证
- 移除设置页面的 API Key 配置项
- Claude Code / Codex 配置注入改用固定占位符 `"api_key"`，用户通过密钥详情页的"写入本地"功能将真实 Key 写入本地

### 新增
- 密钥详情页重构为 Tabs 布局：基本信息 / 统计 / 日志
  - **基本信息**：展示 API Key（脱敏 + 复制）、策略、状态、创建时间、最后活跃、备注等
  - **统计**：概览卡片 + Token/请求量/错误数趋势图，支持 7/30/90 天切换
  - **日志**：完整日志列表，支持日期筛选、分页、自动刷新，复用 `LogDetailModal` 组件
- 新增"写入本地"功能：将 AccessKey 真实 Key 写入 Claude Code / Codex 本地配置文件
  - 后端 API：`POST /api/access-keys/:id/write-local`
  - 弹窗支持选择目标（Claude Code / Codex）
- 新增 `writeAccessKeyToLocal` 前端 API 方法

### 移除
- `AppConfig.apiKey` 类型定义
- `fs-database.ts` 中 `apiKey` 默认值
- `proxy-server.ts` 中 4 处 `config.apiKey` 认证分支
- `SettingsPage` 中 API Key 表单项

## 2026-06-10: 日志详情弹窗组件化重构

### 优化
- 将日志详情弹窗从 LogsPage 提炼为公共组件 `LogDetailModal`，支持 RequestLog 和 ErrorLog 两种类型
- 将 SSE 解析、日志格式化等工具函数提取到 `src/ui/utils/log-utils.ts`，消除 LogsPage 与 SessionsPage 之间的代码重复
- 修复会话详情页"详情"按钮无法弹出日志详情的问题，现在使用与日志管理页相同的富格式弹窗

## 2026-06-10: AccessKey 接入密钥共享功能

### 新增
- 新增 AccessKey（接入密钥）功能模块，支持通过 `sk_` 前缀的 API Key 实现多端接入共享
- 新增 Policy（策略）管理功能，支持可复用的策略模板（路由绑定 + 配额限制 + 模型过滤）
- 新增 Key 级独立日志和统计系统，AccessKey 请求完全独立于现有系统
- 新增配额检查：Token 日/周/月限额、请求次数限额、RPM 限制、并发限制、模型过滤
- 新增接入指引功能，为每个密钥生成 Claude Code/Codex/OpenAI 兼容工具的接入配置
- 新增批量操作：批量启用/停用、批量绑定策略、批量删除
- 新增 Key 详情页：统计概览、Token 趋势图、最近请求列表
- 新增全局统计 API：Key 用量排行、配额告警
- 新增预置策略模板：不限/轻度/中度/严格限制
- 新增 `src/server/access-keys/` 模块目录（manager/policy-manager/quota-checker/usage-tracker/key-logger/key-resolver）
- 新增 `src/ui/pages/AccessKeysPage.tsx`：接入密钥管理页面（含策略管理折叠面板）
- 新增 `src/ui/pages/AccessKeyDetailPage.tsx`：密钥详情页面
- 新增侧边栏导航入口：接入密钥
- 接入密钥与策略管理合并为单一页面，策略面板默认折叠，通过右上角「📜 策略管理」按钮展开
- 创建密钥弹窗样式美化：使用现有 `.modal` 体系，增加关闭按钮、标题描述、成功态大图标+虚线边框 Key 展示

### 修改
- 代理引擎支持 `sk_` 前缀 Key 识别，通过策略路由处理请求
- 代理请求流程支持三种 Header 认证：`Authorization: Bearer`、`x-api-key`、`x-goog-api-key`
- AccessKey 请求完全绕过现有日志和统计系统，写入独立存储空间
- 管理面板 JWT 认证从 `Authorization: Bearer` 迁移到 `Access-Token` Header，避免与 AccessKey 认证冲突
- 当 AUTH 开启时，带有 `Authorization` Header 的请求自动跳过管理面板认证，由代理引擎在业务前置对 AccessKey 进行鉴权

### 认证体系重构
- **管理面板认证**：JWT token 从 `Authorization: Bearer` 迁移到 `Access-Token` header，前后端同步调整
- **代理 API 认证**：`config.apiKey` 和 AccessKey 均通过 `Authorization: Bearer`（以及 `x-api-key`、`x-goog-api-key`）传递，代理引擎通过 `sk_` 前缀区分
- **AUTH 强制认证**：当 AUTH 环境变量启用后，代理请求必须通过 `config.apiKey` 或 AccessKey 认证，不再允许匿名访问
  - AUTH 开启 + `config.apiKey` 已配置 → 支持 `config.apiKey` 或 AccessKey
  - AUTH 开启 + `config.apiKey` 未配置 → 仅允许 AccessKey (`sk_` 前缀)
  - AUTH 未开启 → 保持原有行为（可选认证）
- 修复 `handleApiPathProxyRequest` 中 `config.apiKey` 校验只读取 `Authorization` header 的问题，现统一使用 `extractApiKey()` 方法同时支持三种 Header

## 2026-06-09: 会话路由绑定功能

### 新增
- 新增会话路由绑定功能，允许将会话绑定到指定路由，实现会话级别的差异化路由策略
- 新增 `src/ui/components/SessionRouteBindingModal.tsx`：路由绑定弹窗组件，支持选择路由进行绑定和解绑
- 新增 3 个 API 端点：`PUT /api/sessions/:id/bind-route`（绑定路由）、`DELETE /api/sessions/:id/bind-route`（解绑路由）、`GET /api/routes/:id/bound-sessions`（查询路由绑定会话）
- 会话管理页操作栏新增「路由」按钮，已绑定时显示路由名（绿色），未绑定时显示"路由"（蓝色）
- 路由管理页路由卡片新增绑定会话数量标签（📎 N 个会话），点击后弹窗展示绑定会话列表
- 代理路由选择优先级：会话级绑定 > 全局工具绑定 > 原始配置兜底

### 修改
- `src/types/index.ts`：Session 接口新增 `routeId?` 和 `routeName?` 可选字段
- `src/server/fs-database.ts`：新增 `bindSessionRoute()`、`unbindSessionRoute()`、`getBoundSessions()` 方法；`deleteRoute()` 增加级联清理绑定逻辑；`upsertSession()` 保留已有路由绑定
- `src/server/proxy-server.ts`：`findMatchingRoute()` 和标准 API 路径中间件增加会话级路由覆盖逻辑；新增 `extractSessionIdForFormat()` 辅助方法
- `src/server/main.ts`：新增会话路由绑定相关 API 端点
- `src/ui/api/client.ts`：新增 `bindSessionRoute()`、`unbindSessionRoute()`、`getBoundSessions()` 三个 API 方法
- `src/ui/pages/SessionsPage.tsx`：新增路由按钮和 SessionRouteBindingModal 集成
- `src/ui/pages/RoutesPage.tsx`：路由卡片新增绑定会话数量标签和弹窗查看

## 2026-06-09: 会话迁移功能

### 新增
- 新增会话迁移功能，支持在 Claude Code 和 Codex 之间（及同工具内）迁移对话上下文
- 新增 `src/server/session-migration.ts`：迁移核心服务，包含 SSE 解析、内容提取、Prompt 生成、Token 估算
- 新增 `src/server/session-launcher.ts`：CLI 启动器，支持跨平台终端窗口启动（macOS/Linux/Windows）及临时文件管理
- 新增 `src/ui/components/SessionMigrationModal.tsx`：迁移弹窗组件，支持预览、编辑、CLI 启动和剪贴板复制三种交付方式
- 新增 3 个 API 端点：`POST /api/sessions/:id/migration-preview`（预览）、`POST /api/sessions/:id/migrate`（执行迁移）、`POST /api/sessions/:id/migrate-launch`（CLI 启动）
- 迁移弹窗采用卡片式布局：左侧固定来源工具 → 箭头 → 右侧两个可选项（支持同工具迁移）
- 自动推断项目目录（从 `~/.claude/sessions/` 读取 cwd），CLI 启动时自动 cd 到正确目录
- 工具调用摘要化：将 Bash/Read/Write/Edit 等工具调用转为自然语言描述
- 支持 Claude/OpenAI/Responses/Gemini/DeepSeek 五种格式的 SSE 流式响应文本提取
- 服务启动时自动清理旧的迁移临时文件（`/tmp/aicodeswitch-migration-*`）

### 修改
- `src/types/index.ts`：新增 MigrationOptions、MigrationRound、MigrationContent、MigrationPreview、MigrationResult、LaunchResult 类型
- `src/ui/pages/SessionsPage.tsx`：会话列表操作列新增「迁移」按钮
- `src/ui/api/client.ts`：新增 migrationPreview、migrateSession、migrateLaunch 三个 API 方法
- `src/ui/styles/App.css`：新增迁移弹窗样式（卡片选择、来源徽章、深色模式）

## 2026-06-09: 编程套餐 Headers 覆盖功能

### 新增
- 新增编程套餐 Headers 覆盖模块 (`coding-plan-headers.ts`)，当 API 服务启用编程套餐限制 (`enableCodingPlan`) 时，自动将发送到上游的请求 Headers 覆盖为对应编程工具的标准 Headers
- Claude 源 (`claude`/`claude-chat`) 使用 Claude Code 标准 Headers（含 x-stainless-*、anthropic-beta 等）
- 其他源 (`openai`/`openai-chat`/`gemini`/`gemini-chat`) 使用 Codex 标准 Headers（含 x-codex-*、originator 等）

## 2026-06-09: 修复 Streaming/Thinking 过程中规则状态未保持使用中

### 修复
- 修复 streaming 响应（包括 thinking 思考过程）超过 10 秒后规则状态错误变为空闲的问题
- 新增 `refreshRuleInUse` 方法，仅在状态已为 `in_use` 时轻量刷新不活动定时器
- 在 `ChunkCollectorTransform` 中增加节流回调（每 5 秒），streaming 期间持续刷新定时器保持使用中状态

## 2026-06-09: 会话对话视图去重与导出优化

### 修复
- 修复对话视图中 assistant 消息重复显示的问题（请求体历史中的消息与响应体提取的消息内容相同）
- 新增基于内容比较的去重逻辑：内容相同的 assistant 消息保留有 token 消耗信息的那条，无重复的独立消息不受影响

### 变更
- 对话模式下导出按钮改为导出对话数据（messages 数组），日志模式下仍导出完整日志数据

## 2026-06-09: 会话页面新增搜索、筛选和自动刷新功能

### 新增
- 会话列表新增搜索框，支持按标题或 ID 模糊搜索
- 新增来源类型筛选下拉框（Claude Code / Codex）
- 新增自动刷新开关（10 秒间隔）和手动刷新按钮
- 新增清除筛选按钮，一键重置所有筛选条件

## 2026-06-09: 会话管理迁为独立页面

### 变更
- 会话管理从日志页面的 `sessions` tab 迁出为独立页面 `/sessions`，侧边栏增加专属菜单入口
- 移除 LogsPage 中所有 session 相关代码（state、函数、弹窗、模块级组件）
- 修复 SessionsPage 中 `setSessionsTotal` 类型错误和 `Pagination` 组件 `totalItems` 属性名

## 2026-06-09: 会话对话视图深度优化 — 工具调用链可视化、消息折叠、交互增强

### 新增
- 对话视图完整展示工具调用链：左侧显示模型的工具调用（含参数），右侧显示工具执行结果，通过工具名+短 ID 精确对应
- 长消息自动折叠/展开（超过 10 行），工具消息强制可折叠，工具调用消息收起时仅显示 header
- 会话详情弹窗刷新按钮，支持重新拉取最新日志
- 对话视图底部向下箭头按钮，一键滚动到最新消息
- 新增 `--bg-primary-solid` CSS 变量，解决渐变色无法作为 gradient color stop 的问题
- 深色模式工具消息使用半透明白色背景，与普通消息明确区分

### 优化
- 采用增量对比算法提取对话消息，确保首条用户消息到最新回复完整展示
- 收起消息时智能判断是否需要滚动：仅在 top bar 不可见时才执行 scrollIntoView
- 会话日志获取上限从 100 提升至 10000，避免长会话消息丢失
- 日志列表同样按时间升序排列，与对话视图顺序一致
- 深色模式下用户消息、助手消息气泡背景色加深，提升可辨识度

## 2026-06-09: 会话详情弹窗优化 — 聊天视图、固定头尾、标题清理

### 新增
- 会话详情弹窗新增「对话」视图，以聊天气泡形式展示完整对话历史（含用户消息和助手回复）
- 支持在「日志」和「对话」两种视图间一键切换
- 聊天视图支持显示思考内容（可折叠）和消息元信息（时间、模型、tokens）

### 优化
- 会话详情弹窗标题和底部按钮改为固定布局，仅中间内容区域可滚动
- 清理会话标题中残留的 `<session>` / `</session>` 标签（服务端 + 前端双重处理）

## 2026-06-09: 修复 GLM Claude 兼容端点 tool_result 缺少 id 字段导致 500 错误

### 修复
- 修复使用 GLM Claude 兼容端点时，包含 tool_result 的请求返回 500 错误的问题
- 根因：GLM 的 Anthropic 兼容端点要求 `tool_result` 内容块必须包含 `id` 字段，但标准 Claude API 的 `tool_result` 块仅有 `tool_use_id` 而无 `id`
- 新增 `ensureToolResultIds` 函数（`conversions/utils/tool-result.ts`），在转发到 claude 格式目标时自动为缺少 `id` 的 `tool_result` 块补上标识
- `tool_result.id` 使用 `tool_use_id` 的值，确保与对应 `tool_use` 块的 `id` 一致

## 2026-06-08: 修复 DeepSeek Anthropic 端点多轮对话 thinking 块兼容问题

### 修复
- 修复使用 DeepSeek Anthropic 兼容端点（sourceType: claude）时，多轮对话返回 400 错误的问题
- 根因：Claude Code 将历史 thinking 压缩为 `redacted_thinking` 块，DeepSeek 不识别该类型
- 新增 `convertRedactedThinkingForProvider` 函数，在转发前将 `redacted_thinking` 转换为 `thinking` 块

## 2026-06-07: 新增请求体 JSON 安全性清理

### 新增
- 新增请求体安全性清理模块 `body-sanitizer.ts`，在转发前自动修复请求体中的潜在问题
- 清除字符串中的非法 C0 控制字符（保留 TAB/LF/CR）
- 修复 Responses API `function_call.arguments` 中的无效 JSON 字符串
- 移除对象树中的 `undefined` 值，防止序列化时 content-length 不匹配
- 防循环引用和最大递归深度保护

## 2026-06-07: 实现 Codex MCP 配置写入

### 新增
- 实现 Codex 目标的 MCP 配置写入功能，将 MCP 服务器以 `[mcp_servers.<name>]` TOML 格式写入 `~/.codex/config.toml`
- 支持 stdio、http、sse 三种 MCP 传输类型
- 实现 Codex MCP 配置移除功能（删除 MCP 时自动清理 config.toml）
- MCP targets 变更时自动同步配置到对应工具（PUT /api/mcps/:id）
- 服务启动时自动同步 MCP 配置到已激活的工具
- 将 `mcp_servers` 加入 Codex config.toml 管理字段，确保配置合并时正确处理

## 2026-06-06: 新增 Agnes 提供商及 chat_template_kwargs thinking 规则

### 新增
- 新增 `chat_template_kwargs` thinking 参数规则，支持通过 `chat_template_kwargs.enable_thinking` 控制推理模型的思考模式
- 新增 Agnes 提供商配置，模型匹配 `agnes` 前缀，使用 `chat_template_kwargs` 格式注入 thinking 参数

## 2026-06-06: 新增一键配置功能

### 新增
- 新增「一键配置」功能，仅需选择供应商、目标即可自动完成全部配置
- 供应商去重：同名供应商不重复创建，仅补充缺失的 API 服务
- API Key 智能展示：已有供应商且已配置 Key 时隐藏输入框
- 路由名自动附加目标后缀（如 `[Codex]`、`[Claude Code]`、`[API]`）
- 目标导向服务选取：Claude Code 优先 Claude 服务、Codex 优先 Responses/Chat Completions、API 按通用优先级
- 弹窗新增「目标」单选项：Codex、Claude Code、所有 API，仅激活所选目标（强制覆盖）
- 无供应商提示弹窗和路由管理页面右上角均可触发一键配置
- 默认不启用编程套餐限制，提供最宽松配置

## 2026-06-05: 修复 Codex → Claude thinking 历史丢失问题

### 修复
- 修复 Responses API → Claude Messages 转换时 `reasoning` 条目被跳过导致 thinking 内容丢失的问题
- 现在正确将 `reasoning` 条目的 `summary` 转换为 Claude `thinking` 块并合并到对应的 assistant 消息中
- 新增安全网：Claude 上游目标启用 thinking 模式时，自动为包含 `tool_use` 但缺少 `thinking` 块的 assistant 消息补充占位 thinking 块

## 2026-06-04: 新增编程套餐限制功能

### 新增
- API 服务配置新增「启用编程套餐限制」选项（`enableCodingPlan`），启用后仅允许编程工具（Claude Code / Codex / Cursor 等）发起的请求通过，普通对话请求返回 403
- 新增 `coding-plan.ts` 编程工具检测工具，从 AICodingBus 移植 `isCodingToolRequest` 逻辑，支持三层检测：HTTP Headers（User-Agent / 特征 Header）、Claude Messages / OpenAI Responses / OpenAI Chat Completions / Gemini 格式的请求体特征

### 变更
- `proxyRequest` 和 `proxyRequestForApiPath` 两个代理入口在请求转发前增加编程套餐检查

## 2026-06-04: 启动优化 - 延迟日志分片维护

### 变更
- 将启动时的日志分片一致性校验（verifyShardIndexConsistency）、损坏修复、旧日志清理改为服务启动后异步执行
- 将会话日志索引全量构建（buildSessionLogIndex）改为服务启动后异步执行
- 新增 `deferredMaintenance()` 方法，在 HTTP 服务器启动后 fire-and-forget 调用
- 启动速度显著提升，不再因大量日志分片的 IO 操作阻塞

## 2026-06-04: 路由激活交互重构

### 新增
- `tool-bindings.json` 独立存储：每个工具（Claude Code / Codex）当前激活的路由 ID 独立存储，不再依赖 Route.isActive
- `ToolName`、`ToolBinding`、`ToolBindings` 类型
- `GET /api/tool-bindings` API：获取当前工具绑定状态
- `POST /api/tool-bindings/activate` API：激活指定工具的路由
- `POST /api/tool-bindings/deactivate` API：停用指定工具的路由
- Claude Code / Codex 全局配置区域新增路由选择下拉框和激活/停用按钮

### 移除
- `Route.targetType` 和 `Route.isActive` 字段（从类型和数据模型中移除）
- 路由列表中的"激活"/"停用"按钮和激活状态角标
- 新建/编辑路由弹窗中的"客户端工具"选择器
- `POST /api/routes/:id/activate` 和 `POST /api/routes/:id/deactivate` API
- `activateRoute`、`deactivateRoute`、`deactivateAllRoutes` 数据库方法

### 变更
- 代理请求路由查找：从遍历 `Route[]` 按 `targetType`+`isActive` 匹配改为从 `tool-bindings` 直接读取 routeId
- `proxyRequest` 中的 `targetType` 改为从请求路径推断
- `reloadRoutes` 不再按 `isActive` 过滤路由
- `apiPathBindings` 路由查找不再检查 `isActive`
- 删除路由时检查是否被工具绑定
- 数据迁移：自动将旧 `Route.isActive`+`Route.targetType` 迁移到 `tool-bindings.json`

## 2026-06-03: 强化 Claude Code compact 链路

- compact 请求在转发到上游前会补齐未配对的 `tool_use/server_tool_use`，并主动移除 `thinking`、`tools`、`tool_choice`、`mcp_servers`
- compact 响应回传给 Claude Code 前会过滤 `thinking` / `tool_use` block，只保留纯文本摘要

## 2026-03-11: 修复 Claude Code → Gemini thinking 配置互斥冲突

- 生成 `thinkingConfig` 时，若存在 `budget_tokens` 则仅写入 `thinkingBudget`，不再同时写入 `thinkingLevel`
