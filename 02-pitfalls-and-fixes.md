# 02. 实战踩坑实录与根治方案（22 坑全记录）

这篇只写真实 Chromium 浏览器与前后端分离生产环境里撞出来、通过诊断日志和源码定位根治过的 22 个问题：其中坑 1 到坑 12 是 `@ui-sdk` + 停靠式 AI 侧边栏 + 接管锁 + 非模态弹窗的通用基础坑；坑 13 到坑 16 是前后端分离企业项目上线复测中进一步暴露出的门禁、推理模型和 BFF 流式坑；坑 17 到坑 22 是生产环境真实操作员脱敏诊断日志与全局浮空助手连续 5 轮发版迭代中揪出的滚轮死锁、接管生命周期、路由切换防闪、弹窗消歧、无文字续跑与响应式碰撞坑。

每条按「现象 -> 根因 -> 落地解法 -> 企业项目注意点」展开，方便直接拿去做代码评审和防回归。

---

## 坑 1：程序化点击 `<button type="submit">` 触发 `isTrusted: true` 的 `submit` 事件，被接管锁静默吞掉

**现象**
AI 打开新建弹窗、填完表单、点击提交按钮，工具调用返回 `ok: true`，页面上能看到点击波纹，但表单根本没有发请求，弹窗也没关闭。模型以为没点上，下一轮继续点，陷入死循环。更隐蔽的是，只用 `<Button onClick={save}>`（`type="button"`）的页面全正常，只有用 `<form onSubmit={...}>` 配 `<Button type="submit">` 的页面全军覆没。

**根因**
工作区接管锁（`AgentTakeoverGuard`）在 `document` 捕获阶段拦截 `event.isTrusted === true` 的用户输入，同时放行 `event.isTrusted === false` 的程序化事件（`@ui-sdk` 触发的 `button.click()`）。
按照 HTML 表单提交规范，当脚本调用 `<button type="submit">` 的 `.click()` 时，浏览器先派发一个 `isTrusted: false` 的 `click` 事件，随后由浏览器内核执行默认表单提交算法，派发一个 **`isTrusted: true` 的 `submit` 事件**。捕获阶段的 `submit` 监听器分不清这是人按回车提交还是 AI 点提交按钮派生的，于是把它当成人类操作静默 `preventDefault()` 拦截掉了。

**落地解法**
在捕获阶段的 `click` 监听器里检测：如果当前处于接管锁定态且收到一个 `isTrusted === false` 的 `click`，就点亮一个极短生命周期的标记 `programmaticSubmitAllowed = true`（并在 `setTimeout(..., 0)` 宏任务末尾自动复位）；紧随其后到达的 `submit` 事件只要发现该标记为真，立即消费并放行。

**企业项目注意点**
企业后台大量使用 Ant Design `Form`、React Hook Form、Formik，底部主按钮几乎清一色是 `htmlType="submit"`。如果你做了任何基于 `isTrusted` 的操作拦截层，必须在真实浏览器（非 jsdom）里针对 `<form onSubmit>` + `<button type="submit">` 写专门的回归用例。

---

## 坑 2：焦点归还 AI 输入框触发 `Popover` / `Combobox` / `MultiCombobox` 闪关

**现象**
AI 刚刚点开一个下拉选择框、多选 Combobox 或气泡弹出层（上一步返回 `ok: true`，且快照里明确出现弹层），但下一轮模型去选里面的选项时，工具直接报错 `overlay_closed`，弹层已经莫名其妙关了。

**根因**
为了不打断用户随时在侧边栏里打字或按快捷键，每次 `runAgentAct` 结束后，桥接层都会调用 `restoreAssistantFocusIfStolen()` 把焦点还原回 AI 面板的输入框。
对于 `Dialog` 和 `Sheet`，`@ui-sdk` 支持传 `persistentElements` 保活；但 `Popover`、`Combobox`、`MultiCombobox` 的实现没有 `persistentElements`，它们通过监听焦点离开来自动关闭（`details.reason === 'focus-out'`）。当焦点被还给 AI 面板时，它们就认为用户点到外面去了，立刻自毁。
更细的坑在于事件载体不同：
- `Popover` 走的是 `focusin` 事件，新焦点目标在 `event.target`；
- `Combobox` 和 `MultiCombobox` 走的是 `focusout` 事件，新焦点目标在 `event.relatedTarget`。

**落地解法**
封装统一的 `shouldCancelAssistantFocusOut(details, keepAssistantInteractive)`，在 `Popover`、`Combobox`、`MultiCombobox` 的 `onOpenChange` 中检查：当 `details.reason === 'focus-out'` 时，根据事件类型正确取出目标节点（`focusout` / `blur` 取 `event.relatedTarget`，其余取 `event.target`，兜底取 `document.activeElement`），如果目标落在 `[data-assistant-surface], [data-takeover-bar], [data-toast-region], [data-agent-confirm-card]` 内，直接调用 `details.cancel()` 阻止关闭。

**企业项目注意点**
如果是接入存量 AntD / MUI / Element Plus 浮层，同样要检查「侧边栏抢回焦点 / 用户点击侧边栏确认卡」会不会把正在打开的 `Select`、`DatePicker`、`Cascader` 或 `Popover` 关掉。做不到阻止关闭的旧组件，就必须在 AI 操作期间避免把焦点切回侧边栏，或把交互合并在单次 `act` 内完成。

---

## 坑 3：停靠 AI 侧边栏迫使弹窗 `modal={false}`，引发弹窗与背景页控件重名冲突

**现象**
业务页是左列表右编辑器的主从布局（例如正在编辑某条策略组，右侧面板里有「香港」「日本」「保存」按钮）。此时 AI 点开「新建策略组」弹窗，弹窗里也有「香港」「日本」快捷按钮。模型去按「香港」时，频繁报 `label_ambiguous`（找到多个同名按钮）。

**根因**
当 AI 侧边栏停靠在页面右侧时，如果业务弹窗采用默认 `modal={true}`，底层会把整个页面（包含右侧 AI 侧边栏）设成 `inert` 并锁死焦点陷阱，导致用户既不能在侧边栏里打字，也点不了「允许执行」确认卡。
为了保证侧边栏始终可点击，业务弹窗不得不把遮罩挂载到主工作区 `#main-overlay-root` 并切换为 `modal={false}`。但非模态弹窗不会自动对背景 DOM 隐身，`@ui-sdk` 扫描整棵树时，把弹窗里的「香港」和背后 `#scroll-root` 编辑器里的「香港」一起收进了快照。

**落地解法**
在 `Dialog` 与 `Sheet` 原语内接入引用计数的 `useIsolateBackgroundForAgent(open, contentRef)`：
1. 只要有一个工作区弹窗或抽屉打开，就向全局 `Set<symbol>` 放入一个 token，给主滚动容器 `#scroll-root` 打上 `data-agent-hidden="true"` 和私有标记 `data-agent-overlay-hidden="true"`；
2. 弹窗卸载时删除 token，直到集合归零才移除属性（支持多层弹窗嵌套不提前解锁）；
3. **防御窄屏自杀**：动手隐藏前先检查 `scrollRoot.contains(contentRef.current)`，如果窄屏下弹窗是内联挂载在 `#scroll-root` 内部的，绝对不要隐藏 `#scroll-root`，否则连弹窗自己都会对 Agent 消失。

**企业项目注意点**
除了非模态弹窗，企业后台常见的 **Keep-Alive 多标签页工作台** 和 **多抽屉叠加** 也会遇到一模一样的重名污染。记住同一个原则：所有视觉上被挡住或非激活的业务容器，都要用引用计数方式动态挂上 `data-agent-hidden="true"`。

