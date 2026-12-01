# UI_design_skill

一个用于 Codex 的界面设计与实现技能。给它一个页面目标，Design-model 会在 **最多五个问题**内确定设计方向；你回答后，Coding-model 根据设计交接稿和项目约定实现页面。同一个助手依次承担这两个角色，无需分别配置模型。

## 安装

1. 下载并解压 [UI_design_skill.zip](./UI_design_skill.zip)。
2. 将解压得到的 `ui-design-skill` 文件夹复制到个人技能目录。Windows 默认路径为 `%USERPROFILE%\.codex\skills\`，macOS 和 Linux 默认路径为 `~/.codex/skills/`。如果设置了 `CODEX_HOME`，请使用该目录下的 `skills/`。
3. 检查最终路径为 `skills/ui-design-skill/SKILL.md`。打开目标项目，在新的 Codex 聊天中输入 `$ui-design-skill` 调用。

## 第一次使用

把下面这段话发给 Codex，替换成你的项目目标即可。

```text
使用 $ui-design-skill 改版科研项目管理首页。
主要用户是课题组成员，打开首页后要能找到自己本周到期的任务。
保留现有导航和组件库。先问我需要确定的设计问题，答完后直接实现。
```

1. **确定方向。** Design-model 会沿用你已经给出的信息，只询问会影响成品的取舍。例如，手机首屏优先展示「我的待办」还是「全组进度」？整个澄清过程最多五问，追问也计入。
2. **形成设计交接稿。** 根据你的回答，列出页面结构、视觉规则、组件状态、窄屏变化和可观察的验收条件。以上例为例，如果你选择「我的待办」，验收条件可以是「手机首屏能看到最近到期任务，并能从该项进入详情」。
3. **实现并验证。** Coding-model 读取目标项目中适用的 `AGENTS.md`，从实际页面入口修改代码并复用已有组件。如果项目没有这份文件，就沿用现有工程约定。完成后说明页面入口、已验证的操作和仍待验证的部分。

## 指定风格或只做设计

- **指定参考。** 可以写「参考 Linear 的信息密度，保留我们的品牌色」。从 [84 份本地风格参考](./ui-design-skill/references/catalog.md) 中选择品牌，再指出想借鉴的细节。
- **先审设计。** 在请求末尾加上「先给我设计交接稿，我确认后再写代码」。适合需要先和团队确定首屏结构、视觉方向或交互范围的项目。

完整工作约定见 [SKILL.md](./ui-design-skill/SKILL.md)。品牌设计参考取自 [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)，随附[上游 MIT 许可证](./ui-design-skill/references/LICENSE)。
