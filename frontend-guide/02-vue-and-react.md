# 02 · Vue 与 React：两个心智模型

> 适用对象：想搞清"为什么会有两个框架、我该用哪个、AI 写出来的代码在干什么"的后端。
> 记录时间：2026-12-02 ｜ 当前版本：React 19.x、Vue 3.5.x

## 先说结论

两者解决的问题**完全一样**：把 `state` 映射成界面，并在状态变化时高效更新。区别只在**"你怎么告诉框架数据变了"**。

| | React | Vue |
|---|---|---|
| 核心隐喻 | **重新执行函数**（re-render） | **依赖追踪**（reactivity） |
| 数据变化后 | 组件函数整体重跑，产出一棵新的虚拟 DOM，再 diff 出最小改动 | 响应式代理记录"谁读过这个值"，值变了只通知读过它的地方 |
| 你的写法 | 声明"这一刻的 UI 长什么样"（快照） | 声明"数据变了 UI 自动跟着变"（绑定） |
| 心智负担 | 高（要理解闭包、依赖数组、渲染时机） | 低（改值就生效） |
| 上限与灵活度 | 高（就是 JS，任意抽象） | 高（但模板有边界） |
| AI 生成质量 | 最好（训练语料最多） | 好（SFC 结构规整，中文语料多） |
| 国内招聘与生态 | 大厂多、海外多 | 国内中后台、外包、政企最多 |

如果只记一句：**React 里"渲染"是一个会反复执行的函数，Vue 里"数据"是一个会被监听的代理对象。**

## 同一个需求，两边怎么写

需求：输入关键词搜索用户列表，带 loading。

### React

```tsx
function UserList() {
  const [keyword, setKeyword] = useState('')
  const [users, setUsers] = useState<User[]>([])
  const [loading, setLoading] = useState(false)

  useEffect(() => {
    let cancelled = false
    setLoading(true)
    listUsers({ keyword })
      .then(data => { if (!cancelled) setUsers(data) })
      .finally(() => { if (!cancelled) setLoading(false) })
    return () => { cancelled = true }   // 清理：避免旧请求覆盖新结果
  }, [keyword])                          // 依赖：keyword 变才重跑

  return (
    <div>
      <input value={keyword} onChange={e => setKeyword(e.target.value)} />
      {loading ? <Spinner /> : <List data={users} />}
    </div>
  )
}
```

注意三处 React 特有的东西：

- `value` + `onChange` 手动双向绑定（**受控组件**）
- `useEffect` 的**依赖数组**决定副作用何时重跑
- 清理函数 + `cancelled` 标志，用来丢弃过期响应

### Vue

```vue
<script setup lang="ts">
const keyword = ref('')
const users = ref<User[]>([])
const loading = ref(false)

watch(keyword, async () => {
  loading.value = true
  try {
    users.value = await listUsers({ keyword: keyword.value })
  } finally {
    loading.value = false
  }
}, { immediate: true })
</script>

<template>
  <div>
    <input v-model="keyword" />
    <Spinner v-if="loading" />
    <List v-else :data="users" />
  </div>
</template>
```

差别一眼可见：`v-model` 自动双向绑定，`watch` 自动追踪依赖，不需要手写依赖数组。代价是**在 `<script>` 里访问 ref 必须写 `.value`**（模板里会自动解包，这是新手最容易懵的地方）。

## 概念对照表（打印出来贴墙上）

| 概念 | React | Vue 3 |
|---|---|---|
| 组件定义 | 函数返回 JSX | `.vue` 单文件：`<template>` + `<script setup>` |
| 本地状态 | `useState` / `useReducer` | `ref` / `reactive` |
| 派生值 | 直接算，或用 `useMemo` 缓存 | `computed`（自动缓存） |
| 副作用 | `useEffect(fn, deps)` | `watch` / `watchEffect` / `onMounted` |
| 清理副作用 | `useEffect` 返回函数 | `onUnmounted` / `watch` 的 `onCleanup` |
| 子传父 | 把函数当 prop 传下去 | `defineEmits` + `emit('change')` |
| 内容分发 | `children` | `<slot>` / 具名插槽 |
| 条件渲染 | `cond && <X/>` 或三元 | `v-if` / `v-show` |
| 列表渲染 | `arr.map(x => <Item key={x.id}/>)` | `v-for="x in arr" :key="x.id"` |
| 样式隔离 | CSS Modules / Tailwind | `<style scoped>` / CSS Modules |
| 全局状态 | Zustand / Redux Toolkit / Context | Pinia |
| 路由 | React Router / Next 文件路由 | Vue Router / Nuxt 文件路由 |
| 表单 | React Hook Form + Zod | vee-validate + Zod，或 Element Plus Form |
| 拿到 DOM 引用 | `useRef` | `ref` + `onMounted` |
| 跨层级传值 | Context / Provider | `provide` / `inject` |
| 挂到 body 外 | Portal | `<Teleport to="body">` |
| 异步加载 | `lazy()` + `Suspense` | `defineAsyncComponent` + `<Suspense>` |

## 各自的经典坑（按出现频率排序）

### React

**1. state 更新不生效 —— 直接改了对象**

```tsx
users.push(newUser)        // ❌ 原地修改，React 认为没变
setUsers(users)

setUsers([...users, newUser])   // ✅ 造新数组
```

