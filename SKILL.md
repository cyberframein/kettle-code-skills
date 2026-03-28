---
name: kettle
description: >
  Manage local macOS development environment via Kettle Code MCP.
  Virtual hosts, PHP versions, Node.js versions, and dev services
  (httpd, mysql, dnsmasq, php-fpm). Use when user says "vhost",
  "virtual host", "php version", "node version", "switch php",
  "switch node", "check services", "start mysql", "stop apache",
  "create vhost", "list vhosts", "dev environment", "kettle",
  "local dev", "php-fpm", "httpd", "dnsmasq", "check php",
  "installed php", "installed node", "service status".
user_invocable: true
---

# Kettle Code — Local Dev Environment Manager

Manage PHP, Node.js, virtual hosts, and dev services on macOS via Kettle MCP tools.

## Quick Reference

| Command | What it does |
|---------|-------------|
| `/kettle php` | Show installed + available PHP versions |
| `/kettle node` | Show installed + available Node.js versions |
| `/kettle services` | Show status of all dev services |
| `/kettle vhosts` | List all virtual hosts |
| `/kettle create <domain>` | Create a new virtual host |
| `/kettle update <domain>` | Modify an existing virtual host |
| `/kettle delete <domain>` | Remove a virtual host |

## Available Tools (18)

### Virtual Hosts

Use these instead of reading Apache configs or running `httpd -S`:

| Tool | Purpose |
|------|---------|
| `kettle_vhost_list` | List all managed + detected vhosts |
| `kettle_vhost_get` | Get details of a single vhost by domain |
| `kettle_vhost_create` | Create a new vhost (returns preview first, re-call with `confirmed:true`) |
| `kettle_vhost_update` | Modify an existing vhost (returns preview first, re-call with `confirmed:true`) |
| `kettle_vhost_remove` | Remove a vhost (returns preview first, re-call with `confirmed:true`) |

### PHP

Use these instead of running `php -v`, `brew list`, or checking PHP versions manually:

| Tool | Purpose |
|------|---------|
| `kettle_php_list` | List installed + available PHP versions with active indicator |
| `kettle_php_current` | Get currently active PHP version |
| `kettle_php_switch` | Switch active PHP version globally |
| `kettle_php_install` | Install a PHP version via Homebrew |
| `kettle_php_uninstall` | Uninstall a PHP version |

### Node.js

Use these instead of running `node -v`, `nvm list`, or `nvm ls-remote`:

| Tool | Purpose |
|------|---------|
| `kettle_node_list` | List installed + available Node.js LTS versions |
| `kettle_node_current` | Get currently active Node.js version |
| `kettle_node_switch` | Switch active Node.js version via nvm |
| `kettle_node_install` | Install a Node.js version via nvm |

### Services

Use these instead of running `brew services list` or checking process status:

| Tool | Purpose |
|------|---------|
| `kettle_service_status` | Status of all services (httpd, mysql, dnsmasq, php-fpm) |
| `kettle_service_start` | Start a service |
| `kettle_service_stop` | Stop a service |
| `kettle_service_restart` | Restart a service |

**IMPORTANT — PHP-FPM version format**: When the user specifies a PHP version (e.g. "restart php 8.3", "start php 8.5 fpm", "stop php-fpm 8.3"), you MUST pass the service name as `php-fpm@8.3` NOT `php-fpm`. Only use `php-fpm` without a version when no specific version is mentioned.

## Usage Rules

1. **Always use kettle_* tools** instead of shell commands for PHP/Node/vhost/service tasks
2. **Never run** `php -v`, `node -v`, `brew services list`, `httpd -S`, or `apachectl` directly when kettle tools are available
3. **PHP version auto-detection**: When creating a vhost without specifying phpVersion, the tool reads `composer.json` automatically
4. **Vhost list** returns both Kettle-managed and manually-created Apache vhosts

## Confirmation Flow (vhost create/update/remove)

Vhost mutations use a two-step confirmation. NEVER skip the preview step.

```
User: "Create myapp.test pointing to ~/Sites/myapp/public"

Step 1 — Preview:
  Call kettle_vhost_create with domain, documentRoot, etc.
  Tool returns a preview with all values that will be set.
  Show the preview to the user and ask for confirmation.

Step 2 — Execute:
  User confirms → re-call the same tool with confirmed: true
  User wants changes → adjust values and preview again
```

## Error Handling

| Error | Action |
|-------|--------|
| "Domain already exists" | Ask user if they want to update instead, then use `kettle_vhost_update` |
| "Document root not found" | Ask user for the correct path |
| "PHP version not installed" | Show available versions via `kettle_php_list`, offer to install with `kettle_php_install` |
| "Service not running" | Offer to start it via `kettle_service_start` |
| "Node version not installed" | Show available via `kettle_node_list`, offer to install with `kettle_node_install` |
| MCP connection failed | Switch to fallback commands (see below) |

## Fallback (if kettle_* tools are unavailable)

If MCP tools return connection errors, timeout, or aren't loaded, fall back to these shell commands:

| Task | Fallback Command |
|------|-----------------|
| PHP version | `php -v` |
| Installed PHPs | `ls /opt/homebrew/Cellar/ \| grep php` |
| Switch PHP | `brew unlink php@X.Y && brew link php@Z.W --force --overwrite` |
| Node version | `node -v` |
| Installed Nodes | `source ~/.nvm/nvm.sh && nvm list` |
| List vhosts | `cat ~/.kettle/vhosts.json` or `ls /opt/homebrew/etc/httpd/extra/vhosts/` |
| Service status | `brew services list` |
| Start service | `brew services start <name>` |
| Stop service | `brew services stop <name>` |

**Important**: Fallbacks are basic — they don't auto-detect PHP from composer.json, don't configure DNS/SSL, and don't validate Apache configs. Always prefer kettle_* tools when available. If fallbacks are used, inform the user that full functionality requires the Kettle Code app to be installed.