---

## 坑 4：背景隔离衍生出的新报错：`isn't available to agents here`

**现象**
加上 `#scroll-root` 隔离后，`label_ambiguous` 明显下降，但在第 2 轮真实跑测里突然冒出 8 次被归类为 `unknown` 的报错，底层文本都是 `"..." isn't available to agents here. Ask the person.`。

**根因**
当目标按钮位于被打了 `data-agent-hidden="true"` 的 `#scroll-root` 里（例如上一步打开的弹窗还没完全关掉，或者模型误以为弹窗关了、直接去点页面上的「新建策略组」按钮），`@ui-sdk` 不会报 `component_missing`，而是直接返回这句提示。早期错误分析器没识别这个文案，既没给模型具体恢复指导，又把这 8 次全算进了难以定位的 `unknown`。

**落地解法**
新增专门的错误码 `overlay_blocked`，正则匹配 `isn't available to agents here`。触发时自动扫描当前未关闭的顶层 Dialog / AlertDialog 名称，在工具错误 `hint` 里直接告诉模型：当前页面主区域被「新建策略组」弹窗遮挡隔离了，如果表单已提交完成请先 `snapshot` 确认是否已关闭，若未关闭请先完成或关闭该弹窗。

**企业项目注意点**
任何时候你引入了 `data-agent-hidden`（不管是弹窗隔离、Tab 隐藏还是敏感区隐藏），都要配套把底层报错映射成明确语义，区分「被当前弹层临时挡住」和「权限/敏感区永久不可用」，否则模型会不断重试一个永远点不到的控件。

---

## 坑 5：异步提交竞态：`void onClick()`、`initialDialogs` 快照时机与退场动画三重叠加

**现象**
这是最绕也最典型的一个链式坑，先后经历了三个阶段：
1. 最早 `<Button>` 把 `onClick` 返回的 Promise 透传给 `@ui-sdk`，导致需要弹 `confirmAction()` 的按钮直接把 `act` 卡死到超时；
2. 改成 `void onClick()` 后不死锁了，但异步 POST（`loading={busy}`）还在飞行时 `act` 就立刻返回，模型下一轮直接操作背景页或重复点按钮，撞上 `overlay_closed` / `control_disabled` / `overlay_blocked`；
3. 补上 `waitForBusySubmitSettle()` 等待 `aria-busy="true"` 结束后，第 2 轮跑测仍然冒出 8 次 `overlay_blocked`，排查后发现 `waitForBusySubmitSettle` 居然 0ms 直接退出了。

**根因**
第 3 阶段翻车有两个叠加原因：
- **快照时机错了**：原先是在 `runAgentAct` **执行前**记录 `initialDialogs` 和 `initialPath`。如果模型在同一次 `act` 里先点「新建」打开弹窗、填完表再点「提交」，提交结束后 `waitForBusySubmitSettle` 把弹窗本身当成了「新冒出来的确认弹窗」，0ms 提前放行；同理，如果上一轮残留的 `router.push` 刚好在本轮中途落地，路径已经变化，也会提前退出等待。
- **忽略了 CSS 退场动画**：接口成功调用 `setBusy(false)` 并触发 `onOpenChange(false)` 后，弹窗还会播 160ms 到 200ms 的退场动画（`data-ending-style` 存在、DOM 尚未卸载），期间 `#scroll-root` 仍然挂着 `data-agent-hidden="true"`。如果不等动画卸载完就返回 `act`，模型紧接着拍快照或点背景按钮就会撞上隔离态。

**落地解法**
在 `waitForBusySubmitSettle` 里改掉两件事：
1. 必须在 `runAgentAct` **执行完毕、微任务刷新之后**，再拍 `dialogsAtSettleStart` 和 `settleStartPath`；
2. 观察到 `aria-busy` 从 `true` 变 `false` 后，给 React / Router 留一个 80ms 提交窗口，如果发现宿主弹窗进入关闭态（存在 `data-ending-style` 或失去 `data-open`），继续等待直到宿主弹窗从 DOM 卸载（设 360ms 上限兜底，避免动画卡死），再把干净的 `act` 结果还给模型。

**企业项目注意点**
企业中后台的保存弹窗几乎全是异步提交 + 关闭动画（AntD Modal 默认 200ms 到 300ms 退场）。务必统一约定：所有异步提交按钮在请求期间必须挂 `aria-busy="true"`，且工具编排层的提交收敛逻辑必须等完「接口结束 + 弹窗退场卸载」再返回。

---

## 坑 6：触发器双注册与控件标签歧义

**现象**
模型想点列表里的某个菜单或按钮，反复报 `label_ambiguous`，或者工具列表里出现完全一模一样的两个控件名，模型无从下手。

**根因**
我们在真实页面里一共揪出了四种制造重名和乱名的根源：
1. **触发器双注册**：把封装过的 `<Button>`（内部带 `<UiButton>`）直接塞进 `<MenuTrigger render={...}>`、`<PopoverTrigger>` 或 `<Combobox>` 触发器里，导致同一个 DOM 元素在 `@ui-sdk` 里注册出两个按钮。
2. **`<Field>` 包了两个输入控件**：一个 `<UiField>` 下面同时放了分段选择器和下拉框，两个控件继承了同一个 `<label>`（「节点来源」），直接冲突。
3. **懒人通用词和导航撞名**：表格每行操作按钮都叫「管理」「编辑」「删除」，或者页内卡片标题按钮叫「策略组」「规则集」，跟左侧主导航菜单完全重名。
4. **名称拼接重复**：数据行里当 `display_name === name` 时，同时渲染主标题和副标题，组合出来的可访问文本变成 `prod-mainprod-main` 这样的双倍拼接串。

**落地解法**
- 给 `<Button>` 增加 `native={true}` 属性，`Menu` / `Popover` 触发器内部调用 `normalizeTrigger` 自动注入 `native: true`，只渲染原生 `<button>`。
- 强制一字段一 `<Field>`，复合输入区把说明文字拆成独立标题和各自独立的 `aria-label`。
- 列表行操作和卡片按钮一律带实体名或上下文消歧，例如「管理 配置 A」「链路 2 的更多操作」「查看策略组详情」，与左侧主导航错开。
- 副标题仅在 `display_name !== name` 时渲染。

**企业项目注意点**
这是企业老项目迁移时工作量最大、但回报最高的一步。建议写一条 ESLint 规则或 Playwright 巡检脚本：打开每个核心页面后调用 `agent.snapshot()`，自动检查同一可见作用域下是否存在重名交互控件，在开发期就拦下来。

---

## 坑 7：模型把浮层按钮或命令项当成独立组件去按

**现象**
模型打开了右键/更多菜单（`menu`）、确认框（`alertdialog`）、普通弹窗（`dialog`）或全局命令面板（`command`），下一轮却直接调用 `{ ref: "调整筛选与测速", action: "press" }` 或 `{ ref: "策略组", action: "press" }`，结果报 `No component "..."`、`No item "..."`、`No button "..."` 或 `command c1 has nothing to press now`。

**根因**
在 `@ui-sdk` 的语义模型里，`menu`、`dialog`、`alertdialog`、`toast` 里的按钮列在宿主组件的 `buttons` 数组里，`command` 的候选项列在 `items` 里，它们不是顶层独立组件，必须对宿主 `ref` 传 `args`（例如对菜单用 `action: "press", args: ["菜单项名"]`，对命令面板用 `action: "run", args: ["<value>"]`）。中小型模型即使读过一次 System Prompt，长对话几十轮之后依然会忘。

