# 03. 可观测性、诊断闭环与浏览器回归测试

很多团队做 AI 操作界面时，遇到执行不稳定就凭感觉改 Prompt 或换更贵的模型。ProxyManager 的实际经验证明，这通常是效率最低的做法：你不知道那次失败到底是模型理解错了、控件重名了、弹层在上一轮偷偷关了，还是提交接口还没返回。

把报错率从 20% 压到 8.5%、并把前端根因打到 0，靠的不是盲猜，而是先搭了一套「结构化诊断采集 + 零隐私脱敏导出 + 确定性 Chromium 回归测试」的闭环。

---

## 一、为什么只看聊天记录查不出 UI Agent 的根因

在 UI Agent 场景里，**真正出事的动作，往往是一次返回 `ok: true` 的前置调用**。

典型例子是上一篇的坑 2 和坑 5：
- 第 11 轮调用 `act` 打开一个 Combobox，返回 `ok: true`，但在 `act` 结束归还焦点回 AI 输入框的那一瞬间，Combobox 悄悄触发 `focus-out` 关掉了；
- 第 12 轮模型去选选项时，只看到一行报错 `component_missing` 或 `overlay_closed`。

如果只记录报错那一轮的上下文，你根本看不出这个弹层是在第 11 轮「返回前就关了」，还是在第 11 轮和第 12 轮之间被用户或焦点归还关掉的，甚至不知道它曾经打开过。

因此诊断录制器（`RunDiagnosticRecorder`）的第一条铁律是：**从对话第 1 步就开始记录所有调用（无论成败），并且全程订阅 `agent.subscribe` 的弹层状态变化。**

---

## 二、结构化诊断体系的 5 个核心设计

### 1. 每一次工具调用记清「前后快照与弹层漂移」

每次工具调用（`snapshot`、`query`、`act`、自定义工具）前后，录制器只采轻量的结构化状态，不存整棵大 DOM：

- **调用定位**：`segment`（第几段续跑）、`round`（轮次）、`tool`、`status`、`tsOffsetMs`、`durationMs`。
- **路径与焦点迁移**：`routeBefore` -> `routeAfter`、`focusBefore` -> `focusAfter`（归类为 `assistant` / `takeover_bar` / `overlay` / `sidebar` / `main` / `other` / `none` 七个区域）。
- **步骤与结果计数**：`stepCount`、`completedSteps`、`failedStepIndex`、`changesCount`、`appearedCount`、`goneCount`、`navigated`、`navigationPending`。
- **弹层漂移证据（定位闪关的核心）**：
  - `overlaysBefore` / `overlaysAfter`：调用前后处于打开态的弹层列表；
  - `closedSincePrevCall`：上一次调用结束到本次调用开始之间，悄悄关闭的弹层（抓焦点归还闪关、接口异步关闭）；
  - `closedBeforeReturn`：本次调用内部打开又关掉的弹层。
- **审批等待与真实执行耗时拆分（`confirmWaitMs` vs `execDurationMs`）**：生产环境中操作员收到 L1/L2 确认卡后，往往要花 15 到 30 秒阅读 Diff 或滚屏核对原表数据。如果只记总耗时 `durationMs`，这 20 多秒人工审阅在日志里看起来就像一次严重的前端卡死或接口超时。实战必须在 `requestAgentConfirm` 挂起期间独立累加 `confirmWaitMs`，落盘时计算 `execDurationMs = Math.max(0, durationMs - confirmWaitMs)`，一眼拆开「等人的时间」与「真正 DOM/API 执行及收敛的时间」。
- **多步合批明细与单次调用内弹窗开闭计数**：模型常在单次 `act` 内合并「点新建开窗 -> 填多个字段 -> 点保存自动关窗」（`stepCount > 1`，且调用首尾 `overlaysBefore` 与 `overlaysAfter` 均为空）。仅记单步 `action` 或只对比首尾快照差集，既会丢掉中间动作特征，也会漏计这次弹窗生命周期。应在每条记录中同步采集白名单过滤后的动作序列 `actions[]`、稳定目标别名序列 `targetAliases[]`，并结合执行后收敛前中间快照（`midSnap`）与 `steps[].appeared / gone / changes` 统计单次调用内弹层开闭次数（`intraOverlayOpenedCount` / `intraOverlayClosedCount`），一并计入 `overlayTransitions`。

