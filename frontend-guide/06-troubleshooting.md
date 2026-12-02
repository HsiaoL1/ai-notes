# 06 · 故障手册：按症状查

> 适用对象：页面不对但不知道从哪下手。**先定位故障域，再改代码。**
> 记录时间：2026-12-02

## 诊断的第一步：分清故障域

90% 的时间浪费在"改错地方"。看到问题先问一句：**这是哪一层的问题？**

| 现象 | 故障域 | 去哪看 |
|---|---|---|
| 整个页面白屏、什么都不显示 | 运行时 / 构建产物 | Console、Network、build 输出 |
| 页面有框架，但某块区域空 | 组件 / 数据 | 组件树、Network |
| 数据有，显示不对 | 数据映射 / 格式化 | 组件 props、接口返回 |
| 长得不对 | 样式 | DevTools 的 computed style |
| 本地好的，线上坏 | 构建 / 部署 / 环境变量 | 产物内容、缓存头、环境配置 |
| 只有一个用户报错 | 环境 / 数据 / 时区 | 用户环境信息、特定数据 |

**Console 是第一现场。** 打开 F12 看红字，比读代码快十倍。如果 Console 干净，问题多半在数据或样式。

---

## 1. 白屏（整个页面什么都没有）

按概率排查：

1. **JS 运行时错误** → Console 有红字。常见是读了 `undefined` 的属性（`user.name` 但 `user` 是 `undefined`）。
2. **构建产物路径错** → Network 里 JS 全 404。Vite 部署到子路径要配 `base: '/sub/'`。
3. **路由没匹配上** → 地址栏路径对但页面空。检查路由前缀、`basename`。
4. **环境变量没注入** → 用了 `import.meta.env.VITE_API_URL` 但没定义，值是 `undefined`，接口地址变成 `undefined/api/users`。
5. **SSR 与 CSR 不一致** → 见第 5 条。

确认方法：Console 有没有红字？有 → 第 1 条；没有但 Network 有 404 → 第 2 条；都没有 → 看 Elements 里 `#app` / `#root` 是否为空。

**加错误边界**能让你看到错误而不是白屏：

```tsx
<ErrorBoundary fallback={<ErrorPage />}>
  <App />
</ErrorBoundary>
```

## 2. 刷新页面就 404（部署后）

**100% 是路由回退没配。** 前端路由是 history 模式，`/users/12` 在服务器上并不存在这个文件。

```nginx
location / {
  try_files $uri $uri/ /index.html;
}
```

Vercel/Netlify 也有一行配置（`rewrites`），纯静态托管要在控制台设置"所有路径回退到 index.html"。

## 3. 接口报 CORS 错误

浏览器报 `blocked by CORS policy`。**这不是前端能修的**，配置在服务端。

排查顺序：

1. **响应头有没有 `Access-Control-Allow-Origin`。** 没有 → 后端加。
2. **带 cookie 时不能用 `*`。** 必须写具体域名 + `Access-Control-Allow-Credentials: true`，前端 `credentials: 'include'`。
3. **预检请求（OPTIONS）被拦。** 只要请求带自定义头或 `Content-Type: application/json`，浏览器会先发 OPTIONS。后端必须正确处理 OPTIONS 并返回 204。
4. **开发环境用代理绕开。** 这是最省事的做法，别在生产环境也想着绕：

```ts
// vite.config.ts
server: { proxy: { '/api': { target: 'http://localhost:8000', changeOrigin: true } } }
```

然后前端请求写相对路径 `/api/users`，同源，没有 CORS 问题。

**常见的假 CORS**：网关返回 502/401 时没有 CORS 头，浏览器也报 CORS。**先看 Network 里的真实状态码**，别被错误信息误导。

## 4. 登录态丢失 / 一刷新就退出

| 原因 | 确认方法 |
|---|---|
| Cookie `SameSite` 太严 | 跨站请求下 `SameSite=Lax` 不发送，需要 `None` + `Secure` |
| Cookie 没设 `Domain` | 前端 `app.com`、接口 `api.app.com`，需要 `Domain=.app.com` |
| HTTPS 才生效的 `Secure` | 本地 http 下 cookie 存不住 |
| token 存在内存里 | 刷新即丢，改存 localStorage 或 cookie |
| 401 后没刷新 token | 拦截器里要做"刷新 token 并重放原请求" |