**落地解法**
双保险：
1. 在 System Prompt 里给一个极短、可直接照抄的 JSON 示例，点明 `menu / dialog / alertdialog / toast` 和 `command` 的正确调用格式；
2. 更关键的是在 `analyzeToolError` 里兜底：当捕捉到组件缺失或 `No item` / `No button` / `has nothing to press now` 时，立刻扫描当前快照里打开的 `menu` / `dialog` / `alertdialog` / `command`，一旦在它们的 `buttons` 或 `items` 里命中了模型写错的文本，归类为 `option_as_component`，并把**可直接复制执行的修正 JSON 步骤**塞进错误 `hint` 返回给模型，模型 1 轮就能改对。

**企业项目注意点**
不要幻想靠写 3000 字 Prompt 让模型永不犯语法错。把高频协议误用做成运行时的「错误改写提示」，比堆 Prompt 稳定得多，也省每轮的输入 Token。

---

## 坑 8：表单校验未通过导致按钮禁用，模型盲猜重试

**现象**
提交按钮因为某个字段校验不通过或必填项为空处于 `disabled` 状态。AI 点了按钮，底层只返回一个笼统的禁用错误；模型不知道是哪个字段没填对、格式错在哪，只能瞎改几个字段再试，白耗 3 到 5 轮。

**根因**
肉眼看屏幕能直接看到输入框下面那行红色校验提示，但 `@ui-sdk` 报错本身不会去扫周围的校验文案，所以模型对「为什么禁用」完全是瞎的。

**落地解法**
错误分类器识别到按钮禁用（`control_disabled`）时，主动扫描当前活跃弹窗或 `#main` 内的四个来源：
- `[aria-invalid="true"]` 及其 `aria-describedby` 指向的错误节点；
- `[id$="-error"]` 表单错误文案；
- `.text-bad` 或 `[data-validation-hint]` 显式提示；
- 是否存在 `aria-busy="true"`（区分「校验未过」还是「正在提交中」）。

把收集到的具体校验文案拼进错误 `hint` 还给模型。在 ProxyManager 第 3 轮跑测中，剩下的 4 次 `control_disabled` 全部在 1 到 2 轮内靠这条 `hint` 自行修正通过。

**企业项目注意点**
企业表单校验规则往往非常复杂（跨字段联动、正则、异步查重）。只要你们的表单组件规范输出 `aria-invalid="true"` + `aria-describedby`（AntD Form、MUI、Radix 默认都支持或容易补齐），就能低成本让 AI 看懂所有表单校验错误。

---

## 坑 9：右下角 Toast 通知遮挡确认卡，点关闭按钮还误触接管暂停

**现象**
AI 正在批量创建策略组，每建完一条右下角就弹出「已创建策略组」Toast，正好盖在右侧停靠 AI 侧边栏底部的「允许执行 / 取消」确认卡上。用户想点 Toast 右上角的 `×` 把通知关掉，结果一点击反而弹出接管暂停提示「AI 操作已暂停」，用户只能干等 5 秒让 Toast 自己消失才能点确认。

**根因**
三处配置同时漏掉了 Toast：
1. **定位层没避让停靠侧边栏**：`AppToaster` 固定写死 `bottom-5 right-5 z-[70]`，直接压在 432px 宽的停靠侧边栏上方；
2. **接管锁没豁免 Toast**：`ToastRegion` 和 `Toast` 没打 `data-takeover-exempt`，用户点 `×` 时被捕获阶段的 `pointerdown` 当成「点击了工作区」，直接触发 `pauseTakeover('click', 'workspace')`；
3. **弹层持久化列表漏了 Toast**：`ASSISTANT_PERSISTENT_SELECTORS` 没包含 `[data-toast-region]`，即便放行了点击，点通知也可能把正在打开的非模态业务弹窗或下拉框误关。

**落地解法**
三处一起修：
1. `AppToaster` 感知 AI 面板布局：停靠态挪到 `bottom-5 right-[452px]`（贴着主工作区右下角，完全避开侧边栏），窄屏抽屉展开态挪到 `left-4 top-4`，收起态保持 `bottom-5 right-5`；
2. 给 `ToastRegion` 和每条 `Toast` 加上 `data-toast-region` 与 `data-takeover-exempt`；
3. 把 `[data-toast-region]` 加入 `ASSISTANT_PERSISTENT_SELECTORS`，点通知既不暂停 AI 接管，也不误关业务浮层。

**企业项目注意点**
检查全局所有挂载在 `document.body` 下的浮动层：不仅 Toast / `message` / `notification`，还包括客服悬浮球、新手引导气泡、右下角导出任务进度条、全局快捷键提示条。只要它们可能和停靠 AI 侧边栏重叠或会被用户顺手点到，都必须过一遍「避让定位 + 接管豁免 + 浮层保活」三项检查。

---

## 坑 10：SPA 异步路由、骨架屏、受控弹窗与 WebMCP 卸载竞态

**现象**
这是一组跟现代 SPA 生命周期强相关的零散暗坑：
- AI 点击左侧导航后立刻调 `wait_for({ text: "策略组" })`，结果 0ms 返回 `found: true`，但主区域明明还是骨架屏；
- 弹出的侧滑抽屉或对话框里放了 `<Link>` 导航，点击跳转时弹窗的 `onOpenChange(false)` 又调了 `router.push` 把跳转冲掉；
- AI 在配置切换命令面板里不小心重新选了「当前已经在的配置」，结果 `waitForRouteChange` 干等 4.5 秒直到超时；
- 开发环境热更新（HMR）或组件卸载时，控制台狂报未捕获的 `AbortError`。

**根因与解法**
1. **`wait_for` 误命中侧边栏**：全页面搜索「策略组」会把左侧导航菜单里的文案直接命中。解法是 `waitForMainTarget` 严格把匹配和 `MutationObserver` 作用域限制在 `#main`（加可见弹窗），显式排除 `[data-takeover-sidebar]` 和主导航。
2. **弹窗关闭回调冲掉外部导航**：点击弹窗里的 `<Link>` 跳转时，路由卸载会先触发弹窗关闭。统一用 `useGuardedOpenChange` 在导航期间屏蔽冗余关闭回调，并在需要跳转的菜单项显式声明 `nav` 元数据（写入 `data-agent-nav-items`）。
3. **选中当前已激活项误等路由变化**：给命令面板挂 `data-agent-active-value`，`detectNavigationIntent` 发现目标值等于当前值时直接判定 `expected: false`，不空等路由超时。
4. **Chrome 原生 WebMCP `AbortError`**：Chrome 原生 `document.modelContext.registerTool(tool, { signal })` 返回的 Promise 在 `controller.abort()` 卸载时会以 `AbortError` reject。注册时必须补上 `Promise.resolve(registration).catch(() => undefined)`。

**企业项目注意点**
在 React Router / Vue Router + Redux / Zustand / Pinia 的企业项目里，同样要梳理「带未保存离开拦截（`useBlocker` / `beforeRouteLeave`）的跳转」。`waitForRouteChange` 必须监听是否新弹出确认框，一旦被未保存拦截弹窗打断，要立即结束路由等待并把弹窗暴露给模型，不要傻等超时。

---

## 坑 11：模型跨页合批、连续创建合批与大数据分页空转

**现象**
模型在拿到一个多步骤任务（比如「按节点地区建 7 个策略组」）时，容易出现两个极端：
- **过度合批**：在一次 `act` 的 `steps` 数组里，把「点导航跳去策略组页 + 点新建 + 填字段 + 提交 + 再点新建建第二条」全塞进去，第一步刚触发异步跳转或异步提交，后面 8 步全在旧 DOM 上连环报错；
- **分页空转**：为了搞清有哪几个地区的节点，模型对着 200 多条节点列表连调 5 到 6 轮 `query({ from: 20 / 40 / 60 ... })`，把 40 轮上限浪费掉一大截。