另外单独挂一条 `overlayTransitions` 时间线，直接监听 `agent.subscribe` 里的弹层 `open: true / false` 事件。有了这两组数据，任何弹层闪关都能一眼精确到毫秒级原因。

### 2. 对话级多段续跑聚合与环形缓冲

复杂业务流程经常跑满单次轮次上限（ProxyManager 中 `MAX_ROUNDS = 40`），用户点「继续」后会接着跑第 2 段、第 3 段。如果每次点继续就清空上一轮诊断日志，最关键的前半程上下文就丢了。

ProxyManager 的做法是按**整场会话**累积诊断：
- `segments[]` 数组记录每一段的 `index`、`trigger`（`message` | `continue`）、`initialRoute`、`totalCalls`、`errorCalls` 和结束原因 `endReason`（`done` | `cap` | `interrupted` | `error`）；
- 为防长时间对话把浏览器内存撑爆，设置环形上限：`MAX_CALL_RECORDS = 200`、`MAX_OVERLAY_EVENTS = 200`、`MAX_SEGMENTS = 20`，同时单独保留累计计数器（`totalRecordedCalls`、`totalErrorCalls`、`totalErrorCounts`、`droppedCalls`），确保即使早期明细被滚出窗口，整场会话的真实总数与错误分布依然准确。

### 3. 10 类错误归因 + 「把修复方法直接写进 tool error」

不要把底层英文异常原文直接甩给模型，也不要全归为一句「操作失败」。建议把前端工具报错收口为 10 类 `ToolErrorCode`（在最初 9 类基础上，将「策略门禁拦截」从 `user_rejected` 中独立拆出）：

| 错误码 | 含义 | 典型触发原因 | 注入给模型的自纠 `hint` 策略 |
| --- | --- | --- | --- |
| `component_missing` | 组件缺失 | 控件尚未渲染、页签未切、ref 拼错 | 提示先 `snapshot` 确认当前可见控件或查 `loading` |
| `label_ambiguous` | 标签歧义 | 多个可见控件同名 | 提示页面存在重名，建议用 `ref` 或更具体的上下文 |
| `option_as_component` | 把选项当组件 | 把菜单项、弹窗按钮、命令项当顶层组件按 | 反查当前打开的浮层，直接给出正确的 JSON 重写步骤 |
| `overlay_closed` | 观察到弹层关闭 | 弹层在操作前已关闭 | 说明目标弹层已关闭，需重新打开或 `snapshot` 核对 |
| `overlay_blocked` | 被弹层隔离 | 试图点击处于 `data-agent-hidden` 的背景区 | 报出当前打开的弹窗名，提示先完成/关闭弹窗或确认提交是否已结束 |
| `control_disabled` | 控件已禁用 | 按钮禁用（表单校验未过或正在 `aria-busy`） | 自动抓取 DOM 里的校验错误信息（`aria-invalid` 等）塞进 `hint` |
| `invalid_args` | 参数格式错误 | 步骤缺字段、动作名或参数类型不对 | 指明缺少的参数结构与合法动作名 |
| `policy_blocked` | 策略门禁拦截 | 触发未开放的 L2 高风险或未分级写操作 | 明确告知受安全策略限制（不是用户点取消），禁止换方式绕过，直接引导用户手动完成或改走授权的 `preview/apply` 工具 |
| `user_rejected` | 用户拒绝或中断 | 人工在确认卡点了拒绝，或触发暂停/中止 | 明确要求停止自动重试，直接向用户说明情况 |
| `unknown` | 未分类错误 | 新的未知错误形态 | 保留脱敏后的 `errorPattern`，方便研发在下一轮补充分类 |

