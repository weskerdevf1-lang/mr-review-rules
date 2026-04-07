# MR Code Review

## 基础用法

```
请阅读并严格遵循 @skills/mr-review-rules/SKILL.md 中的所有规则，
对以下分支进行代码审查：

来源分支：release-1.0
目标分支：release-wesker
```

## 完整用法（推荐）

```
请阅读并严格遵循 @skills/mr-review-rules/SKILL.md 中的所有规则，
对以下分支的变更进行代码审查：

来源分支：release-1.0
目标分支：main
GitLab 项目 ID：263
GitLab Token：glpat-xxxxxxxxxxxxxxxx

完成后：
1. 将 review 结果以标准格式发布为 GitLab MR 评论
2. 同时在 prompts/ 目录下生成 HTML 报告文件
```

## 仅生成本地 HTML 报告（不发布评论）

```
请阅读并严格遵循 @skills/mr-review-rules/SKILL.md 中的所有规则，
对以下分支的变更进行代码审查：

来源分支：release-1.0
目标分支：main

只需生成本地 HTML 报告，不需要发布到 GitLab。
```

## 全量审查整个项目

```
请阅读并严格遵循 @skills/mr-review-rules/SKILL.md 中的所有规则，
对整个项目进行全量代码审查：

审查目录：
- app/pages/
- app/components/custom/

只需生成本地 HTML 报告，不需要发布到 GitLab。
```

## 对指定文件 Review

```
请阅读并严格遵循 @skills/mr-review-rules/SKILL.md 中的所有规则，
对以下文件进行代码审查：

目标文件：
- @app/pages/index.vue
- @app/components/custom/c-main-header-navbar.vue

完成后生成 HTML 报告到 prompts/ 目录。
```

## 注意事项

- prompt 里必须包含 `@skills/mr-review-rules/SKILL.md` 的 `@` 引用，AI 才会读取完整审查规则
- 只审查 `app/pages/` 和 `app/components/custom/` 下的文件，其他路径自动跳过
- 发布 GitLab 评论需要提供拥有 `api` scope 的 Personal Access Token
- HTML 报告自动保存到 `prompts/mr-review-{分支名}-{YYYYMMDD}.html`，可直接浏览器打开
- Token 请勿提交到 git，用完可在 GitLab 设置页撤销
