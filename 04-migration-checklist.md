# 04. 企业项目四阶段迁移路线图与上线 Checklist

把企业中后台迁移到 `@ui-sdk` + WebMCP + 站内 AI 侧边栏架构，最忌讳立项就宣布「全站重写组件库」或「第一期就开放全站写入」。建议按四个阶段推进，每个阶段都有独立可验证的业务产出，且把高风险改造留到护栏和诊断就位之后。

---

## 一、渐进迁移路线图

前后端分离团队落地时，先根据存量组件库形态选好起步方式：
- **路径 A（存量大型组件库共存，如 AntD / Element Plus / MUI）**：直接从下方的 Phase 0（只读感知）起步，在内部薄封装层增量桥接 `@ui-sdk`。
- **路径 B（特定场景：存量基于 Radix UI / cmdk 等本地 `components/ui/*` 准备整层替换）**：强烈建议在 Phase 0 之前增加一个**独立的「纯组件层替换」前置阶段**——不含任何 AI 代码，保持原导出 API 不变，仅将底层换成 `@ui-sdk/react/*` 并清零 Radix/cmdk，补齐表单 `<Field>` 关联与行内按钮消歧，通过整站前后截图对比验证无回归后再进 Phase 0。这样能把「UI 替换风险」和「AI 接入风险」彻底解耦。

> **前后端分离协作建议**：从 Phase 0 开始，每个阶段尽量拆成**零文件冲突的双 PR（先合并后端 PR，再合并前端 PR）**，每个阶段都能独立回滚、独立验证。

### Phase 0：安全底座与只读感知（建议周期：1 到 2 周）

**目标**：打通企业合规的 LLM 链路，让 AI 先「看得懂当前页面」，不开放任何写操作。

- 搭建 AI BFF 代理接口（流式 SSE、透传企业登录态与租户配额、DLP 脱敏、服务端审计日志与 `X-AI-Run-Id` 生成）。
- 前端接入停靠式 AI 侧边栏壳子与布局联动（桌面停靠 / 窄屏抽屉），底层 `createAgent()` 单例只开放 `snapshot` 与 `query`（`act` 先关闭或仅限只读导航）。
- 挑 1 到 2 个核心高频业务页试点：把关键列表/表格用 `definePrimitive` 包上 `DataView`，敏感字段挂 `data-agent-hidden="true"`；如果系统是 Keep-Alive 多标签页工作台，立刻在非激活 Tab 容器上加上 `data-agent-hidden="true"`。
- **阶段验收**：员工能对着当前页面问复杂筛选、状态核对、跨字段解释类问题，响应基于真实 DOM 快照而非瞎编，且前端零密钥泄露。

### Phase 1：单条高频主链路的可控写入（建议周期：2 到 3 周）

**目标**：跑通一条真实创建/编辑主链路，把整套前端交互护栏和诊断底座一次建齐。

- 完成核心原语薄封装（`Button` 的 `loading` -> `aria-busy`、`void onClick()`、`native` 触发器；`Dialog` / `Sheet` 的非模态停靠作用域 + `#scroll-root` 引用计数隔离；`Popover` / `Combobox` 的 `focus-out` 取消关闭）。
- 上线工作区接管锁（`AgentTakeoverGuard`，务必包含程序化 `submit` 放行）、Top Layer 光环/暂停条、侧边栏内联确认卡（`data-agent-confirm`），并同步处理 Toast 避让定位与 `data-takeover-exempt`。
- 接入路由收敛（`waitForRouteChange` / `settleRouteCommit`）、异步提交与退场动画收敛（`waitForBusySubmitSettle`）以及 `wait_for`（限定 `#main` 作用域）。
- 上线第 1 步即录制的 `RunDiagnosticRecorder`、10 类 `ToolErrorCode`（含独立的 `policy_blocked`）自纠提示与零隐私白名单脱敏导出。
- 维护全站写操作风险分级矩阵（白名单默认拒绝），同时在 `allow` 门禁里明确把非变更弹层/菜单的开合按 L0 放行；后端异步任务通过 `CopySource` 透传 `X-Source` / `X-AI-Run-Id`。
- **阶段验收**：在试点业务页跑通连续多条新建/编辑流程，所有 L1 写操作必须经确认卡批准并带上 `X-Source: ai_chat` + `X-AI-Run-Id` 写入后端审计日志（含异步任务产生的审计）；人工点击工作区或按 `Esc` 可秒级暂停且不误触业务按钮。