**实战心得**：
1. `unknown` 的数量是诊断体系健康度的晴雨表。ProxyManager 第 2 轮给脱敏日志补上 `errorPattern` 后，一次把 10 个 `unknown` 全拆开，第 3 轮直接归零；
2. 独立出 `policy_blocked` 非常关键：一方面诊断面板能一眼区分「策略拦住的」和「用户不想做的」，另一方面要注意分类顺序——当用户人工拒绝一条 L2 确认卡时，拒绝文案里可能包含「高风险操作」字样，必须优先识别为用户拒绝（`user_rejected`），避免误判成 `policy_blocked`。

### 4. 轻量「为什么跑了这么多轮」空转与热点信号

有时候 AI 并没有大量报错，却莫名其妙跑了 30 多轮才做完一件小事。单靠错误计数看不出这种浪费，ProxyManager 加了两个极轻的信号：

- **`noEffect` 标记**：仅针对 `act` 调用判断。如果一次成功 `act` 既没有路由变化（`!navigated && !navigationPending`），又没有组件状态变化（`changesCount === 0`）、没有新元素出现（`appearedCount === 0`）、没有元素消失（`goneCount === 0`）、且不是在展开或关闭弹层，就标为 `noEffect: true`。
  - **去误报要点**：如果本次 `act` 里有步骤修改了文本输入框（`fill` / `setValue`），某些受控组件在原地改值时可能不触发结构增删，不要把合法输入误判成 `noEffect`；另外遇到 `navigated: true` 时也绝不能标 `noEffect`。
- **`repeatedTargetHotspots` 热点聚合**：汇总同一目标控件被反复调用（含反复翻页 `query` 或反复点击同一按钮）次数 >= 3 的前几名热点。在 ProxyManager 第 1 轮日志里，就是靠热点一眼抓出节点列表被连续 `query` 了 5 次，直接促成了 `get_node_catalog_summary` 工具。

### 5. 严格白名单、零隐私泄露的脱敏导出

在企业系统里，让业务用户复制诊断日志发给研发或自动上报监控平台时，**绝对不能泄露业务数据、客户姓名、订单号、输入文本、Token 或 URL 里的敏感 ID**。黑名单正则替换总有漏网之鱼，唯一稳妥的做法是**严格白名单序列化（`buildLatestDiagnosticReport`）**：

1. **绝不导出任何用户输入、对话正文、工具入参值、响应载荷或异常堆栈原文**；
2. **路由模板化（`scrubRouteTemplate`）**：把路径里的动态参数、UUID、数字 ID 统一折成占位符，例如 `/orders/ORD-20260401/items/42` -> `/orders/:id/items/:id`；
3. **会话级稳定别名**：控件 `ref` 和人类可读标签全部映射成导出文件内的稳定代号 `ref_1`、`label_1`、`label_2`。研发既看不到客户名称，又能精确判断「第 4 轮和第 7 轮点的是不是同一个控件」「第 9 轮是不是出现了重名」；
4. **未知报错骨架提取（`scrubErrorPattern`）**：对报错文本先剥掉引号内的具体控件名/用户输入、URL、长字符串和数字，只保留错误句式骨架（例如 `No button "<label>" in dialog`、`"<label>" isn't available to agents here`），既零隐私泄露又能定位底层源码；
5. **版本化契约与动作名严格白名单（`schemaVersion: 1`）**：顶层固定声明 `schemaVersion: 1`，工具名与动作名均通过静态白名单（`SAFE_TOOL_NAMES`、`SAFE_ACTIONS`）过滤，每条 `recentCalls` 完整输出脱敏后的 `stepCount`、`actions`、`targetAliases`（如 `target_1`）、`durationMs`、`confirmWaitMs` 与 `execDurationMs`，确保任何未登记的自定义字段或业务载荷都无法混入导出包。

