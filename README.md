# Keyway

Keyway is a Mac app for clicking with the keyboard. Press `f` and every button, link and row in the front window gets a short label. Type the label and Keyway clicks it.

This repo holds the docs and the issue tracker. Keyway itself is paid and closed source, so there is no app code here. Get it at [keyway.rajgupta.site](https://keyway.rajgupta.site/).

## What it does

- Labels the controls in any app that reports them to the macOS accessibility tree, which is most native apps.
- Draws a grid over windows that report nothing, like canvases and games, so you can still click a spot by typing its cell.
- Scrolls with Vim keys: `j` `k` `h` `l`, `d` `u` for half a page, `gg` and `G` for top and bottom.
- Keeps keys per app in TOML files, so Finder and Xcode can each have their own.
- Runs an MCP server, so an AI agent can click by label instead of reading screenshots.

Needs macOS 14 or later and Accessibility access.

## Default keys

| Key | Action |
| --- | --- |
| `f` | Show labels and click the one you type |
| `F` | Command-click, which opens a link in a new tab |
| `r` | Right-click |
| `D` | Double-click |
| `c` | Show the grid and click a cell |
| `s` | Label the panes that scroll, then scroll the one you pick |
| `i` | Stop handling keys until `esc` |
| `?` | List every key that works in the current app |
| `cmd-shift-space` | Show labels, also while you type in a text field |

The full list is in the [shortcuts guide](https://keyway.rajgupta.site/guides/keyway-keyboard-shortcuts).

## MCP server for AI agents

Keyway's MCP server ships inside the app. It's off until you turn on "Let agents use Keyway" in Settings. Each action shows a short notice on screen, and pressing `esc` while an agent works stops it and turns agent access off again.

Add it to Claude Code:

```
claude mcp add keyway -- /Applications/Keyway.app/Contents/MacOS/Keyway --mcp
```

The agent lists the controls in the front window, each with a label, a role and a name, then clicks, types or scrolls by label. The current tool list is in the [MCP guide](https://keyway.rajgupta.site/guides/mcp-server-ai-agent-mac-apps).

When the window changes, old labels stop working and Keyway says so, instead of clicking where a control used to be.

## Reporting a bug

[Open an issue](../../issues/new) with:

- your macOS version and Keyway version
- the app you were using
- what you pressed, what you expected, and what happened

If labels are missing in one app, the [troubleshooting guide](https://keyway.rajgupta.site/guides/troubleshooting) covers the usual causes. Please leave out window contents you wouldn't want public.

## Links

- [Website](https://keyway.rajgupta.site/)
- [Guides](https://keyway.rajgupta.site/guides)
- [Pricing](https://keyway.rajgupta.site/pricing)
- [Compared with Homerow, Shortcat, Vimac and Scoot](https://keyway.rajgupta.site/alternatives)
