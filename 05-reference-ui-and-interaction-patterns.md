# 05. 可参考样式与交互实现设计方案

前四篇正文（`01` 至 `04`）聚焦所有接入 `@ui-sdk` + WebMCP + 站内 AI 助手的企业项目都必须遵守的**通用架构不变量与正确性底线**：包括单一 `AgentBridge` 双通道共享 `allow` 门禁、BFF 流式代理、L0/L1/L2 写操作确认治理、工作区接管互斥锁、异步 DOM 收敛、白名单脱敏诊断以及 22 个真实线上深坑的根因解法。只要违背这些底座约束，系统就会出现越权风险、人机竞态报错或上下文污染。

但在视觉形态与微交互层，不同业务系统的屏幕密度、品牌规范和运维习惯差异很大：并不是所有项目都必须做成浮空贴边隐藏面板，也不是所有系统都需要全视口流光边框或云端会话同步。因此，本篇将我们在企业级管理台多轮线上迭代中打磨成熟的 UI 形态、CSS 动效与面板交互单独沉淀为**可参考样式与交互实现设计（Reference UI & Interaction Patterns）**。研发与设计团队可根据自身业务场景按需选用、裁剪或替换视觉皮肤，无需将其视为强制架构绑定。

### 选型速查：何时采用本篇参考方案，何时选择其他形态

| 设计维度 | 本篇可参考实现方案 | 适用场景与核心收益 | 何时选择其他方案 |
| --- | --- | --- | --- |
| **助手容器形态** | 全局右侧浮空（`position: fixed; width: 400px`）+ 双定时器贴边自动隐藏 + 顶部「钉住（Pin）」切换 | 多列宽表格、分栏详情、高频弹窗的中后台管理台；主工作区与业务弹窗 **0px 挤压位移**，读表审单时自动收起让出视野 | 双栏文档协同写作、BI 报表画布、宽屏代码工作台：更适合采用**停靠挤压式（Docked Layout-Squeezing）**常驻侧栏，让左右区域长期并排 |
| **AI 运行存在感与光效** | 纯 GPU 合成层驱动的全视口内发光与顶部流光束（`.takeover-aura`）+ 顶部接管胶囊脉冲信标 + 贴边把手呼吸灯 + 确认目标高亮环 | 需要跨多页连续巡检或自动填表的运维操作台；在 LLM 推理（`standby`）与点击执行（`acting`）全程提供零重绘开销的直观接管感知 | 极简只读问答助手（无页面 `act` 写操作）：仅保留面板内部流式光标与停止按钮即可，无需挂载全视口接管光环 |
| **工具调用与回复渲染** | 原生 `<details class="ai-tool-card">` 单行可折叠工具卡 + 零第三方 HTML 注入的 React AST 流式 GFM Markdown + 无文字「继续」条 | 需要向运维/研发透明展示 AI 每一步动作摘要、耗时与原始 JSON 参数结果，且严防不可信业务文本触发 XSS 的企业管理台 | 面向外部 C 端消费者的客服对话窗：可隐藏底层 JSON 参数细节，仅用简化进度文案（如「正在查询订单...」）呈现工具状态 |
| **会话留存与运维配置** | 400px 紧凑顶栏 + 前端 `SessionArchiveQueue` 串行归档用户级云端会话 + 平台管理员 `/settings` 在线热重载（只写脱敏密钥） | 跨设备办公、长周期排障复盘，以及不允许频繁改环境变量重启容器的企业私有化/云端部署环境 | 高敏阅后即焚终端或无数据库轻工具：可关闭云端会话落库，仅保留浏览器内存态单次对话，用只读环境变量下发网关配置 |

---

## 一、参考设计一：切页零重载的全局浮空、贴边隐藏与钉住（Pin）AI 助手栏

传统中后台接入 AI 侧边栏时，最先遇到的是「空间争夺」问题：在 `1280px` 至 `1440px` 的主流笔记本屏幕上，左侧导航栏已经占去 `236px`（或折叠窄轨 `60px`），如果右侧再硬挤出 `400px` 的文档流停靠栏，中间 8 到 10 列的数据表格会瞬间折行变形，打开居中业务 `<Dialog>` 时也会发生视觉偏心与二次重排。

将 AI 助手设计为**独立于页面滚动根之外的全局浮空面板**，配合**双定时器贴边自动隐藏**与**顶部钉住（Pin）开关**，可以同时兼顾「零布局干扰」与「随时唤出协同」。

### 1. 浮空几何契约与顶层控件避让

- **主工作区零挤压（`0px` Layout Shift）**：外层 `.ai-sidebar` 采用 `position: fixed; top: 12px; right: 12px; bottom: 12px; width: 400px; max-width: calc(100vw - 24px); z-index: 108; pointer-events: none;`，真正承载卡片圆角与阴影的内层 `.ai-panel` 设 `pointer-events: auto`。这样主内容区 `#scroll-root` 和业务 `<Dialog>` 的几何尺寸完全不受助手开关影响。
- **顶部接管条与右下角 Toast 动态避让**：浮空面板展开（`docked = open && !effectiveCollapsed`）时，若顶部接管提示胶囊仍然按 `left: 50%; transform: translateX(-50%)` 全视口居中，在 `1280px` 视口下胶囊右缘会直接撞上右侧 `400px` 面板头部（详见 [02-pitfalls-and-fixes.md](./02-pitfalls-and-fixes.md) 坑 22）。桌面端应在面板展开时为接管条附加 `.takeover-bar-docked`（`left: 16px; right: 424px; width: fit-content; margin-inline: auto`），使其在**剩余主工作区**内自动水平居中；同理，右下角持久顶层 `.toast-layer` 在面板展开时切换到 `right: 428px`，面板贴边收起后自动恢复 `right: 16px`。
- **窄屏移动端自动降级为底部抽屉**：在 `< 720px` 视口下，禁用贴边滑出逻辑，自动切换为全屏遮罩 + 底部圆角抽屉（`margin-top: 48px; border-radius: 16px 16px 0 0`），隐藏右侧边缘感应条与浮标把手。

### 2. 路由切换零闪烁与零重挂挂载隔离

当 AI 正在跨路由连续操作（例如从「批次列表」点进「单卡历史」再跳到「维护任务」）时，面板一旦因为路由切换发生重挂或快照交叉淡入淡出，流式回复就会闪烁甚至中断。落地时需同时做好三层隔离（详见 [02-pitfalls-and-fixes.md](./02-pitfalls-and-fixes.md) 坑 19）：

