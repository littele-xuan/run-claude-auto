# Claude Code Auto-Runner

Claude Code 自动化执行脚本，用于处理交互式提示并提供自动执行功能。

## 功能特性

- **自动技能确认**：自动确认技能激活提示
- **智能菜单导航**：处理方向键菜单和数字菜单
- **自动继续**：在等待用户输入时自动继续对话
- **虚假完成检测**：检测 Claude 何时过早标记任务为完成
- **缓冲区管理**：维护输出历史以实现上下文感知响应
- **TTY 处理**：正确的终端处理以进行交互式会话

## 安装

```bash
# 克隆仓库
git clone https://github.com/littele-xuan/run-claude-auto.git
cd run-claude-auto

# 使脚本可执行
chmod +x run_claude_auto.expect
```

## 使用方法

该脚本包装了 Claude Code 并自动处理常见的交互式提示：

```bash
# 使用默认设置运行
./run_claude_auto.expect

# 使用调试模式运行
DEBUG=1 ./run_claude_auto.expect
```

## 配置

脚本可以通过环境变量进行配置：

| 变量 | 默认值 | 描述 |
|----------|---------|-------------|
| `DEBUG` | `0` | 启用调试输出（设置为 `1` 启用） |

脚本中的关键配置参数：

| 参数 | 默认值 | 描述 |
|-----------|---------|-------------|
| `prompt_idle_limit` | 90 | 自动提示前的空闲秒数 |
| `auto_cooldown` | 8 | 自动响应之间的最小秒数 |
| `interaction_lock_time` | 15 | 自动响应后的锁定时间 |
| `user_grace_period` | 20 | 用户活动的宽限期 |

## 自动响应行为

脚本自动处理以下情况：

1. **技能确认** - 选择选项 "1" 进行技能激活
2. **方向键菜单** - 使用方向键和回车键导航
3. **数字菜单** - 选择配置选项（默认："1"）
4. **是/否提示** - 响应 "yes"
5. **继续问题** - 发送 "continue" 命令
6. **虚假完成** - 当任务未完成时提示 Claude 继续

## 代理状态

脚本跟踪 Claude Code 的状态：
- `THINKING` - Claude 正在处理
- `WAITING` - Claude 等待输入

## 系统要求

- Expect（Tcl 扩展）
- Claude Code CLI 已安装并配置

## 许可证

MIT
