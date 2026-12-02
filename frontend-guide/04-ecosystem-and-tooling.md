# 04 · 生态地图：每件事该用什么，去哪找

> 适用对象：知道要做什么，但不知道该装哪个包的后端。
> 记录时间：2026-12-02 ｜ 版本为 npm 当前发布（约 2026 年底）

## 怎么用这一章

不要从头读到尾。**按"我现在要做什么"查表**。每个格子只给你两个信息：选谁、为什么。

选包的三条硬规则先说：

1. **选周下载量百万级的。** 不是从众，是因为 AI 的语料密度和"遇到坑时能搜到答案"的概率都跟这个正相关。
2. **选 TypeScript 类型自带或 `@types/*` 齐全的。** 类型是 AI 自检的唯一可靠信号。
3. **选还在发版的。** 打开 GitHub 看最近一次 commit，超过 12 个月没动就换。

## 一、脚手架与框架

| 你要做的事 | 选 | 版本 | 说明 |
|---|---|---|---|
| 纯前端 SPA（后台管理） | **Vite** | 8.x | 启动毫秒级，配置极少，默认就是最佳实践 |
| React 全栈 / 要 SEO | **Next.js** | 16.x | App Router，SSR/SSG/ISR 一体，AI 生成质量最高 |
| Vue 全栈 / 要 SEO | **Nuxt** | 4.x | 和 Next 对位，Vue 生态的答案 |
| 内容站、博客、文档 | **Astro** | 5.x | 默认零 JS，只在需要交互的地方"岛屿激活" |
| 只要一个后端 API + 一点交互 | **FastAPI + Jinja2 + HTMX** | — | 不用 Node，构建产物都不需要，和你后端同语言 |

脚手架命令（用官方模板，别从零搭）：

```bash
pnpm create vite my-app --template react-ts     # 或 vue-ts
npx create-next-app@latest my-app --tailwind --typescript --app
npx nuxi@latest init my-app
```

## 二、语言与类型

| | 说明 |
|---|---|
| **TypeScript** 7.x | 必选。`strict: true` 一开始就开，后期再开等于重写 |
| `tsc --noEmit` | 类型检查不产出文件，是 CI 里最有价值的一步 |
| Zod 4.x | 运行时校验 + 类型推导，**和 Pydantic 是同一个定位**。表单校验、接口响应校验都用它 |

Zod 值得单独说：后端有 Pydantic 做"请求进来先校验、顺便得到类型"，前端对应物就是 Zod。而且它能**前后端共用一份 schema**——同一份定义，后端生成 OpenAPI，前端推导 TS 类型。

```ts
const UserSchema = z.object({
  id: z.number().int(),
  email: z.string().email(),
  role: z.enum(['admin', 'member']),
})
type User = z.infer<typeof UserSchema>   // 类型自动推导，不用手写 interface
```

## 三、样式

| 方案 | 什么时候用 | 代价 |
|---|---|---|
| **Tailwind CSS** 4.x | 默认选择。样式即类名，AI 描述准确率最高 | 类名很长；v4 改成 CSS-first 配置，别抄 v3 的 `tailwind.config.js` |
| **CSS Modules** | 需要写复杂动画、伪元素、媒体查询时 | 仍是手写 CSS |
| **Sass/SCSS** | 已有设计系统、团队习惯 | 需要编译 |
| **CSS 变量** | 主题、暗色模式 | 只是机制，不是方案 |
| **UnoCSS** | 想要 Tailwind 的写法但更灵活 | 生态小于 Tailwind |

给后端的建议：**只用 Tailwind + 少量 CSS 变量**。不要同时引入三套样式方案，那是灾难的开始。

一个 v4 的认知更新：配置文件没了，主题在 CSS 里定义。

```css
@import "tailwindcss";

@theme {
  --color-brand: #1677ff;
  --radius-card: 12px;
}
```

## 四、路由

| 场景 | 选 |
|---|---|
| React SPA | `react-router` 8.x（数据路由，loader/action 类似后端 controller） |
| Next.js | 文件路由（`app/users/page.tsx` → `/users`），不用装 |
| Vue SPA | `vue-router` 5.x |
| Nuxt | 文件路由（`pages/users.vue`） |

