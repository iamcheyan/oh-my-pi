# 模型系统

omp 模型系统管理模型发现、基于角色的选择、思维链等级、每轮自动分类以及模型切换（prewalk、plan mode、carousel）。

---

## 1. 模型发现

模型通过四个渠道进入系统：

| 来源 | 方式 | 配置 |
|--------|-----|------|
| 内置目录 | `packages/catalog/src/models.json`（由 `generate-models.ts` 生成） | 切勿直接编辑；在 provider 描述符/resolver 中修复源头 |
| 运行时发现 | Provider OAuth 流程、扩展 `registerProvider`、动态模型获取 | `providers.*` 设置（maxInFlightRequests、流超时） |
| 自定义模型 | 配置根目录下的 `models.yml`/`models.yaml` | 定义新模型或补丁（baseUrl、headers、compat、apiKey） |
| 覆盖 | `models.yml` 的 `modelOverrides` 部分 | 按 provider+id 键补丁内置模型字段 |

**过滤与排序：**
- `enabledModels` — 模型选择器白名单
- `disabledProviders` — provider ID 黑名单
- `modelProviderOrder` — 首选 provider 排序顺序

`ModelRegistry`（`model-registry.ts`）整合所有来源，按 `(provider, id)` 去重，解析 API 密钥，并暴露 `.getAvailable()` 供解析使用。

---

## 2. 模型角色

内置角色 — 每个角色映射到一个模型选择器字符串，延迟解析。

| 角色 | 标签 | 显示名 | 用途 | 隐藏 |
|------|------|--------|------|------|
| `default` | DEFAULT | 默认 | 通用会话模型 | |
| `smol` | SMOL | 快速 | 快速/廉价模型（prewalk 目标、auto-thinking 分类器） | |
| `slow` | SLOW | 思考 | 慢速/强大模型（advisor 别名） | |
| `vision` | VISION | 视觉 | 视觉模型 | |
| `plan` | PLAN | 架构 | 计划模式的角色（进入/退出时切换） | |
| `designer` | DESIGNER | 设计师 | UI/视觉设计 | |
| `commit` | COMMIT | 提交 | 提交信息生成 | |
| `tiny` | TINY | 微型 | 设备端模型（标题生成、记忆、意外停止） | ✓ |
| `task` | TASK | 子任务 | 子代理执行 | ✓ |
| `advisor` | ADVISOR | 顾问 | 后台监控代理 | |

角色在 `modelRoles` 设置记录中配置 — 一个 `Record<string, string>`，将角色名称映射到模型选择器（例如 `"anthropic/claude-sonnet-4"` 或 `@smol` 或 `gpt-5*`）。

### 语法

- **选择器格式**：`provider/model-id`、`*` 通配符模式（`gpt-5*`、`gemini-*`）或 `@role` 别名
- **别名前缀**：`@rolename`（规范）或 `pi/rolename`（旧版）
- **默认别名**：`@*` / `*` 解析为 `default`
- **思维后缀**：`model:high`、`@smol:auto`、`@plan:off`

### 优先级链

当角色没有明确分配时，解析会落到 `priority.json`。内置链：

- **smol**：`cerebras/zai-glm-4.7` → `cerebras/zai-glm-4.6` → ... → `haiku` → `flash` → `mini`
- **slow**：`openai-codex/gpt-5.5` → ... → `opus-4.8` → ... → `pro`
- **designer**：`google-gemini-cli/gemini-3.1-pro` → ... → `gemini-3.5-flash`

**别名**：`advisor` → `slow`，`tiny` → `smol`。`smol`/`slow`/`designer` 在自己的链之前继承 `default`。

### 自定义角色

可以通过向 `modelRoles`、`cycleOrder` 或 `modelTags` 添加条目来创建超出内置集合的角色。UI 通过 `getKnownRoleIds()` 发现它们。

---

## 3. 模型解析

解析逻辑位于 `model-resolver.ts`。核心函数：`resolveModelRoleValue(roleValue, availableModels, opts)`。

