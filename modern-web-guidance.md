# Modern Web Guidance 对前端 AI Coding 的意义与提升

**Modern Web Guidance 的核心价值，是让 AI 不仅能写出“功能可以运行”的前端代码，还能尽可能写出符合现代 Web 标准、具备良好性能、可访问性、兼容性和可维护性的代码。**

对于使用 Cursor、Claude Code、Codex 等工具进行前端开发的团队，这类 Guidance 的价值尤其明显。

不过，需要先区分两个概念：

- **AI Coding 能力**：模型理解需求、分析代码、编写和修改代码的能力。
- **Modern Web Guidance**：为 AI 提供现代 Web 开发的工程规范、最佳实践和约束条件。

前者决定 AI 能不能完成任务，后者帮助 AI 判断**应该采用什么方案、哪些实现需要避免，以及如何验证代码质量**。

## 一、它究竟解决了什么问题？

传统 AI Coding 有一个很常见的问题：

> AI 可以很快生成一个看起来正确的功能，但不一定会主动考虑浏览器兼容性、性能、可访问性和长期维护成本。

例如要求 AI：

“实现一个支持移动端滑动、桌面端固定顶部的商品分类导航栏。”

AI 可能会生成：

```css
.category-nav {
  display: flex;
  overflow-x: auto;
  position: sticky;
  top: 0;
}
```

这段代码并没有明显的语法问题，基本功能也能实现。

但它没有充分考虑：

- iOS Safari 中 Sticky 与滚动容器的相互影响。
- 父元素设置 `overflow` 后可能改变 Sticky 的行为。
- 横向滑动与页面纵向滑动的手势冲突。
- 动态 Header 高度对 `top` 的影响。
- 键盘用户能否操作导航。
- 浏览器对滚动条和滚动行为的支持差异。

Modern Web Guidance 的作用，就是让 AI 在生成代码之前或过程中，把这些工程因素纳入决策，而不是等线上出现 Bug 才逐个修复。

## 二、Modern Web Guidance 到底是什么？

这里讨论的是 Google Chrome 团队推出的开源项目 [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance)，而不只是泛指一套前端开发规范。

2026 年 11 月 10 日，它正式发布了稳定版 1.0，由 Chrome、Firefox、Edge 等浏览器生态共同参与，包含 200 多项经过专家审核的 Web 开发指南。

它的工作机制可以理解为一条按需取用的检索链路：

```text
平时只保留 Skill 描述（大约 200 Token）
        ↓ 遇到界面、CSS、客户端逻辑任务
search：2～5 个英文词，本地混合检索
        ↓ 约 10 条 { id, description }，大约 500 Token
retrieve：只读中选的那一篇指南
        ↓ 常见大约 800 Token，含写法、回退和易错点
Agent 再按项目的目标浏览器写代码
```

两百多篇指南的全文大约 1.7 MB。写进 `AGENTS.md` 之后，每一轮都会占窗口，而且绝大多数和当前任务无关。平时上下文里只留技能说明；Agent 判断这轮要写界面时，再用本地 CLI 检索。`search` 同时做语义匹配和关键词匹配，返回短描述。模型根据描述选 `id`，`retrieve` 才把那一篇完整指南读进来。

检索在本机完成，不依赖网络，也不会把网上过时的问答当成规范。指南里还带有 Baseline 和 `web-features` 的支持数据：已经广泛可用的特性直接用；新可用或尚未全浏览器支持的特性，附带特性检测、`@supports` 或经过核对的回退。

它并不需要重新训练大模型，而是采用类似 **Agent Skills + 按需知识检索** 的方式，为模型补充专业知识。

## 三、对 AI Coding 的提升有多大？

不使用 Guidance **约 51%** 现代 Web 规范测试通过率

使用 Guidance **91%** 现代 Web 规范测试通过率

Google 官方公开评测中的对比结果，反映的是特定现代 Web 最佳实践检查项的通过率，不是开发速度提升 40% 或线上 Bug 减少 40%。

最明显的提升集中在以下几个方面：

| 能力维度     | 主要提升                                       |
| ------------ | ---------------------------------------------- |
| 技术方案选择 | 优先考虑原生 HTML/CSS/Web API，而非不必要的 JS |
| 代码质量     | 减少过时模式、重复逻辑和不必要的依赖           |
| 性能优化     | 更主动考虑 INP、LCP、CLS、主线程阻塞           |
| 浏览器兼容性 | 依据 Baseline 和项目目标浏览器决定是否回退     |
| 可访问性     | 更正确地处理语义、焦点、键盘交互               |
| 旧代码重构   | 发现可安全现代化的实现模式                     |

下面看几个更具体的例子。

## 四、五个典型前端案例

### 1. 横向分类导航：少写一套手势物理