后端的直觉迁移：**路由 = URL 到处理器的映射**。前端的区别是这个"处理器"返回的是组件而不是响应体。带参数的路由 `/users/:id` 就是路径参数。

## 五、请求与数据层

这是后端最该重视的一块，因为它决定你的接口会被怎么调用。

| 层次 | 选 | 说明 |
|---|---|---|
| 底层 HTTP | `fetch`（内置）或 `axios` 1.x | axios 的拦截器好用：统一加 token、统一处理 401 |
| 轻量封装 | `ky`（React）、`ofetch`（Nuxt 自带） | 基于 fetch，体积更小 |
| **服务端状态缓存** | **TanStack Query 5.x**（React）、`@tanstack/vue-query` | 缓存、去重、重试、失效刷新、分页、乐观更新，全都有 |
| 全局状态 | Zustand 5.x（React）、Pinia 4.x（Vue） | 只放"客户端自己的状态" |

**必须分清的两类状态**（这是新手最大的分水岭）：

| | 客户端状态 | 服务端状态 |
|---|---|---|
| 例子 | 弹窗开关、表单草稿、主题、侧边栏折叠 | 用户列表、订单详情、统计数字 |
| 真相在哪 | 浏览器内存 | 你的数据库 |
| 谁管 | `useState` / Zustand / Pinia | TanStack Query / SWR |
| 关键问题 | 组件间怎么共享 | **什么时候失效、什么时候重取** |

把服务端数据塞进 Zustand 再手写 loading/error/重取，是纯 AI 项目里最常见的浪费——相当于在后端手写了一个没有索引的缓存层。

## 六、表单

| 场景 | 选 |
|---|---|
| React + 需要复杂校验 | `react-hook-form` 7.x + `@hookform/resolvers` + Zod |
| React + 用了 antd | 直接用 `Form` 组件，别混 react-hook-form（两套状态会打架） |
| Vue | `vee-validate` 4.x + Zod，或 Element Plus 的 `el-form` |
| 简单表单 | 原生 `<form>` + 自己管，别上库 |

选择原则：**一个表单只能有一套状态源**。用了组件库的 Form 就别再引 react-hook-form，否则 AI 会写出两个 state 互相不同步的代码。

## 七、图表与可视化

| 需求 | 选 | 说明 |
|---|---|---|
| 通用业务图表 | **ECharts** 6.x | 中文生态最好，配置式，什么图都有 |
| React 声明式 | **Recharts** | 写起来像组件，适合简单图表 |
| 高度定制 / 数据量大 | **D3** / **visx** | 学习曲线陡，AI 出错率高，慎用 |
| 轻量 | **Chart.js** 4.x | 够用就行 |
| 地图 | 高德/腾讯地图 JS API | **国内项目别用 Google Maps / Mapbox**，坐标体系和合规都是问题 |

图表是 AI 相对擅长的领域，因为 ECharts 的 `option` 是纯数据结构。但要注意：**它会给你编不存在的配置项**。写完先把 `option` 贴到 ECharts 官方示例里跑一遍。

## 八、表格（重数据场景）

| 场景 | 选 |
|---|---|
| 普通列表 | 组件库自带的 Table（antd Table / el-table） |
| 需要列拖拽、聚合、虚拟滚动 | **TanStack Table** 8.x（无渲染，自己配 UI） |
| 类 Excel、上万行、单元格编辑 | **AG Grid**（社区版够用）/ `vxe-table`（Vue） |

判断标准：**超过 1000 行、需要固定列 + 虚拟滚动 + 复杂表头，就别自己拼了**，直接上 AG Grid。

## 九、富文本与 Markdown

| 需求 | 选 |
|---|---|
| 现代编辑器（Notion 风格） | **Tiptap** 3.x（基于 ProseMirror，扩展性最好） |
| 轻量富文本 | **Quill** 2.x |
| Markdown 编辑 + 预览 | `@uiw/react-md-editor`、`milkdown` |
| 渲染 Markdown | `react-markdown` / `markdown-it` + **Shiki**（代码高亮） |

安全提醒：富文本渲染必须清洗。`dangerouslySetInnerHTML` 和 `v-html` 是 XSS 的头号入口，配 `DOMPurify` 过滤。

## 十、动效

