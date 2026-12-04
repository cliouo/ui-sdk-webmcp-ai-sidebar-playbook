# 56 秒变 13 秒：AI 不用再"点"网页了

### 一文看懂 Vercel UI SDK 与 WebMCP：网页的下一个用户，不是人

> 整理自 ui-sdk.dev 官方文档、vercel-labs/ui 仓库和公开报道 · UI SDK 版本 0.1.0-beta.17 · 2026 年 11 月

---

现在的 AI 已经能替你"用浏览器"了：打开网页、看页面、移动鼠标、点按钮、填表单，ChatGPT、Claude、Gemini 都在做这件事。

如果你看过 AI 操作网页的过程，大概见过这样的场面。

你打开某个网站的后台设置页，对 AI 说："帮我把项目名改成 Atlas，地区换成欧洲，然后保存。"

接下来的一分钟里，它先对页面截图，读了**二十九万个 token** 的页面结构；然后在页面上找到项目名输入框，点一下，全选，打字；再去找地区下拉框，点开，滚动，点错一次，又重新点开……最后终于找到"保存"按钮，点了下去。

**56 秒，17 次操作，花了 1 块钱。** 改的只是两个字段。

同样的任务，换一种做法：AI 先问页面"你身上有哪些控件"，然后一句话下达"项目名改成 Atlas，地区改成欧洲，保存"。

**13 秒，2 次调用，成本只有原来的七分之一。**

这不是哪家 AI 变聪明了，变的是网页：它第一次**主动告诉 AI 自己能做什么**。

这就是 Vercel 本月开源的 **UI SDK**，加上 Chrome 正在试验的 **WebMCP**，要一起做的事。三十年来，网页只有一种用户：拿着鼠标的人。现在，它要迎来第二种用户了。

这篇文章会讲清楚三件事：

- **它们是什么**：WebMCP 是网页递给 AI 的"菜单"，UI SDK 让每个按钮、下拉框天生就能被 AI 调用；
- **为什么值得关注**：官方测试里 token 少了 92%，速度快了 4 倍，背后是"界面即 API"这个新思路；
- **怎么用起来**：你的网站接入这套东西需要几步，写几行代码。

---

## 一、为什么 AI 用网页这么费劲

开头那一分钟里，AI 每一步都在**模仿人的眼睛和手**：看截图、找位置、点击、打字。这种做法慢，费 token，还很脆弱：按钮挪个位置，或者弹层晚出现半秒，它就可能点错。

**问题不在 AI 不够聪明，而在网页从来没有为 AI 准备过使用方式。**

WebMCP 和 UI SDK 从两个方向解决这件事：

- **WebMCP**：网页主动**告诉** AI 自己能做什么；
- **UI SDK**：网页上的每个组件**天生就能被 AI 调用**。

---

## 二、WebMCP：网页递给 AI 一份菜单

### 是什么

MCP（Model Context Protocol）是让 AI 调用外部工具的通用协议，比如 Claude 能读 Linear、发 Slack，靠的就是它。

**WebMCP 把这套机制搬进了网页**：网页通过浏览器 API 登记"我提供这些工具"，浏览器里的 AI 就能直接调用，不用再模拟点击。

```js
// 网页注册一个工具：名字、说明、参数格式、执行函数
document.modelContext.registerTool({
  name: "rename_project",
  description: "修改项目名称",
  inputSchema: { type: "object", properties: { name: { type: "string" } } },
  execute: async ({ name }) => { await api.rename(name); return "ok" }
})
```

Chrome 还在试验一种更省事的写法：给 `<form>` 加上 `toolname` 和 `tooldescription` 属性，浏览器会根据表单里的输入框推断参数，自动生成一个工具。这种写法还没写进标准。

### AI 怎么知道页面上有哪些工具

AI 自己不会去"发现"，它得**连着浏览器**，向浏览器要当前页面的工具列表。

| 谁 | 怎么拿到工具 |
|---|---|
| 浏览器内置的 AI | 本来就连着浏览器，直接能读到 |
| 本地的 Claude Code 等编程助手 | 需要一座桥，目前常用 `chrome-devtools-mcp` |

用 Claude Code 连接的方法：

```bash
claude mcp add chrome-devtools --scope user -- npx -y chrome-devtools-mcp@latest \
  --categoryExperimentalWebmcp --chromeArg=--enable-features=WebMCP
```

