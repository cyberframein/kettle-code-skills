# Kettle Code

**Manage your entire dev environment without leaving your terminal.** Switch PHP versions, create virtual hosts, start MySQL — all through natural language in your AI coding tool.

macOS local development environment manager with MCP server for Claude Code, Cursor, VS Code Copilot, Windsurf, Gemini CLI, and OpenAI Codex.

## What is Kettle Code?

Kettle Code is a native macOS menu bar app that replaces MAMP, XAMPP, Laravel Valet, and Docker for local web development. It provides:

- **PHP Version Management** — Install, switch, and manage multiple PHP versions (7.4–8.6) via Homebrew
- **Node.js Version Management** — Install and switch Node.js versions via nvm
- **Virtual Host Management** — Create Apache vhosts with custom `.test` domains, SSL, and PHP-FPM
- **Service Control** — Start, stop, and monitor httpd, MySQL, dnsmasq, and PHP-FPM
- **SSL Certificates** — Auto-generate trusted local SSL certificates via mkcert
- **DNS Resolution** — Automatic `.test` domain resolution via dnsmasq
- **Reverse Proxy** — Proxy mode for Node.js/Next.js apps (no PHP needed)
- **phpMyAdmin** — One-click phpMyAdmin installation with Apache alias

## MCP Server — AI-Powered Dev Environment

Kettle Code includes a built-in **MCP (Model Context Protocol) server** that exposes 18 tools to any compatible AI coding tool. Ask your AI assistant to manage your dev environment using natural language.

### Supported AI Tools

| AI Tool | MCP Support | Skill Support |
|---------|------------|---------------|
| Claude Code | MCP tools + skills | `~/.claude/skills/kettle/SKILL.md` |
| Cursor | MCP tools + commands | `~/.cursor/commands/kettle.md` |
| VS Code Copilot | MCP tools + skills | `~/.agents/skills/kettle/SKILL.md` |
| Windsurf | MCP tools + skills | `~/.codeium/windsurf/skills/kettle/SKILL.md` |
| Gemini CLI | MCP tools + skills | `~/.gemini/skills/kettle/SKILL.md` |
| OpenAI Codex | MCP tools + skills | `~/.agents/skills/kettle/SKILL.md` |

### 18 MCP Tools

#### Virtual Hosts (5 tools)
| Tool | Description |
|------|-------------|
| `kettle_vhost_list` | List all managed and detected virtual hosts |
| `kettle_vhost_get` | Get full details of a single vhost by domain |
| `kettle_vhost_create` | Create and apply a new vhost with PHP-FPM, SSL, and DNS |
| `kettle_vhost_update` | Modify an existing vhost and re-apply configuration |
| `kettle_vhost_remove` | Remove a vhost and clean up all related configs |

#### PHP (5 tools)
| Tool | Description |
|------|-------------|
| `kettle_php_list` | List installed and available PHP versions |
| `kettle_php_current` | Get currently active PHP version |
| `kettle_php_switch` | Switch active PHP version globally |
| `kettle_php_install` | Install a new PHP version via Homebrew |
| `kettle_php_uninstall` | Uninstall a PHP version |

#### Node.js (4 tools)
| Tool | Description |
|------|-------------|
| `kettle_node_list` | List installed and available Node.js versions |
| `kettle_node_current` | Get currently active Node.js version |
| `kettle_node_switch` | Switch active Node.js version via nvm |
| `kettle_node_install` | Install a new Node.js version via nvm |

#### Services (4 tools)
| Tool | Description |
|------|-------------|
| `kettle_service_status` | Get status of httpd, MySQL, dnsmasq, and PHP-FPM |
| `kettle_service_start` | Start a development service |
| `kettle_service_stop` | Stop a development service |
| `kettle_service_restart` | Restart a development service |

## One-Click Setup

The Kettle Code app includes an **MCP Server** tab that:

1. **Detects** which AI coding tools are installed on your Mac
2. **Registers** the MCP server with one click per tool
3. **Installs** the appropriate skill file for that tool
4. **Unregisters** cleanly when you want to remove it

No manual config file editing needed.

## Usage Examples

```
# In Claude Code, Cursor, or any MCP-compatible AI tool:

> "What PHP versions do I have?"
> "Switch to PHP 8.4"
> "Create a vhost for myapp.test pointing to ~/Sites/myapp/public with SSL"
> "What services are running?"
> "Start MySQL"
> "List my virtual hosts"
> "Remove the old legacy.test vhost"
```

## How It Works

```
┌──────────────────┐     ┌──────────────────────────────┐
│  AI Coding Tool   │     │                              │
│  (Claude, Cursor,│     │   Kettle Code App            │
│   VS Code, etc.) │     │   ┌────────────────────┐     │
│                  ├────►│   │  kettle-mcp binary  │     │
│  MCP Protocol    │     │   │  (thin CLI wrapper) │     │
│  (stdio)         │◄────│   └─────────┬──────────┘     │
└──────────────────┘     │             │                 │
                         │   ┌─────────▼──────────┐     │
                         │   │   KettleCore        │     │
                         │   │   (shared logic)    │     │
                         │   │   PHP, Node, VHost, │     │
                         │   │   SSL, DNS, Apache  │     │
                         │   └────────────────────┘     │
                         └──────────────────────────────┘
```

The MCP binary is a thin wrapper — all logic lives in KettleCore, shared with the GUI app. Changes to the app automatically apply to the MCP server.

## Requirements

- macOS 14+ (Sonoma or later)
- Homebrew
- Kettle Code app installed in `/Applications/`

## Links

- [Website](https://kettlecode.org)
- [Download](https://kettlecode.org/download)