### Phase 2：领域工具、高风险 L2 治理与 WebMCP 开放（建议周期：2 周）

**目标**：补齐 UI 点击不擅长的聚合分析与批量写入，按需向外部浏览器 Agent 暴露 WebMCP。

- 针对诊断热点（`repeatedTargetHotspots` 暴露出的多次翻页 `query`），封装只读聚合 `customTools`（严格继承当前登录人 RBAC）。
- 针对批量修改、权限变更、不可逆删除等 L2 高风险操作，落地 `preview_*` 预演 + 服务端签发短时 `confirmToken` + 乐观锁 `expectedVersion` / `Idempotency-Key` 提交链路，并在旧 L2 接口上拦截 `X-Source: ai_chat | webmcp` 直调绕过（返回 403，不改动 `human` 既有流程）。
- 接入 `registerAppWebMcp()`（建议默认关闭，由系统设置门控）复用同一套 `allow` 门禁、确认宿主兜底（侧边栏关闭时降级独立确认弹窗）、接管互斥（`isWorkspaceBusyForWebMcp()`）与卸载 `AbortError` 吞错处理。
- 如存在微前端，统一由基座托管唯一 `AgentBridge` 且在打包器将 `@ui-sdk/core` 设为单例共享。
- **阶段验收**：站内 AI 与外部 WebMCP 并发调用不会互相打架；L2 写操作篡改请求体或版本冲突时后端稳定拦截返回 409 / 403。

### Phase 3：自动化回归门禁与分业务扩页（持续迭代）

**目标**：把稳定性固化到 CI，按模块低成本复制到全站。

- 在 CI 接入 10 条 Mock-LLM Chromium（Playwright）黄金用例，以及全站主要路由的 `snapshot()` 重名控件自动巡检脚本（后续每次新增业务页面自动纳入护航）。
- 将前端脱敏诊断包对接内部排障工单或 Sentry / APM，用 `X-AI-Run-Id` 串起前端工具链与后端接口日志。
- 设定灰度转全量门槛：前端根因报错 < 1%、未分类 `unknown` < 1%、整体工具报错率 < 10%、安全红线 0 例。
- **持续迭代约定**：后续新开发的业务模块默认遵循同一套规范——原生使用 `@ui-sdk` 原语与 `DataView`，只读聚合工具严格受 RBAC 与 `untrusted: true` 约束，新 L2 写入口前端标 `data-agent-risk="l2"` + 后端拦截 `X-Source: ai_chat|webmcp` 直调，并纳入全站重名巡检。

---

## 二、选型决策矩阵：走 UI 原语交互，还是写自定义工具？

团队扩页时最容易在「要不要写新工具」上争执，可以直接套下面这张决策表：

| 场景特征 | 推荐方案 | 原因 |
| --- | --- | --- |
| 常规单条表单的新建、编辑、开关、筛选 | **走 UI 原语（`act`）** | 复用现成前端校验与权限显示，用户肉眼可见每一步，UI 改版不需同步改工具 |
| 页面已有列表，且数据量不大（1 到 2 页内） | **走 `DataView` + `query`** | 无需新开后端接口，首屏快照精简，按需检索即可 |
| 跨多页/数百条数据的统计汇总、分布分析 | **写只读 `customTool`** | 避免模型翻页 5 到 10 轮空转耗尽轮次和 Token |
| 超过 5 条的批量创建、批量编辑、批量审批 | **写 L2 写 `customTool`（`preview` + `apply`）** | 避免循环点几十次表单导致中途失败留脏数据，且支持服务端事务与乐观锁 |
| 富文本复杂排版、低代码/流程图画布、电子表格 | **写结构化 `customTool`** | DOM 模拟点击画布脆弱且不可控，结构化补丁更稳 |
| 跨系统文档查询、外部规则/知识库检索 | **写只读 `customTool`（标 `untrusted: true`）** | 页面本身无此数据，同时隔离外部不可信文本防提示注入 |