**企业级对接建议**
ProxyManager 提供的是「复制本次诊断日志」按钮；企业项目可以在此基础上做好两件事：
- **入口位置放在 AI 助手面板顶部工具栏（`.ai-head`），不要塞进普通用户的「个人账户 / 系统设置」页**：生产实测表明，把「复制脱敏诊断日志」放在常规个人账户页既远离问题第一现场、污染普通账户设置职责，又迫使用户离开当前卡住的页面或弹窗。直接放在常驻右侧的 AI 面板头部工具栏里，哪怕当前业务子路由局部报错或正停在确认卡中间，操作员也能原地一键复制出当前会话的零 PII 诊断 JSON；
- 在 AI 面板顶部进一步集成「反馈问题」按钮，自动把这份 `schemaVersion: 1` 白名单 JSON 附加上 `X-AI-Run-Id` 推送到内部工单系统或 Sentry / Datadog；
- 后端 BFF 同时按 `X-AI-Run-Id` 关联模型耗时、Token 消耗和 HTTP 状态码，研发拿到一个 Run ID 就能拼出完整的前后端链路。

---

## 三、测试与回归体系：Vitest 守逻辑，Playwright 守真实浏览器

前面第 2 篇第 12 坑已经证明：光靠 jsdom 跑全绿，上线真实 Chrome 一样会在 `isTrusted`、Top Layer、退场动画和布局遮挡上翻车。企业团队落地这套架构，测试必须分层建设。

### 1. Vitest（jsdom）应该守什么

jsdom 的优势是毫秒级反馈，适合把纯逻辑和状态机锁死：
- **接管状态机**：`acquireTakeover` / `pauseTakeover` / `resumeTakeover` / `stopTakeover`、4 分钟自动超时、路由漂移标记 `routeDrifted`、WebMCP 并发互斥 `isWorkspaceBusyForWebMcp`。
- **错误分类器与自纠提示**：覆盖全部 10 类 `ToolErrorCode`（含 `policy_blocked` 与 `user_rejected` 边界区分），确保每类输入产出正确的分类和可执行 `hint`。
- **白名单脱敏导出器**：断言导出 JSON 里绝对不包含构造的敏感明文（Token、手机号、客户名、表单输入值、UUID），同时稳定保留热点计数与 `errorPattern`。
- **SSE 跨块解析与截断续写**：模拟 `\r\n` 被拆在两个 chunk、半截 JSON、多行 `data:`、`[DONE]` 中断，以及 `finish_reason=length` 时的残缺工具标签清理（`stripTruncatedToolMarkup`）、半截工具调用丢弃与自动续写轮次上限。
- **辅助纯函数**：`shouldCancelAssistantFocusOut`（分别 mock `focusin` 和 `focusout`）、`useIsolateBackgroundForAgent` 多层弹窗引用计数、`detectNavigationIntent` 各种路由规则。

### 2. Playwright（真实 Chromium）必须补的确定性 Mock-LLM 回归

不要在 CI 里连真实大模型跑 E2E：又贵、又慢、又因为模型随机性天天误报导致大家关掉检查。正确做法是**拦截 AI 请求接口，用确定性的 Mock SSE 脚本驱动真实前端代码在 Chromium 里完整跑一遍**。

做法很简单：
1. 用 Playwright 的 `page.route('**/api/ai/chat/stream', ...)`（或 ProxyManager 里的 `/chat/completions`）拦截模型请求，按轮次返回预录好的 SSE `tool_calls` 流；
2. 业务后端接口可以连测试环境，也可以用轻量内存 Mock Server 模拟真实网络延迟（例如刻意延迟 150ms 到 300ms 触发 `aria-busy="true"`，用来检验异步提交等待）；
3. 浏览器里跑的是 100% 真实的 React 页面、`@ui-sdk`、接管锁、焦点事件、Top Layer 和 CSS 退场动画。

### 3. 企业项目上线前必跑的 10 条 Chromium 黄金用例与全站重名巡检

前 6 条兜住最致命的前端交互与渲染事故，第 7 到 10 条兜住企业级治理与上线后的高频回归：