1. **挂载在 `#scroll-root` 之外的应用壳层（`Shell`）**：让 `<AssistantSidebar />` 与主路由插座 `<Outlet />` 成为兄弟分支，而不是挂在具体页面组件内部。
2. **`<Outlet />` 独占内层 `<CatchBoundary>` 与 `<Suspense fallback={null}>`**：不要让懒加载路由分包的 `Suspense` 挂起态或某个子页面的渲染异常向上冒泡到外层 `Shell`，否则整个壳层连同正在流式输出的 AI 面板会被一并卸载。
3. **CSS View Transitions 独立命名并关闭快照动画**：开启路由 `defaultViewTransition: true` 后，浏览器默认会把 `position: fixed` 的面板拍进 `root` 旧快照做交叉淡出。必须给 `.ai-sidebar` 声明独立的 `view-transition-name: ai-sidebar` 并显式关闭其伪元素过渡动画。

```tsx
// Shell.tsx：把 <Outlet /> 关进独立的错误边界与 Suspense，AI 面板在 #scroll-root 之外常驻
export function AppShell() {
  const path = useRouterState({ select: (s) => s.location.pathname });
  const [aiOpen, setAiOpen] = useState(false);

  return (
    <div className="app">
      <AppToastHost />
      <AgentOverlayHost />
      <aside className="sidebar">{/* 左侧主导航与底部「AI 助手」开关 */}</aside>

      <div className="main" id="main-overlay-root">
        <div id="scroll-root">
          <CatchBoundary
            getResetKey={() => path}
            errorComponent={({ error }) => <PageErrorView error={error} />}
          >
            <Suspense fallback={null}>
              <Outlet />
            </Suspense>
          </CatchBoundary>
        </div>
      </div>

      {aiEnabled && (
        <Suspense fallback={null}>
          <LazyAssistantSidebar open={aiOpen} onClose={() => setAiOpen(false)} />
        </Suspense>
      )}
    </div>
  );
}
```

### 3. 双定时器丝滑贴边自动隐藏状态机（Dual-Timer Silky Edge Auto-Hide）

很多团队尝试做「鼠标移出自动收起」时，直接写成 `onMouseLeave={() => setCollapsed(true)}`，上线后手感极差：用户点击左侧导航栏底部的「AI 助手」按钮打开面板时，鼠标本来就不在屏幕右侧；或者在阅读长回复、拖拽复制代码时指针稍微擦过面板左边缘，面板就瞬间弹走。

经过多轮实测校准的贴边隐藏状态机由**双定时器 + 四项强制展开覆盖条件**构成：

- **`INITIAL_IDLE_HIDE_DELAY_MS = 5000`（首次唤出 5 秒空闲宽限期）**：用户点击「AI 助手」打开面板（或输入框失焦且指针不在面板内）但鼠标尚未移入 `.ai-panel` 时，给予 5 秒充裕时间移动视线与光标；5 秒内若未移入、未处于运行态且焦点不在面板内，再自动向右贴边收起。
- **`EDGE_HIDE_DELAY_MS = 500`（鼠标移出 `0.5s` 防抖缓冲期）**：光标曾进入 `.ai-panel` 后移出左边界时，延迟 `500ms` 再触发贴边收起；期间只要光标重新移回面板，立即取消定时器。同时对屏幕最右侧边缘做豁免（`e.clientX >= window.innerWidth - 14` 时不视为离开），防止用户把鼠标甩向右侧滚动条或窗口右边缘时误触收起。
- **丝滑位移与延迟透明度曲线**：收起态（`data-collapsed="true"`）驱动 `.ai-panel` 执行 `460ms cubic-bezier(0.4, 0, 0.2, 1)` 的 `translate3d(calc(100% + 24px), 0, 0)`，同时让 `opacity` 延迟 `180ms` 再在 `260ms` 内淡出，保证面板先有清晰的向右滑入边缘物理运动感，再在窗口右侧露出 `34px` 宽的浮标把手（`.ai-edge-tab`）与 `10px` 宽的全高边缘感应带（`.ai-edge-sensor`）。光标触碰屏幕右缘或点击把手时，以 `380ms cubic-bezier(0.32, 0.72, 0, 1)` 立即滑出。
- **四项强制常驻 / 自动滑出覆盖条件**：
  1. **已钉住（`pinned === true`）**：点击面板顶栏图钉按钮后锁定展开，彻底停用自动贴边收起。
  2. **输入焦点在面板内部（`isFocusInsidePanel()`）**：用户在输入框打字、处于中文输入法（IME）组合态或键盘聚焦工具卡片时绝不自动收起；当焦点离开面板（`onBlur` 且 `relatedTarget` 在面板外）且鼠标不在面板内时，重新挂载 5 秒空闲定时器。
  3. **存在待审批的 L1/L2 人工确认卡（`activeConfirmRequest !== null`）**：即使面板当前处于贴边收起态，一旦 AI 触发高风险写操作确认，立即清空所有收起定时器并自动滑出面板，确保操作员第一时间看到内联确认卡与变更 Diff。
  4. **移动端窄屏视口（`isPhone === true`）**：底部抽屉模式下恒定展开，由关闭按钮显式收起。

### 4. 可直接复用的参考 CSS 与状态机代码骨架

```css
/* 1. 隔离 View Transitions 快照，彻底消除路由切换时浮空面板闪烁 */
::view-transition-group(ai-sidebar),
::view-transition-old(ai-sidebar),
::view-transition-new(ai-sidebar) {
  animation: none;
  mix-blend-mode: normal;
}
::view-transition-old(ai-sidebar) {
  display: none;
}

/* 2. 全局右侧浮空容器与丝滑贴边滑出面板 */
.ai-sidebar {
  position: fixed;
  top: 12px;
  right: 12px;
  bottom: 12px;
  width: 400px;
  max-width: calc(100vw - 24px);
  z-index: 108;
  display: flex;
  flex-direction: column;
  pointer-events: none;
  overscroll-behavior: contain;
  view-transition-name: ai-sidebar;
}
.ai-panel {
  pointer-events: auto;
  flex: 1;
  height: 100%;
  min-height: 0;
  display: flex;
  flex-direction: column;
  background: var(--surface, #ffffff);
  border-radius: 14px;
  box-shadow:
    0 0 0 1px rgb(23 23 26 / 0.08),
    0 18px 48px -8px rgb(23 23 26 / 0.18);
  overflow: hidden;
  overscroll-behavior: contain;
  transform: translate3d(0, 0, 0);
  opacity: 1;
  transition:
    transform 380ms cubic-bezier(0.32, 0.72, 0, 1),
    opacity 220ms ease,
    box-shadow 220ms ease;
}
@media (min-width: 720px) {
  @starting-style {
    .ai-panel {
      transform: translate3d(calc(100% + 24px), 0, 0);
      opacity: 0;
    }
  }
}
.ai-sidebar[data-collapsed="true"] .ai-panel {
  transform: translate3d(calc(100% + 24px), 0, 0);
  opacity: 0;
  pointer-events: none;
  transition:
    transform 460ms cubic-bezier(0.4, 0, 0.2, 1),
    opacity 260ms ease 180ms,
    box-shadow 220ms ease;
}

/* 3. 右侧 10px 全高唤醒感应带与 34px 贴边浮标把手 */
.ai-edge-sensor {
  position: fixed;
  right: 0;
  top: 12px;
  bottom: 12px;
  width: 10px;
  z-index: 108;
  pointer-events: auto;
}
.ai-edge-tab {
  position: fixed;
  right: 0;
  top: 50%;
  transform: translate3d(0, -50%, 0);
  opacity: 1;
  z-index: 108;
  pointer-events: auto;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  width: 34px;
  padding: 12px 0;
  border: 1px solid rgb(23 23 26 / 0.1);
  border-right: 0;
  border-radius: 12px 0 0 12px;
  background: var(--surface, #ffffff);
  color: var(--ink-2, #3c3c43);
  box-shadow:
    0 0 0 1px rgb(23 23 26 / 0.04),
    -6px 10px 26px -6px rgb(23 23 26 / 0.16);
  cursor: pointer;
  transition:
    transform 320ms cubic-bezier(0.32, 0.72, 0, 1) 160ms,
    opacity 220ms ease 160ms,
    background-color 140ms ease,
    box-shadow 180ms ease;
}
@starting-style {
  .ai-edge-tab {
    transform: translate3d(100%, -50%, 0);
    opacity: 0;
  }
}
.ai-edge-tab:hover,
.ai-edge-tab:focus-visible {
  transform: translate3d(-2px, -50%, 0);
  background: var(--fill, #f7f7f8);
  transition-delay: 0ms;
}

/* 4. 面板展开时，顶部接管胶囊在剩余工作区内居中避让（防止 1280px 撞头） */
@media (min-width: 720px) {
  .takeover-bar-docked {
    left: 16px;
    right: 424px;
    width: fit-content;
    max-width: calc(100vw - 440px);
    margin-inline: auto;
    transform: none;
  }
  .toast-layer-docked {
    right: 428px;
  }
}
```