模型很容易在 `sticky` 和 `overflow-x: auto` 之外，再补一组 `touchmove` 监听来「优化滑动」。指南会把这件事拆开：

- `position: sticky` 相对的是最近的滚动祖先。父级的 `overflow` 只要不是 `visible` 或 `clip`，粘性参照就会从视口变成那个容器，移动端上经常表现为「怎么滑都不吸顶」。
- 横向滑动优先用滚动容器和 `scroll-snap`，让合成与滑动惯性留在浏览器里。`overscroll-behavior-x: none` 用来避免横滑带出浏览器的前进、后退。
- 滑动进度不要在 `scroll` 回调里连续读布局。需要视差或显隐时，优先滚动驱动动画；目标浏览器不够时再退回更窄的监听。
- 只做触摸等于没有键盘路径。导航项仍要能聚焦、能用方向键移动。

这一例同时碰到兼容、主线程和可访问性。功能能滑，不代表这三项过关。

### 2. 确认框：用原生对话框，而不是再写一个模态层

删除确认是评测里很稳定的失分点。模型常交 `window.confirm()`，或者一个 `position: fixed` 的遮罩，配上手写的焦点陷阱、`aria-modal` 和 `popstate`。

指南会把它收成原生能力：

- 模态确认用 `<dialog>` 和 `showModal()`。打开时焦点进入对话框，关闭后回到触发按钮。
- 背景内容用对话框自带的顶层行为或 `inert` 退出 Tab 序列和读屏，而不是自己循环 `tabindex`。
- 点击外部关闭，按指南选用 `popover` 或 `<dialog closedby>`；返回键优先用模态对话框已有的行为。是否可以直接用，仍看这条特性的 Baseline。
- 页面滚动锁定也交给对话框。在 `body` 上设 `overflow: hidden`，再配一套 Android 返回键监听，容易漏掉嵌套滚动和焦点恢复。

`window.confirm()` 能跑，但样式、焦点和移动端返回键都不可控。这正是「能运行」和「符合现代平台」之间的差距。

### 3. 长列表：把离屏工作交给浏览器

模型对首屏图片尺寸、Lighthouse 里的老建议通常记得住，主线程响应更容易漏。一个商品长列表，常见生成是：隐藏的面板用 `display: none`，滚动提示用 `scroll` 监听，低优先级工作用自己写的 `setTimeout` 队列。

指南会改三个决策：

- 长列表使用 `content-visibility: auto`，并给 `contain-intrinsic-size`，避免每次交互都做整页布局。暂时离开的视图优先 `content-visibility: hidden` 加 `inert`，保留已算过的渲染结果，同时退出无障碍树。
- 滚动条、吸顶阴影这类「滑到某处才出现」的提示，优先用滚动状态查询；不支持时再退到 Intersection Observer。不要用持续的 `scroll` 监听强迫布局。
- 低优先级任务用 `scheduler.postTask()`，长任务中间用 `scheduler.yield()` 把控制权交回交互。浏览器不支持时再保留更窄的回退，而不是默认自己调度。

INP 看的是交互之后主线程能否尽快响应。指南只能让模型少写阻塞写法，任务有没有低于目标毫秒数，仍要靠运行时轨迹。

### 4. 新特性：按 Baseline 决定要不要回退

同一段动画或弹出层，模型常走两个极端：要么全量手写兼容代码，要么直接用最新 API、不写检测。指南把 Baseline 分成三种状态来决定：

| Baseline 状态        | 含义                   | Agent 应采取的做法                                          |
| -------------------- | ---------------------- | ----------------------------------------------------------- |
| Widely available     | 核心浏览器已支持足够久 | 直接使用，不再包一层检测                                    |
| Newly available      | 刚刚全核心浏览器可用   | 使用新特性，并带上已核对的回退                              |
| Limited availability | 仍有核心浏览器不支持   | 支持处用新特性，其余走 `@supports`、渐进增强或有限 polyfill |

官方兼容性评测里，未使用指南时，特性检测和回退相关检查的通过率大约 43%；使用后大约 87%。这是回退这一类检查，不是第三节那个总通过率。

目标浏览器必须来自项目，例如 `browserslist` 或在任务里写明的范围。Agent 不知道要支持哪一档 Safari 时，回退会多写，或者该写的检测被省略。

### 5. 结账表单：校验时机和自动填充

模型会做「失焦就校验」。用户刚用 Tab 走过一个还没填的必填框，字段已经变红。格式说明放在 `placeholder` 里，一点击就消失；卡号格式写在输入框下面，移动端键盘和自动填充弹层正好把它挡住。

指南里的改法更具体：

- 用 `:user-invalid` 表达「用户已经交互过且当前无效」，不要用 `blur` 监听把没碰过的必填项提前标错。
- 可见错误和 `aria-invalid` 保持同步。只改边框颜色，读屏用户得不到状态。
- 格式说明做成持久文本，用 `aria-describedby` 关联，并放在输入框之前，避免被键盘挡住。
- 自动填充高亮不要只改边框色，也不要改出会引起布局偏移的尺寸。`box-shadow` 这类不占布局的提示更稳。