```
角色字符串 → 展开角色别名 (@role) → 拆分思维后缀 (:level) →
解析配置的模式 → 在可用模型中 matchModel()
```

**matchModel** 按顺序尝试：
1. 精确模型 ID 匹配
2. 带 provider 前缀的匹配（`provider/id`）
3. 针对目录的通配符模式匹配
4. OpenRouter 去除日期的后备 ID
5. 上游路由（聚合器上的 `@upstream` 后缀）

**解析上下文**（`ModelPreferenceContext`）：
- `modelProviderOrder` — 首选排序
- `modelTags` — 元数据覆盖
- 存储中的使用频率（最近使用的模型排名更高）

### CLI 解析

`resolveCliModel()` 处理 `--model` / `--provider` 标志：
1. 精确 `provider/id` 匹配
2. 角色别名（`--model @smol`）
3. 限定 provider 的精确匹配
4. 针对过滤后候选的模式匹配

`findInitialModel()` 确定启动模型优先级：
1. `--provider` + `--model` CLI 参数
2. 第一个作用域模型（`--models` 标志）
3. 设置中保存的默认值（会话恢复）
4. 第一个有有效 API 密钥的可用模型

---

## 4. 模型存储

`modelRoleStorage` 设置控制持久化：

- **`"global"`**（默认）：角色分配保存到活动的配置文件
- **`"project"`**：角色分配保存到项目目录下的 `.omp/config.yml`；未分配的角色回退到全局默认值

设置层（从高到低优先级）：运行时覆盖 → 配置覆盖层 → 项目层 → 全局层 → 内置默认值。

`getModelRoleProvenance()` 返回角色值所在的层。

---

## 5. 模型切换

### TUI 模型轮换

通过 `Alt+P`（模型选择器）或 `Ctrl+P`（下一个循环）激活：

1. **作用域模型**（`--models` 标志）：`cycleScopedModel()` — 过滤到有 API 密钥的模型；按列表顺序循环，可回绕；应用作用域模型的思维等级（保留 auto）。
2. **角色模型循环**（`cycleRoleModels()`）：`getRoleModelCycle()` 将每个配置的角色解析为其模型，通过匹配最后变更的角色或模型身份查找当前位置，使用 `applyRoleModel()` 在解析的条目中前后循环。
3. **平面可用模型**（`cycleAvailableModel()`）：通过 `registry.getAvailable()` 的纯线性循环，重新应用思维等级。

### 模型选择器（`Alt+P` 浮层）

紧凑的底部固定浮层，支持模糊搜索、`@` 前缀的快速角色选择，仅影响会话（不持久化角色分配）。

### /models 中心

全屏备用屏幕模型浏览器，包含：
- 侧边栏：最近使用、角色管理、按 provider 的作用域
- 角色管理视图：为角色分配模型，配置回退链
- 模型详情：费用、上下文窗口、速度、版本

### 计划模式模型切换

计划模式驱动活动会话模型从 `plan` 角色切换：

1. **进入**（`#applyPlanModeModel`）：解析 `plan` 角色，保存计划前模型状态，切换到计划模型（如果正在流式传输则延迟）。
2. **计划中角色变更**（`#reapplyPlanModeModelOnRoleChange`）：当设置发生变化且计划模式激活时重新解析 `plan` 角色。
3. **退出**：恢复计划前模型和思维等级。

`resolvePlanModelTransition()` 决定动作：
- `none` — 已在计划模型上且思维等级无变化
- `thinking` — 同一模型，仅更新思维等级
- `apply` — 切换到新模型（如果流式中则标记为延迟）

---

## 6. Prewalk

从起始模型到快速/廉价目标（默认 `@smol`）的单向模型切换。

**流程：**
1. 会话在主（强）模型上启动。
2. Prewalk 注入计划提示：要求强模型编写计划并开始。
3. 一旦代理调用 `todo` + 然后 `edit`/`write`/`lsp rename`/`xd://`，prewalk 触发：
   - 从上下文中擦除计划提示
   - `setModelTemporary(target, ephemeral: true)` — 切换到目标模型
   - 注入清单 steer，要求目标实现计划