```tsx
export const EDGE_HIDE_DELAY_MS = 500;
export const INITIAL_IDLE_HIDE_DELAY_MS = 5000;

export function useFloatingEdgeAutoHide({
  open,
  isPhone,
  running,
  hasActiveConfirm,
  panelRef,
  edgeHideDelayMs = EDGE_HIDE_DELAY_MS,
  initialIdleDelayMs = INITIAL_IDLE_HIDE_DELAY_MS,
}: {
  open: boolean;
  isPhone: boolean;
  running: boolean;
  hasActiveConfirm: boolean;
  panelRef: React.RefObject<HTMLDivElement | null>;
  edgeHideDelayMs?: number;
  initialIdleDelayMs?: number;
}) {
  const [pinned, setPinned] = useState(false);
  const [collapsedToEdge, setCollapsedToEdge] = useState(false);

  const pinnedRef = useRef(pinned);
  pinnedRef.current = pinned;
  const isPhoneRef = useRef(isPhone);
  isPhoneRef.current = isPhone;
  const runningRef = useRef(running);
  runningRef.current = running;
  const confirmRef = useRef(hasActiveConfirm);
  confirmRef.current = hasActiveConfirm;
  const pointerInsideRef = useRef(false);
  const wasOpenRef = useRef(false);

  const collapseTimerRef = useRef<ReturnType<typeof setTimeout> | null>(null);
  const initialIdleTimerRef = useRef<ReturnType<typeof setTimeout> | null>(null);

  const clearAllTimers = () => {
    if (collapseTimerRef.current) clearTimeout(collapseTimerRef.current);
    if (initialIdleTimerRef.current) clearTimeout(initialIdleTimerRef.current);
    collapseTimerRef.current = null;
    initialIdleTimerRef.current = null;
  };

  useEffect(() => () => clearAllTimers(), []);

  // 每次重新打开面板时默认展开，并重置指针曾进入标记
  useEffect(() => {
    clearAllTimers();
    if ((open && !wasOpenRef.current) || !open) {
      pointerInsideRef.current = false;
      setCollapsedToEdge(false);
    }
    wasOpenRef.current = open;
  }, [open]);

  const isFocusInsidePanel = () =>
    typeof document !== "undefined" &&
    document.activeElement !== null &&
    document.activeElement !== document.body &&
    Boolean(panelRef.current?.contains(document.activeElement));

  const effectiveCollapsed =
    !isPhone && !pinned && !hasActiveConfirm && collapsedToEdge;

  const armInitialIdleTimer = () => {
    if (initialIdleTimerRef.current) clearTimeout(initialIdleTimerRef.current);
    if (
      !open ||
      effectiveCollapsed ||
      pinnedRef.current ||
      isPhoneRef.current ||
      confirmRef.current ||
      runningRef.current ||
      pointerInsideRef.current
    ) {
      return;
    }
    initialIdleTimerRef.current = setTimeout(() => {
      initialIdleTimerRef.current = null;
      if (
        !pointerInsideRef.current &&
        !pinnedRef.current &&
        !isPhoneRef.current &&
        !confirmRef.current &&
        !runningRef.current &&
        !isFocusInsidePanel()
      ) {
        setCollapsedToEdge(true);
      }
    }, initialIdleDelayMs);
  };

  // 钉住、切窄屏或收到 L1/L2 人工确认请求时立即自动滑出
  useEffect(() => {
    if (pinned || isPhone || hasActiveConfirm) {
      clearAllTimers();
      setCollapsedToEdge(false);
    }
  }, [pinned, isPhone, hasActiveConfirm]);

  // 首次唤出后 5s 未移入鼠标则自动贴边收起
  useEffect(() => {
    if (!open || effectiveCollapsed || pinned || isPhone || hasActiveConfirm || running) {
      if (initialIdleTimerRef.current) clearTimeout(initialIdleTimerRef.current);
      return;
    }
    if (!pointerInsideRef.current) armInitialIdleTimer();
    return () => {
      if (initialIdleTimerRef.current) clearTimeout(initialIdleTimerRef.current);
    };
  }, [open, effectiveCollapsed, pinned, isPhone, hasActiveConfirm, running]);

  const onPanelMouseEnter = () => {
    pointerInsideRef.current = true;
    clearAllTimers();
  };

  const onPanelMouseLeave = (e: React.MouseEvent<HTMLDivElement>) => {
    // 贴近窗口右边缘滑出（如拖动滚动条）时不误判为离开面板
    if (window.innerWidth >= 720 && e.clientX >= window.innerWidth - 14) return;
    pointerInsideRef.current = false;
    if (pinnedRef.current || isPhoneRef.current || confirmRef.current) return;
    clearAllTimers();
    collapseTimerRef.current = setTimeout(() => {
      collapseTimerRef.current = null;
      if (!pointerInsideRef.current && !pinnedRef.current && !isPhoneRef.current && !confirmRef.current) {
        setCollapsedToEdge(true);
      }
    }, edgeHideDelayMs);
  };

  const expandFromEdge = () => {
    clearAllTimers();
    setCollapsedToEdge(false);
  };

  return {
    pinned,
    setPinned,
    effectiveCollapsed,
    expandFromEdge,
    onPanelMouseEnter,
    onPanelMouseLeave,
    armInitialIdleTimer,
    pointerInsideRef,
  };
}
```