1. **接管锁下提交 `<form>` 表单**：开启 AI 运行态 -> Mock-LLM 填表并点 `<button type="submit">` -> 断言真实发出了 POST 请求且表单关闭（守坑 1）。
2. **停靠侧边栏 + 非模态弹窗 + 同名背景控件**：打开停靠 AI 面板 -> 背后编辑器和前面新建弹窗同时存在同名按钮 -> 断言 `#scroll-root` 挂上 `data-agent-hidden="true"` 且 `act` 零歧义命中弹窗内按钮（守坑 3）。
3. **异步提交 + 退场动画连续创建两条**：Mock 后端提交接口延迟 200ms -> 第 1 轮在同一次 `act` 里打开弹窗、填表并提交 -> 第 2 轮紧接着点背景页「新建」建第二条 -> 断言不触发 `overlay_blocked`（守坑 4、坑 5）。
4. **焦点归还下的 Popover / Combobox 跨轮操作**：第 1 轮打开 Combobox（焦点归还 AI 输入框）-> 第 2 轮选中候选项 -> 断言弹层没有闪关，值成功写入（守坑 2）。
5. **写操作确认卡 + Toast 通知并存**：触发一条带 `data-agent-confirm` 的写操作，同时弹出一条右下角 Toast -> 断言 Toast 边界框与确认卡边界框**不相交**，且人工点击 Toast 关闭按钮后，接管锁仍保持运行态而不进入 `paused`（守坑 9）。
6. **人工点击工作区 / 按 `Esc` 暂停与恢复**：AI 运行中途人工点击工作区按钮 -> 断言原业务按钮的 `onClick` 未被触发、接管态切为 `paused`、点击「停止」后一切恢复可交互。
7. **L2 预演与 Diff 确认卡**：触发 L2 高风险工具 -> 断言先调 `preview_*` 并在侧边栏渲染受影响条数与结构化 Diff -> 人工批准后才携带 `X-AI-Confirm-Token` 与 `Idempotency-Key` 调 `apply_*`。
8. **L2 服务端防篡改与并发冲突拦截**：模拟篡改 `confirmToken` / payload（断言返回 403）以及预演后目标数据版本号变更（断言返回 409 且零副作用）。
9. **表格行操作菜单的 L0 / L1 / L2 分流**：AI 展开行操作菜单（L0 放行，且不被单条敏感项 `data-agent-hidden` 连坐封杀）-> 点 L2 项报 `policy_blocked` -> 点 L1 项人工拒绝报 `user_rejected` -> 点 L0 导航项成功跳转（守坑 13、坑 14）。
10. **长度截断自动续写与残缺清理**：Mock-LLM 第 1 段返回 `finish_reason: "length"` 并带尾部残缺 `<` 或未闭合工具标签 -> 断言残缺工具未执行、孤立标签被清理、自动无缝续写拼接，达到轮次上限后展示手动「继续」按钮（守坑 15）。

**生产加固演进：5 条高韧性 UX 与会话归档黄金用例（完整套件扩展至 15 到 16 条）**

当项目进一步演进到全局浮空侧边栏、富文本 Markdown 报告与云端会话同步时，建议在上面 10 条核心用例基础上补齐下面 5 条生产实测黄金回归（加上 `snapshot-audit` 全站巡检共 15 到 16 条 Chromium E2E）：

