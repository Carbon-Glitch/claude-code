# Claude Code 架构与功能全面解析

## 目录

1. [系统总览与入口](#1-系统总览与入口)
2. [核心查询循环 (Query Loop)](#2-核心查询循环)
3. [Agent 编排体系](#3-agent-编排体系)
4. [工具系统 (Tool System)](#4-工具系统)
5. [上下文管理与压缩](#5-上下文管理与压缩)
6. [权限系统](#6-权限系统)
7. [Hook 系统](#7-hook-系统)
8. [状态管理](#8-状态管理)
9. [API 与流式传输](#9-api-与流式传输)

---

## 1. 系统总览与入口

### 1.1 入口文件 ([cli.tsx](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/entrypoints/cli.tsx))

Claude Code 的启动使用**渐进式加载**（Progressive Loading）策略，通过快速路径（fast-path）避免不必要的模块加载：

```
cli.tsx main()
  ├── --version/-v  → 零导入，直接输出版本号
  ├── --dump-system-prompt → 加载 config + prompts，输出系统提示
  ├── --daemon-worker → 内部 worker 进程
  ├── remote-control/rc → Bridge 模式
  ├── daemon → 守护进程模式
  ├── ps/logs/attach/kill → 后台会话管理
  ├── new/list/reply → Template Jobs
  ├── environment-runner → BYOC headless runner
  └── 默认 → import('../main.js') → 完整 CLI
```

### 1.2 Feature Flag 系统

代码通过 `feature()` 函数（来自 `bun:bundle`）实现构建时的死代码消除（DCE）：

```typescript
// 仅 Anthropic 内部构建包含
if (feature('COORDINATOR_MODE')) { ... }
if (feature('FORK_SUBAGENT')) { ... }
if (feature('CONTEXT_COLLAPSE')) { ... }
```

外部构建会在编译时将这些分支完全移除，确保不暴露实验性功能。

### 1.3 关键模块依赖关系

```mermaid
graph TD
    CLI["cli.tsx"] --> Main["main.js"]
    Main --> QE["QueryEngine"]
    QE --> Query["query()"]
    Query --> API["claude.ts (API)"]
    Query --> ToolOrch["toolOrchestration"]
    Query --> Compact["compact services"]
    ToolOrch --> ToolExec["toolExecution"]
    ToolExec --> Tools["Tool implementations"]
    Tools --> AgentTool["AgentTool"]
    AgentTool --> RunAgent["runAgent"]
    RunAgent --> Query
```

---

## 2. 核心查询循环

### 2.1 QueryEngine ([QueryEngine.ts](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/QueryEngine.ts))

`QueryEngine` 是会话级别的控制器，管理整个对话的生命周期：

- **会话状态**：消息历史、工具权限、AppState
- **用户输入处理**：斜杠命令解析、输入预处理
- **Turn 管理**：每次用户输入触发一个 "turn"，内部可能包含多次 API 调用

### 2.2 query() 主循环 ([query.ts](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/query.ts))

`query()` 是整个系统的核心——一个 `AsyncGenerator` 函数，实现了**状态机驱动的 agentic 循环**：

```typescript
export async function* query({ messages, systemPrompt, ... }): AsyncGenerator<...> {
  let state: State = { messages, turnCount: 1, ... }
  
  while (true) {
    // 阶段 1: 上下文压缩检查
    if (shouldAutoCompact) → autoCompactIfNeeded()
    if (shouldMicroCompact) → microcompactMessages()
    
    // 阶段 2: 调用 API (流式)
    const response = queryModelWithStreaming(...)
    
    // 阶段 3: 处理响应（流式工具执行）
    if (feature('STREAMING_TOOL_EXECUTION')) {
      // StreamingToolExecutor: 边接收边执行
    } else {
      // 批量工具执行 (toolOrchestration)
    }
    
    // 阶段 4: Stop Hooks
    handleStopHooks(...)
    
    // 阶段 5: 注入 attachments（文件变更、内存预取、技能发现）
    
    // 阶段 6: 递归或终止
    if (no tool_use in response) → return  // 模型完成
    if (maxTurns reached) → return
    state = nextState  // 继续循环
  }
}
```

### 2.3 State 转换

每次循环迭代的状态包含：

| 字段 | 说明 |
|------|------|
| `messages` | 完整消息历史 |
| `turnCount` | 当前 turn 计数 |
| `autoCompactTracking` | 压缩跟踪状态 |
| `maxOutputTokensRecoveryCount` | 输出 token 恢复计数 |
| `hasAttemptedReactiveCompact` | 是否尝试过反应式压缩 |
| `stopHookActive` | Stop hook 是否激活 |
| `transition.reason` | 状态转换原因 |

### 2.4 错误恢复机制

query 循环内置多层错误恢复：

1. **Prompt Too Long**：触发反应式压缩 → 自动缩减消息历史
2. **Max Output Tokens**：增大 `maxOutputTokens` 后重试
3. **API 错误**：使用 `withRetry` 进行指数退避重试
4. **模型降级 (Fallback)**：主模型不可用时切换到备用模型

---

## 3. Agent 编排体系

> [!IMPORTANT]
> Agent 编排是 Claude Code 最核心的架构，支持**层级化多 Agent 协作**。

### 3.1 Agent 定义与加载

#### 3.1.1 AgentDefinition 类型体系 ([loadAgentsDir.ts](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/tools/AgentTool/loadAgentsDir.ts))

```typescript
type AgentDefinition = BuiltInAgentDefinition | CustomAgentDefinition | PluginAgentDefinition

// 内置 Agent（Explore, Plan 等）
type BuiltInAgentDefinition = BaseAgentDefinition & {
  source: 'built-in'
  getSystemPrompt: (params) => string  // 动态系统提示
  callback?: () => void
}

// 自定义 Agent（用户 .md 文件定义）
type CustomAgentDefinition = BaseAgentDefinition & {
  getSystemPrompt: () => string  // 从 markdown 内容获取
  source: SettingSource  // 'userSettings' | 'projectSettings' | 'policySettings' | 'flagSettings'
}

// 插件 Agent
type PluginAgentDefinition = BaseAgentDefinition & {
  source: 'plugin'
  plugin: string
}
```

#### 3.1.2 Agent 加载优先级

```
Built-in Agents → Plugin Agents → User Agents → Project Agents → Flag Agents → Managed Agents
```

后加载的同名 Agent 会覆盖先加载的，通过 `getActiveAgentsFromList()` 实现去重。

#### 3.1.3 BaseAgentDefinition 关键字段

| 字段 | 说明 |
|------|------|
| `agentType` | Agent 类型名（唯一标识） |
| `whenToUse` | 使用场景描述（展示给模型） |
| `tools` / `disallowedTools` | 白名单 / 黑名单工具列表 |
| `model` | 指定模型（支持 `'inherit'`） |
| `effort` | 推理努力级别 |
| `permissionMode` | 权限模式覆盖 |
| `maxTurns` | 最大 turn 数限制 |
| `background` | 是否后台运行 |
| `isolation` | 隔离模式（`'worktree'` / `'remote'`） |
| `memory` | 持久化记忆范围 |
| `hooks` | Agent 作用域的 hooks |
| `skills` | 预加载的 skills |
| `mcpServers` | Agent 专属 MCP 服务器 |

### 3.2 AgentTool —— Agent 的入口

AgentTool 是模型调用子 Agent 的核心工具。其 `call()` 方法决定派生 Agent 的路径：

```
AgentTool.call(input)
  ├── input.subagent_type 存在 → 查找 AgentDefinition → runAgent()
  ├── input.subagent_type 不存在 + Fork 启用 → Fork 子 Agent
  └── input.subagent_type 不存在 + Fork 未启用 → 使用默认 Agent
```

### 3.3 runAgent() —— Agent 执行引擎 ([runAgent.ts](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/tools/AgentTool/runAgent.ts))

`runAgent()` 是 Agent 生命周期的完整实现，约 **974 行**：

```
runAgent()
  ├── 1. 模型解析: getAgentModel() → 确定使用的模型
  ├── 2. Agent ID: createAgentId() → 唯一标识  
  ├── 3. 上下文构建:
  │   ├── getUserContext() / getSystemContext()
  │   ├── 只读 Agent (Explore/Plan) 省略 CLAUDE.md 和 gitStatus
  │   └── 权限模式覆盖 (agentGetAppState)
  ├── 4. 工具解析: resolveAgentTools() → 根据白/黑名单过滤
  ├── 5. 系统提示构建: getAgentSystemPrompt()
  ├── 6. AbortController:
  │   ├── 同步 Agent → 共享父级 controller
  │   └── 异步 Agent → 新建独立 controller
  ├── 7. Hooks 注册: registerFrontmatterHooks()
  ├── 8. Skills 预加载: getSkillToolCommands() → 注入初始消息
  ├── 9. MCP 服务器初始化: initializeAgentMcpServers()
  ├── 10. 上下文创建: createSubagentContext() → ToolUseContext
  ├── 11. 执行 query() 循环
  │   ├── 转发 stream_event 到父级
  │   ├── 记录副链转录 (recordSidechainTranscript)
  │   └── 处理 max_turns_reached
  └── 12. 清理 (finally):
      ├── MCP 服务器清理
      ├── Session hooks 清理
      ├── Prompt cache tracking 清理
      ├── File state cache 释放
      ├── Perfetto agent 注销
      ├── Todos 条目清理
      └── Shell tasks 清理
```

### 3.4 Agent 权限隔离

```typescript
const agentGetAppState = () => {
  const state = toolUseContext.getAppState()
  let toolPermissionContext = state.toolPermissionContext
  
  // 1. 权限模式覆盖（除非父级是 bypassPermissions/acceptEdits/auto）
  if (agentPermissionMode && parentMode !== 'bypassPermissions' && ...) {
    toolPermissionContext = { ...toolPermissionContext, mode: agentPermissionMode }
  }
  
  // 2. 异步 Agent 设置 shouldAvoidPermissionPrompts
  if (isAsync && !canShowPermissionPrompts) {
    toolPermissionContext.shouldAvoidPermissionPrompts = true
  }
  
  // 3. 工具权限作用域：allowedTools 替换 session 级规则
  if (allowedTools !== undefined) {
    toolPermissionContext.alwaysAllowRules = {
      cliArg: parent.cliArg,  // 保留 SDK 级权限
      session: [...allowedTools],  // 替换为 Agent 特定权限
    }
  }
}
```

### 3.5 Fork 子 Agent ([forkSubagent.ts](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/tools/AgentTool/forkSubagent.ts))

Fork 是一种**轻量化 Agent 派生**机制：

- **触发条件**：`subagent_type` 参数省略 + `FORK_SUBAGENT` feature 启用
- **核心优势**：共享父级完整对话上下文和 prompt cache
- **与 Coordinator 互斥**：Coordinator 模式下自动禁用

#### Fork 消息构建

```typescript
function buildForkedMessages(directive, assistantMessage) {
  // 1. 克隆助手消息（保持所有 tool_use 块）
  // 2. 为每个 tool_use 创建占位 tool_result（内容相同 → cache 命中）
  // 3. 追加子 Agent 特定的指令文本块
  return [fullAssistantMessage, toolResultMessage]
}
```

**关键设计**：所有 fork 子进程使用**相同的占位结果文本**，仅最后的指令块不同，最大化 prompt cache 命中率。

#### Fork 子 Agent 约束

`buildChildMessage()` 注入严格的操作规则：
- 禁止再次 fork（通过 `FORK_BOILERPLATE_TAG` 检测递归）
- 禁止对话、提问、建议
- 必须直接使用工具执行任务
- 修改文件后必须 commit
- 输出格式：Scope → Result → Key files → Files changed → Issues

### 3.6 Coordinator 模式 ([coordinatorMode.ts](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/coordinator/coordinatorMode.ts))

Coordinator 模式实现**层级化多 Agent 编排**：

```
Coordinator (主 Agent)
  ├── Worker 1 (子 Agent)
  ├── Worker 2 (子 Agent)
  └── Worker 3 (子 Agent)
```

**核心特点**：
- Coordinator 通过 `AgentTool` 派发任务给 Worker
- Worker 通过 `<task-notification>` XML 格式向 Coordinator 报告结果
- Worker 拥有受限的工具集（由 `coordinatorAllTools` / `coordinatorWorkersOnly` 控制）
- Coordinator 负责综合、决策、面向用户

---

## 4. 工具系统

### 4.1 Tool 基类 ([Tool.ts](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/Tool.ts))

每个工具实现 `Tool<Input, Output>` 接口：

```typescript
interface Tool<Input, Output> {
  name: string
  description: string              // 展示给模型的描述
  inputSchema: ZodSchema           // Zod 输入验证
  
  call(input, context): Output     // 执行逻辑
  validateInput?(input, ctx)       // 业务层输入验证
  checkPermissions?(input, ctx)    // 权限检查
  isConcurrencySafe(input): bool   // 是否支持并发执行
  interruptBehavior?(): 'cancel' | 'block'  // 中断行为
  
  // UI 渲染
  renderResultForAssistant(output) // 给模型的结果
  renderToolUseMessage(input)      // 给用户的工具调用展示
  renderToolResultMessage(output)  // 给用户的结果展示
}
```

### 4.2 工具注册 ([tools.ts](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/tools.ts))

`getAllBaseTools()` 是工具注册中心，条件加载：

```typescript
function getAllBaseTools(): Tools {
  const tools = [
    BashTool, FileReadTool, FileWriteTool, FileEditTool,
    GlobTool, GrepTool, AgentTool, ...
  ]
  
  // 条件工具
  if (!CLAUDE_CODE_SIMPLE) tools.push(WebSearchTool, WebFetchTool)
  if (feature('MCP')) tools.push(...mcpTools)
  if (feature('MONITOR_TOOL')) tools.push(MonitorTool)
  
  return tools
}
```

### 4.3 工具编排 ([toolOrchestration.ts](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/services/tools/toolOrchestration.ts))

工具执行采用**智能分区**策略：

```typescript
function partitionToolCalls(toolUseMessages, context): Batch[] {
  // 将工具调用分为两类批次：
  // 1. concurrencySafe 批次：只读工具，可并发执行
  // 2. non-concurrencySafe 批次：写入工具，必须串行执行
  // 连续的 concurrencySafe 工具合并为一个批次
}

// 执行策略：
// concurrencySafe 批次 → runToolsConcurrently() (最大并发数 10)
// non-concurrencySafe 批次 → runToolsSerially()
```

### 4.4 StreamingToolExecutor ([StreamingToolExecutor.ts](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/services/tools/StreamingToolExecutor.ts))

这是**流式工具执行器**，支持边接收 API 响应边执行工具：

```
API Response Stream
  ├── tool_use block 1 完成 → addTool() → 立即开始执行
  ├── tool_use block 2 完成 → addTool() → 检查并发条件
  ├── ...
  └── stream 结束 → getRemainingResults() → 等待所有完成
```

**并发控制**：
- `canExecuteTool(isConcurrencySafe)`: 无执行中 OR (自身安全 AND 所有执行中都安全)
- 每个工具有独立的 `AbortController`（siblingAbortController 的子级）
- Bash 工具错误会取消同级所有并发工具（`siblingAbortController.abort('sibling_error')`）

### 4.5 工具执行流程 ([toolExecution.ts](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/services/tools/toolExecution.ts))

```
runToolUse(toolUse, assistantMessage, canUseTool, context)
  ├── 1. 查找工具定义（支持 alias 降级查找）
  ├── 2. 检查 abort 信号
  └── 3. streamedCheckPermissionsAndCallTool()
      └── checkPermissionsAndCallTool()
          ├── a. Zod Schema 验证 (safeParse)
          ├── b. 业务验证 (tool.validateInput)
          ├── c. 预启动 Bash 分类器检查 (speculative)
          ├── d. PreToolUse Hooks
          ├── e. 权限决策 (resolveHookPermissionDecision → canUseTool)
          ├── f. 工具执行 (tool.call)
          ├── g. PostToolUse Hooks
          ├── h. 结果处理与存储
          └── i. 进度报告
```

---

## 5. 上下文管理与压缩

### 5.1 层级化压缩策略

Claude Code 实现了**四层上下文压缩**：

```
Layer 1: Micro-Compact (微压缩)
  → 删除旧的只读工具结果，保留最近 N 个
  → 不调用 API，零延迟

Layer 2: Auto-Compact (自动压缩)
  → token 使用量超过阈值时自动触发
  → 调用模型生成对话摘要

Layer 3: Session Memory Compact (会话记忆压缩)
  → 基于会话记忆的智能压缩
  → 在 Auto-Compact 之前尝试

Layer 4: Context Collapse (上下文折叠)
  → 投影式归档，保留粒度上下文
  → 实验性功能，与 Auto-Compact 互斥
```

### 5.2 Micro-Compact ([microCompact.ts](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/services/compact/microCompact.ts))

支持两种模式：

**时间触发模式**：
- 当上次助手消息距今超过阈值（服务器 cache 已过期），清除旧工具结果
- 仅保留最近 N 个可压缩工具的结果

**缓存编辑模式**（Cached MC，内部构建）：
- 使用 API 的 `cache_edits` 能力，不修改本地消息内容
- 通过 `cache_reference` 和 `cache_edits` 在 API 层删除工具结果
- 保持 prompt cache 前缀不变

可压缩工具：`FileRead, Bash/PowerShell, Grep, Glob, WebSearch, WebFetch, FileEdit, FileWrite`

### 5.3 Auto-Compact ([autoCompact.ts](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/services/compact/autoCompact.ts))

```typescript
// 阈值计算
threshold = effectiveContextWindow - AUTOCOMPACT_BUFFER_TOKENS(13K)
// 其中 effectiveContextWindow = contextWindow - MIN(maxOutputTokens, 20K)

// 触发条件
tokenCount >= threshold && isAutoCompactEnabled()
  && querySource !== 'session_memory' && querySource !== 'compact'
  && !isContextCollapseEnabled()

// 熔断器: 连续 3 次失败后停止重试
if (consecutiveFailures >= 3) return { wasCompacted: false }
```

### 5.4 完整压缩流程 ([compact.ts](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/services/compact/compact.ts))

```
compactConversation()
  ├── 1. PreCompact Hooks
  ├── 2. 构建压缩提示 (getCompactPrompt)
  ├── 3. 调用模型生成摘要 (streamCompactSummary)
  │   └── 处理 Prompt Too Long: truncateHeadForPTLRetry() 循环
  ├── 4. 清除 readFileState 缓存
  ├── 5. 生成恢复附件：
  │   ├── 最近读取的文件（最多 5 个，每个最多 5K tokens）
  │   ├── 异步 Agent 状态附件
  │   ├── Plan 附件
  │   ├── Skill 附件
  │   ├── 工具 schema 增量附件
  │   ├── Agent 列表增量附件
  │   └── MCP 指令增量附件
  ├── 6. SessionStart Hooks
  ├── 7. PostCompact Hooks
  └── 8. 返回 CompactionResult
```

---

## 6. 权限系统

### 6.1 权限模式

```typescript
type PermissionMode = 
  | 'default'           // 默认：每个危险操作都要确认
  | 'plan'              // 计划模式：只允许只读
  | 'auto'              // 自动模式：分类器决策
  | 'bypassPermissions' // 绕过：全部允许
  | 'acceptEdits'       // 接受编辑：文件编辑自动通过
  | 'bubble'            // 冒泡：权限提示传递给父 Agent 终端
```

### 6.2 权限决策流程

```
toolExecution: checkPermissionsAndCallTool()
  ├── PreToolUse Hook → hookPermissionResult
  ├── resolveHookPermissionDecision()
  │   ├── hook allow + no requiresInteraction → checkRuleBasedPermissions()
  │   │   ├── null (无规则匹配) → 使用 hook 的 allow
  │   │   ├── deny → 拒绝（deny 规则优先于 hook allow）
  │   │   └── ask → canUseTool()（ask 规则需要用户确认）
  │   ├── hook deny → 直接拒绝
  │   └── hook ask / 无 hook → canUseTool() (正常交互流)
  └── canUseTool() → PermissionDecision
```

### 6.3 Always Allow Rules

```typescript
alwaysAllowRules: {
  cliArg: string[]     // SDK --allowedTools 传入，所有 Agent 继承
  session: string[]    // 会话级别，可被 Agent 的 allowedTools 替换
}
```

---

## 7. Hook 系统

### 7.1 Hook 事件生命周期

```
SessionStart → [UserPromptSubmit] → PreToolUse → (tool execution) → PostToolUse
                                                                      ↓
PostToolUseFailure ←── (on error) ──────────────────────────────────────
                                                                      ↓
Stop / SubagentStop → TeammateIdle → TaskCompleted → PreCompact → PostCompact
```

### 7.2 PreToolUse Hook 能力 ([toolHooks.ts](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/services/tools/toolHooks.ts))

```typescript
// Hook 可以返回的结果类型：
| { permissionBehavior: 'allow' | 'deny' | 'ask', updatedInput? }  // 权限决策
| { blockingError: string }                                         // 阻断错误
| { preventContinuation: true, stopReason? }                        // 阻止继续
| { additionalContexts: string[] }                                  // 注入额外上下文
| { updatedInput: Record<string, unknown> }                         // 修改工具输入
```

### 7.3 Stop Hooks ([stopHooks.ts](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/query/stopHooks.ts))

在模型完成（`end_turn`）后执行的 hooks，功能包括：

- **阻断错误**：阻止 turn 结束，将错误反馈给模型
- **阻止继续**：强制结束对话
- **附加操作**：Prompt Suggestion、Extract Memories、Auto Dream
- **Teammate hooks**：TeammateIdle、TaskCompleted

---

## 8. 状态管理

### 8.1 AppState ([AppState.tsx](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/state/AppState.tsx))

使用**自定义外部存储** + React `useSyncExternalStore` 进行状态管理：

```typescript
// 创建 store（类似 Zustand 的最小实现）
const store = createStore<AppState>(initialState, onChangeAppState)

// 选择器驱动的精确订阅
const verbose = useAppState(s => s.verbose)  // 仅此值变化时重渲染
```

### 8.2 ToolUseContext

`ToolUseContext` 是贯穿整个工具执行链的上下文对象，包含：

| 字段 | 说明 |
|------|------|
| `options.tools` | 可用工具列表 |
| `options.mainLoopModel` | 当前模型 |
| `options.mcpClients` | MCP 服务器连接 |
| `abortController` | 取消控制器 |
| `getAppState / setAppState` | 状态访问 |
| `readFileState` | 文件读取缓存 |
| `agentId / agentType` | Agent 标识 |
| `messages` | 消息引用 |
| `queryTracking` | 查询链追踪 |

---

## 9. API 与流式传输

### 9.1 上下文窗口 ([context.ts](file:///e:/claude-code-source-code-main/claude-code-source-code-main/src/context.ts))

系统上下文和用户上下文在会话开始时缓存（memoize）：

```typescript
// 系统上下文
getSystemContext() → { gitStatus?, cacheBreaker? }

// 用户上下文  
getUserContext() → { claudeMd?, currentDate }
```

### 9.2 流式响应处理

query 循环中的 API 响应处理支持两种模式：

**标准模式** (toolOrchestration)：
```
等待完整响应 → 分区 tool calls → 并发/串行执行 → 收集结果
```

**流式模式** (StreamingToolExecutor)：
```
逐块接收响应 → 每完成一个 tool_use → 立即入队执行
                                    → 并行接收后续块
等待流结束 → getRemainingResults() → 有序输出所有结果
```

### 9.3 工具结果预算

工具结果受 `toolResultBudget` 限制，过大的结果会被截断或替换为摘要，防止上下文膨胀。

---

## 架构总结

```mermaid
graph TB
    subgraph "用户层"
        CLI["CLI / SDK / REPL"]
    end
    
    subgraph "控制层"
        QE["QueryEngine"]
        Query["query() 循环"]
    end
    
    subgraph "Agent 编排层"
        AT["AgentTool"]
        RA["runAgent()"]
        Fork["Fork Subagent"]
        Coord["Coordinator Mode"]
    end
    
    subgraph "工具执行层"
        TO["toolOrchestration"]
        STE["StreamingToolExecutor"]
        TE["toolExecution"]
    end
    
    subgraph "上下文管理层"
        MC["Micro-Compact"]
        AC["Auto-Compact"]
        SM["Session Memory"]
        CC["Context Collapse"]
    end
    
    subgraph "基础设施层"
        API["Anthropic API"]
        MCP["MCP Servers"]
        Hooks["Hook System"]
        Perms["Permission System"]
    end
    
    CLI --> QE --> Query
    Query --> TO & STE
    TO & STE --> TE
    TE --> AT --> RA --> Query
    AT --> Fork --> RA
    Query --> MC & AC & SM & CC
    TE --> Hooks & Perms
    Query --> API
    TE --> MCP
```

Claude Code 的架构核心是一个**递归的、状态机驱动的 agentic 循环**，通过 `query()` 函数实现。Agent 编排通过 `AgentTool → runAgent() → query()` 的递归调用链实现层级化多 Agent 协作。四层上下文压缩策略确保长会话的可持续性，而精细的权限系统和 Hook 机制提供了安全性和可扩展性。
