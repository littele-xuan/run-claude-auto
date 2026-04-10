# Claude Code Auto-Runner

An automated wrapper for Claude Code that handles interactive prompts and provides autonomous execution capabilities.

## Features

- **Auto-skill confirmation**: Automatically confirms skill activation prompts
- **Smart menu navigation**: Handles arrow-key menus and numeric menus
- **Auto-continue**: Automatically continues conversations when waiting for user input
- **False completion detection**: Detects when Claude prematurely marks a task as complete
- **Buffer management**: Maintains output history for context-aware responses
- **TTY handling**: Proper terminal handling for interactive sessions

## Installation

```bash
# Clone the repository
git clone https://github.com/littele-xuan/run-claude-auto.git
cd run-claude-auto

# Make the script executable
chmod +x run_claude_auto.expect
```

## Usage

The script wraps around Claude Code and automatically handles common interactive prompts:

```bash
# Run with default settings
./run_claude_auto.expect

# Run with debug mode
DEBUG=1 ./run_claude_auto.expect
```

## Configuration

The script can be configured via environment variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `DEBUG` | `0` | Enable debug output (set to `1` to enable) |

Key configuration parameters in the script:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `prompt_idle_limit` | 90 | Seconds of idle time before auto-nudge |
| `auto_cooldown` | 8 | Minimum seconds between auto-responses |
| `interaction_lock_time` | 15 | Lock duration after auto-response |
| `user_grace_period` | 20 | Grace period for user activity |

## Auto-Response Behaviors

The script automatically handles:

1. **Skill confirmations** - Selects option "1" for skill activation
2. **Arrow-key menus** - Navigates using arrow keys and Enter
3. **Numeric menus** - Selects the configured option (default: "1")
4. **Yes/No prompts** - Responds with "yes"
5. **Continue questions** - Sends "continue" command
6. **False completion** - Prompts Claude to continue when task is incomplete

## Agent States

The script tracks Claude Code's state:
- `THINKING` - Claude is processing
- `WAITING` - Claude is waiting for input

## Requirements

- Expect (Tcl extension)
- Claude Code CLI installed and configured

## License

MIT