11. **光标悬停 Markdown 宽表格 / 代码块的纵向滚轮链式传递**：构造纵向溢出的 `.ai-messages` 与横向溢出的多列 GFM 表格（`.ai-md-table-wrap`），将真实光标 `mouse.move` 到表格 `td` 单元格中心（确认 `elementFromPoint` 命中 `td`）并发出 `page.mouse.wheel(0, 220)` -> 断言外层 `.ai-messages.scrollTop > 0` 正常滚动，且滚到底部边界后继续拨动滚轮时底层 `window.scrollY === 0` 零穿透（守坑 17）。
12. **全周期接管提示常驻 + 主工作区滚轮暂停且不误拒待决确认卡**：挂起首轮 SSE 流断言 `standby` 阶段顶部接管胶囊立即显示；在 `standby` / `acting` 及 L1/L2 确认卡打开期间，将光标移至 `#scroll-root` 触发 `page.mouse.wheel(0, 400)` -> 断言 `window.scrollY === 0` 页面不误滚、接管态立即切为 `paused`，且正在打开的确认卡不被误拒，恢复或批准后流程继续完成（守坑 18）。
13. **跨懒加载/局部异常路由零闪烁不重挂 + 浮空贴边隐藏与钉住**：在 `.ai-sidebar` DOM 节点写入内存哨兵属性 `__persistSentinel = true`，跨多个懒加载或局部异常子路由往返跳转 -> 断言同一节点全程存活不重挂、主内容区宽度变化 `0px`；验证未钉住时打开 `5s` 空闲未移入或鼠标移出 `0.5s` 后自动收入右边缘浮标把手、点击顶部「钉住（Pin）」开关后常驻，且 `1280x800` 视口下运行态 `.takeover-bar` 与展开的 `.ai-panel` 几何边界零碰撞（守坑 19、坑 22）。
14. **工具执行中途手动停止自动闭合 `tool_calls` + 零文本「继续」恢复**：在多步工具调用执行或等待期间点击「停止」（或顶部「结束接管」）-> 断言 `finally` 自动为所有未完成 `tool_call_id` 合成 `{ ok: false, errorCode: "user_rejected", stopped: true }` 的 `role: "tool"` 闭合消息；随后点击内联或底栏「继续」按钮 -> 断言不注入任何用户文本气泡，直接从原生工具上下文恢复推理且不触发后端 `400` 错误（守坑 21）。
15. **用户级云端会话实时归档、刷新自动恢复与跨账号 `404` 隔离**：用户 A 连续完成两段对话并断言云端同步徽标就绪 -> 刷新页面后重新打开 AI 面板，断言自动恢复最近一场会话（含消息与可展开 `<details>` 工具卡片）并可在「历史对话」列表切换或单条删除；退出并登录用户 B 后，断言历史列表为空，且以用户 B 身份直接请求用户 A 的 `GET / PUT / DELETE /api/v1/ai/sessions/:id` 全部返回 `404 not_found`。

**强烈建议配套一条 CI 巡检：`snapshot-audit` 全站路由重名检测**
在 Playwright 里写一条独立脚本，自动遍历应用所有主要业务路由，在每个页面加载完成后调用 `@ui-sdk` 的 `agent.snapshot()`，断言同一可见作用域下**不存在任何重名可交互控件**。
- 落地收益极高：企业项目首轮接入就能顺手揪出肉眼容易忽略的隐藏重名控件；更重要的是，后续每新增一个业务页面都会自动受这条门禁保护，彻底杜绝新需求把 `label_ambiguous` 重新带回线上。

---

## 四、量化演进参考与企业 SLO 门禁

回到 ProxyManager 的三轮实测轨迹，可以给企业项目定一个务实的质量基线：

- **初期接入期（还没清掉前端坑）**：复杂多步任务工具报错率通常在 15% 到 25% 之间，大量集中在 `label_ambiguous`、`overlay_closed`、`option_as_component` 和异步提交竞态。
- **前置避坑后的基准表现**：在前后端分离企业项目里，如果开工时就按本手册一次性落地原语薄封装、接管锁、背景隔离与异步收敛，写入阶段隔离实测即可直接压到**前端根因报错 = 0、`unknown` = 0**。
- **稳定上线门禁（推荐设为灰度转全量门槛）**：
  - 核心 10 条黄金路径 + 全站路由重名巡检在 Chromium 确定性回归中 **100% 通过**；
  - 真实业务试用日志中，**前端根因报错（`label_ambiguous` + `overlay_closed` + `overlay_blocked` + `closedSincePrevCall`）低于 1%**；
  - 未分类报错 **`unknown` 占比低于 1%**（一旦冒头立刻按 `errorPattern` 归因补齐）；
  - 整体工具报错率压到 **10% 以内**（剩余部分主要应是合法的表单校验 `control_disabled`、策略拦截 `policy_blocked` 或用户主动拒绝 `user_rejected`）；
  - 安全红线 **0 容忍**：任何未经人工批准的 L1/L2 写操作、任何越权请求、任何诊断日志明文 PII 泄露均为 P0 阻断缺陷。
