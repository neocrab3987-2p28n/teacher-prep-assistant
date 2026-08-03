# 教师备课助手

**English primary — [README.md](./README.md)**

## 盒内有什么

本包提供 `SKILL.md`、双语说明、MIT 许可和一个备课卡示例。它先帮助教师明确目标、学习者、
教学路径和评估检查，再决定是否生成完整教案或课件。

示例：[samples/demo.md](./samples/demo.md)。

## 安装

```bash
npx skills add <github-user>/<repo> --skill teacher-prep-assistant
```

## 选项

| 选项 | 可选值 | 默认值 |
|---|---|---|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `prep_depth` | quick · standard · packet | `standard` |
| `audience` | school · higher-ed · workplace · mixed | `mixed` |

## 适用边界

适合准备教学方案、材料、提问、差异化支持和课堂预案。不在没有依据时声称课程标准对齐，
不读取或输出学生身份信息，也不代替学科专家和正式政策审核。

## 许可

MIT 许可，详见 [LICENSE](./LICENSE)。
