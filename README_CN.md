# Skills

[English](./README.md) | **中文**

这个仓库用于存放可复用的 AI agent skills。当前技能统一放在 [skills](./skills) 目录下，每个 skill 都以独立文件夹存在，核心工作流写在 `SKILL.md`，面向人的补充介绍写在各自的 `README.md`。

## 当前 Skills

| Skill | 说明 | 目录 |
| --- | --- | --- |
| `replica-to-vue` | 将现有 React 组件、小型前端插件或 headless 组件族复刻为 Vue 3，实现依赖审计、Vue 化 API 设计与 parity 校验。 | [skills/replica-to-vue](./skills/replica-to-vue) |

## 仓库结构

```text
.
├── README.md
├── README_CN.md
└── skills/
    └── replica-to-vue/
        ├── README.md
        ├── README_CN.md
        ├── SKILL.md
        ├── agents/
        └── references/
```

## 安装全部 Skills

如果你想安装这个仓库里的全部 skills，使用 `skills` CLI：

```bash
pnpx skills add hooray/skills --skill='*' -g
```

## 使用方式

如果你只是想查看某个 skill 的用途和使用说明，直接打开对应目录下的 `README.md`。

例如 `replica-to-vue` 的说明见 [skills/replica-to-vue/README.md](./skills/replica-to-vue/README.md)。

## 备注

- 当前仓库里只有一个 skill。
- 每个 skill 可以额外提供一个中文说明文件 `README_CN.md`。
