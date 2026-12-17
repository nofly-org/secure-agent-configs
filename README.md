# Secure agent configs

[![check](https://github.com/nofly-org/secure-agent-configs/actions/workflows/check.yml/badge.svg)](https://github.com/nofly-org/secure-agent-configs/actions/workflows/check.yml)

Copy-paste settings that stop coding agents from running whatever they like. Our [agent config study](https://github.com/nofly-org/agent-config-study) read 67,800 files from 56,000 public repos, and nearly half of the personal approval lists let the agent run any code without asking. These files do the opposite. They allow a few named commands, block the dangerous ones, pin MCP servers to exact versions, and turn off the modes that skip approval.

## What's here

| Agent | Files |
|---|---|
| Claude Code | `claude-code/.claude/settings.json`, `claude-code/.mcp.json` |
| Cursor | `cursor/.cursor/mcp.json`, `cursor/.cursorignore`, `cursor/.grok/config.toml` |
| Codex | `codex/.codex/config.toml` |
| Gemini CLI | `gemini-cli/.gemini/settings.json`, `gemini-cli/.geminiignore`, `gemini-cli/user-policies/safe-defaults.toml` |
| VS Code with Copilot | `vscode-copilot/.vscode/settings.json`, `vscode-copilot/.vscode/mcp.json` |
| CI | `ci/.github/workflows/nofly.yml` |

## Use them

1. Copy the files from your agent's folder into the root of your repo and keep their paths. For Claude Code that means `.claude/settings.json` and `.mcp.json`.
2. Edit the allow list. `npm run lint` and `npm test` stand in for your own lint and test commands. Only add exact commands you are happy to run without a prompt.
3. Remove the `filesystem` MCP server if you don't need it. Pin every server you add to an exact version.
4. Check the result:

```sh
npx -y @nofly/agent check .
```

## What each file does

### Claude Code

- `defaultMode: "default"` prompts before edits and commands. `disableBypassPermissionsMode: "disable"` stops anyone switching to bypass mode.
- **allow:** `git status`, `git diff`, `git log`, `git show`, `npm run lint` and `npm test`. Everything else asks first.
- **ask:** `git push`, `git reset --hard`, `git clean`, `npm install` and `npm publish` always prompt. Claude Code checks deny, then ask, then allow across all settings files, so these prompt even if your personal settings allow them.
- **deny:** `curl` and `wget` (use the WebFetch tool, which asks per domain), recursive `rm`, force pushes, and reading `.env` files, `.pem` and `.key` files, `~/.ssh`, `~/.aws` and `~/.npmrc`.
- **hooks:** exactly what `nofly install-hook` writes for a project. They screen each tool call, tool result and prompt on your machine, and send nothing unless you enroll it with `nofly init`. They run NoFly through `npx`, pinned to 0.3.62, so they need Node.js 18 or newer, and the first run downloads it. To put the same hooks in your own settings instead, run `npm i -g @nofly/agent`, then `nofly install-hook`.
- **`.mcp.json`:** the reference filesystem server, pinned to 2.4.3 and limited to the project folder. Claude Code asks you to approve a project's MCP servers before it starts them.

### Cursor

Cursor's docs now live at docs.grok.com, under the name Grok Build.

- **`.cursor/mcp.json`:** the same pinned filesystem server.
- **`.cursorignore`:** keeps `.env` files, keys and cloud credentials away from the agent. Cursor says this is best effort.
- **`.grok/config.toml`:** allow, ask and deny rules for the terminal agent, matching the Claude Code lists. The Agents Window has its own run modes.

### Codex

- `approval_policy = "on-request"` and `sandbox_mode = "workspace-write"`: writes stay in the project, and Codex asks before it runs anything outside the sandbox.
- `network_access = false`: no outbound network from the sandbox.
- `allow_login_shell = false`: commands don't load your shell profile.
- `shell_environment_policy`: commands get a trimmed environment without variables whose names contain KEY, SECRET or TOKEN.
- `[mcp_servers.filesystem]`: the pinned filesystem server.
- Codex only reads a project's `.codex/config.toml` after you trust the project.

### Gemini CLI

- `defaultApprovalMode: "default"` prompts for tool calls, and `disableYoloMode: true` ignores `--yolo`.
- `tools.allowed`: only `git status`, `git diff`, `git log`, `npm run lint` and `npm test` skip the prompt. Gemini matches these as prefixes, so `git diff` also covers `git diff --stat`.
- `environmentVariableRedaction`: hides environment variables that may hold secrets.
- `trust: false` keeps the MCP server's tool calls behind a prompt.
- **`.geminiignore`:** keeps secrets out of file search.
- **`user-policies/safe-defaults.toml`:** blocks recursive deletes, piping a download into a shell and force pushes, and asks before push, install, publish, `curl` and `wget`. Gemini CLI doesn't load a project's policy files yet, so copy this one to `~/.gemini/policies/`.

### VS Code with Copilot

- `chat.tools.global.autoApprove: false`, and `chat.defaultConfiguration` starts new sessions interactive with manual approvals.
- `chat.tools.terminal.autoApprove`: the same five commands run without asking. Entries set to `false` always ask, and the list keeps VS Code's own defaults such as `rm`, `curl`, `wget`, `eval` and `chmod`.
- `chat.tools.edits.autoApprove`: edits to `.env` files, `.vscode/*.json` and workflow files always need your approval.
- **`.vscode/mcp.json`:** the pinned filesystem server, limited to the workspace folder.

### CI

`ci/.github/workflows/nofly.yml` runs `nofly check --strict` on every pull request, with a read-only token and actions pinned to commit SHAs (checkout v7.0.1, setup-node v7.2.0). Copy it to `.github/workflows/`. This repo runs the same check on itself.

## Across a team

These files cover one repo. To screen what agents do on every developer machine, `sudo nofly install-hook --managed` puts NoFly's hooks where a developer cannot remove them, and `nofly admin mdm-script --guard` adds that to a Jamf, Intune or Kandji rollout. A [NoFly org](https://www.nofly.ai/?utm_source=github&utm_medium=readme&utm_campaign=secure-agent-configs&utm_content=team) adds org policy and a dashboard on top.

## Limits

- Command rules match the command text the agent writes. They are not a sandbox: a denied program can still run under another name or from inside a script. Use the agent's sandbox as well where it has one.
- Ignore files are best effort.
- Managed settings from your organization override project settings.

## License

[CC0-1.0](LICENSE). Copy freely, no credit needed.
