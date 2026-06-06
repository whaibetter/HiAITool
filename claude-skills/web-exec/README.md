# 🌐 Web Exec - 网页自动操作器

通用网页自动操作 Claude Code 技能，通过 chrome-devtools-mcp 在任意网页上自动执行操作。

## ✨ 功能特性

- 🔍 **智能页面识别**：自动识别输入框、执行按钮、结果区域
- ⏳ **登录等待机制**：打开页面后等待用户完成登录再执行
- 📝 **多行内容支持**：支持带换行格式的 SQL、HTML、代码等
- 📸 **自动截图保存**：每条执行后自动保存截图
- 📊 **结果汇总导出**：生成 Markdown 格式的完整结果文档

## 📦 安装

将 `web-exec.md` 复制到你的 Claude Code 命令目录：

```bash
# 全局安装（推荐）
cp web-exec.md ~/.claude/commands/

# 或项目级安装
cp web-exec.md .claude/commands/
```

## 🚀 使用方法

在 Claude Code 中输入：

```
/web-exec
```

或带参数直接执行：

```
/web-exec https://example.com
```

## 📝 输入格式

每条执行内容之间用 `---` 分隔符隔开，每条内容可以是多行文本：

```
SELECT * FROM users
WHERE age > 18
ORDER BY id;
---
SELECT p.name, p.price
FROM products p
WHERE p.category = '电子产品'
  AND p.price > 100;
---
INSERT INTO logs (action, time)
VALUES ('login', NOW());
```

如果没有使用 `---` 分隔符：
- 单行文本 → 按每行一条处理
- 多行 SQL/代码块 → 按语句边界自动拆分

## 📋 执行流程

```
1️⃣  收集信息
   └─ 询问 URL 和执行内容

2️⃣  打开浏览器 & 等待登录
   └─ 打开页面 → 等用户登录 → 用户确认后继续

3️⃣  识别页面结构 & 逐条执行
   └─ 输入内容 → 点击执行 → 等待结果 → 截图保存

4️⃣  汇总输出
   └─ 生成 web-exec-results.md + N 张截图
```

## 🔧 页面元素识别

技能会自动识别以下元素：

**输入框**（优先级）：
- `textarea` 元素
- `textbox` 角色元素
- `contenteditable="true"` 元素
- `input[type="text"]` 元素

**执行按钮**（关键词）：
- 中文：执行、运行、提交、查询、搜索、确定、发送
- 英文：Run、Execute、Submit、Search、Go、Send
- 快捷键：Ctrl+Enter、Ctrl+↵

**结果区域**：
- 包含"结果"、"输出"、"Result"、"Output"的区域
- iframe 中的结果预览区域

## 📁 输出文件

执行完成后会生成：

- `web-exec-results.md` - 结果汇总文档
- `web-exec-1.png` - 第 1 条执行截图
- `web-exec-2.png` - 第 2 条执行截图
- ... 依此类推

## ⚠️ 注意事项

- 需要安装 [chrome-devtools-mcp](https://github.com/anthropics/chrome-devtools-mcp) 扩展
- 浏览器需要在执行前打开并完成登录
- 对于 CodeMirror 等代码编辑器，会自动使用脚本方式设置内容

## 📄 License

MIT