**落地解法**
- **硬边界写进 Prompt**：明确告知「同一张表单内填多个字段可以合并在同一次 `act`，但只要遇到页面导航链接或异步提交按钮，必须立刻结束本次 `act`，等返回最新状态再做下一条」。
- **用只读聚合工具消灭翻页空转**：新增 `get_node_catalog_summary` 一次返回地区分布、数量、样本与推荐正则。改完之后，模型 1 轮拿到全貌，接下来 14 轮稳定建完 7 个策略组零失误。

**企业项目注意点**
企业里经常有「批量导入 50 条」「批量给 30 个账号授权」「汇总三个月财务明细」的需求。千万别让 AI 通过 `act` 在网页表单里循环点 50 次按钮，既慢又极易中途断连留脏数据。超过 5 条的重复写操作或跨页汇总分析，一律封装成后端聚合接口 + 共享 `customTools`（写操作走 L2 预览与审批）。

---

## 坑 12：单靠 jsdom 单元测试必漏的五类真实浏览器缺陷

**现象**
ProxyManager 每次改完代码，几百条 Vitest（jsdom）单测全绿，但一上真实 Chrome 跑实际流程，前面提到的多个重磅 Bug（包括坑 1、坑 2、坑 5、坑 9）照样炸。

**根因**
jsdom 模拟 DOM 非常快，但它在下面五个关键行为上和真实 Chromium 存在本质差异：

| 差异点 | jsdom 的表现 | 真实 Chromium 的表现 | 实际漏掉的 Bug |
| --- | --- | --- | --- |
| 信任事件 `isTrusted` | 所有合成事件都是 `false` | 程序化 `button.click()` 触发 `isTrusted: true` 的 `submit` | 坑 1（接管锁吞掉所有 `<form>` 提交） |
| Top Layer 渲染层 | 不支持 `popover="manual"` 层叠上下文 | Top Layer 永远压在普通 `z-index` 上方 | 光环、暂停条、Toast、弹窗层叠遮挡 |
| CSS 动画与退场卸载 | 无真实过渡时间，状态瞬间切换 | 退场动画持续 160ms 到 300ms，`data-ending-style` 驻留 | 坑 5（退场期间 `#scroll-root` 仍被隔离） |
| 焦点事件链路 | 简化版聚焦模型 | `Popover` 走 `focusin(target)`，`Combobox` 走 `focusout(relatedTarget)` | 坑 2（焦点归还导致下拉框闪关） |
| 视口与容器查询 | 无真实布局几何计算（`getBoundingClientRect` 全 0） | 真实计算 `@3xl/main`、停靠栏宽 `452px` 碰撞与遮挡 | 坑 9（Toast 遮挡确认卡）、波纹坐标错位 |

**落地解法**
把测试分层：Vitest 负责纯逻辑和状态机（错误分类、脱敏规则、接管状态流转），但凡涉及**接管锁拦截、表单提交、焦点切换、弹层隔离、退场动画、布局遮挡**，一律在 CI 里跑真实无头 Chromium（Playwright）测试。具体怎么零外部模型依赖地搭这套回归测试，见下一篇。

---

## 坑 13：共享菜单里单个敏感子项挂 `data-agent-hidden`，展开后把整棵 `@ui-sdk` `menu` 污染成禁区

**现象**
表格行里的「操作菜单」包含「查看详情」「开机」「关机」「显示密码…」等 7 个菜单项。开发时为了防止 AI 读取敏感密码，顺手给「显示密码…」这一条菜单项挂了 `data-agent-hidden="true"`。结果一上线，AI 只要展开这行的操作菜单，整棵菜单都被 `@ui-sdk` 判成禁区（`offLimits`），连里面的「查看详情」等纯只读项都全部报不可用。

**根因**
`data-agent-hidden="true"` 在 `@ui-sdk` 中表达的是「该区域对 Agent 不可见/禁止访问」。当共享弹层容器（如 `DropdownMenu`）展开时，其子项带有 `data-agent-hidden` 会向上或按弹层作用域影响整棵 `menu` 组件的可用性判定，把同一菜单里的合法 L0/L1 操作一起连坐封杀。

**落地解法**
把「内容隐藏」和「动作拦截」彻底分开：
1. `data-agent-hidden="true"` 只挂在**真正展示敏感内容的容器或弹窗本身**（如密码揭露弹窗、密钥展示卡片、登录密码框）；
2. 共享菜单里的敏感触发项不挂 `data-agent-hidden`，改为挂风险分级属性（如 `data-agent-risk="l2"`），由 `allow` 门禁按 `policy_blocked` 精准拦截该单项点击，不影响同菜单内其它只读或 L1 项。

**企业项目注意点**
排查所有带敏感入口的下拉菜单、操作栏和 Tab 组：凡是「菜单里既有普通操作又有查看密钥/导出敏感数据」的混合容器，一律用风险分级拦截入口 + 对弹出的敏感内容区挂 `data-agent-hidden`，不要在共享菜单子项上直接贴 `data-agent-hidden`。

---

## 坑 14：写操作白名单门禁误伤「展开只读菜单 / 弹层 / 下拉」触发器

**现象**
上线「默认拒绝 + 白名单放行」的写操作门禁后，AI 想看表格某一行有哪些操作，点击了「更多操作」触发按钮，结果直接被门禁拦下，提示「该写操作未开放，请手动完成」，而且诊断统计里还被记成了一次 `user_rejected`。另外，部分把写按钮放在 `Popover` 里的页面，门禁在反查目标 DOM 元素时因为 `Popover` 渲染在 Portal 里，还容易找不到实际点击的按钮。

**根因**
1. 白名单门禁只识别显式标了 `data-agent-readonly="true"`、`data-agent-nav` 或 `data-agent-confirm` 的元素，把「展开菜单 / 打开 Popover / 展开 Select 或 Combobox」这类**纯容器开合动作**误当成了未分级的写操作；
2. 目标元素解析器（`resolveActionTargetElement`）只查了菜单 Portal，漏查了 `[data-slot="popover-content"]` 等其它浮层 Portal。

**落地解法**
1. 在 `allow` 门禁里明确区分「容器开合」和「容器内具体动作」：对 `menu`、`popover`、`select`、`combobox`、`multi-combobox`、`autocomplete`、`dropdown`、`tooltip`、`hover-card`、`collapsible`、`accordion`、`command` 的 `open` / `close` / `toggle` / `setOpen` / `setQuery`、无参触发器 `press` / `click`（及 `aria-haspopup="menu|listbox"` 按钮），以及关闭 `dialog` / `alertdialog` / `sheet` / `drawer`，**一律按 L0 放行**，无需逐个页面手工贴只读标；
2. 展开后真正点击菜单项、Popover 内按钮或选定提交项时，依然严格走既有的 L0 / L1 / L2 白名单与风险分级判定；
3. 目标元素解析补齐 portaled 菜单项与 `[data-slot="popover-content"]`，确保浮层内写按钮不会逃逸门禁；同时把策略门禁拦截拆成独立错误码 `policy_blocked`（见第 3 篇）。

**企业项目注意点**
写操作门禁一定要把「看菜单」和「点菜单里的危险动作」拆成两件事。同时建议加一条 Playwright 回归用例：展开行操作菜单（L0 成功）-> 点 L2 项（报 `policy_blocked`）-> 点 L1 项取消（报 `user_rejected`）-> 点 L0 导航项（成功跳转）。

---

## 坑 15：【特定场景：接入推理模型】思考链吃光 `max_tokens`，正文截断成孤立字符或半截工具调用

