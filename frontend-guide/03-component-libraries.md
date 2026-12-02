# 03 · 组件库：选型、接入、以及用得对

> 适用对象：需要用 AI 搭出"看起来像个正经产品"的界面，但不想从零设计每个控件的后端。
> 记录时间：2026-12-02 ｜ 版本以 npm 当前发布为准

## 组件库到底解决什么问题

它卖的不是"按钮长什么样"，而是三样东西：

1. **一整套设计决策** —— 间距、字号、圆角、色彩、阴影的默认值。你不设计，也有 70 分的观感。
2. **交互复杂度** —— 下拉选择的位置计算、弹窗的焦点陷阱、表格的固定列、日期面板的键盘导航。这些自己写要几百行，而且一定有 bug。
3. **一致性** —— 一百个页面长得像同一个产品。

所以**没有理由不用**。唯一要判断的是用哪一个、以及改多少。

## 四类库，先分清再选

| 类型 | 代表 | 特点 | 适合 |
|---|---|---|---|
| **设计体系型** | Ant Design、Element Plus、MUI、Arco、TDesign | 全套组件 + 官方设计规范，开箱即用，风格固定 | 中后台、内部系统、快速交付 |
| **源码复制型** | shadcn/ui、shadcn-vue | 不是依赖包，`npx` 把组件源码写进你的项目，完全可改 | 要品牌化视觉、长期维护的产品 |
| **Headless（无样式）** | Radix UI、Base UI、React Aria、Ark UI | 只给行为和可访问性，样式自己写 | 有设计师、要极致定制 |
| **移动端** | Vant、Varlet、antd-mobile、NutUI | 触摸手势、适配 H5/小程序 | 移动 Web、H5 |

注意 shadcn 这类**不是传统意义的库**：它没有 `node_modules/shadcn`，装进来的是 `components/ui/button.tsx` 这样的源码文件。好处是 AI 能直接改它、你能看懂每一行；代价是升级要自己处理，以及它不提供复杂表格、日期区间这类重组件。

## 速查表

| 库 | 生态 | 位置 | 一句话 |
|---|---|---|---|
| **Ant Design** `antd@6.x` | React | 中后台事实标准，组件最全，中文文档最厚 | 需要 React 18+，v5 维护已于 2026 年底结束 |
| **Element Plus** `element-plus@2.x` | Vue 3 | Vue 后台事实标准，上手最快 | 中文资料最多，默认视觉偏传统 |
| **Naive UI** `naive-ui@2.x` | Vue 3 | 全 TS 编写，主题配置化，暗色模式丝滑 | 视觉比 Element 年轻 |
| **Ant Design Vue** `ant-design-vue@4.x` | Vue 3 | 沿用 Ant 的设计规范 | 从 React 项目平移过来最省心 |
| **Arco Design** | React / Vue | 字节出品，企业级但更轻 | 想要"不那么像 Ant" |
| **TDesign** `tdesign-react` / `tdesign-vue-next` | React / Vue / 小程序 | 腾讯出品，一套设计多端覆盖 | 要做 Web + 小程序统一视觉 |
| **MUI** `@mui/material` | React | Material Design，国际化项目首选 | MUI X 的数据网格是护城河 |
| **shadcn/ui** | React | 源码复制 + Tailwind + Radix | 新项目默认，视觉最可控 |
| **Vant** `vant@4.x` | Vue 3 | 移动端 H5 主力 | 京东/有赞系电商体验 |

## 安装与引入

```bash
# React
pnpm add antd @ant-design/icons

# Vue 3
pnpm add element-plus @element-plus/icons-vue
```

**关于"按需引入"**：网上大量教程还在教你配 `unplugin-vue-components`、`babel-plugin-import`。这些在现代构建下**多数情况已经不需要**——Vite/Rspack 对 ESM 的 tree-shaking 足够好，只要你别 `import ElementPlus from 'element-plus'` 全量注册。

正确的做法：

```ts
// ✅ 直接按名字引入，构建时会摇掉没用到的
import { ElButton, ElTable } from 'element-plus'
import 'element-plus/es/components/button/style/css'
```

```tsx
// ✅ antd 同理，v5/v6 从 ESM 入口引入即可
import { Button, Table } from 'antd'
```

```ts
// ❌ 全量注册，产物直接多几百 KB
app.use(ElementPlus)
```