4. 切换后，目标模型运行直到终端 yield 或新会话。

**配置：**
- `prewalk.enabled` — 全局开关（默认 false）
- `--prewalk` / `--no-prewalk` — 会话级覆盖
- `--prewalk-into <model>` — 覆盖目标模型
- `task.prewalk` — 为捆绑的 task 子代理启用
- Agent 前言 `prewalk: true/false`

Prewalk 是一次性的：一旦触发，`#prewalk` 被清除。

Prewalk 也为 PlanYolo 提供支持：自动批准计划提案 → 切换到目标 → 实现（交互式计划模式"批准并执行"的无头等效）。

---

## 7. 思维链

### 等级

| 等级 | 预算（默认） | 描述 |
|-------|-------------|------|
| `off` | — | 无推理（如果支持则禁用） |
| `low` | 2048 | 轻量 |
| `medium` | 8192 | 默认平衡 |
| `high` | 16384 | 深入 |
| `xhigh` | 32768 | 深度 |
| `max` | 32768 | 最大 |

预算可通过 `thinkingBudgets.*` 设置配置。

### `auto` 思维

每轮难度分类。在每个用户轮次，分类器模型读取提示并选择 `low|medium|high|xhigh`。

**流程：**
1. 会话配置了 `defaultThinkingLevel: auto`
2. 显示临时等级：模型的 `defaultLevel`（上限为 XHigh），否则为 High。
3. 在第一个 assistant 轮次前，`#applyAutoThinkingLevel` 运行：
   - **在线**（默认）：使用 `auto-thinking-difficulty.md` 提示调用 smol/tiny 模型
   - **本地**：设备端记忆模型通过本地推理分类
4. 保护措施：4 秒超时，失败时回退到临时等级
5. Auto 从不提供 `max` — 只有用户明确选择才能达到。
6. 非推理模型：auto 解析为 `undefined`（不发送 effort）。

**配置：**
- `defaultThinkingLevel: "auto"` — 启用 auto 模式
- `providers.autoThinkingModel` — 后端：`online`（默认）或本地模型键

### 模型选择器的思维后缀

模型选择器接受 `:level` 后缀：
- `anthropic/claude-sonnet-4:high`
- `@smol:auto`
- `@plan:off`

后缀覆盖该角色的默认思维。在 `splitThinkingSuffix()` 中解析 — 经过保护以避免误解读以 `:max` 结尾的模型 ID（例如 `glm-4.7:max`）。

### 界面设置

- `hideThinkingBlock` — 折叠记录中的思维块
- `proseOnlyThinking` — 从思维摘要中省略代码块（默认开启）
- `omitThinking` — 告知 provider 完全跳过思维摘要
- 循环守卫设置：检测推理循环、工具调用循环

---

## 8. 子代理与 Advisor

### 子代理（task、scout 等）

每个子代理类型通过 `resolveAgentModelPatterns()` 解析模型：
1. 代理特定的 `model` 前言
2. 代理类型角色（例如 `task`、`scout`）
3. 通用代理的 `@smol` 回退

`prewalk` 也可以在子代理上启用（`task.prewalk` 设置、代理级前言）。

### Advisor

后台代理，审查主对话并注入建议。属性：
- 从 `advisor` 角色解析（别名：`slow` 优先级链）
- 免疫轮次：可配置的轮数，在此期间 advisor 在用户或工具活动后保持静默
- 子代理级开关（`advisor.subagents`）
- 同步积压：缓冲的 advisor 消息分批投递

---

## 9. CLI 标志