**现象**
BFF 给模型代理默认配了 `AI_CHAT_MAX_TOKENS=4096`。接入带长思考链的推理模型后，用户问一个稍复杂的多资源汇总问题，模型在 `reasoning_content` 里消耗掉几乎全部 4096 token，正文刚吐出一个孤立的 `<` 或半截未闭合的 XML/DSML 工具调用标签就收到 `finish_reason: "length"` 中断。用户界面上只看到一个莫名其妙的 `<`，或者前端把半截工具调用当成合法调用去执行而报错。

**根因**
1. 多数推理模型的 `max_tokens` 是「思考 token + 正文/工具调用 token」共享上限，`4096` 对普通对话够用，但对多轮工具推理远远不够；
2. 前端流式消费器只处理了 `finish_reason === "stop"` 和 `"tool_calls"`，没有针对 `finish_reason === "length"` 清理残缺工具标记、丢弃半截工具调用并自动续写。

**落地解法**
前后端配合根治：
1. **后端调高默认额度**：BFF 将默认 `max_tokens` 提升到适合推理模型的档位（如 `16384`，硬上限 `32768`，保留环境变量按模型档位覆盖）；
2. **前端清理残缺输出**：检测到 `finish_reason === "length"` 时，先用正则清理正文末尾残留的孤立 `<` 或未闭合工具标签（`stripTruncatedToolMarkup`）；对参数 JSON 未闭合或结构残缺的 `tool_calls` 直接丢弃（`hasIncompleteToolCall`），既不执行也不当作正文展示；
3. **有限次自动续写 + 手动兜底**：截断时自动发续写请求（默认最多 2 轮，可配置）并将新正文无缝拼回同一条消息；若达到续写上限仍未说完或续写失败，保留已生成的干净正文，给出明确提示并提供可点击的「继续」按钮。

**企业项目注意点**
只要你的 BFF 允许切换或升级到推理档模型，这条几乎必现。务必在 Playwright 的 Mock-LLM 套件里加一条模拟 `finish_reason: "length"` + 尾部残缺工具标签的回归用例，锁死自动续写与残缺清理逻辑。

---

## 坑 16：【特定场景：独立后端 BFF】日志中间件丢失 `Flusher` 或反代缓冲导致 SSE 整包卡顿

**现象**
前后端分离改造接入 BFF 流式代理后，接口响应头明明已经写了 `Content-Type: text/event-stream` 和 `X-Accel-Buffering: no`，但浏览器里的 AI 侧边栏始终转圈卡住十几秒，直到模型整段回答全部生成完才瞬间一次性弹出，期间停止按钮体验极差，长回答还容易触发反代 60 秒默认读超时断连。

**根因**
流式 SSE 链路只要有一环缓冲就会全链路失效，最常见的两处漏网点是：
1. **后端 HTTP 中间件吃掉了 `Flusher`**：例如 Go/Java/Node 的全局访问日志中间件为了记录 HTTP 状态码和响应字节数，自定义包装了 `ResponseWriter`，但没有实现 `Flush()` 或 `Unwrap()`，导致下层 AI 代理的流式刷新调用静默失效；
2. **反向代理通用 `/api/` 规则覆盖了 AI 接口**：Nginx 默认开启 `proxy_buffering on` 且 `proxy_read_timeout 60s`，如果没给 `/api/v1/ai/` 单独配 location，即使后端发了 `Flush()` 也会被代理攒着或中途掐断。

**落地解法**
1. **中间件透传流式接口**：所有包装 `ResponseWriter` 的日志/监控/压缩中间件，必须显式实现 `Flush()`（委托底层 `Flusher`）与 `Unwrap()`，且对 `text/event-stream` 响应禁用 Gzip 压缩缓冲；
2. **Nginx 为 AI 流式路径单开 location**：显式配置 `proxy_http_version 1.1`、`proxy_set_header Connection ""`、`proxy_buffering off`、`proxy_cache off`、`chunked_transfer_encoding on` 和长读超时（如 `proxy_read_timeout 600s`）。

**企业项目注意点**
上线前别只看接口返回 `200`，直接用 `curl -N` 打经过生产同款反代的 `/api/v1/ai/chat`（或在 Playwright 里测首字节到首条 SSE chunk 的到达间隔），确认每个 `data:` 分片都能毫秒级实时刷出，而不是等结束才整包返回。

---

## 坑 17：横向滚动容器（Markdown 表格 / 代码块）设 `overflow-x: auto` + `overscroll-behavior: contain`，导致悬停表格时纵向滚轮死锁

**现象**
AI 助手在 400px 宽的侧边栏里输出了带多列 GFM Markdown 表格或长单行代码块的巡检报告，消息列表（`.ai-messages`）已经超出可视高度。操作员把鼠标移到消息区用滚轮下滑阅读，滚到一半光标刚好落进表格单元格（`.ai-md-table-wrap td`）或代码块（`.ai-markdown pre`）上，整个纵向滚动瞬间「卡死」，无论怎么拨动滚轮都纹丝不动，必须把光标挪到表格外的空白边距才能继续滚动。

**根因**
两层机制叠加，把一个纯横向包装盒变成了纵向滚轮死锁陷阱：
1. **CSS Overflow Level 3 隐式轴升级 + 双轴 `overscroll-behavior` 简写**：为了防止宽表格和长代码撑爆侧栏，`.ai-md-table-wrap` 和 `.ai-markdown pre` 设了 `overflow-x: auto`（未显式声明 `overflow-y`，初始值为 `visible`）。根据 CSS Overflow Level 3 规范，只要任一轴的计算值不是 `visible`，另一轴的 `visible` 会被浏览器内核强制隐式升级为 `auto`。于是这个原本只想横向滚动、纵向可滚行程为 `0px`（`scrollHeight === clientHeight`）的包装容器，在 Chromium 里同时成了一个**纵向滚动容器**。紧接着开发为了防滚动穿透随手写了简写 `overscroll-behavior: contain`（等价于同时设置 `overscroll-behavior-x: contain` 和 `overscroll-behavior-y: contain`），等于给一个纵向滚不动（0px 行程）的盒子焊死了纵向滚动链阻断墙，纵向 `wheel` 事件到达表格后既滚不动自身，也无法向上传递（scroll chaining）给外层的 `.ai-messages`；
2. **JS 边界守卫被内层隐式 `auto` 容器与亚像素误差误导**：侧边栏根节点挂了非被动 `wheel` 监听器（`canScrollWithinSidebar`）阻止滚到底后穿透主页面。如果在向上遍历祖先节点匹配 `/(auto|scroll)/.test(style.overflowY)` 时没有跳过这类仅横向滚动的 Markdown 包装盒，一旦遇到高分屏缩放下的 `1px` 亚像素舍入误差或横向滚动条高度计算偏差，JS 边界判定也会错误接管或误拦事件。

**落地解法**
CSS 分轴声明与 JS 纵向判定双管齐下：
1. **CSS 拆开 X/Y 轴 `overscroll-behavior`**：在 `.ai-md-table-wrap`、`.ai-markdown pre` 与可展开工具载荷 `.ai-tool-pre` 上，严禁用双轴简写，统一拆分为 `overscroll-behavior-x: contain; overscroll-behavior-y: auto;`。既阻止横向滑到头触发浏览器的历史前进/后退手势，又允许纵向滚轮顺畅向上链式传递给 `.ai-messages`，最终由外层 `.ai-messages` 和 `.ai-sidebar` 的 `overscroll-behavior: contain` 在面板最外层兜底锁死；
2. **JS `canScrollWithinSidebar` 按轴分流并跳过纯横向包装盒**：先按 `Math.abs(deltaX) > Math.abs(deltaY)` 区分横向与纵向手势；在纵向分支（`deltaY !== 0`）显式跳过 `.ai-md-table-wrap` 与 `.ai-markdown pre` 等纯横向 Markdown 包装容器，并对所有滚动边界比较加 `+ 1` 像素容差（`el.scrollHeight > el.clientHeight + 1`）消除高 DPI 亚像素抖动，直接向上判定真正承担纵向滚动的 `.ai-messages`、`.ai-history-list`、`textarea` 或带 `max-height` 的 `.ai-tool-pre`。

