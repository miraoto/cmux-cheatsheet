# c-help

[English](README.md) | [日本語](README.ja.md)

A terminal cheatsheet tool for quickly looking up keyboard shortcuts and CLI commands for [cmux](https://cmux.com/) (a Ghostty-based terminal multiplexer).

## Installation

### Copy to PATH

```bash
cp c-help /usr/local/bin/
chmod +x /usr/local/bin/c-help
```

### Symlink

```bash
ln -s "$(pwd)/c-help" /usr/local/bin/c-help
```

### Alias with the old name (optional)

```bash
ln -s /usr/local/bin/c-help /usr/local/bin/cmux-cheatsheet
```

## Usage

```bash
# Show all entries
c-help

# Search by keyword (case-insensitive)
c-help <keyword>

# Help
c-help -h
```

### Examples

```bash
c-help split        # Split pane related
c-help browser      # Browser related (shortcuts + Automation API)
c-help notify       # Notification related
c-help workspace    # Workspace related
```

## Categories

| Category | Description |
|----------|-------------|
| **Window** | Create, configure, and quit windows |
| **Workspace** | Create, switch, and manage workspaces |
| **Surface (Tab)** | Create, switch, and close tabs |
| **Split Pane** | Split panes and move focus |
| **Browser** | Browser shortcuts and search |
| **Terminal** | Copy, paste, zoom, and other terminal operations |
| **Notification** | Notification shortcuts, CLI, and OSC sequences |
| **CLI: Workspace** | Workspace operations via `cmux` command |
| **CLI: Split & Surface** | Split and surface operations via `cmux` command |
| **CLI: Input** | Send text and keys |
| **CLI: Sidebar Metadata** | Status, progress, and log management |
| **CLI: Utility** | `ping` / `capabilities` / `identify` |
| **CLI: Browser Automation** | Navigation, DOM, state checking, and advanced browser operations |
| **Environment Variables** | Socket, session, terminal, and notification variables |

## Output Example

```
   ██████╗███╗   ███╗██╗   ██╗██╗  ██╗
  ██╔════╝████╗ ████║██║   ██║╚██╗██╔╝
  ██║     ██╔████╔██║██║   ██║ ╚███╔╝
  ██║     ██║╚██╔╝██║██║   ██║ ██╔██╗
  ╚██████╗██║ ╚═╝ ██║╚██████╔╝██╔╝ ██╗
   ╚═════╝╚═╝     ╚═╝ ╚═════╝╚═╝  ╚═╝
  Ghostty-based terminal multiplexer cheatsheet

━━ Window ━━

  操作
  ⌘⇧N                 新しいウィンドウを作成
  ⌘,                   設定を開く
  ⌘Q                   アプリを終了

━━ Workspace ━━

  操作
  ⌘N                   新しいワークスペースを作成
  ⌘1-⌘8               ワークスペース 1〜8 に切替
  ...
```

## References

- [cmux Official Site](https://cmux.com/)
- [cmux API Documentation](https://cmux.com/docs/api)
- [cmux Keyboard Shortcuts](https://cmux.com/docs/keyboard-shortcuts)
- [Web Cheatsheet - cmux](https://web-cheatsheet.com/cmux/)

## License

MIT