---

## 二、参考设计二：纯 GPU 合成层驱动的全局 AI 操作光效（Ambient Takeover Aura & Target Ring）

在真实运维场景里，AI 完成一次多步任务往往经历「3 到 8 秒模型流式思考（`standby`）-> 几十毫秒页面点击填表（`acting`）-> 再次流式思考」的循环。如果只在 `acting` 的几十毫秒里闪一下边框，操作员在漫长的 `standby` 阶段会误以为 AI 还没开始工作而顺手滚动或点击页面，或者在面板贴边收起后完全不知道后台任务做到哪一步了（详见 [02-pitfalls-and-fixes.md](./02-pitfalls-and-fixes.md) 坑 18）。

### 1. 零布局与零重绘开销（0ms Layout / Paint Cost）的合成层原则

企业管理台底层通常铺着几百个 DOM 单元格的数据表格。如果在全视口遮罩上直接对 `box-shadow`、`border-color` 或 `background-position` 做无限循环关键帧动画，浏览器每一帧都会在主线程触发大面积重绘（Paint），导致流式打字和表格滚动掉帧。

**工程解法是静态阴影分层 + 仅动画 `transform` 与 `opacity`**：
- 把静态渐变和 `box-shadow` 预先画在 `position: fixed; pointer-events: none` 的容器及 `::before` / `::after` 伪元素上，并通过 `will-change: transform, opacity` 提升为独立 GPU 合成层；
- 运行期关键帧**只修改 `transform: translate3d(...)` / `scale(...)` 和 `opacity`**，全程由合成器线程处理，主线程 Layout 与 Paint 开销恒为 `0ms`。

### 2. 五处协同视觉反馈设计

1. **全视口柔和内发光与顶部流光束（`.takeover-aura`）**：通过 `popover="manual"` + `bindPersistentLayer` 挂载在浏览器 Top Layer，跨越所有 `phase !== "idle"` 阶段常驻。底框提供柔和蓝色内发光（`acting` 阶段略微提亮边缘对比度），`::before` 伪元素驱动一条 `2.5px` 高的顶部青蓝渐变光束沿视口顶边平滑扫过，`::after` 伪元素以 `2.4s` 周期做柔和透明度呼吸。
2. **顶部接管胶囊脉冲信标与双动作分离（`.takeover-bar` + `.takeover-beacon`）**：胶囊左侧设置 `8px` 蓝色信标点，通过 `::after` 扩散环（`scale(0.85)` 到 `scale(1.75)`）传达活跃心跳；右侧按钮明确拆分为**「暂停」**（临时让出工作区查看页面，不丢失工具链上下文与已打开的确认卡）和**「结束接管」**（立即中止本次运行循环）。若暂停期间操作员手动切到了其他路由，文案自动切换为路由偏移提示（`routeDrifted`）。
3. **浮空面板边框与贴边把手呼吸同步（`.ai-panel-running` + `.ai-edge-tab-running`）**：面板展开且处于运行态时，外框叠加蓝色呼吸描边；当面板向右贴边收起为 `34px` 浮标把手时，把手本身同步点亮蓝色边框与 `7px` 的 `.ai-edge-beacon-running` 脉冲灯（触达轮次上限等待「继续」时则切为暖琥珀色 `.ai-edge-beacon-paused`），让用户即便收起面板读表也能用余光感知 AI 状态。
4. **L1/L2 确认目标控件高亮环（`[data-agent-confirm-target="true"]`）**：当侧栏弹出内联确认卡等待人工点「批准」时，自动给页面上即将被点击或提交的目标 DOM 元素挂上暖琥珀色高亮外框与柔和呼吸偏置（`outline-offset: 2px <-> 4px`），视线无需在页面上盲找目标按钮。
5. **暂停态静态暖琥珀色与 `prefers-reduced-motion` 无障碍降级**：一旦进入 `paused` 状态（无论是点「暂停」、按 `Esc` 还是滚轮触碰主页面），全视口光环、顶部信标与贴边把手立即冻结动画（`animation-play-state: paused`）并切换为静态暖琥珀色（`rgb(242 165 22)`），用色彩与动静对比直觉传达「AI 已挂起让权」。所有循环关键帧统一包裹在 `@media (prefers-reduced-motion: no-preference)` 中，并在 `prefers-reduced-motion: reduce` 下彻底关闭过渡与动画。

### 3. 可直接复用的参考 CSS

