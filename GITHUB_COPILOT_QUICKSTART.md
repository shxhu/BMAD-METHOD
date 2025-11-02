# GitHub Copilot Chat + BMAD-METHOD 快速开始

## ✅ 已完成配置

Chat Modes已安装在 `.github/chatmodes/`

## 🚀 3步开始使用

### 1️⃣ 打开GitHub Copilot Chat

- 点击VS Code侧边栏的Copilot图标
- 或使用快捷键打开Chat面板

### 2️⃣ 选择Chat Mode

- 点击聊天框顶部的**模式选择器**（下拉菜单）
- 选择BMAD代理：
  - `bmad-agent-core-bmad-master` - 主执行器
  - `bmad-agent-bmb-bmad-builder` - 构建器

### 3️⃣ 使用命令

代理加载后会显示菜单，输入：

```
*help          # 查看所有命令
*list-workflows # 查看可用工作流
*list-tasks    # 查看可用任务
```

## 📋 快速命令参考

### BMad Master 命令

- `*help` - 显示菜单
- `*list-tasks` - 列出所有任务
- `*list-workflows` - 列出所有工作流
- `*party-mode` - 多代理协作
- `*exit` - 退出代理

### BMad Builder 命令

- `*create-agent` - 创建新代理
- `*create-workflow` - 创建新工作流
- `*create-module` - 创建完整模块
- `*edit-agent` - 编辑代理
- `*audit-workflow` - 审计工作流

## 💡 提示

1. **新会话** - 每个工作流用新聊天会话
2. **等待菜单** - 代理加载后会显示可用命令
3. **输入命令** - 使用`*`前缀触发命令（如`*help`）
4. **查看文档** - 完整文档: `GITHUB_COPILOT_SETUP.md`

## 🔗 相关文件

- 完整指南: `GITHUB_COPILOT_SETUP.md`
- Chat Modes: `.github/chatmodes/`
- VS Code设置: `.vscode/settings.json`
- 配置文件: `bmad/_cfg/ides/github-copilot.yaml`

---

现在就开始使用GitHub Copilot + BMAD吧！🎉
