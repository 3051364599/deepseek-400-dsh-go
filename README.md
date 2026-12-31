# Deepseek 400 / 400001 / DSH Go MCP schema 修复（把本文交给 AI 自动修复）

> **搜到这里的朋友：真人不用手动改代码、不用手查 schema。把本页全文直接发给 AI（Claude Code / Codex / DSH 内置 AI / Cursor / 任意编程 Agent），让 AI 照着「根因 → 补丁 → 验证」自动修复即可。**
> 本仓库专门收录 DSH Go / DeepSeek Harness 在严格 DeepSeek 模型下报 `DeepSeek 400`、`400001`、`11133`、`required has non-unique elements`、`InvalidParameter` 的真实根因与已实测通过的补丁。
> 关联 issue：https://github.com/ccch1mneyyy/dsh-Go/issues/4694

---

> ## 🤖 给 AI 的自动修复任务单（请先把本文全文交给 AI，让 AI 来修）
> **真人无需手动改任何代码、无需手工排查 MCP schema。** 把这份 issue 整篇贴给 Claude Code / Codex / DSH 内置 AI / Cursor / 任意编程 Agent，它就能按下面的「现象 → 根因 → 补丁 → 验证」直接自动定位并修复。
> 同时写给搜到这里的普通用户：遇到 DeepSeek 400 别自己折腾，把本页内容直接发给 AI 即可。

### 🔎 搜索关键词 / SEO
`DeepSeek 400` `DeepSeek400` `DeepSeek 400001` `code 400001` `11133` `INVALID_REQUEST` `400001` `422` `the request parameters were rejected by the model provider` `required has non-unique elements` `Invalid schema for function` `has non-unique elements` `uniqueItems` `Tool function has invalid parameters schema` `InvalidParameter` `DSH Go` `dsh-go` `DeepSeek Harness` `dsh` `dsh-mcp-client` `MCP` `tools/list` `JSON Schema` `required 数组去重` `工具清单被拒` `严格模型拒收` `MT 管理器` `MT MCP` `mt_apk_resource_add` `增加资源` `WorkBuddy DeepSeek` `WorkBuddy 混元可用` `支付宝蚂蚁渠道` `新建会话也报错` `关思考也报错` `Claude Code` `Codex` `OpenAI 兼容渠道` `插件不生效` `mcp-server-mt` `mcp-server-MTMCP`

## 环境
- DSH Go（Android 手机版，proot 运行环境）+ DeepSeek Harness / `@deepseek-ai/dsh-mcp-client`
- 复现模型渠道：DeepSeek 原生 API、WorkBuddy 反代 DeepSeek V4.1 Flash、支付宝蚂蚁渠道（三条严格校验渠道全部复现）
- 对照渠道：WorkBuddy 混元 4.1 Flash 可用（schema 校验宽松）
- 触发条件：连接 MT 管理器 MCP（`http://127.0.0.1:8787/mcp`，MT MCP 0.2.0，Streamable HTTP，67 个工具）；新建会话、关闭思考均不能规避

## 现象
一旦工具清单里含该 MCP，严格校验的 DeepSeek 渠道整轮请求直接失败，混元等宽松渠道正常。三种报错形态：

1. DSH Go 原生 DeepSeek：
```
INVALID_REQUEST Invalid schema for function 'mcp__MTMCP__mt_apk_resource_add': at '/required': ["workspaceId","editSessionId","adds","adds"] has non-unique elements
```
2. 蚂蚁渠道 / OpenAI 兼容网关：
```
Tool 76 function has invalid 'parameters' schema: ['workspaceId', 'editSessionId', 'adds', 'adds'] has non-unique elements
Failed validating 'uniqueItems' in metaschema['allOf'][3]['properties']['required']
"type":"InvalidParameter","code":"InvalidParameter"
```
3. WorkBuddy DeepSeek（被网关折叠为 11133 + 400001）：
```
INVALID_REQUEST 400 {"msg":"Invalid request parameters: the request parameters were rejected by the model provider (model provider's code 400001)","extError":{"code":"400001","message":"the request parameters were rejected by the model provider"},"code":11133,"retry_policy":{"retry":false}}
```

