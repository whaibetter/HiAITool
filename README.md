# 🛠️ HiAITool

AI 工具集合，包含 Claude Code Skills、实用脚本等。

## 📂 目录结构

```
HiAITool/
├── claude-skills/          # Claude Code 技能
│   └── web-exec/           # 🌐 网页自动操作器
│       ├── web-exec.md     # 技能文件
│       └── README.md       # 使用说明
└── README.md               # 本文件
```

## 🚀 快速开始

### Claude Code Skills

每个技能都是一个 Markdown 文件，复制到 `~/.claude/commands/` 目录即可使用：

```bash
# 安装网页自动操作器
cp claude-skills/web-exec/web-exec.md ~/.claude/commands/
```

然后在 Claude Code 中输入 `/web-exec` 即可使用。

## 📦 包含的工具

### 🌐 Web Exec - 网页自动操作器

通用网页自动操作技能，支持：
- 在任意网页上自动输入并执行内容
- 智能识别页面元素（输入框、按钮、结果区域）
- 支持多行格式的 SQL、HTML、代码等
- 自动截图保存和结果汇总

[查看详细文档 →](claude-skills/web-exec/README.md)

## 📄 License

MIT