表单是指南覆盖「可访问性」时最容易在业务里看见收益的一类：少一次误报，比多一个动画库更影响能否下单。

## 五、这些提升在什么情况下落不到代码上

第三节的 51% 和 91% 是公开评测里、同一批检查项的通过率。案例里的改写只有在指南真的进入这一轮上下文时才会发生。下面几种情况，安装了也不会变成那 91%。

**这轮没有读到指南。** 技能描述只负责让 Agent 想起去检索。查询如果夹进框架名、页面名和文件名，或者一次搜好几个不相关特性，`search` 可能返回空列表或选错 `id`。官方记录过一次真实失败：检索「confirm destructive action」时结果为空，Agent 就退回 `window.confirm()`。1.0 的混合检索专门收紧了这类漏检，但空结果仍然可能出现。空了就按任务继续写，不要把不相关的指南硬塞进上下文。

**目标浏览器没有交给 Agent。** 回退是按 Baseline 和项目支持范围选的。范围没写清楚，Widely available 的特性会被包进多余 polyfill，Limited availability 的特性又可能直接上线。

**旧代码扫描的范围是有限的。** 1.0 的 `legacy-scan` 和现代化流程先做静态模式匹配，只覆盖一批已知、结果可预期的旧写法。它不会把整个主题或设计系统重新设计一遍。已经稳定、只是写法旧的代码，不应为了换成新 API 就整段重写。

**检查通过还不是页面合格。** 指南约束的是源码和一批可自动断言的行为，例如焦点是否进入对话框、是否写了特性检测。滚动是否跟手、动画是否符合动效偏好、INP 是否达标，要在真实浏览器里看。知识负责少走错路，运行时证据负责证明这页确实好了。

公开通过率也会变。换模型、换检查项、指南本身更新，数字都会动。引用时要说清是哪一次评测的检查项通过率。

## 六、如何在 Cursor 等 AI Coding 工具中使用？

官方推荐的安装命令：

```bash
npx modern-web-guidance@latest install
```

也可以使用 Agent Skills 安装方式：

```bash
npx skills add GoogleChrome/modern-web-guidance
```

如果只想先试用检索能力：

```bash
# 搜索相关指南
npx modern-web-guidance@latest search "container queries"

# 读取具体指南
npx modern-web-guidance@latest retrieve "animate-to-from-top-layer"

# 扫描旧代码
npx modern-web-guidance@latest legacy-scan .
```

安装后，可以在 Cursor Agent 中使用这样的提示词：

```text
请基于 Modern Web Guidance 的最佳实践实现当前前端需求。

要求：

1. 优先评估原生 HTML、CSS 和 Web API，避免不必要的 JavaScript 和第三方依赖。
2. 根据项目的目标浏览器版本检查 Baseline 兼容性，必要时提供渐进增强或回退方案。
3. 重点考虑移动端 Safari、性能、可访问性及长期维护成本。
4. 不要为了使用新 API 而重构已经稳定的代码。
5. 完成后说明采用的现代 Web 特性、兼容性风险及测试方法。
```

需要注意，**提示词本身不能替代安装**。只有 Agent 真正读取到相关指南，才能获得完整的知识补充效果。

官方文档：[Modern Web Guidance](https://developer.chrome.com/docs/modern-web-guidance?utm_source=chatgpt.com) · [GitHub 源码](https://github.com/GoogleChrome/modern-web-guidance?utm_source=chatgpt.com)

## 七、Modern Web Guidance、Skills、MCP 有什么区别？

这也是它对 AI Coding 工作流很有意义的地方。

| 机制                       | 主要作用                   | 示例                        |
| -------------------------- | -------------------------- | --------------------------- |
| Modern Web Guidance        | 提供现代 Web 工程知识      | 告诉 AI 如何正确使用 Dialog |
| Agent Skills               | 封装可复用的任务知识与流程 | 根据任务检索对应指南        |
| MCP                        | 连接外部工具和执行环境     | 让 AI 读取浏览器性能数据    |
| Chrome DevTools for Agents | 观察真实浏览器运行情况     | 分析布局、网络和性能        |

**Modern Web Guidance 负责指导怎么写，Chrome DevTools 负责验证写得对不对。**

比如要求 AI 修复一个页面滚动卡顿问题：

1. Agent 通过 Guidance 获取 INP、滚动动画和布局性能相关建议。
2. Agent 阅读项目代码，定位可能的问题。
3. 使用 Chrome DevTools 检查长任务、样式计算和布局开销。
4. 修改代码后重新测试，并比较性能数据。

这比单纯让 AI “优化一下页面性能”更加可靠。