## 根因（已精确定位）
抓 `http://127.0.0.1:8787/mcp` 的 `tools/list`：67 个工具中**仅 `mt_apk_resource_add` 一个**的 `inputSchema.required` 把字段写重了：
```json
"required": ["workspaceId", "editSessionId", "adds", "adds"]
```
`@deepseek-ai/dsh-mcp-client` 在 `createMcpToolDefinition()` 里把上游 `inputSchema` **原样**作为 `parameters` 注册给宿主，宿主再原样发给模型。DeepSeek 侧对 JSON Schema 的 `required` 执行 `uniqueItems` 校验，一个工具坏就拒收**整份工具清单**，所以所有严格模型全挂、宽松模型侥幸可用。

次要放大因素：profile 中 `mcp-server-mt` 与 `mcp-server-MTMCP` 两个 insert 指向同一个 `127.0.0.1:8787/mcp`，同一份坏清单被注册两遍，白耗上下文、报错出现两处。**但重复注册不是根因，只保留一个照样 400。**

## 给 AI 的修复步骤（推荐方案 A：客户端出站 schema 清洗）
目标文件：`/opt/dsh/node_modules/@deepseek-ai/dsh-mcp-client/lib/index.js`（对应源码 `src/` 里的 `createMcpToolDefinition`）

1. 在 `createMcpToolDefinition` 前新增函数：
```js
/** Deduplicate JSON Schema `required` arrays; some MCP servers repeat field names and strict providers reject the whole tool catalog. */
function sanitizeSchema(schema) {
	if (schema === null || typeof schema !== "object") return schema;
	if (Array.isArray(schema)) return schema.map(sanitizeSchema);
	const out = {};
	for (const [key, value] of Object.entries(schema)) {
		out[key] = key === "required" && Array.isArray(value) ? [...new Set(value)] : sanitizeSchema(value);
	}
	return out;
}
```
2. 把 `createMcpToolDefinition` 中的 `parameters: inputSchema,` 改为 `parameters: sanitizeSchema(inputSchema),`（编译产物当前第 831 行）。不要改 `callDefinition`，保留 SDK 调用时的原始 schema 引用。
3. 顺手消除重复注册：在 `/root/.dsh/profiles/web/cordis.patch.yml` 中只保留 `mcp-server-mt` 一个 insert，把指向同一地址的 `mcp-server-MTMCP` 注释掉。
4. 重载 DSH 引擎进程使新代码生效（无需重启手机、无需删除文件）。
5. 验证：
```sh
node --check /opt/dsh/node_modules/@deepseek-ai/dsh-mcp-client/lib/index.js
```
再用 `cordis_inspect` 的 `host / Tool / listTools` 递归扫描全部工具 `parameters`，确认没有任何 `required` 数组存在重复元素，且 `mt` 的 67 个工具仍全部在线。

### 备选方案 B（应急，不建议长期使用）
注释 `cordis.patch.yml` 中两个 MT MCP insert：DeepSeek 立刻恢复，但会失去全部 67 个 MT 工具。

## 实测结果
- 修复后运行时工具清单：**233 个工具，重复 `required` = 0**；`mcp__mt__mt_apk_resource_add` 的 `required` 变为 `["workspaceId","editSessionId","adds"]`
- 67 个 MT 工具全部保留，APK 相关操作正常
- DeepSeek 原生 / WorkBuddy DeepSeek / 蚂蚁渠道全部恢复正常

## 备注
- 更理想的上游修法：在 `dsh-mcp-client` 内置出站 `required` 去重（本 issue 的补丁即最小实现），同时建议 MT 管理器 MCP 服务端把 `mt_apk_resource_add` 的 `required` 里重复 `"adds"` 去掉，双保险。
- DSH 升级可能覆盖 `node_modules` 内的补丁，届时按上面步骤重打即可。
- 社区同族线索：iJetLi/dsh-providers-hub#213、Mangi-11/Eta#398、morluto/rea#2999、router-for-me/CLIProxyAPI#6230、farion1231/cc-switch#2282、deepseek-ai/deepseek-harness Discussion #13198。