**企业项目注意点**
所有在窄侧边栏里渲染富文本、日志片段、SQL/JSON 预览或宽表格的容器（包括第三方 Markdown 组件套的 `.table-responsive`），只要写了 `overflow-x: auto`，切忌配简写 `overscroll-behavior: contain`。而且 Playwright 回归测试不能靠改 `el.scrollTop` 偷懒，必须把真实鼠标 `mouse.move` 到表格 `td` 单元格中心后再调 `page.mouse.wheel(0, 220)`，同时断言 `.ai-messages.scrollTop > 0` 且 `window.scrollY === 0`。

---

## 坑 18：接管提示栏仅在确认/点击瞬间出现、侧栏滚轮穿透底层页面，以及滚动主页面未触发接管暂停（或暂停误拒打开中的确认卡）

**现象**
上线初期操作员连续反馈了三个相互关联的接管交互缺陷：
1. 发送指令后 AI 正在流式思考（`standby`）或调用只读工具，页面顶部没有任何接管状态提示，直到某一步弹确认卡或点击控件的那几百毫秒才闪出提示条，操作员误以为 AI 没在运行而去点页面；
2. 浮空或停靠 AI 面板刚打开、消息尚未撑满可视区，或者光标停在面板顶部标题栏 `.ai-head` / 底部输入框外框拨动滚轮时，底下主工作区页面跟着上下乱滚；
3. AI 正在操作页面时，操作员在主工作区 `#scroll-root` 上拨动滚轮想看下方表格，不仅主页面被滚走了，接管状态还没自动切入 `paused`；而如果在 `pauseTakeover` 里一刀切调用 `actingAbortController.abort()`，当操作员为了核对一条正在打开的 L1/L2 确认卡而去滚动主页面查看上下文时，这个滚动暂停又会把待批确认卡直接当成取消给拒掉（`user_rejected`）。

**根因**
1. **接管 UI 可见性只绑了 `acting` 子阶段**：`TakeoverTopLayer` 未覆盖占整轮耗时大头的模型流式等待阶段 `standby`，导致接管视觉反馈断成碎片；
2. **CSS `overscroll-behavior: contain` 无法拦截非滚动区**：该 CSS 属性只在目标处于**自身可滚动的激活滚动容器内**时才阻断滚动链。当光标落在不可滚动的 `.ai-head`、`.ai-composer` 外框，或尚未溢出的空 `.ai-messages` 上时，原生 `wheel` / `touchmove` 会直接穿透 `position: fixed` 的 `.ai-sidebar` 落到底层文档；
3. **工作区捕获守卫漏拦 `wheel` / `touchmove` 且暂停中止未区分确认态**：`installTakeoverGuards` 起初只拦了指针点击、键盘与表单提交，漏了捕获阶段的滚轮与触控滑动；同时 `pauseTakeover` 没有检查当前是否挂着待决人工确认请求（`getActiveConfirmRequest() !== null`），一旦 abort 当前步骤信号，绑定在该信号上的确认 Promise 就会立即按取消结算。

**落地解法**
把「全周期提示常驻 + 侧栏滚轮封闭隔离 + 工作区滚轮暂停保卡」串成完整闭环：
1. **全运行周期常驻接管层**：会话循环启动时调 `startTakeoverRun()` 进入 `standby`，单步工具执行切 `acting`、执行完回落 `standby`，整场运行结束才 `stopTakeover()` 回 `idle`；`TakeoverTopLayer` 改为 `visible = takeover.phase !== "idle"`，在 `standby`、`acting`、`paused` 全程常驻展示顶部胶囊与边框光效（按钮明确区分为「暂停 / 继续」与「结束接管」，并通过 `subscribeTakeover` 与侧栏 `AbortController` 双向同步）；
2. **侧栏根容器非被动 `wheel` / `touchmove` 边界守卫**：在 `.ai-sidebar` 根节点挂载 `{ passive: false }` 的 `wheel` 和 `touchmove` 监听（放行 `event.ctrlKey` 缩放手势），一旦 `canScrollWithinSidebar(root, event.target, deltaX, deltaY)` 判定当前方向在侧栏内部已无可滚行程（或位于标题栏、空列表等不可滚区域），立即 `event.preventDefault()`，彻底杜绝向底层 `window` 穿透；同时仅在距离底部 `<= 56px`（`stickToBottomRef.current === true`）时才随流式输出自动滚底，用户上滑看历史或展开工具卡片时绝不强拉回底部；
3. **工作区捕获阶段滚轮暂停 + 待决确认卡保活**：`installTakeoverGuards` 在 `isTakeoverOperating()`（覆盖 `standby` 与 `acting`）期间，对非豁免区（`!isTakeoverExemptTarget(event.target)`）注册 `{ capture: true, passive: false }` 的 `wheel` 与 `touchmove` 拦截，执行 `event.preventDefault(); event.stopPropagation(); pauseTakeover("user_scroll")`。关键保护点是在 `pauseTakeover` 内先判断 `const confirmOpen = getActiveConfirmRequest() !== null`，**仅当 `!confirmOpen` 时才 abort `actingAbortController`**；点击「继续」恢复接管（`resumeTakeover`）时，若 `confirmOpen && actingAbortController !== null` 则恢复回 `acting` 态，让操作员在审批前可以安心暂停查看主页面而不丢失打开中的确认卡。

**企业项目注意点**
企业后台操作员面对写操作确认卡时，「先滚一下主页面核对原表数据，再回侧栏点批准」是最自然的动作。接管锁既要防止误滚误点打乱 AI 定位，也必须确保「暂停看一眼页面」不会误杀正在等待人工审批的 L1/L2 确认卡。

---

## 坑 19：切换路由时 AI 助手面板闪烁、卸载重挂（`<Outlet />` Suspense / ErrorBoundary 冒泡与 View Transitions 根快照污染）

**现象**
AI 助手面板作为全局组件挂在认证外壳 `Shell` 下，但在跨页面切换路由（人工点击左导航或 AI 自动跳转）时出现两类稳定性与视觉故障：
1. 首次跳往某个按需懒加载（`React.lazy`）的子路由，或某个业务子页面因后端历史数据缺字段（例如可空数组为 `null` 时直接调 `.map()`）抛出渲染异常时，右侧整个 AI 面板连同正在进行的对话瞬间被卸载清空或随整页一起崩溃；
2. 即便目标路由代码已预加载且 DOM 节点并未卸载，只要路由开启了浏览器原生 View Transitions，每次切页时固定在右侧的浮空 AI 面板都会跟着主页面一起做 120ms 到 180ms 的半透明交叉淡入淡出闪烁。

