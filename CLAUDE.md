# CodeUnderstand — 代码理解问答项目

本项目为 Git 仓库生成 37-43 轮英文代码理解问答，模拟初级工程师在 Claude Code plan 模式下探索陌生仓库的真实对话。产出用于打包交付的会话记录。

**核心目标**：通过 QC 真人感审查。所有规则服务于一件事——让生成的问题看起来是真人在聊天中问出来的。

## 使用方式

```
/code-understand [仓库路径]
```

生成的问题列表保存为 `{repo-name}-questions.md`，位于仓库所在目录。

## 绝对禁令（所有对话生效）

无论做什么操作，以下规则不可违反：

1. **零翻译腔**：禁止 `That is to say`、`Could you please explain`、`I would like to know`、`what should be done`、`occurred successively`、`in actual operation` 等中文直译表达。问题必须是原生英文思维写出来的
2. **零 Wait/Hmm**：`Wait` 和 `Hmm` 不得出现在问题中任何位置（句首、过渡、填充均禁止）
3. **零破折号**：禁止 `—`（em dash）和 `–`（en dash）。需要停顿用逗号、句号或拆成两句。普通连字符 `-`（如 `happy-path`）允许
4. **零助手语气**：禁止 `Would you like me to`、`Shall I continue`、`Can you explain`、`Could you describe`、`Please provide`、`Analyze the`
5. **必须缩略**：`it's`、`don't`、`I'm`、`there's`、`doesn't` 等缩略词使用率 ≥20%，不能全用完整形式
6. **单问单答**：每个问题只含一个 `?`，不打包子问题

## 项目文件结构

| 文件 | 用途 | 何时使用 |
|------|------|---------|
| `.claude/skills/code-understand/SKILL.md` | `/code-understand` 完整执行流程 | 运行 skill 时自动加载 |
| `知识库/检查清单.md` | 详细自检：24 条 R 规则 + 36 项 AI 标记 + 30 项全局检查 + QC 扣分机制 | Phase 4 自检时 Read |
| `知识库/案例分析.md` | DRAKVUF / CAROUSEL / libunifex 三个项目的失败模式与合规对比 | Phase 3 生成前校准时 Read |
| `知识库/操作与打包.md` | 操作者参考卡 + 收尾打包规范 + doc/ 文档要求 + 产出结构 | 打包交付时参考 |