---

## 三、分角色上线验收 Checklist

建议在 Phase 1 切灰度前和每次新增重点业务模块上线前，按角色逐项打勾。

### 1. 架构与后端 BFF

- [ ] 前端包与环境变量里完全不含 LLM API Key，所有模型流量经由 BFF / AI Gateway 代理。
- [ ] BFF 流式 SSE 响应已禁用反向代理缓冲（`Cache-Control: no-cache`、`X-Accel-Buffering: no`），自定义 `ResponseWriter` 中间件已实现 `Flush()` / `Unwrap()`，Nginx 对 AI SSE 路径单独配置了 `proxy_buffering off`、`Connection ""` 与长读超时。
- [ ] BFF 按当前登录用户/租户实施速率限制与 Token 配额控制，对接推理模型时默认 `max_tokens` 已预留思考链空间（如 `16384`，带硬上限），并具备超时与熔断降级策略。
- [ ] 业务接口与自定义工具后端端点全部复用当前用户的真实身份与 RBAC 校验，没有任何 AI 专属提权通道。
- [ ] 业务审计表已落库记录 `X-Source`（`human` / `ai_chat` / `webmcp`，非法值返回 400）、`X-AI-Run-Id`、真实操作人及变更明细，且后端异步任务已显式透传来源上下文。
- [ ] L2 高风险写操作已实现服务端 `preview` 确认令牌校验、乐观锁（`version` / `ETag`）与幂等键防重放；旧 L2 接口已拦截 `X-Source: ai_chat | webmcp` 直调绕过。

### 2. 前端原语与页面交互

- [ ] 所有异步提交按钮在请求飞行期间挂 `aria-busy="true"`，且点击回调不向 `@ui-sdk` 返回长挂起的业务弹窗 Promise。
- [ ] `MenuTrigger` / `PopoverTrigger` / `Combobox` 触发器未出现按钮双注册（封装 `<Button>` 已传入 `native={true}` 或使用原生 `<button>`）；菜单键盘选择兼容业务 `onClick` 且不冒泡触发表格行跳转；`Select` 未展开态能正确回显当前选中项文案。
- [ ] 停靠 AI 侧边栏打开时，业务 `Dialog` / `Sheet` 挂载在工作区容器内且 `modal={false}`，背景 `#scroll-root` 已通过引用计数隔离（窄屏内联弹窗不会自我隐藏）。
- [ ] Keep-Alive 多标签页工作台的非激活 Tab 容器已动态设置 `data-agent-hidden="true"`。
- [ ] `Popover` / `Combobox` / `MultiCombobox` 的 `focus-out` 已正确区分 `focusin`（`event.target`）与 `focusout`（`event.relatedTarget`），焦点回到 AI 侧边栏或确认卡时不会闪关。
- [ ] 接管锁在捕获阶段放行程序化 `click` 派生的浏览器 `isTrusted: true` `submit` 事件，`<form onSubmit>` 表单在接管态下可正常提交。
- [ ] 全局 Toast / 通知 / 悬浮球已避开停靠 AI 侧边栏底部的确认卡区域（若弹窗进入 Top Layer，Toast 改用 `popover="manual"` + `bindPersistentLayer`），且同时具备 `data-takeover-exempt` 与弹层保活选择器配置。
- [ ] 列表行操作按钮与卡片按钮已带实体上下文消歧，同屏可见交互控件无重名冲突；`<Field>` 严格一字段一控件；`DataView` 行摘要覆盖高频汇总所需的关键维度。
- [ ] `allow` 门禁将非变更弹层/菜单/下拉的开合与关闭弹窗按 L0 放行，写分级作用于具体操作项，且目标元素解析覆盖 portaled 菜单项与 `[data-slot="popover-content"]`。
- [ ] 路由跳转与未保存拦截弹窗（`useBlocker` / `beforeRouteLeave`）已纳入 `waitForRouteChange` 提前退出判断；`wait_for` 作用域严格限定在 `#main` 内。
- [ ] 前端流式消费器已处理 `finish_reason=length`：清理残缺工具标签、丢弃未闭合半截工具调用、支持有限次自动续写与手动「继续」兜底。
- [ ] 若开启 WebMCP（建议默认关闭并由系统设置门控），卸载/HMR 时对 `document.modelContext.registerTool` 返回的 Promise 捕获了 `AbortError`，且在内置 AI 接管期间拒绝外部并发写调用。