React 靠**引用比较**（`Object.is`）判断是否变化。所以状态必须不可变：数组用 `map/filter/展开`，对象用 `{...obj, k: v}`。

**2. useEffect 无限循环**

依赖数组里放了每次渲染都新建的对象/函数，导致"effect 跑 → setState → 重渲染 → 依赖又变了 → effect 又跑"。判断方法：看 console 是否在刷屏，看 Network 是否在重复请求。

**3. 闭包拿到旧值**

```tsx
useEffect(() => {
  const t = setInterval(() => setCount(count + 1), 1000)  // ❌ count 永远是 0
  return () => clearInterval(t)
}, [])
```

用函数式更新 `setCount(c => c + 1)` 绕开闭包。

**4. 开发环境请求发了两次**

`<StrictMode>` 会故意双调用 effect 来暴露副作用不纯的问题。**不要为了消掉它去删依赖**，那会掩盖真 bug。生产环境只跑一次。

**5. `key` 用了数组下标**

列表增删后，React 按 key 复用组件，用 index 会导致"删了第 2 行，输入框里的内容跑到第 3 行"。**永远用业务 id。**

### Vue

**1. 忘了 `.value`**

`ref` 在 `<script>` 里是 `{ value: x }`，忘了 `.value` 就是把整个对象当值用。模板里 Vue 自动解包，所以"模板里好的，脚本里错了"很有迷惑性。

**2. 解构 reactive 丢响应式**

```ts
const state = reactive({ count: 0 })
const { count } = state      // ❌ count 变成普通数字，不再响应
const count = computed(() => state.count)   // ✅
```

用 `toRefs(state)` 或干脆用 `ref`。

**3. 直接改 props**

子组件 `props.user.name = 'x'` 在开发环境会警告。数据流是单向的，要改就 `emit` 出去让父组件改。

**4. `v-if` 和 `v-for` 写在同一元素上**

Vue 3 里 `v-if` 优先级更高，拿不到 `v-for` 的变量。应该在外层套 `<template v-for>` 再在内层 `v-if`。

**5. 忘了 `:key`，或用 index**

和 React 同理，列表 diff 会错位。

## 状态管理：什么时候才需要

后端容易一上来就上 Redux/Pinia。**大部分页面不需要**。

判断标准：**这个状态是否被两个以上"不相邻"的组件读写？**

| 场景 | 用什么 |
|---|---|
| 一个组件内部 | `useState` / `ref` |
| 父子之间 | props / emit |
| 兄弟、隔两三层 | 提到共同父级，或 Context / provide-inject |
| 跨页面共享（登录用户、主题、权限） | Zustand（React）/ Pinia（Vue） |
| **服务端数据**（列表、详情） | **别放全局状态**，用 TanStack Query / SWR 之类的请求缓存 |

最后一条是新手最常犯的错：把接口返回的列表塞进 Redux，然后自己手写 loading、error、失效重取、去重。这类"服务端状态"有专门的库管，它们自带缓存、重试、并发去重、窗口聚焦刷新。

## 怎么选

**给你的建议（纯 AI 全栈开发）**：

| 你的情况 | 选 | 理由 |
|---|---|---|
| 主要做中后台、内部系统，要快 | **Vue 3 + Element Plus** | 模板直观，表单表格开箱即用，中文资料多，AI 出错率低 |
| 想跟海外生态、用最好的组件生成工具 | **React + Next.js + shadcn/ui** | v0、21st.dev、规则库、AI 语料都集中在这边 |
| 已有后端是 Python/Go，只想加个轻前端 | **Vue 3 + Vite** 或 **HTMX** | 不用 Node 服务，构建产物丢给 Nginx 就行 |
| 要 SEO 的官网/内容站 | **Next.js** 或 **Nuxt** 或 **Astro** | SSG/SSR 内建 |

**两条不要做的事**：

- 不要为了"技术先进"选 Svelte/Solid/Qwik。AI 对它们的语料少一个量级，你会在"它写了个不存在的 API"上浪费大量时间。
- 不要在一个项目里混用两个框架的写法（比如 Vue 里塞 JSX、React 里塞模板字符串）。AI 会顺着你的混乱继续混乱。

## 给后端的学习建议：别学框架细节，学这五件事

框架 API 半年一变，下面五件事十年不变：

1. **状态与渲染的关系** —— 为什么改数组要用新数组、为什么不能直接操作 DOM。
2. **异步与竞态** —— 请求乱序、取消、去重、乐观更新、错误边界。这是前端最像后端的地方（并发控制）。
3. **布局** —— Flex 和 Grid 两个模型，能解释 80% 的"页面怎么歪了"。不需要背属性，要能看懂 `display:flex` 那几行在干什么。
4. **浏览器网络模型** —— 同源、CORS、cookie、缓存头、预检请求。这块你有天然优势。
5. **构建与部署** —— 产物是什么、静态托管和 Node 服务的区别、缓存怎么配。

至于 `useMemo` 什么时候用、`watch` 的 `deep` 要不要开，**交给 AI，你只需要能看懂它在干什么、以及出问题时知道去哪一章查。**

---

上一章：[01 · 心智模型](01-mental-model.md) ｜ 下一章：[03 · 组件库](03-component-libraries.md) ｜ [目录](README.md)