装好以后会多出两个工具：`list_webmcp_tools`（列出当前页面有哪些工具）和 `execute_webmcp_tool`（调用某个工具）。不同版本的工具名可能不一样。

注意：它默认会**另外开一个 Chrome**，里面没有你的登录状态。`/chrome`（Claude in Chrome 扩展）目前**不支持** WebMCP。

#### 这两个参数分别管什么

命令末尾的两个参数各管一头，**缺一个都用不了**：

```
Claude Code ←── chrome-devtools-mcp ──→ Chrome ←── 网页
              ↑                          ↑
   --categoryExperimentalWebmcp    --chromeArg=--enable-features=WebMCP
   MCP 把 WebMCP 工具交给 Claude      浏览器能接收网页注册的工具
```

- **`--chromeArg=--enable-features=WebMCP`（浏览器这头）**：chrome-devtools-mcp 默认启动的是**一个独立的 Chrome**，有自己的配置目录，和你日常用的 Chrome 互不相通。所以你在日常 Chrome 的 `chrome://flags` 里打开 WebMCP，它读不到。这个参数会在启动那个 Chrome 时把 WebMCP 打开，效果等同于在 flags 里设成 Enabled。
- **`--categoryExperimentalWebmcp`（MCP 这头）**：chrome-devtools-mcp 提供给 Claude 的工具是分组的（导航、点击、截图、网络、性能……）。WebMCP 的两个工具在"实验性"分组里，**默认隐藏**。加上这个参数，Claude 才拿得到它们。

只开其中一头会怎样：

| 只开浏览器那头 | 只开 MCP 那头 |
|---|---|
| 网页注册了工具，但 Claude 没有"列出/调用"的能力，看不到也用不了 | Claude 有了这两个工具，但浏览器不支持 WebMCP，列出来永远是空的 |

#### 已经装过 chrome-devtools-mcp？多半要重新加

很多人早就装过 chrome-devtools-mcp，当时用的是默认命令，**没带这两个参数**。参数是在 `claude mcp add` 那一刻写进配置的，之后不会自动补上。先查一下：

```bash
claude mcp get chrome-devtools
```

如果 `Args` 只有 `-y chrome-devtools-mcp@latest`，说明缺参数。按查到的 Scope 删掉再加回去（下面以 user 级为例）：

```bash
claude mcp remove chrome-devtools -s user
claude mcp add chrome-devtools --scope user -- npx -y chrome-devtools-mcp@latest --categoryExperimentalWebmcp --chromeArg=--enable-features=WebMCP
```

也可以直接编辑配置文件（user 级在 `~/.claude.json`，项目级在 `.mcp.json`），在 `chrome-devtools` 的 `args` 数组里补上这两项。改完后**重启 Claude Code**，再对它说"列出当前页面的 WebMCP 工具"，能调到 `list_webmcp_tools` 就说明成功了。

补充两点：

- 如果你用 `--browserUrl` 或 `--autoConnect` **连接自己日常用的 Chrome**，那个 Chrome 不是 MCP 启动的，`--chromeArg` 对它不起作用。这种情况在 `chrome://flags` 里打开 WebMCP for testing 就行，`--categoryExperimentalWebmcp` 照样要加。
- 参数名可能随版本变化。启动报错的话，运行 `npx chrome-devtools-mcp@latest --help | grep -i webmcp` 查一下当前的写法。

### 自己动手看一眼

1. 打开 `chrome://flags`，搜索 **WebMCP for testing**（`#enable-webmcp-testing`），设为 **Enabled**，然后重启浏览器。
2. 打开 DevTools → **Application** → **WebMCP**，就能看到当前页面注册了哪些工具，也可以点 Run tool 手动运行。比如 Vercel 控制台注册了一个 `vercel.open_plugin`。

WebMCP 解决了"AI 怎么调用网页"的问题，但留下一个麻烦：**工具得一个个手写**。一个有几十个字段的后台，总不能给每个下拉框都写一遍 `registerTool`。这正是 UI SDK 要补的部分。

---

## 三、UI SDK：交互是积木，组件天生可被 AI 调用

UI SDK 是 Vercel Labs 在 **2026 年 11 月 12 日**发布的开源项目，Apache-2.0 协议，目前还是 beta。官方的定位是：