调试：DevTools → Application → Cookies，看这个 cookie 到底存不存在、域和过期时间对不对。

## 5. hydration 报错（仅 SSR）

报错长这样：`Hydration failed because the initial UI does not match what was rendered on the server.`

原因：服务端渲染出的 HTML 和客户端第一次渲染的结果不一致。常见触发：

- 用了 `Date.now()`、`Math.random()`、`new Date()` 直接渲染（两侧值不同）
- 用了 `window` / `localStorage` 判断（服务端没有）
- 浏览器插件改了 DOM（比如翻译插件、广告拦截）
- HTML 结构非法（`<p>` 里套 `<div>`，浏览器会自动纠正，导致树不一致）

修法：**把依赖浏览器环境的内容放到 `useEffect` 里**，或者用"只在客户端渲染"的组件包一层。

```tsx
const [mounted, setMounted] = useState(false)
useEffect(() => setMounted(true), [])
if (!mounted) return <Skeleton />
```

如果你做的是纯 CSR（Vite SPA），根本不会有这个问题——**别为了消一个不存在的警告去改架构**。

## 6. 数据改了但页面没更新

按这个顺序查：

1. **改的是原对象。** React 里 `arr.push()` / `obj.x = 1` 不算变化，要造新对象。
2. **Vue 里解构丢了响应式。** `const { count } = reactive(...)` 之后 `count` 是普通值。
3. **请求发了但结果没用上。** 看 Network 有响应，但组件里的 state 没变——检查 `await` 有没有漏、`.then` 里的赋值是不是给了局部变量。
4. **被缓存了。** 浏览器缓存、请求库缓存（TanStack Query 默认 staleTime）、框架的 fetch 缓存。刷新时勾上 Disable cache 试一次。
5. **组件没重渲染。** 状态变了但父组件没把新值传下来，或者 `memo` 的比较函数写错了。

**最快的确认方式**：装 React/Vue DevTools，直接看组件的当前 state。不要猜。

## 7. 闭包拿到旧值

典型症状：定时器里读的永远是初始值、事件回调里的 state 是上一次的。

```tsx
useEffect(() => {
  const id = setInterval(() => setCount(count + 1), 1000)  // count 恒为 0
  return () => clearInterval(id)
}, [])
```

修法：`setCount(c => c + 1)`（函数式更新），或者把依赖加进数组。

Vue 里对应的问题是 `watch` 的回调捕获了旧值——用 `watch(source, cb)` 拿新值参数，而不是在回调里读外部变量。

## 8. 表单重复提交 / 双击两次入库

三件事一起做：

1. **按钮在提交中禁用**（`loading` 或 `disabled`）。
2. **后端接口幂等**（幂等键 / 唯一索引）。前端防抖永远不可靠，用户可能真的点了两次。
3. **提交成功后立刻关闭弹窗或跳转**，别让它停在那里等用户再点。

## 9. 金额算错、大整数精度丢失

```js
0.1 + 0.2 === 0.30000000000000004   // true
JSON.parse('{"id": 1234567890123456789}')  // id 精度丢失
```

原因：JS 的 `number` 是 IEEE 754 双精度，安全整数上限 `2^53-1`（约 9e15）。后端 `bigint` / `int64` 的 ID 和金额过来就废了。

三条规则：

- **ID 用字符串传。** 后端序列化时把 `int64` 转成 string，前端全程当字符串。
- **金额用"分"存整数，或用字符串 + decimal 库。** 不要用浮点算钱。
- **展示时才格式化**，用 `Intl.NumberFormat`。

## 10. 时间差 8 小时 / 显示成昨天

| 原因 | 说明 |
|---|---|
| 后端返回不带时区的字符串 | `"2026-12-02 13:00:00"` 会被 `new Date()` 当**本地时间**解析，而它其实是 UTC |
| 后端返回带 Z 的 ISO | `"2026-12-02T13:00:00Z"`，正确，浏览器会转本地时区显示 |
| 用了 `toISOString()` 显示 | 那是 UTC，用户看到的是"昨天" |