| 需求 | 选 |
|---|---|
| 交互动效（淡入、位移、布局动画） | `motion`（原 framer-motion）11.x、`@vueuse/motion` |
| 时间线/复杂动画 | GSAP 3.x |
| 列表增删的自动过渡 | `@formkit/auto-animate`（一行代码，性价比极高） |

克制一点。**后台系统不需要动效**，加了只会变慢。营销页才需要。

## 十一、工程质量工具

| 用途 | 选 | 备注 |
|---|---|---|
| Lint | **ESLint** 9.x（flat config） | 或用 **Biome** 2.x，一个工具同时管 lint + format，快 10 倍 |
| 格式化 | Prettier 3.x / Biome | 别和人争论风格，交给工具 |
| 单元测试 | **Vitest** 3.x | 配置和 Vite 共用，比 Jest 快得多 |
| 组件测试 | Testing Library | 按"用户怎么操作"测，不测实现细节 |
| 端到端 | **Playwright** 1.5x | 同时能截图、能录屏、能给 AI 当"眼睛" |
| Mock 接口 | **MSW** 2.x | 在 Service Worker 层拦截请求，前端可以完全不等后端 |
| 组件文档 | **Storybook** 9.x | 组件多了才需要，小项目别上 |
| 提交前检查 | Husky + lint-staged | 防止把类型错误提交上去 |

**最小可用组合（强烈建议）**：Biome 或 ESLint + Prettier、Vitest、Playwright。有这四个就够撑起一个正经项目。

## 十二、部署

| 形态 | 选 | 说明 |
|---|---|---|
| 纯静态（CSR/SSG） | Nginx / 对象存储 + CDN / Cloudflare Pages / Vercel | 产物是文件，最省心 |
| SSR（Next/Nuxt） | Vercel / 自建 Node + Docker | **需要一个长期运行的 Node 进程**，不能只丢静态文件 |
| 国内合规 | 阿里云 OSS + CDN、腾讯云 COS | 备案、HTTPS 证书、CDN 刷新都要提前弄 |

部署侧最容易忽略的三件事：

- `index.html` 设 `no-cache`，带 hash 的静态资源设 `max-age=31536000, immutable`
- 前端路由是 history 模式，Nginx 必须配 `try_files $uri $uri/ /index.html`，否则刷新 `/users/12` 直接 404
- 环境变量在**构建时**就固化了。改完配置要重新 build，不是重启服务

## 十三、去哪找包 / 判断一个包靠不靠谱

| 站点 | 用途 |
|---|---|
| **npmjs.com** | 看版本、周下载量、最后发布时间、依赖数量 |
| **bundlephobia.com** | 看这个包会让产物大多少 KB —— **必查** |
| **GitHub** | 看 issue 响应速度、最近 commit、star 增长曲线 |
| **State of JS / State of Vue** | 每年一份的生态调查，看趋势和满意度 |
| **awesome-{react,vue}** 系列 | 分类清单，适合找冷门领域的库 |
| **shadcn registry / 21st.dev** | 找现成区块，比找库更快 |

判断一个包能不能进项目，问四个问题：

1. 周下载量 > 10 万吗？（低于这个数，遇到问题搜不到答案）
2. 有 TypeScript 类型吗？
3. 最近 6 个月发过版吗？
4. gzip 后体积多少？（超过 50KB 的，想想值不值）

## 一个反模式：依赖地狱

AI 有个坏习惯：**遇到问题就装包**。`import { debounce } from 'lodash'` 没装？它会去装整个 lodash（70KB），而不是写三行防抖。

规则里写死这两条，能省掉一半的依赖膨胀：

```
- 禁止自行新增依赖，需要时先告诉我包名和理由
- 能用平台原生能力（fetch、Intl、structuredClone、dialog、popover）解决的，不要装库
```

第二条尤其重要。现在浏览器原生已经能做的事，比大多数人的认知多得多：`<dialog>`、Popover API、容器查询、`view transitions`、`Intl` 全套格式化。让 AI 先查 [modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance-src) 再决定要不要装包。

---

上一章：[03 · 组件库](03-component-libraries.md) ｜ 下一章：[05 · AI 原生工作流](05-ai-native-workflow.md) ｜ [目录](README.md)