> *A library of behaviors for agents to build and drive the next generation of user interfaces.*

这句话里有两层意思：让 AI **build**（写组件），也让 AI **drive**（操作组件）。

它分三层：

| 层 | 包 | 作用 |
|---|---|---|
| 行为 | `@ui-sdk/core` | 键盘导航、焦点、选择、弹层、拖放，以及配套的 ARIA。都是测试过的积木，比如 `createPopup`、`createSelection`、`createTypeahead` |
| 组件 | `@ui-sdk/react` 等 | 约 55 个官方组合好的**无样式**组件，比如 Select、Dialog、Tabs、Date Picker、Combobox，样式自己写 |
| bridge | `@ui-sdk/react/agent` | 页面运行起来后，AI 通过它读取组件状态、调用组件动作 |

支持 React、Vue、Svelte、Solid 和 Web Components（对应 `@ui-sdk/vue`、`/svelte`、`/solid`、`/web`）。

### 第一层：AI 只负责拼积木

让 AI 写一个下拉框，外观很快就能写出来，难的是交互细节：

- 上下键能不能切换选项，Esc 能不能关闭；
- 关闭后焦点有没有回到按钮上；
- 输入字母能不能跳到对应的选项；
- 读屏软件需要的 `aria-*` 属性有没有写对。

AI 每次从头写，每次都会漏掉几项。UI SDK 把这些细节做成测试过的"行为"，AI 只要用 `definePrimitive` 把它们组合起来：

```ts
import { definePrimitive } from "@ui-sdk/core"

const muteButton = definePrimitive({
  name: "mute-button",
  state: () => ({ muted: false }),
  api: (ctx) => ({ toggle: () => ctx.store.set({ muted: !ctx.store.get().muted }) }),
  slots: (slot) => ({
    root: slot({
      attrs: (s) => ({ type: "button", "aria-pressed": String(s.muted) }),
      press: ({ api }) => api.toggle(),
    }),
  }),
})
```

同一个原语可以在五个框架里渲染，React 里用的是 `createParts`（来自 `@ui-sdk/react/primitive`）。官方 README 有一句："你不需要学怎么写这个，你的 agent 会写。"

### 第二层：组件自动登记到 bridge

这是整套方案最关键的一步。**创建 bridge 之后，页面上所有 UI SDK 组件都会自动登记**，之后新渲染出来的组件也会自动加入，不用逐个注册。AI 只需要三个动作：

```ts
import { createAgent } from "@ui-sdk/react/agent"
const agent = createAgent()

agent.snapshot()
// → [{ ref: "c1", component: "input", label: "Project name",
//      value: "Apollo", actions: ["setValue", "clear"] }]

await agent.act({ steps: [{ ref: "Project name", action: "setValue", args: ["Atlas"] }] })

await agent.query({ within: "Region", text: "Europe" })   // 在下拉框里找选项
```

| 动作 | 作用 |
|---|---|
| `snapshot()` | 看页面：列出组件、名字、当前值、现在能做哪些操作 |
| `act()` | 执行操作：可以一次执行多个步骤，按名字（不区分大小写）或编号找组件 |
| `query()` | 在 Select、Combobox 这类组件里找选项，不用先打开它 |

几个要点：

- AI **靠 `aria-label` 或 label 认出组件**。无障碍做得好的页面，AI 也用得好。
- 修改走的是组件自己的 API，会触发你原来的 `onValueChange`，并带上 `source: "agent"`，所以你的代码能分辨出这次修改是 AI 做的。
- 页面里的 Tabs 也能读：`query({ closed: true })` 会依次切到其他标签页，读完再切回来。

### 两个出口：一个 bridge，两种 AI

```
            页面上的 UI SDK 组件（自动登记）
                         ↓
              bridge = createAgent()      ← 只有一个
               ↙                    ↘
      出口 1：agentTools        出口 2：registerTools(agent)
      网站自己的 AI              浏览器里的 AI（WebMCP）
```

组件只登记一次，两个出口可以同时开着。

**出口 2：接 WebMCP，一行代码**

```ts
import { registerTools } from "@ui-sdk/react/agent"
registerTools(agent, { allow: (step) => !step.confirm })
```

前面说的"手写几十个 `registerTool`"，被这一行代替了。