约定：**接口一律传 ISO 8601 带时区（UTC），只在渲染层转本地时区**。日期库固定用 dayjs（antd 的依赖）或 date-fns，别混用。

## 11. 中文输入法按回车，表单提前提交

用户用拼音输入"你好"，选词时按回车，`keydown` 的 Enter 被当成提交。

```ts
if (e.nativeEvent.isComposing) return   // 输入法组合中，忽略
```

这是只有中文用户会遇到的 bug，AI 基本不会主动写。**任何"回车提交"都要加这一句。**

## 12. 长列表滚动卡顿

超过 200 行就开始卡，1000 行直接卡死。

- 上**虚拟滚动**：antd 的 `Table virtual`、`el-table-v2`、TanStack Virtual。
- 列表项里少用重组件（每个 item 里塞一个 ECharts 就完了）。
- 图片懒加载 + 固定宽高（避免布局抖动）。

## 13. 打包体积过大，首屏慢

```bash
pnpm build                       # 先看输出，哪个 chunk 大
npx vite-bundle-visualizer       # 可视化依赖占比
```

常见元凶：整个 lodash、moment（换成 dayjs）、全量 ECharts、全量图标库、没用到的语言包。

拆法：路由级 `lazy` 动态导入、把大依赖挪到按需加载的模块里、`manualChunks` 拆 vendor。

## 14. 样式不生效

按这个顺序查，基本一步命中：

1. **选择器优先级不够** → DevTools 里看被谁覆盖了（划掉的那条就是赢家）。
2. **scoped 样式作用不到子组件** → Vue 用 `:deep()`。
3. **CSS 加载顺序** → 后加载的覆盖前面的，`import` 顺序会变。
4. **类名被构建工具改写了** → CSS Modules 下要用 `styles.xxx`。
5. **Tailwind 的类没生成** → 检查该文件在 `content`/扫描路径里；v4 是自动扫描，但动态拼接的类名（`bg-${color}-500`）永远不会生成。

第 5 条特别常见：**Tailwind 不认动态拼接的类名**，必须写完整字符串。

## 15. 部署后还是旧页面

| 层 | 检查 |
|---|---|
| CDN | 有没有刷新缓存 |
| `index.html` | 是否被设成了长缓存（应该是 `no-cache`） |
| Service Worker | 有没有注册 PWA，旧 SW 会一直返回旧资源 |
| 浏览器 | 强刷一次（Cmd+Shift+R）确认 |

判断依据：打开 Network，看 `index.html` 引用的 JS 文件名 hash 是不是新的。不是 → 缓存问题；是 → 代码没构建进去。

## 16. 上传大文件失败 / 超时

- Nginx `client_max_body_size` 默认 1MB，改大。
- 网关/负载均衡有请求体上限和超时（通常 30-60s），大文件走**分片上传**。
- 直传对象存储，别让文件流经你的应用服务器。

## 17. WebSocket / SSE 断线

浏览器会静默断开，界面上看起来"数据不动了"。

- 加**心跳**（30s 一次 ping）。
- 加**重连**（指数退避）。
- 页面切到后台时浏览器会节流，回来时要主动重连。
- 经过 Nginx 要配 `proxy_read_timeout` 和 `proxy_buffering off`（SSE）。

---

## 一张速查表

| 症状 | 第一反应 |
|---|---|
| 白屏 | 看 Console |
| 刷新 404 | Nginx `try_files` |
| CORS | 看 Network 真实状态码，然后改后端 |
| 一刷新就退出 | 看 Application → Cookies |
| 数据不更新 | 装 DevTools 看 state |
| 长得不对 | 看 computed style，找覆盖者 |
| 本地好线上坏 | 对比产物文件名 hash |
| 只有中文用户出问题 | 输入法 `isComposing` |
| 金额/ID 错 | 精度，改字符串 |
| 时间差 8 小时 | 时区，统一 UTC 传输 |

---

上一章：[05 · AI 原生工作流](05-ai-native-workflow.md) ｜ 下一章：[07 · 上线清单与术语表](07-checklist-and-glossary.md) ｜ [目录](README.md)