**根因**
1. **`<Outlet />` 缺少局部 `<Suspense>` 导致挂起向上冒泡**：如果 `#scroll-root` 内的 `<Outlet />` 外层没有紧包一层局部 `<Suspense>`，子路由异步加载 chunk 抛出的 Promise 会一路向上冒泡到包裹整个 `Shell`（甚至应用根节点）的外层 `<Suspense>`，导致同级的 `<AssistantSidebar />` 被一并挂起隐藏甚至重挂；
2. **`<Outlet />` 缺少局部错误边界导致子页异常击穿外壳**：同理，没有局部错误边界兜底时，单个子页面的运行时空指针会直接炸毁整棵 `Shell` 组件树，用户连点开 AI 面板顶部导出脱敏诊断日志排障的机会都没有；
3. **View Transitions 默认把固定面板压入 `root` 位图快照**：开启路由级 `defaultViewTransition: true` 后，浏览器默认把整个视口（含 `position: fixed` 的 `.ai-sidebar`）拍进 `::view-transition-old(root)` 与 `::view-transition-new(root)` 做交叉渐变动画，造成固定侧栏出现重影与闪烁。

**落地解法**
从 React 组件树边界与浏览器合成层快照两处同时隔离：
1. **`#scroll-root` 内给 `<Outlet />` 套紧局部错误边界与 `<Suspense fallback={null}>`**：在布局外壳 `Shell` 中，将 `<CatchBoundary getResetKey={() => path}>`（或局部 `ErrorBoundary`）与 `<Suspense fallback={null}>` 严格限制在 `#scroll-root` 内部包裹 `<Outlet />`，并给外层 `<LazyAssistantSidebar />` 单独配独立的 `<Suspense fallback={null}>`。任何子路由的懒加载挂起与渲染崩溃都被彻底关在 `#scroll-root` 沙箱内（同时在数据入库和前端转换层将可空数组统一规范化为 `[]`）；
2. **声明独立 `view-transition-name: ai-sidebar` 并禁用交叉动画**：把 AI 侧栏从 `root` 快照层剥离，并显式关闭其过渡伪元素动画：
   ```css
   .ai-sidebar {
       view-transition-name: ai-sidebar;
   }
   ::view-transition-group(ai-sidebar),
   ::view-transition-old(ai-sidebar),
   ::view-transition-new(ai-sidebar) {
       animation: none;
       mix-blend-mode: normal;
   }
   ::view-transition-old(ai-sidebar) {
       display: none;
   }
   ```

**企业项目注意点**
凡是启用了按路由拆包（Code Splitting）或 View Transitions 的 SPA，建议在 Playwright 里加一条零成本的「DOM 存活哨兵」断言：打开 AI 面板后执行 `sidebar.evaluate(el => { el.__persistSentinel = true; })`，跨多个懒加载业务路由往返跳转后再断言 `el.__persistSentinel === true`，确保后续任何重构都不会误删局部 `<Suspense>` 导致面板重挂失忆。

---

## 坑 20：`<Dialog>` 头部关闭、底部 `<DialogCancel>关闭</DialogCancel>` 与 Toast 关闭按钮三方重名，以及保存自动关窗后模型盲点已卸载弹窗

**现象**
从生产环境真实操作员导出的脱敏诊断日志（`schemaVersion: 1`）中定位出两类高频连环报错：
1. 打开只读详情弹窗（如「待审核条目详情」「硬件信息详情」）或刚执行完一步弹出成功 Toast 后，AI 调用 `act({ steps: [{ ref: "关闭", action: "press" }] })` 想关掉弹窗，结果报 `label_ambiguous`（命中多个同名「关闭」按钮）；
2. AI 在编辑弹窗里填完表点「保存」，或在已修改字段的脏表单（`dirty`）弹窗里点「关闭 / 取消」后，高吞吐轻量模型（如 `deepseek-flash`）下一轮要么继续对已经保存并自动卸载的旧弹窗 `ref` 发操作（连报 `component_missing`），要么对着弹出「放弃未保存更改？」确认条的脏弹窗连续死按三四次「关闭」（全部变成 `noEffect` 空转）。

**根因**
1. **三处「关闭」按钮暴露在同一快照作用域**：统一的 `<Dialog>` 头部自带右上角关闭图标按钮 `label="关闭"`；常规编辑弹窗底部 `<DialogCancel>` 默认文案是「取消」所以不冲突，但部分只读详情弹窗底部显式写了 `<DialogCancel>关闭</DialogCancel>`；再加上全局 `AppToastHost` 里的 `<ToastClose aria-label="关闭">` 未对 Agent 隐藏，导致三颗同名「关闭」同时出现在 `snapshot` 中；
2. **`act` 返回载荷缺少弹窗生命周期显式信号**：点击保存成功后弹窗自动卸载且底层列表异步刷新，但原生 `act` 只回 `{ ok: true, steps: [...] }`，轻量高速模型在多条批处理中为了省轮次跳过重新 `snapshot`，直接拿旧 `c<N>` 引用点下一项；而在 `dirty` 表单弹窗中点关闭不会直接关窗，而是展开内联 `.dialog-discard[data-asking="true"]` 二次确认栏，模型未收到结构化提示就误以为点击未生效。

**落地解法**
原语层自动消歧与桥接层生命周期信号同步落地：
1. **`<DialogCancel>` 同名自动隐身 + `ToastHost` 全局对 Agent 隐藏**：在 `<DialogCancel>` 原语内做自适应判重，当传入文案与头部关闭按钮相同时（如 `children === "关闭"` / `"Close"` 或显式传 `hiddenFromAgent`），自动渲染 `data-agent-hidden="true"`，保留人类视觉习惯的同时对 Agent 只暴露头部唯一的「关闭」；给全局 `AppToastHost` 与 `<Toast>` 统一挂上 `data-agent-hidden="true"`；`<Dialog>` 内联的 `.dialog-discard` 确认条平时挂 `data-agent-hidden={!questioning ? "true" : undefined}`，仅在触发未保存拦截时才向 Agent 暴露「放弃更改 / 继续编辑」；
2. **`runAgentAct` 返回 `overlayClosed` 与 `dirtyDiscardPromptOpen` 显式信号 + System Prompt 规则对齐**：在桥接层对比 `beforeSnap`、`midSnap` 与 `afterSnap`（覆盖预存弹窗关闭及单次合批 `act` 内开闭弹窗），一旦弹窗关闭即在 `act` 返回 JSON 顶层附加 `{ overlayClosed: true, notice: "Dialog closed and page data refreshed; call snapshot before targeting updated rows or refs." }`；若检测到 `.dialog-discard[data-asking="true"]` 激活，则附加 `{ dirtyDiscardPromptOpen: true, notice: "..." }` 指引按「放弃更改」或「继续编辑」，并在服务端内置提示词中同步写明这两条状态跃迁规则。

**企业项目注意点**
企业线上环境为了兼顾首字响应速度与推理成本，往往会接入 Flash / Mini 档轻量模型。不要指望轻量模型靠隐式上下文猜出「点保存 = 弹窗已卸载且 `c4` 已失效」：把 `overlayClosed: true` 和 `dirtyDiscardPromptOpen: true` 直接作为工具返回值的显式协议字段喂给模型，能立竿见影地把高速模型的空转与 `component_missing` 压到零。

---

## 坑 21：触达轮次上限或手动停止后要求输入 `continue` 污染上下文，以及中途停止留下悬空 `tool_calls` 引发下一轮 `400` 报错

**现象**
操作员让 AI 执行跨多个业务页面的巡检或分批核查时遇到两类中断故障：
1. 早期单段工具循环上限偏低（如 `12` 轮），跨页任务中途撞线停下后，若引导用户在输入框打字发 `continue`，不仅交互割裂，而且往对话历史里塞入多条 `{ role: "user", content: "continue" }` 气泡会干扰部分模型的任务注意力（转去寒暄回复这句指令而非继续刚才的工具链），把聊天记录刷满无意义的 `continue`；
2. 更严重的是，当操作员在工具正在执行或等待确认中途点击「停止」（或顶部接管条「结束接管」），随后再点继续或追问下一句新问题时，后端大模型网关直接返回 `HTTP 400 Bad Request`（报错 `assistant` 的 `tool_calls` 缺少配对的 `role: "tool"` 响应消息），导致整场对话彻底损坏无法继续使用。