**出口 1：接你网站自己的 AI 助手**

`agentTools` 不是一个函数，而是三个工具的**说明书**（名字、描述、参数格式）。你把它交给服务器上的模型，模型发起调用时，由前端交给 `agent` 去执行，再把结果送回模型。如果用 Vercel AI SDK，声明工具时不写 `execute`，这个工具就会交给浏览器执行：

```ts
// 服务端 app/api/chat/route.ts：只声明，不执行
import { agentTools } from "@ui-sdk/react/agent"
const tools = Object.fromEntries(agentTools.map(t =>
  [t.name, tool({ description: t.description, inputSchema: jsonSchema(t.inputSchema) })]))
streamText({ model: "anthropic/claude-sonnet-5.5", messages, tools })
```

```tsx
// 前端聊天组件：模型发起调用时，交给 bridge 执行
useChat({
  sendAutomaticallyWhen: lastAssistantMessageIsCompleteWithToolCalls,
  async onToolCall({ toolCall }) {
    const output = await agent[toolCall.toolName](toolCall.input)
    addToolOutput({ tool: toolCall.toolName, toolCallId: toolCall.toolCallId, output })
  },
})
```

不用 Vercel AI SDK、直接调 Claude API 也一样：告诉模型有哪些工具，模型调用时交给 `agent` 执行，再把结果还给模型。

| | `createAgent` | `registerTools` 一行 | 服务端路由 + 聊天框 |
|---|---|---|---|
| 只开出口 1 | ✅ | — | ✅ |
| 只开出口 2 | ✅ | ✅ | — |
| 两个都开 | ✅ | ✅ | ✅ |

---

## 四、到底快多少：官方的对比测试

测试任务：在项目设置页上改名、改可见性、更新两个成员和通知设置，然后保存。同一个页面分别用不同组件库实现，都由 Claude Code 加 Sonnet 完成。其他组件库靠浏览器工具模拟点击，ui-sdk 走 bridge。下面是三次运行的中位数：

| React | Base UI + 浏览器工具 | Ark UI + 浏览器工具 | **ui-sdk + bridge** | 差距 |
|---|---:|---:|---:|---:|
| 工具调用 | 17 | 19 | **2** | 少 88% |
| Token | 291.1k | 330.3k | **21.8k** | 少 92% |
| 耗时 | 56 秒 | 58 秒 | **13 秒** | 快 77% |
| 成本 | $0.138 | $0.143 | **$0.021** | 省 85% |

Vue（对比 Reka UI）和 Svelte（对比 Bits UI）的结果几乎一样，都节省了 80% 到 90%。

官方也说明了：用浏览器工具去操作 ui-sdk 的页面，成绩和其他组件库差不多。**差距不在组件本身，而在于 AI 是"看着点"还是"直接调"。** 测试代码在仓库的 `benchmarks/agent` 目录下，可以自己跑。

---

## 五、把"删除"按钮留给人：权限

| 机制 | 作用 |
|---|---|
| `allow` 回调 | 每一步执行前都要经过它，返回 false 就拒绝。WebMCP 出口还要求再设一道自己的 allow，因为浏览器里的 AI 不是你写的 |
| `data-agent-confirm="会扣 20 元"` | AI 走到这一步会停下，必须由用户确认 |
| `data-agent-secret` | AI 能往里填，但读不到值（显示为 `[redacted]`）。密码、银行卡、验证码字段默认就是这样 |
| `data-agent-hidden` | 这块区域对 AI 完全不可见，比如 AI 聊天栏自己，免得 AI 把它关掉 |

还有一条原则：**人能操作到的，AI 才能操作到。** 被 CSS 隐藏的组件、被模态弹窗挡住的组件，AI 同样碰不到。

所以网站内的 AI 聊天栏应该做成**常驻、非模态**的，比如固定在右侧的侧边栏，或者不带遮罩的悬浮窗，同时加上 `data-agent-hidden`。这样用户能一边看着 AI 改左边的表单，一边在右边看到它的说明。

---

## 六、为什么说这是一次变革