| 标志 | 值 | 效果 |
|------|-------|------|
| `--model <model>` | 选择器 | 使用指定模型启动 |
| `--provider <name>` | provider ID | 将模型过滤到该 provider |
| `--smol <model>` | 选择器 | 设置 `@smol` 角色分配 |
| `--slow <model>` | 选择器 | 设置 `@slow` 角色分配 |
| `--plan <model>` | 选择器 | 设置 `@plan` 角色分配 |
| `--models <list>` | 逗号分隔的选择器 | 将模型循环限定到该列表 |
| `--thinking <level>` | `off`|`low`|`medium`|`high`|`xhigh`|`max`|`auto` | 默认思维等级 |
| `--prewalk` | 布尔 | 启用 prewalk |
| `--no-prewalk` | 布尔 | 禁用 prewalk |
| `--prewalk-into <model>` | 选择器 | Prewalk 目标模型 |
| `--plan-yolo` | 布尔 | 自动批准计划 → 在目标上实现 |
| `--plan-yolo-into <model>` | 选择器 | PlanYolo 目标模型 |

---

## 10. 架构图

```mermaid
flowchart LR
    subgraph 发现
        Catalog[models.json]
        Runtime[运行时发现]
        Custom[models.yml]
        Overrides[modelOverrides]
    end

    subgraph Registry[ModelRegistry]
        Available[getAvailable&#40;&#41;]
        KeyResolution[getApiKey&#40;&#41;]
    end

    subgraph Config[设置]
        ModelRoles[modelRoles]
        CycleOrder[cycleOrder]
        Enabled[enabledModels]
        ProviderOrder[modelProviderOrder]
    end

    subgraph Resolution[model-resolver.ts]
        ResolveRole[resolveModelRoleValue]
        ResolveCli[resolveCliModel]
        FindInit[findInitialModel]
        Match[matchModel]
    end

    subgraph Session[AgentSession]
        Cycle[cycleModel]
        Set[setModel]
        Thinking[setThinkingLevel]
        Auto[auto-thinking]
        Prewalk[prewalk]
        PlanMode[plan模式切换]
    end

    Catalog --> Registry
    Runtime --> Registry
    Custom --> Registry
    Overrides --> Registry

    Registry --> Available
    Config --> Resolution
    Available --> Resolution

    Resolution --> Session
    Session --> Cycle
    Session --> Set
    Session --> Thinking
    Session --> Auto
    Session --> Prewalk
    Session --> PlanMode
```

---

## 11. 关键文件

| 文件 | 用途 |
|------|------|
| `config/settings-schema.ts` | `modelRoles`、`defaultThinkingLevel`、`thinkingBudgets`、provider 设置的 schema |
| `config/settings.ts` | `setModelRole()`、`getModelRole()`、`getModelRoles()`、模型角色持久化和来源 |
| `config/model-roles.ts` | `ModelRole` 类型、角色元数据、`getKnownRoleIds()` |
| `config/model-resolver.ts` | `resolveModelRoleValue()`、`matchModel()`、优先级链、CLI 解析、`findInitialModel()` |
| `config/model-registry.ts` | `ModelRegistry` — 模型发现、合并、缓存、API 密钥解析 |
| `model-discovery.ts` | Provider 特定的发现逻辑 |
| `thinking.ts` | 等级解析、`auto` 临时等级、effort 限制、元数据 |
| `auto-thinking/classifier.ts` | 每轮难度分类（在线/本地后端） |
| `priority.json` | smol/slow/designer 回退优先级链 |
| `plan-mode/model-transition.ts` | 计划模式模型切换决策 |
| `session/agent-session.ts` | `cycleModel()`、`#advancePrewalk()`、`#applyAutoThinkingLevel()`、模型作用域 |
| `modes/interactive-mode.ts` | 计划模式模型进入/退出、延迟切换 |
| `modes/components/model-browser.ts` | 模型列表组件（排序、过滤、显示） |
| `modes/components/model-hub.ts` | 全屏 /models 中心（角色分配、回退链、provider 作用域） |
| `modes/components/model-picker.ts` | 紧凑的 Alt+P 浮层，用于仅影响会话的切换 |
| `prompts/system/auto-thinking-difficulty.md` | Auto-thinking 分类器系统提示词 |