**根因**
1. **工具循环尾态无需伪造用户文本**：触达轮次上限停下时，`wireHistory` 的末尾天然就是上一轮刚落盘的 `role: "tool"` 消息。按标准工具调用协议，直接把当前 `wireHistory` 原样发给下一轮流式接口就能无缝继续推理，强插一条 `role: "user"` 文本纯粹是反模式；
2. **中途 `abort` 破坏了 `tool_calls -> tool` 成对闭合不变量**：流式接收完模型输出的 `tool_calls` 后，前端已先将该条 `role: "assistant"` 消息推入 `wireHistory`。若在顺序执行 `for (const tc of turn.toolCalls)` 循环中途被 `AbortController.abort()` 打断跳出，当前被中断及后续尚未执行的 `tc.id` 就没有对应的 `role: "tool"` 消息写入 `wireHistory`，留下悬空的 `tool_calls`，下一轮请求任何校验消息配对的 OpenAI 兼容接口都会必现 `400`。

**落地解法**
放宽单段上限、零文本一键续跑与 `finally` 协议闭合三步根治：
1. **提升轮次上限并提供内联/底栏双「继续」按钮**：将单段工具轮次上限调至更贴合多页巡检的 `MAX_TOOL_ROUNDS = 30`；当因触达上限（`round_limit`）、手动停止（`stopped`）或输出截断（`truncated`）停下时，在最后一条助手消息下方内联黄底提示卡与输入框底栏同时渲染一键「继续」按钮；
2. **按末尾消息角色执行零气泡续跑（`handleContinue`）**：点击「继续」时先清理旧暂停提示框，不往 UI 插入任何用户气泡。若 `wireHistory` 末尾是 `role: "tool"` 或 `role: "user"`，直接复用原 `wireHistory` 启动下一段 `runConversationLoop`；仅当末尾是纯文本回答因 `max_tokens` 截断的 `role: "assistant"` 时，才在首轮请求临时附带一条不展示在 UI 中的续写提示；
3. **`finally` 强制合成缺失的 `stopped` 工具闭合消息**：在工具循环外维护 `recordedToolCallIds = new Set<string>()`，无论因正常完成、手动停止还是异常退出，统一在 `finally` 中检查 `turn.toolCalls` 里尚未记录的 `tc.id`，为每一条缺口自动合成并追加 `{ role: "tool", tool_call_id: tc.id, name: tc.name, content: JSON.stringify({ ok: false, errorCode: "user_rejected", stopped: true }) }`，从协议层保证 `wireHistory` 在任意时刻被打断后依然 100% 合法闭合。

**企业项目注意点**
一旦系统接入了会话云端持久化归档（每轮自动把 `wire_messages` 同步到数据库），这条 `finally` 合成闭合更是生命线：否则一次中途停止就会把未闭合的坏历史写进云端存档，用户刷新页面或跨设备恢复会话后照样会持续触发 `400` 死锁。

---

## 坑 22：【特定场景：全局浮空侧边栏演进】条件短路调用 React Hooks 崩溃，以及 `1280px` 视口下顶部居中接管条与浮空面板头部碰撞

**现象**
在把传统的「挤压主工作区宽度」停靠栏演进为「主内容区零位移 + 鼠标移出自动贴右边缘隐藏」的全局浮空面板（详见 [05-reference-ui-and-interaction-patterns.md](./05-reference-ui-and-interaction-patterns.md)）时，暴露出两个极易在桌面端复现的回归缺陷：
1. 页面打开 `<Dialog>` 的同时，只要右侧 AI 浮空面板发生开启、关闭或贴边收起状态切换，控制台立刻抛出致命的 `Rendered more/fewer hooks than during the previous render` 错误，整页被错误边界接管；
2. 在企业最主流的 `1280x800` 笔记本视口下，当 AI 正在运行且右侧 `400px` 宽的浮空面板处于展开态（`right: 12px`）时，固定在屏幕顶部正中央（`left: 50%; transform: translateX(-50%)`）的 `.takeover-bar` 接管胶囊右半截直接撞上甚至遮挡了浮空面板顶部的「新建对话 / 历史 / 钉住 / 关闭」操作按钮栏。

**根因**
1. **逻辑或 `||` 短路破坏了 React Hooks 调用次数恒定原则**：浮空架构拆出了两个外部状态订阅 Hook：`useAssistantOpen()`（面板总开关开启，含贴边收起态，用于维持业务 `<Dialog>` 处于 `modal={false}`）与 `useAssistantSidebarDocked()`（浮空面板当前实际展开在右侧，用于通知 Toast 和接管条避让）。如果为了图省事把它们直接写进短路表达式 `(useAssistantOpen() || useAssistantSidebarDocked()) && !phone`，当 `useAssistantOpen()` 从 `false` 切为 `true` 时，JS `||` 短路会直接跳过第二个 Hook 调用，导致前后两次渲染的 `useSyncExternalStore` 数量不一致而当场崩溃；
2. **浮空面板脱离文档流后不再缩窄视口居中参考系**：挤压式停靠栏会把主工作区容器变窄，而全局 Top Layer 接管条与全局浮空面板均以整个 `100vw` 视口定位。在 `1280px` 宽屏下，视口中心点在 `640px`，右侧展开面板左边缘在 `868px`（`1280 - 12 - 400`），当顶部接管胶囊展示状态文案加「暂停」「结束接管」双按钮（或遇到多语言较长文案、稍窄桌面窗口）时，右边界极易越过 `868px` 与面板头部重叠。

**落地解法**
1. **顶层无条件绑定所有状态 Hook 后再组合布尔表达式**：在 `<Dialog>` 等所有消费组件顶部，严格先把每个 Hook 的返回值赋给独立局部变量，彻底杜绝条件或短路调用：
   ```tsx
   const assistantOpen = useAssistantOpen();
   const assistantDocked = useAssistantSidebarDocked();
   const assistantActive = (assistantOpen || assistantDocked) && !phone;
   ```
2. **面板展开态动态收缩顶部接管胶囊的居中区间（`.takeover-bar-docked`）**：当 `docked`（即 `open && !effectiveCollapsed`，浮空面板实际展开占据右侧）为真且处于桌面视口 `@media (min-width: 720px)` 时，将 `.takeover-bar` 切换为在左侧主可视区间 `[16px, calc(100vw - 424px)]` 内自适应居中：
   ```css
   @media (min-width: 720px) {
       .takeover-bar-docked {
           left: 16px;
           right: 424px;
           width: fit-content;
           max-width: calc(100vw - 440px);
           margin-inline: auto;
           transform: none;
       }
   }
   ```
   一旦面板自动收起为右边缘 `34px` 宽的浮标把手（`effectiveCollapsed === true`），`docked` 立即变回 `false`，顶部接管胶囊与右下角 `.toast-layer-docked` 同步回到默认全视口定位。

**企业项目注意点**
除了在 CI 强制开启 ESLint `react-hooks/rules-of-hooks` 拦截短路 Hook 外，凡是涉及多个 `position: fixed` 全局浮层（顶部接管条、右侧浮空面板、右下角 Toast）并存的界面，都应在 Playwright `1280x800` 标准桌面视口下加一条真实 `boundingBox()` 几何不重叠断言（如断言 `takeoverBarBox.x + takeoverBarBox.width <= aiPanelBox.x`），用精确像素边界代替肉眼抽查。
