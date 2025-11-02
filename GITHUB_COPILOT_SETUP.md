# BMAD-METHOD GitHub Copilot 配置指南

## ✅ 配置完成

BMAD-METHOD已成功配置GitHub Copilot支持！

## 📁 配置文件位置

- **Chat Modes**: `.github/chatmodes/`
  - `bmad-agent-core-bmad-master.chatmode.md` - BMad Master代理
  - `bmad-agent-bmb-bmad-builder.chatmode.md` - BMad Builder代理

- **VS Code设置**: `.vscode/settings.json`
  - GitHub Copilot Chat已优化配置
  - 最大请求数: 15
  - 工具审批已启用

- **配置文件**: `bmad/_cfg/ides/github-copilot.yaml`

## 🚀 使用方法

### 1. 在VS Code中激活Chat Modes

1. 打开GitHub Copilot Chat面板（侧边栏图标）
2. 点击聊天框顶部的**模式选择器**
3. 从下拉菜单中选择BMAD代理：
   - **BMad Master** - 主执行器和工作流编排
   - **BMad Builder** - 创建自定义模块和工作流

### 2. 可用代理

#### BMad Master 🧙

- **功能**: 主任务执行器 + BMAD专家 + 工作流编排
- **适用场景**:
  - 列出可用任务和工作流
  - 执行BMAD核心操作
  - 管理资源和配置
- **命令**:
  - `*help` - 显示菜单
  - `*list-tasks` - 列出所有任务
  - `*list-workflows` - 列出所有工作流
  - `*party-mode` - 多代理协作
  - `*exit` - 退出

#### BMad Builder 🛠️

- **功能**: 模块和工作流构建器
- **适用场景**:
  - 创建新的BMAD代理
  - 开发自定义工作流
  - 审计和编辑现有模块
- **命令**:
  - `*audit-workflow` - 审计工作流
  - `*create-agent` - 创建新代理
  - `*create-module` - 创建完整模块
  - `*create-workflow` - 创建新工作流
  - `*edit-agent` - 编辑代理
  - `*edit-module` - 编辑模块
  - `*edit-workflow` - 编辑工作流
  - `*redoc` - 更新文档

### 3. 工作流程

1. **选择模式**: 在Chat中选择对应的BMAD代理
2. **等待菜单**: 代理会显示可用命令的编号菜单
3. **执行命令**: 输入命令触发词（如`*help`）或选择编号
4. **跟随指引**: 代理会引导你完成工作流的每个步骤

## ⚙️ VS Code设置说明

当前配置的关键设置：

```jsonc
{
  "github.copilot.chat.maxRequests": 15, // 每会话最大请求数
  "github.copilot.chat.runCommands.enabled": true, // 允许运行命令
  "github.copilot.chat.runTasks.enabled": true, // 允许运行任务
  "github.copilot.chat.autoApproveTools": false, // 工具需要审批（安全）
  "github.copilot.chat.mcpServers.enabled": true, // MCP服务器发现
}
```

## 📚 相关文档

- [BMAD V6快速开始](docs/BMad-Method-V6-Quick-Start.md)
- [GitHub Copilot官方文档](docs/ide-info/github-copilot.md)
- [BMAD核心文档](bmad/core/)
- [BMAD Builder模块](bmad/bmb/)

## 🔧 故障排除

### Chat Mode未显示？

1. 重新加载VS Code窗口（Cmd+Shift+P → "Reload Window"）
2. 确保GitHub Copilot扩展已安装并登录
3. 检查`.github/chatmodes/`文件夹是否存在chat mode文件

### 代理无响应？

1. 确保配置文件存在：`bmad/core/config.yaml`和`bmad/bmb/config.yaml`
2. 检查项目根目录设置是否正确
3. 尝试新建聊天会话

### 工具执行失败？

1. 检查VS Code设置中的工具权限
2. 确认`github.copilot.chat.runCommands.enabled`为`true`
3. 手动批准工具执行请求

## 💡 最佳实践

1. **使用新鲜会话**: 每个工作流使用新的聊天会话，避免上下文混淆
2. **遵循菜单**: 代理会显示编号菜单，按提示操作
3. **保存进度**: 工作流完成后检查生成的文件
4. **阅读输出**: 代理会在`{output_folder}`生成文档

## 🎯 下一步

1. 打开VS Code的GitHub Copilot Chat
2. 选择**BMad Master** chat mode
3. 等待菜单显示
4. 输入`*list-workflows`查看可用工作流
5. 开始你的BMAD开发之旅！

---

**版本**: BMAD-METHOD 6.0.0-alpha.3  
**配置日期**: 2025-11-02  
**IDE**: GitHub Copilot Chat
