# replica-to-vue

[English](./README.md) | **中文**

`replica-to-vue` 是一个面向 AI coding agent 的通用 skill，专门用于“复刻 Vue 组件”。它的目标不是把 React 语法逐行翻译成 Vue，而是基于源码、文档、示例和测试，把一个现有 React 组件或小型插件迁移成符合 Vue 3 习惯的实现。

它特别适合下面这些场景：

- 给一个 GitHub 仓库链接，让 agent 复刻其中的组件或子包。
- 给一段 React 代码片段，让 agent 推断缺失上下文并输出 Vue 3 版本。
- 迁移带第三方依赖的开源组件，并先审查这些依赖是否有 Vue 兼容版本或平替。
- 迁移 headless 组件族、带 `Portal`/`Content`/`Item` 的组合式 API，或带全局 helper 的小型前端库。

## 能力范围

这个 skill 默认会做这些事情：

- 收集真实行为来源，而不只盯着一个组件文件。
- 审计 `dependencies`、`peerDependencies`、`workspace:*` 和内部 shared layer。
- 判断源实现是单组件、组件族，还是一个需要保留包级导出的库。
- 将 React 特有模式映射到 Vue 3 习惯写法。
- 在交付前检查行为、样式、可访问性、表单语义和公开导出面的 parity。

它会优先保留：

- 用户可见行为
- 样式意图
- 合理范围内的 API 兼容性

它不会默认保留：

- React 运行时依赖
- 只在 React 生态下成立的实现细节
- 无意义的逐行翻译

## 安装

推荐通过 `skills` CLI 安装这个指定 skill：

```bash
pnpx skills add hooray/skills --skill='replica-to-vue' -g
```

## 使用方式

如果你的 agent runtime 支持显式调用 skill，可以在请求里提到 `$replica-to-vue`，并附上仓库链接、子包路径或代码片段。如果你的平台不使用这种语法，则按平台自己的 skill 加载方式通过名称或路径引用它。

示例 1：从 GitHub 仓库复刻

```text
Use $replica-to-vue to recreate the component at https://github.com/owner/repo as an idiomatic Vue 3 implementation.
```

示例 2：从 monorepo 子包复刻

```text
Use $replica-to-vue to port https://github.com/owner/repo/tree/main/packages/mention to Vue 3 and keep the compound API structure.
```

示例 3：从代码片段复刻

```text
Use $replica-to-vue to convert this React component to Vue 3, audit its dependencies, and note any parity gaps.
```

## 推荐输入

为了让输出更稳定，最好尽量提供这些信息中的一部分：

- GitHub 仓库链接或明确的子目录链接
- `package.json`、导出入口、样式文件
- README、demo、Storybook、截图或录屏
- 测试文件
- 你希望保留的 API 形式

## 默认迁移策略

这个 skill 会默认采用以下策略：

- 优先保留行为和视觉，而不是逐行照抄实现。
- 优先采用 Vue 3 Composition API 和 `<script setup lang="ts">`。
- 优先用 Vue 原生模式替代 React 特有模式。
- 优先减少依赖，其次选择 Vue 平替，最后才是局部重写。
- 遇到许可证、SSR、浏览器 API、无效语义或高风险依赖时先明确说明。

常见映射包括：

- `children` -> slots
- render props -> scoped slots
- hooks -> composables
- context -> `provide/inject`
- imperative refs -> template refs + `defineExpose`
- callback props -> `emits`

## 仓库内文件说明

- [SKILL.md](./SKILL.md)：供 skill runtime 或 agent 使用的正式工作流说明。
- [references/react-to-vue-mapping.md](./references/react-to-vue-mapping.md)：React 到 Vue 的模式映射。
- [references/dependency-audit.md](./references/dependency-audit.md)：依赖审计和替换决策规则。
- [references/parity-checklist.md](./references/parity-checklist.md)：迁移完成前的验收清单。
- [agents/openai.yaml](./agents/openai.yaml)：UI 元数据和默认 prompt。

## 适用边界

这个 skill 适合：

- 小到中型 UI 组件
- toast、popover、menu、mention、autocomplete 等交互组件
- 带少量工具函数或定位、动画依赖的前端插件

这个 skill 会把下面这些情况视为高风险并主动降 scope 或提示补材料：

- 编辑器、拖拽、canvas/webgl、虚拟列表
- 强依赖 React 内部机制或 React-only shared layer 的库
- 输入材料严重不完整，无法可靠判断行为

## 输出预期

一次成功的使用，通常应该至少得到：

- Vue 3 版本的组件或组件族实现方案
- 第三方依赖处理结论
- 有意做出的 API 偏差说明
- 已验证、近似实现和未验证部分的清单