```css
/* 1. Top Layer 全视口接管光环与顶部流光束（仅驱动 transform 与 opacity） */
.takeover-layer {
  position: fixed;
  inset: 0;
  margin: 0;
  padding: 0;
  border: 0;
  width: 100vw;
  height: 100dvh;
  background: transparent;
  pointer-events: none;
  overflow: visible;
  z-index: 115;
}
.takeover-aura {
  position: fixed;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
  box-shadow:
    inset 0 0 0 1.5px rgb(59 123 240 / 0.55),
    inset 0 0 28px -4px rgb(59 123 240 / 0.22),
    inset 0 12px 36px -12px rgb(56 189 248 / 0.18);
  transition: box-shadow 240ms ease;
}
.takeover-aura-acting {
  box-shadow:
    inset 0 0 0 1.75px rgb(59 123 240 / 0.72),
    inset 0 0 34px -4px rgb(59 123 240 / 0.28),
    inset 0 14px 42px -10px rgb(56 189 248 / 0.24);
}
.takeover-aura::before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  width: 44%;
  height: 2.5px;
  border-radius: 999px;
  background: linear-gradient(
    90deg,
    transparent 0%,
    rgb(59 123 240 / 0.35) 22%,
    rgb(56 189 248 / 0.96) 50%,
    rgb(59 123 240 / 0.35) 78%,
    transparent 100%
  );
  transform: translate3d(64%, 0, 0);
  opacity: 0.75;
  will-change: transform, opacity;
}
.takeover-aura::after {
  content: "";
  position: absolute;
  inset: 0;
  pointer-events: none;
  box-shadow:
    inset 0 0 0 1px rgb(56 189 248 / 0.36),
    inset 0 0 42px -8px rgb(59 123 240 / 0.22);
  opacity: 0.45;
  will-change: opacity;
}
@media (prefers-reduced-motion: no-preference) {
  .takeover-aura::before {
    animation: takeover-beam 2.6s cubic-bezier(0.35, 0, 0.25, 1) infinite;
  }
  .takeover-aura::after {
    animation: takeover-breathe 2.4s ease-in-out infinite;
  }
}

/* 暂停态：冻结动画并切换为静态暖琥珀色 */
.takeover-aura-paused {
  box-shadow:
    inset 0 0 0 1.5px rgb(242 165 22 / 0.62),
    inset 0 0 26px -6px rgb(242 165 22 / 0.2),
    inset 0 10px 30px -12px rgb(242 165 22 / 0.16);
}
.takeover-aura-paused::before {
  background: linear-gradient(90deg, transparent 0%, rgb(242 165 22 / 0.85) 50%, transparent 100%);
  animation-play-state: paused;
  opacity: 0.65;
}
.takeover-aura-paused::after {
  box-shadow:
    inset 0 0 0 1px rgb(242 165 22 / 0.34),
    inset 0 0 32px -8px rgb(242 165 22 / 0.18);
  animation-play-state: paused;
  opacity: 0.4;
}

@keyframes takeover-beam {
  0% {
    transform: translate3d(-105%, 0, 0);
    opacity: 0.55;
  }
  50% {
    opacity: 1;
  }
  100% {
    transform: translate3d(235%, 0, 0);
    opacity: 0.55;
  }
}
@keyframes takeover-breathe {
  0%, 100% { opacity: 0.24; }
  50% { opacity: 0.82; }
}

/* 2. 顶部接管控制胶囊与脉冲信标 */
.takeover-bar {
  position: fixed;
  top: 12px;
  left: 50%;
  transform: translateX(-50%);
  pointer-events: auto;
  display: inline-flex;
  align-items: center;
  gap: 9px;
  height: 36px;
  max-width: calc(100vw - 24px);
  padding: 0 8px 0 14px;
  border-radius: 999px;
  background: var(--surface, #ffffff);
  color: var(--ink, #17171a);
  box-shadow:
    0 0 0 1px rgb(59 123 240 / 0.2),
    0 12px 32px -4px rgb(23 23 26 / 0.18);
  font-size: 12.5px;
  font-weight: 500;
  white-space: nowrap;
}
.takeover-beacon {
  position: relative;
  flex: none;
  width: 8px;
  height: 8px;
  border-radius: 999px;
  background: var(--info, #3b7bf0);
  box-shadow: 0 0 0 3px rgb(59 123 240 / 0.22);
}
.takeover-beacon::after {
  content: "";
  position: absolute;
  inset: -3px;
  border-radius: 999px;
  border: 1.5px solid rgb(59 123 240 / 0.6);
  opacity: 0.5;
}
@media (prefers-reduced-motion: no-preference) {
  .takeover-beacon::after {
    animation: ai-beacon-ping 1.8s cubic-bezier(0.2, 0.8, 0.2, 1) infinite;
  }
}
.takeover-beacon-paused {
  background: var(--warn, #f2a516);
  box-shadow: 0 0 0 3px rgb(242 165 22 / 0.24);
}
.takeover-beacon-paused::after {
  animation: none;
  opacity: 0;
}
@keyframes ai-beacon-ping {
  0% {
    transform: scale(0.85);
    opacity: 0.85;
  }
  75%, 100% {
    transform: scale(1.75);
    opacity: 0;
  }
}

/* 3. 运行态浮空面板与贴边把手光效同步 */
.ai-panel-running {
  box-shadow:
    0 0 0 1.5px rgb(59 123 240 / 0.48),
    0 0 26px -4px rgb(59 123 240 / 0.18),
    0 18px 48px -8px rgb(23 23 26 / 0.18);
}
.ai-edge-tab-running {
  color: var(--info-ink, #2257c4);
  border-color: rgb(59 123 240 / 0.45);
  box-shadow:
    0 0 0 1px rgb(59 123 240 / 0.25),
    -6px 10px 28px -4px rgb(59 123 240 / 0.24);
}
.ai-edge-tab-paused {
  color: var(--warn-ink, #8a5a00);
  border-color: rgb(242 165 22 / 0.5);
}
.ai-edge-beacon {
  position: relative;
  width: 7px;
  height: 7px;
  border-radius: 999px;
  background: var(--idle, #b4b4bb);
}
.ai-edge-beacon-running {
  background: var(--info, #3b7bf0);
  box-shadow: 0 0 0 3px rgb(59 123 240 / 0.22);
}
.ai-edge-beacon-running::after {
  content: "";
  position: absolute;
  inset: -3px;
  border-radius: 999px;
  border: 1.5px solid rgb(59 123 240 / 0.55);
  opacity: 0.55;
}
@media (prefers-reduced-motion: no-preference) {
  .ai-edge-beacon-running::after {
    animation: ai-beacon-ping 1.8s cubic-bezier(0.2, 0.8, 0.2, 1) infinite;
  }
}
.ai-edge-beacon-paused {
  background: var(--warn, #f2a516);
  box-shadow: 0 0 0 3px rgb(242 165 22 / 0.24);
}

/* 4. L1/L2 待确认目标控件高亮环 */
[data-agent-confirm-target="true"] {
  position: relative;
  outline: 2px solid var(--warn, #f2a516) !important;
  outline-offset: 2px !important;
  box-shadow:
    0 0 0 5px rgb(242 165 22 / 0.24),
    0 0 18px -2px rgb(242 165 22 / 0.32) !important;
}
@media (prefers-reduced-motion: no-preference) {
  [data-agent-confirm-target="true"] {
    animation: confirm-target-pulse 1.8s ease-in-out infinite;
  }
}
@keyframes confirm-target-pulse {
  0%, 100% { outline-offset: 2px; }
  50% { outline-offset: 4px; }
}

/* 5. 全局减弱动态效果无障碍兜底 */
@media (prefers-reduced-motion: reduce) {
  .takeover-aura::before,
  .takeover-aura::after,
  .takeover-beacon::after,
  .ai-edge-beacon-running::after,
  [data-agent-confirm-target="true"] {
    animation: none !important;
    transition: none !important;
  }
}
```

---

## 三、参考设计三：可折叠 `<details>` 工具调用卡片、无文字「继续」条与零 XSS 流式 GFM Markdown 渲染

在 `400px` 宽的助手面板里，消息流既要容纳多达十几步的连续工具调用，又要渲染带宽表格和长代码块的流式回复。如果工具卡片只是黑盒显示一行 `act`，用户在排障时看不出传了什么参数、返回了什么错误；反过来如果把 JSON 全量铺开，两步调用就会刷满整个屏幕。

### 1. 原生 `<details class="ai-tool-card">` 可折叠工具调用卡片

使用浏览器原生 `<details>` + `<summary>` 替代死板的状态胶囊，兼具零额外状态开销、键盘无障碍（原生 `Enter` / `Space` 展开）与高信息密度：