**唯一还值得装 `unplugin-auto-import` 的场景**：你想在模板里直接用 `<el-button>` 而不写 import。这纯属开发体验，不是性能优化。

## 主题定制：三个库三种做法

这是 AI 最容易写错的地方，因为它会把不同库的写法混在一起。

### Ant Design v6 —— ConfigProvider + design token

```tsx
import { ConfigProvider, theme } from 'antd'

<ConfigProvider
  locale={zhCN}
  theme={{
    algorithm: theme.darkAlgorithm,        // 暗色
    token: { colorPrimary: '#1677ff', borderRadius: 6 },
  }}
>
  <App />
</ConfigProvider>
```

v6 默认走 CSS Variables，**不要再抄 v5 时代的 `@primary-color` Less 覆盖写法**，那套已经过时。

### Element Plus —— 覆盖 CSS 变量

```css
:root {
  --el-color-primary: #409eff;
  --el-border-radius-base: 6px;
}
```

不需要 SCSS 编译，直接改变量。做暗色模式用 `<html class="dark">` 配合官方的暗色变量表。

### Naive UI —— themeOverrides 对象

```ts
const themeOverrides = {
  common: { primaryColor: '#18a058', borderRadius: '6px' },
}
```

```vue
<n-config-provider :theme-overrides="themeOverrides">
  <App />
</n-config-provider>
```

## 六个核心组件：正确用法与常见错法

中后台 80% 的界面是这六个东西拼出来的。掌握它们等于掌握组件库。

### 1. Table —— 最容易出事

```tsx
<Table
  rowKey="id"                     // 必须！否则行复用错乱
  columns={columns}
  dataSource={rows}
  loading={loading}
  pagination={{
    current: page, pageSize: 20, total,
    onChange: (p, s) => { setPage(p); setPageSize(s) },  // 服务端分页
  }}
  onChange={(pag, filters, sorter) => { /* 排序也发给后端 */ }}
/>
```

四个高频坑：

- **忘了 `rowKey`** → 翻页后勾选状态串行。默认用 index，跟第 2 章说的 `key` 问题同源。
- **客户端分页 vs 服务端分页搞混** → 传了 `total` 但 `dataSource` 是当前页数据，表格会只显示一页却算出很多页。服务端分页必须自己截好数据。
- **列宽**：`width` 是建议值，内容超长会撑开。文本列加 `ellipsis: true`，否则一列长文本能把整个表格挤变形。
- **排序状态没写进 URL** → 用户刷新或用浏览器后退就丢了。

### 2. Form —— 校验时机决定体验

```tsx
<Form form={form} layout="vertical" onFinish={submit}>
  <Form.Item
    name="email"
    label="邮箱"
    rules={[
      { required: true, message: '请输入邮箱' },
      { type: 'email', message: '格式不正确' },
    ]}
    validateTrigger="onBlur"        // 失焦才校验，边输边报错很烦
  >
    <Input />
  </Form.Item>
</Form>
```

要点：

- **`validateTrigger` 默认是 `onChange`**，会让用户刚输入第一个字符就看到红字。改成 `onBlur`。
- 提交前统一 `form.validateFields()`，捕获校验失败。
- **异步校验（比如查重名）要防抖**，否则每敲一个字打一次接口。
- 字段联动（选省后加载市）用 `form.setFieldsValue` / `watch`，别用两套状态各存一份。

Element Plus 等价写法：`el-form` + `rules` + `formRef.value.validate()`。

### 3. Modal / Dialog —— 受控与状态重置

```tsx
<Modal
  open={open}
  onCancel={() => setOpen(false)}
  destroyOnHidden            // 关闭时销毁内部，表单状态自动清空
  confirmLoading={submitting}
  onOk={() => form.submit()}
>
```

- **必须受控**（由你的 state 决定开合），不要用命令式 `Modal.confirm` 做复杂表单。
- **不销毁的话，上次输入的内容还在**。要么 `destroyOnHidden`，要么手动 `form.resetFields()`。
- 提交中有 loading，防连点。

### 4. Select —— 远程搜索

```tsx
<Select
  showSearch
  filterOption={false}          // 关掉本地过滤，交给后端
  onSearch={debounce(setKeyword, 300)}
  options={options}
  loading={loading}
  allowClear
/>
```

坑：忘了 `filterOption={false}`，于是"输入关键词先本地过滤一遍、再被远程结果替换"，看起来像闪烁。数据量大时用虚拟滚动（`virtual` / `el-select-v2`）。