- **界面本身就是 API**：以前想让 AI 改数据，得专门给它开一套接口。现在直接调用界面就行，原有的校验、权限和保存逻辑照样生效，不用维护两套。
- **人能看着 AI 干活**：AI 改的是用户眼前的表单，用户能实时看到、随时纠正，保存前还能检查一遍。这比 AI 在后台悄悄调接口透明得多。
- **无障碍有了新的回报**：AI 靠 label 和 ARIA 认出组件。过去常被当作"加分项"的无障碍工作，现在直接决定了 AI 能不能用好你的产品。
- **AI 写，AI 用**：同一套行为积木，编程 AI 用它写组件，运行时的 AI 用它操作组件，开发和使用第一次用的是同一套东西。

### 一个场景：后台配置活动

运营在侧边栏里输入：

> "建一个双十二活动，12 月 10 号到 14 号，只开亚服和欧服，奖励选金币和抽奖券，每人限领 3 次，推送走站内信。"

AI 先 `snapshot` 看页面，再 `query` 找到区服选项，最后用一次 `act` 填完所有字段并切到推送标签页，然后回复"填好了，请检查后保存"。运营看着表单被自动填满，检查一遍，自己点保存。

---

## 七、怎么上手

1. **确认用的是 React 19 或更新版本**，React 18 不行。Vue、Svelte、Solid 换成对应的包。
2. **安装，并教会你的编程 AI**：
   ```bash
   npm install @ui-sdk/react @ui-sdk/core
   npx skills@latest add vercel-labs/ui --skill ui-sdk
   ```
   然后在 AGENTS.md 里写一句：使用前先读 `node_modules/@ui-sdk/react/docs/llms.txt`。这份文档跟着 npm 包一起发布，版本和你装的一致。
3. **先挑一个页面迁移**：选表单多、操作繁琐的页面，把上面能操作的组件改成 ui-sdk 组件，样式不变，每个组件都给出清晰的 label。原来的 CSS 选择器可能要跟着改，比如 Radix 的 `[data-state="open"]` 换成 ui-sdk 的属性。
4. **接上 bridge**：在入口创建 `createAgent()`；给危险按钮加 `data-agent-confirm`，敏感字段加 `data-agent-secret`，聊天栏加 `data-agent-hidden`；再按需要打开出口：`registerTools` 一行接 WebMCP，`agentTools` 接自己的 AI。
5. **验证**：在控制台运行 `window.agent.snapshot()`，看组件是否都在；在 DevTools 的 WebMCP 面板里看工具有没有注册上；最后对你的 AI 说"把地区改成欧洲"，看表单会不会自己变。

可以直接交给编程 AI 的任务描述：

> 用 ui-sdk 重构 XX 页面：可操作组件全部改用 ui-sdk 组件，样式不变，每个组件都要有清晰的 aria-label 或 label；危险按钮加 data-agent-confirm，敏感字段加 data-agent-secret，AI 聊天栏加 data-agent-hidden；在入口创建 createAgent，用 registerTools 注册 WebMCP；网站内 AI 改用 agentTools，在 onToolCall 里交给 agent 执行。完成后用 ui-sdk 的测试工具检查键盘、焦点和 ARIA。

---

## 八、现在要注意的

- **还是 beta**：发布 12 天就到了 beta.17，API 还会变。不建议一次把整个项目的组件库都换掉。
- **只认 UI SDK 组件**：用 shadcn、Radix 等其他库写的组件，bridge 看不到。
- **只管当前标签页**：每个浏览器标签页都有自己独立的 bridge，同一个页面开两次也互不相通。需要打开新标签页的操作，很可能会被浏览器的弹窗拦截挡住，这类操作适合交给用户自己点，或者改成在当前页内跳转。
- **WebMCP 还在实验阶段**：普通用户的浏览器默认没开启，"浏览器 AI 直接用你的网站"还要等一段时间。在自己网站里接 AI 助手，现在就可以做。

---

## 资料来源

- UI SDK 官方文档：https://ui-sdk.dev/docs （Get Started、React、Built for Agents、Connect an Agent、Permissions、WebMCP、Run the Model on Your Server）
- GitHub：https://github.com/vercel-labs/ui
- npm：https://www.npmjs.com/package/@ui-sdk/react
- InfoQ：https://www.infoq.com/news/2026/11/vercel-ui-sdk/
- WebMCP + Claude Code：https://dalenguyen.me/blog/2026-09-25-webmcp-agent-driven-chrome
- WebMCP 草案现状：https://missiongrowth.io/blog/webmcp