- **单行高密度摘要（`.ai-tool-summary`）**：左侧放置随 `[open]` 自动旋转 `90deg` 的箭头图标与等宽工具名（如 `snapshot`、`query`、`act`）；中间单行省略展示可读步骤摘要（例如 `snapshot` 展示 `/batches · 14`，`act` 将合并步骤提炼为 `fill 名称 -> press 保存 (+1)`，`query` 提炼为 `数据列表 · "关键词"`）；最右侧对齐单步执行耗时（`durationMs`，对应真实执行耗时 `execDurationMs`）与三态徽标（蓝色 `...` 运行中、绿色 `OK` 成功、红色 `errorCode` 失败）。
- **按需展开格式化载荷（`.ai-tool-body`）**：点击任意工具行，展开上下分栏的「调用参数」与「返回结果」`<pre class="ai-tool-pre">`，对 JSON 自动做 2 空格缩进美化并限制单块最大展示长度（`MAX_TOOL_PAYLOAD_CHARS = 12_000`），避免超大快照撑卡 DOM。运维与前端开发可直接从展开结果中核对 `overlayClosed`、`dirtyDiscardPromptOpen` 等弹窗收敛信号或排查重名报错（详见 [02-pitfalls-and-fixes.md](./02-pitfalls-and-fixes.md) 坑 20）。
- **展开时不抢滚动条位置**：在 `<details onToggle>` 与 `.ai-messages onScroll` 中仅根据距离底部的阈值（`scrollHeight - scrollTop - clientHeight <= 56`）更新 `stickToBottomRef.current`。当用户上滑翻看并点开历史某一步工具卡片时，后续流式增量不会粗暴地把滚动条拽回最底部（详见 [02-pitfalls-and-fixes.md](./02-pitfalls-and-fixes.md) 坑 18）。

### 2. 零第三方 HTML 注入的轻量流式 GFM Markdown AST 渲染器

企业管理台里的 AI 回复经常包含从设备日志、工单备注或外部输入里摘录的原始字符串。如果引入带 HTML 直通解析的第三方重型富文本管线并通过 `dangerouslySetInnerHTML` 注入页面，稍有配置疏漏就会引入存储型/反射型 XSS；同时在 SSE 逐字流式输出阶段，未闭合的围栏代码块和半截表格也很容易引起排版跳动。

我们在生产环境验证了一套**零外部依赖、纯 React 虚拟节点（`ReactNode` AST）输出**的轻量流式 GFM 渲染器，核心设计要点如下：

- **流式未闭合块天然容错**：行级块解析器（`parseBlocks`）遇到开头为 ```` ``` ```` 或 `~~~` 的围栏行时，若流式尚未收到闭合围栏，直接将剩余行安全收敛为当前 `codeblock` 节点实时渲染；GFM 表格一旦识别出表头行与对齐分隔行（`| --- | :---: |`），后续流式到达的每一行实时追加为 `<tr>` 并在列数不足时自动补空单元格，零闪烁、零崩溃。
- **思考链折叠（`<details class="ai-reasoning">`）**：推理模型的增量思考流（`delta.reasoning_content ?? delta.reasoning`，或上游网关拆分出的 `<think>` 思考段）统一折叠进 `<details class="ai-reasoning"><summary>思考过程</summary><pre>...</pre></details>`，既保留推理透明度，又不喧宾夺主掩盖正文结论。
- **严格链接协议白名单（`classifySafeHref`）**：彻底禁止原始 HTML 标签解析，所有 Markdown 链接 `[label](href)` 与图片链接统一经过 `classifySafeHref` 校验，**仅放行 `https://`、`http://`、`mailto:` 以及单斜杠站内相对路径 `/...`**（显式拦截 `//` 协议相对路径、`/\` 反斜杠绕过、控制字符以及 `javascript:` / `data:` / `vbscript:` 伪协议）。外链自动注入 `target="_blank" rel="noreferrer noopener"`，不合规链接一律自动降级渲染为纯文本标签。
- **横向滚动隔离与纵向滚轮顺畅传递**：`.ai-md-table-wrap`、`.ai-markdown pre` 与 `.ai-tool-pre` 必须将 `overscroll-behavior` 拆写为 **`overscroll-behavior-x: contain; overscroll-behavior-y: auto;`**，并在侧边栏边界滚轮守卫 `canScrollWithinSidebar` 的纵向分支中显式跳过仅横向滚动的 `.ai-md-table-wrap` 与 `.ai-markdown pre`。这样光标悬停在宽表格上上下滚轮时，纵向滚动能顺畅冒泡给 `.ai-messages`，而到达消息列表顶底边界时又能严密阻断向底层主工作区的滚轮穿透（详见 [02-pitfalls-and-fixes.md](./02-pitfalls-and-fixes.md) 坑 17）。

### 3. 零文本污染的内联与底栏双入口「继续」交互

多页巡检或批量核对任务触达单轮工具上限（如 `MAX_TOOL_ROUNDS = 30`）、被操作员手动点「停止」或遇到输出长度截断时，如果让用户在输入框手工敲入 `"继续"` 发送，会在对话上下文里插入一条生硬的人类文本气泡，往往诱发模型重新寒暄甚至推翻前序计划（详见 [02-pitfalls-and-fixes.md](./02-pitfalls-and-fixes.md) 坑 21）。

参考交互将「继续」做成**双入口零文本续跑**：
1. **工具循环 `finally` 兜底闭合**：每轮执行 `turn.toolCalls` 时，在 `finally` 块检查所有未写入响应的 `tool_call_id`，自动补齐 `{ role: "tool", tool_call_id, name, content: JSON.stringify({ ok: false, errorCode: "user_rejected", stopped: true }) }`，确保无论何时点击「停止」或「结束接管」，底层 `wireHistory` 永远满足 OpenAI 兼容接口的 `tool_calls -> tool` 成对闭合约束，下一轮续跑绝不触发 `400 Bad Request`。
2. **消息尾内联提示卡 + 输入框底栏双按钮**：暂停后同时在当前消息末尾渲染 `.ai-continue-callout` 暖色提示条（附主色「继续」按钮）以及输入框左下角快捷「继续」按钮，无论用户视线停留在消息区还是输入区都能一键续跑。
3. **原生工具尾直接恢复推理**：点击「继续」后立即清除暂停提示条；若 `wireHistory` 末尾已经是 `role: "tool"` 或 `role: "user"`，**不向 UI 也不向 `wireHistory` 注入任何额外用户文字**，直接携带当前 `wireHistory` 进入下一轮 `runConversationLoop`（仅当纯文本回答因 `finish_reason === "length"` 停在 `role: "assistant"` 时，才在底层请求临时附带一条不进 UI 气泡的续写指令）。

### 4. 可直接复用的参考代码与样式片段