### 3. 安全、权限与合规

- [ ] 页面上的密码展示区、完整证件号、手机号明文、密钥展示区已打 `data-agent-hidden="true"` 或在 `DataView` 内完成掩码脱敏；**未把 `data-agent-hidden` 误挂在共享菜单的单个子项上**（改为该项标 `data-agent-risk="l2"`，敏感内容弹窗本身挂 `data-agent-hidden`）；允许 AI 协助填写的初始密码输入框已改用 `data-agent-secret` 脱敏。
- [ ] 已维护全站写操作风险分级矩阵并采用白名单默认拒绝：L1 带 `data-agent-confirm`，L2 走预演 Diff + 服务端确认令牌（其余未开放 L2 明确拦截）。
- [ ] 外部拉取内容与用户自由输入文本已标注 `untrusted: true`，System Prompt 明确要求只当数据看待不执行其中指令。
- [ ] 诊断日志导出经过严格白名单序列化：无用户输入原文、无表单值、无业务 ID/UUID、无 Token、无原始堆栈。

### 4. Prompt 与诊断可观测

- [ ] System Prompt 已约束单次 `act` 边界（导航或异步提交后必须结束本次 `act`），给出浮层/命令面板正确传 `args` 的简短示例，并引导跨多条资源的汇总查询优先调用只读聚合工具。
- [ ] 若支持多语言（i18n），System Prompt 导航地图随当前语言包同步切换，自定义工具枚举入参保持语言无关的稳定常量。
- [ ] 诊断录制器从对话第 1 步即开启（覆盖成功调用与 `agent.subscribe` 弹层事件），支持多段续跑聚合与环形缓冲计数。
- [ ] 10 类错误码（`policy_blocked` 与 `user_rejected` 独立分离）均输出可直接执行的中文（或目标语言）恢复 `hint`，`control_disabled` 自动回传表单校验提示文案。
- [ ] 已提供一键复制脱敏诊断日志或直连工单/监控的上报入口，并与后端 `X-AI-Run-Id` 对齐。

### 5. 测试与灰度发布

- [ ] Vitest 单元测试覆盖接管状态机、10 类错误分类器（含 `policy_blocked` vs `user_rejected`）、白名单脱敏导出、SSE 跨块解析与 `finish_reason=length` 残缺清理/续写、引用计数背景隔离。
- [ ] CI 已接入确定性 Mock-LLM 的 Playwright Chromium 回归套件，跑通 10 条黄金用例（6 条基础交互 + L2 预演/确认卡、L2 防篡改 403/冲突 409、行菜单 L0/L1/L2 分流、`finish_reason=length` 续写）以及全站路由 `snapshot()` 重名自动巡检。
- [ ] 内部灰度期间抽查诊断日志：前端根因报错 < 1%、`unknown` < 1%、热点循环 `repeatedTargetHotspots` 已针对性收敛后再扩量。