### 5. Upload —— 别自己实现

组件只管传，不管存。标准链路是：

```
前端选文件 → 请求后端拿直传签名/临时凭证 → 直传对象存储（OSS/S3）
→ 拿到 URL 回填表单 → 提交业务接口时只传 URL
```

要点：

- **文件类型和大小在前端校验只是体验，后端必须再校验一次**（前端可绕过）。
- 大文件走分片上传，组件本身支持（`customRequest` 接管）。
- 图片要先压缩再传，否则用户手机拍的原图 8MB 一张。

### 6. Message / Notification —— 反馈

- `message.success('已保存')` —— 轻量、自动消失，用于操作结果。
- `notification` —— 带标题和描述，用于需要用户读的信息。
- **不要在 catch 里只 `console.error`**。用户看不到 console。后端返回的错误码要翻译成人话再弹出来。

## 本地化：中文项目必做

| 项 | 做法 |
|---|---|
| 组件文案（分页、日期、空状态） | antd：`<ConfigProvider locale={zhCN}>`；Element Plus：全量引入已含中文 |
| 日期库 locale | antd 依赖 dayjs，要 `import 'dayjs/locale/zh-cn'` + `dayjs.locale('zh-cn')` |
| 一周从周一开始 | 日期选择器 `firstDayOfWeek` |
| 表格空状态文案 | 改成"暂无数据"，别留 `No Data` |
| 数字/货币格式 | `Intl.NumberFormat('zh-CN', { style: 'currency', currency: 'CNY' })` |

## 二次封装：什么时候该做，怎么做

AI 特别喜欢给你造一层 `BaseTable` / `ProForm`。**大多数时候是负资产**。

判断标准：

- ✅ 值得封装：同一个东西在 5 个以上页面出现，且每次都要写同样的 10 行样板（比如统一的分页表格 + 请求 loading + 错误提示）。
- ❌ 不要封装：只为了"看起来更规范"包一层，结果原库的 props 传不进去，遇到新需求就去改封装层，越改越乱。

如果确实要封，守住两条：

```tsx
// 1. 透传 rest，否则原库新增的能力你永远用不上
function AppTable({ onLoad, ...rest }: AppTableProps) {
  return <Table {...rest} />
}

// 2. 不要在基础组件里写业务逻辑（用户权限、字段映射）
```

## 去哪找现成的组件和区块

不用从零想界面，下面这些地方可以直接拿：

| 来源 | 有什么 |
|---|---|
| **官方文档的"组件总览"页** | 先看这里，90% 的需求官方已经实现了 |
| **shadcn/ui Blocks** | 登录页、仪表盘、设置页等整块布局，复制即用 |
| **21st.dev** | 5000+ 社区区块，可按提示词生成变体 |
| **Ant Design Pro Components** | `ProTable`、`ProForm`、`ProLayout`，专治中后台重复劳动 |
| **TDesign Starter / Arco Pro** | 完整的中后台模板（布局+路由+权限+Mock） |
| **Tailwind UI / Headless UI** | 付费但质量最高的营销页、表单区块 |
| **Aceternity UI / Magic UI** | 动效和视觉冲击力强的组件，做官网好看 |
| **Iconify** | 20 万+ 图标，一个 API 搜全部图标集 |

图标别自己画。React 用 `lucide-react` 或 `@ant-design/icons`，Vue 用 `@element-plus/icons-vue` 或 Iconify。

## 一个提醒：告诉 AI 版本号

组件库的 API 在大版本之间会变，而 AI 的训练数据往往停留在两三代之前。它很可能给你：

- antd 的 `dropdownRender`（v6 已废弃，改成 `popupRender`）
- Element Plus 的 `el-table` 旧 `slot-scope` 写法
- Tailwind v3 的 `tailwind.config.js`（v4 已改成 CSS-first 配置）

**所以每次让它写组件代码，第一句就写清楚版本**：

```
用 antd 6.7 + React 19，不要用 v4/v5 的 API。
如果不确定某个 prop 在 v6 是否存在，先查 node_modules/antd/es/xxx 的类型定义再写。
```

最后半句非常有效——它让 AI 去读本地安装的类型文件，而不是凭记忆编。

---

上一章：[02 · Vue 与 React](02-vue-and-react.md) ｜ 下一章：[04 · 生态与工具](04-ecosystem-and-tooling.md) ｜ [目录](README.md)