```css
/* 1. 可折叠 <details> 工具调用卡片 */
.ai-tool-steps {
  display: grid;
  gap: 5px;
  min-width: 0;
}
.ai-tool-card {
  min-width: 0;
  border-radius: 8px;
  background: var(--fill, #f7f7f8);
  border: 1px solid var(--line, #ebebed);
  font-size: 12px;
  color: var(--ink-2, #3c3c43);
  overflow: hidden;
}
.ai-tool-card[open] {
  border-color: var(--line-strong, #dcdce0);
}
.ai-tool-summary {
  list-style: none;
  display: flex;
  align-items: center;
  gap: 6px;
  min-width: 0;
  padding: 5px 8px;
  cursor: pointer;
  user-select: none;
}
.ai-tool-summary::-webkit-details-marker {
  display: none;
}
.ai-tool-summary:hover {
  background: var(--fill-strong, #efeff1);
}
.ai-tool-chevron {
  flex: none;
  color: var(--ink-3, #6b6b74);
  transition: transform 140ms ease;
}
.ai-tool-card[open] > .ai-tool-summary .ai-tool-chevron {
  transform: rotate(90deg);
}
.ai-tool-name {
  flex: none;
  font-family: var(--mono, ui-monospace, monospace);
  font-size: 11.5px;
  font-weight: 500;
  color: var(--ink, #17171a);
}
.ai-tool-sub {
  flex: 1;
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  color: var(--ink-3, #6b6b74);
  font-family: var(--mono, ui-monospace, monospace);
  font-size: 11px;
}
.ai-tool-meta {
  margin-left: auto;
  flex: none;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-variant-numeric: tabular-nums;
}
.ai-tool-body {
  display: grid;
  gap: 8px;
  padding: 8px;
  border-top: 1px solid var(--line, #ebebed);
  background: var(--surface, #ffffff);
}

/* 2. 横向滚动隔离 + 纵向滚轮放行（严禁简写为 overscroll-behavior: contain） */
.ai-tool-pre {
  margin: 0;
  padding: 7px 9px;
  max-height: 220px;
  overflow: auto;
  overscroll-behavior-x: contain;
  overscroll-behavior-y: auto;
  border-radius: 6px;
  background: var(--fill, #f7f7f8);
  border: 1px solid var(--line, #ebebed);
  font-family: var(--mono, ui-monospace, monospace);
  font-size: 11.5px;
  line-height: 1.5;
  white-space: pre-wrap;
  word-break: break-word;
}
.ai-markdown pre,
.ai-md-table-wrap {
  max-width: 100%;
  overflow-x: auto;
  overscroll-behavior-x: contain;
  overscroll-behavior-y: auto;
}
```

```tsx
const CONTROL_CHAR_RE = /[\u0000-\u001f\u007f]/;

/** 严格校验 Markdown 链接协议白名单，阻断 javascript:/data:/协议相对路径 XSS */
export function classifySafeHref(
  rawHref: string,
): { safeHref: string; external: boolean } | null {
  const trimmed = rawHref.trim();
  if (!trimmed || CONTROL_CHAR_RE.test(trimmed)) return null;
  if (/^https?:\/\/\S+$/i.test(trimmed)) {
    return { safeHref: trimmed, external: true };
  }
  if (/^mailto:\S+$/i.test(trimmed)) {
    return { safeHref: trimmed, external: false };
  }
  if (
    trimmed.startsWith("/") &&
    !trimmed.startsWith("//") &&
    !trimmed.startsWith("/\\") &&
    !/\s/.test(trimmed)
  ) {
    return { safeHref: trimmed, external: false };
  }
  return null;
}

/** 零文字污染「继续」续跑：直接从已闭合的 role:"tool" | "user" 上下文恢复下一轮推理 */
const handleContinue = () => {
  if (runningRef.current) return;
  const currentHistory = wireHistoryRef.current;
  const lastWire = currentHistory[currentHistory.length - 1];
  if (!lastWire) return;

  stickToBottomRef.current = true;
  commitItems(clearPauseCallouts);
  setCanContinue(false);

  if (lastWire.role === "tool" || lastWire.role === "user") {
    void runConversationLoop(currentHistory, ensureSessionId());
    return;
  }
  // 仅纯文本输出触达 max_tokens 长度截断时，底层附带临时续写提示且不在 UI 渲染用户气泡
  void runConversationLoop(currentHistory, ensureSessionId(), {
    role: "user",
    content: "Continue from the exact point you stopped.",
  });
};
```

---

## 四、参考设计四：用户级云端会话归档交互、紧凑顶栏布局与管理端热重载设置页

当 AI 助手从「技术原型」走向全员日常使用的生产工具后，产品体验需要解决三个收尾问题：一是如何在 `400px` 窄面板里放下会话管理与排障入口而不显得拥挤；二是普通员工的「个人偏好」页不应出现令人困惑的开发者开关；三是运维开启或轮换线上模型密钥时不应被迫重启业务容器。

### 1. 400px 面板紧凑顶栏布局与个人账户页减负

- **主顶栏（`.ai-head`，`48px` 高）聚焦五项高频图标动作**：左侧为助手图标与标题，右侧紧凑排列 `+ 新建对话`、`历史对话`（带 `aria-pressed` 展开态）、`复制脱敏诊断`（复制成功后 1.8 秒内切换为对勾反馈）、`钉住 / 取消钉住`（Pin）与 `关闭`。
- **条件副栏（`.ai-subbar`，`30px` 高）与内嵌历史抽屉（`.ai-history-panel`）**：一旦进入有效会话，顶栏下方展示 `N 条消息` 计数与实时云端同步徽标（`保存中...` / `已云端归档` / `同步失败`）。点击 `历史对话` 时在副栏下方展开限高 `56%` 的内嵌会话列表，展示自动提取的首句标题、消息条数胶囊、按当前用户时区格式化的更新时间以及单条删除按钮，无需跳出当前业务页面。
- **彻底净化普通用户的「个人账户 / 偏好设置」页**：由于浏览器原生 WebMCP 在本地标签页内运行、零服务端配额消耗且完全复用同一套 RBAC 与确认护栏，推荐在管理台默认向浏览器注册 WebMCP（详见 [01-architecture-and-enterprise-adaptation.md](./01-architecture-and-enterprise-adaptation.md)）。这样普通用户的个人设置页只保留纯粹的显示名、语言、时区与修改密码，**不放任何 WebMCP 开发者开关或晦涩的协议说明**；遇到线上 AI 操作异常需要报障时，直接点击 AI 面板顶栏的「复制脱敏诊断」图标即可一键导出白名单 JSON（详见 [03-diagnostics-and-testing.md](./03-diagnostics-and-testing.md)）。

### 2. 前端 `SessionArchiveQueue` 串行合并归档模式

如果支持用户级云端会话归档（如 `GET / PUT / DELETE /api/v1/ai/sessions`，后端严格按 `(id, user_id)` 隔离，跨用户访问一律返回 `404`），前端绝不能在每次消息更新时直接并发调用 `fetch(..., { method: "PUT" })`。在流式多轮工具执行或用户快速追问期间，并发 `PUT` 在弱网乱序到达时会用旧轮次覆盖新轮次；删除会话或切换登录账号时，飞行中的旧请求还会导致「删而复生」或跨会话状态污染。

推荐在前端封装一个轻量的 **`SessionArchiveQueue` 串行合并队列**：

- **单飞串行 + 脏快照合并（Dirty Coalescing）**：每个 `sessionId` 最多只允许 1 个 `PUT` 请求在飞行中（`inFlight`）；飞行期间产生的所有新工具步或新消息只覆盖更新 `pending.set(sessionId, latestSnapshot)`。前一个 `PUT` 返回后若发现 `pending` 非空，立即发出**合并后的最新一帧**，把 10 次高频中间状态自动收敛为最多 2 次有序网络写入。
- **落库前双轨清洗（Sanitization）**：归档前自动剔除尚未收到任何增量的空 `assistant` 占位壳，将中断残留的 `running` 工具步统一标记为 `stopped`，并为未闭合的 `assistant.tool_calls` 自动补齐 `stopped` 工具响应、裁剪最多保留最近 `500` 条记录，保证从另一台设备恢复会话并点击「继续」时上下文 100% 合法。
- **删除取消、切号代际隔离与本地无损降级**：单条删除时调用 `cancelSession(id)` 丢弃排队快照并忽略在途回调；检测到登录用户 `me.id` 变更时调用 `resetAll()` 递增 `generation` 代际号并清空所有会话状态；网络离线或归档接口临时不可用时仅将同步徽标标为告警态，不阻断本地正常对话与 UI 操作。

```ts
export interface PendingArchiveSnapshot<TUi, TWire> {
  title?: string;
  uiItems: readonly TUi[];
  wireMessages: readonly TWire[];
}

/** 按 sessionId 串行发送云端归档 PUT，自动合并飞行期间的高频脏更新 */
export class SessionArchiveQueue<TUi, TWire, TSaved extends { id: string }> {
  private inFlight = new Set<string>();
  private pending = new Map<string, PendingArchiveSnapshot<TUi, TWire>>();
  private cancelledSessions = new Set<string>();
  private generation = 0;

  constructor(
    private readonly saveFn: (
      sessionId: string,
      snapshot: PendingArchiveSnapshot<TUi, TWire>,
    ) => Promise<TSaved>,
    private readonly handlers: {
      onSaving?: (sessionId: string) => void;
      onSaved?: (saved: TSaved) => void;
      onError?: (sessionId: string, err: unknown) => void;
    } = {},
  ) {}

  enqueue(
    sessionId: string,
    uiItems: readonly TUi[],
    wireMessages: readonly TWire[],
    title?: string,
  ): void {
    if (!sessionId) return;
    this.cancelledSessions.delete(sessionId);
    this.pending.set(sessionId, { title, uiItems, wireMessages });
    if (!this.inFlight.has(sessionId)) {
      void this.drain(sessionId, this.generation);
    }
  }

  cancelSession(sessionId: string): void {
    this.cancelledSessions.add(sessionId);
    this.pending.delete(sessionId);
  }

  resetAll(): void {
    this.generation += 1;
    this.pending.clear();
    this.inFlight.clear();
    this.cancelledSessions.clear();
  }

  private async drain(sessionId: string, gen: number): Promise<void> {
    this.inFlight.add(sessionId);
    try {
      while (this.generation === gen && !this.cancelledSessions.has(sessionId)) {
        const next = this.pending.get(sessionId);
        if (!next) break;
        this.pending.delete(sessionId);
        this.handlers.onSaving?.(sessionId);
        try {
          const saved = await this.saveFn(sessionId, next);
          if (this.generation !== gen || this.cancelledSessions.has(sessionId)) break;
          this.handlers.onSaved?.(saved);
        } catch (err) {
          if (this.generation !== gen || this.cancelledSessions.has(sessionId)) break;
          this.handlers.onError?.(sessionId, err);
        }
      }
    } finally {
      if (this.generation === gen) {
        this.inFlight.delete(sessionId);
      }
    }
  }
}
```

### 3. 平台管理员 `/settings` 在线热重载 AI 配置表单模式

站内 AI 助手 BFF 消耗企业模型配额并持有上游 API 密钥，工程上推荐**开箱默认关闭（`ai_enabled = false`）**，由仅对平台管理员开放（如 `settings:manage` 权限）的 `/settings` 系统设置页提供在线热重载配置，数据库持久化值实时覆盖启动环境变量并记入系统审计日志（`settings.update`），保存后前端失效 `["ai", "status"]` 查询即可免重启即时呈现或收起全站 AI 助手入口。

密钥字段推荐采用**只写不回显（Write-Only Secret）表单交互模式**：

- **服务端永不返回明文密钥**：`GET /api/v1/settings` 仅返回布尔值 `ai_api_key_set` 与脱敏尾号预览 `ai_api_key_masked`（例如 `sk-••••9a2f`，短密钥统一掩码为 `••••••••`）。
- **密码框默认留空保持原值**：前端 `type="password"` 输入框初始值始终为空字符串（配合 `autoComplete="new-password"` 防止浏览器密码管理器乱填），在字段下方 `help` 文案中提示：`当前已配置密钥（sk-••••9a2f），留空保持现有密钥不变，输入新值则覆盖`。提交 `PATCH` 时若输入框为空且未勾选清除，请求体省略 `ai_api_key` 字段。
- **显式勾选清除与防 Agent 误触隔离**：当 `ai_api_key_set === true` 时，提供独立的「清除已保存的 API 密钥」复选框（勾选后禁用密码框并置空输入，提交 `clear_ai_api_key: true`）。务必给清除密钥容器加上 `data-agent-hidden="true"`，并将整个系统设置保存按钮标记为高风险人工专属（如 `data-agent-risk="l2"` 并在服务端禁止 AI 来源请求修改 `/api/v1/settings`），彻底杜绝 AI 助手在协助巡检时误改或清空自身网关凭证。

```tsx
{/* 平台管理员系统设置页：只写脱敏 API Key 与显式清除交互参考 */}
<Field
  label="上游 API 密钥"
  help={
    initial.ai_api_key_set
      ? `已配置密钥（${initial.ai_api_key_masked}）；留空保持现有密钥不变，输入新密钥将覆盖。`
      : "当前未配置密钥；若上游网关需要鉴权，请在此填入。"
  }
>
  <TextInput
    name="ai_api_key"
    type="password"
    value={draft.aiApiKey}
    disabled={draft.clearAiApiKey}
    autoComplete="new-password"
    onChange={(e) => setDraft((d) => ({ ...d, aiApiKey: e.target.value }))}
  />
</Field>

{initial.ai_api_key_set && (
  <div data-agent-hidden="true">
    <CheckboxInput
      checked={draft.clearAiApiKey}
      onChange={(clearAiApiKey) =>
        setDraft((d) => ({
          ...d,
          clearAiApiKey,
          aiApiKey: clearAiApiKey ? "" : d.aiApiKey,
        }))
      }
      label="清除已保存的 API 密钥"
    />
  </div>
)}
```

