# Install PDUV and start your first task

Created by **hapy** · [Quick start](README.md) · [한국어](SETUP.ko.md) · [Skill file](pduv/SKILL.md) · [ZIP for Claude](pduv-skill.zip)

**If in doubt, skip setup.** The [no-install prompt](README.md) works as instructions in the current conversation. For repeated use, start with **one** environment. Installing a skill gives no permission to connect conversations, relay messages or create sessions.

- Chat → [ChatGPT](#chatgpt) · [Claude](#claude-chat)
- Local project → [Codex desktop](#desktop) · [Claude Code or Codex CLI](#local) · [Automatic copy](#copy)
- Other interfaces → [Paseo, Orca and Herdr](#hosts)
- [Troubleshooting and removal](#remove)

<a id="chatgpt"></a>
## Regular ChatGPT on web or desktop

1. Open [the skill text](pduv/SKILL.md) as plain text. On a repository page, choose Raw. Copy from the first `---` through the last line.
2. Paste into a fresh chat and add this at the bottom of **the same message**. “Use full PDUV before starting. I need 200 printed programs before my event starts at 9 am on Friday. Shop A charges $80 and ships Thursday. Shop B charges $100 and guarantees delivery by 8 am Friday. Recommend one. Don’t place an order or contact either shop.” These instructions apply in this conversation.
3. When the assistant pauses, follow the [correction, approval and completion example](README.md). Where available, use `@` to select an installed skill. Some accounts and workspaces offer Plugins → Skills → Add. Don't assume every ChatGPT surface accepts this ZIP.

[Official ChatGPT skills guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [Invocation and local paths](https://developers.openai.com/codex/skills/)

<a id="claude-chat"></a>
## Claude web or app

1. Keep [pduv-skill.zip](pduv-skill.zip) **zipped**. The top level must contain the folder `pduv` with `SKILL.md` and `LICENSE` inside. The full kit and repository downloads are separate. If your browser unpacked the download, compress the `pduv` folder itself.
2. Under [Plugins](https://claude.ai/plugins), choose Add → Upload plugin. On the older layout, choose Customize → Skills → + → Create skill → Upload a skill. Enable the entry in your own list and open a new chat.
3. Say “Use full PDUV before starting. [Task]” Regular chat does not require `/pduv`. If the menu is missing, check the web version or paste the skill text.

Claude may require code execution, file creation and workspace permission for skills. Where restricted, keep your existing settings and use the paste route. Local Claude Code folders and Claude account uploads are separate installation paths.

[Official upload, use and deletion](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [ZIP layout](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)

<a id="desktop"></a>
## Codex desktop or Codex in the ChatGPT app

For a **local project** in Codex, use the Codex folder below. One copy can serve the CLI and desktop when they read the same skill location under the same user on the same machine. Look for `pduv` in Skills or the input picker. Select it and ask for “full validation before starting. [Task]” If the list differs or work runs remotely or in the cloud, don't assume the local file travelled with you. Paste the text to start immediately.

[Official desktop and Codex overview](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex) · [Skill locations and selection](https://developers.openai.com/codex/skills/)

<a id="local"></a>
## Claude Code and Codex CLI

Start with an installed, signed-in CLI. Choose **user** for your own projects on this machine or **project** for one repository. Project files may be shared via source control. Avoid installing in both scopes.

| Tool | Mac user | Windows user | Folder relative to project root |
|---|---|---|---|
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `%USERPROFILE%\.claude\skills\` | `.claude/skills/` |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/` | `%USERPROFILE%\.agents\skills\` | `.agents/skills/` |

**Copy with the mouse.** Extract the ZIP and copy the entire `pduv` folder into the location in the table. Use ⇧⌘G in Finder or the File Explorer address bar on Windows to open a user path. Create only missing folders. If creating the user path is difficult, skip to [automatic copy](#copy). For project scope, create the relative path at the top of the repository. Press ⇧⌘. to reveal hidden folders on Mac. **Stop if pduv already exists. Do not replace or merge it.** The path should end in `skills/pduv/SKILL.md`.

**First use.** Open a fresh conversation in the project. Enter these in the **running assistant's input box**, not at a shell prompt.

- Claude Code — `/pduv Use full validation. I need 200 printed programs before my event starts at 9 am on Friday. Shop A charges $80 and ships Thursday. Shop B charges $100 and guarantees delivery by 8 am Friday. Recommend one. Don’t place an order or contact either shop.`
- Codex CLI — `$pduv Use full validation. I need 200 printed programs before my event starts at 9 am on Friday. Shop A charges $80 and ships Thursday. Shop B charges $100 and guarantees delivery by 8 am Friday. Recommend one. Don’t place an order or contact either shop.` You can also select it with `/skills`.

A CLI running inside WSL uses the Linux home directory. For a remote host, container or second computer, install where the agent actually runs or in its project copy. Don't assume access to the Windows user directory. [Claude Code on Windows](https://code.claude.com/docs/en/setup) · [Codex Windows](https://developers.openai.com/codex/windows/)

<a id="copy"></a>
## Optional one-paste user installation

Skip this if you copied by hand. Open a terminal in the **extracted folder that contains the pduv folder**. On Mac, right-click that folder in Finder and choose New Terminal at Folder. On Windows, right-click the folder, open in Terminal and choose PowerShell. Paste one block. Choose **1 for Claude Code, 2 for Codex**. The copy stops if the destination `pduv` folder exists. It leaves configuration, permissions and remote environments alone.

**Mac · Terminal**

```sh
(
  set -eu
  printf '1 = Claude Code, 2 = Codex > '
  read -r choice
  case "$choice" in
    1) base="$HOME/.claude/skills" ;;
    2) base="$HOME/.agents/skills" ;;
    *) echo 'Stopped'; exit 1 ;;
  esac
  test -f pduv/SKILL.md && test -f pduv/LICENSE || { echo 'Open the extracted kit folder first'; exit 1; }
  mkdir -p "$base"
  mkdir "$base/pduv" || { echo 'Stopped. Check the existing folder or permissions.'; exit 1; }
  cp pduv/SKILL.md pduv/LICENSE "$base/pduv/"
  printf 'Installed: %s\n' "$base/pduv/SKILL.md"
)
```

**Windows · PowerShell** (not tested on Windows, manual copy available)

```powershell
& {
  $ErrorActionPreference = 'Stop'
  $choice = Read-Host '1 = Claude Code, 2 = Codex'
  if ($choice -eq '1') { $base = Join-Path $HOME '.claude\skills' }
  elseif ($choice -eq '2') { $base = Join-Path $HOME '.agents\skills' }
  else { throw 'Stopped' }
  $src = Get-Item -LiteralPath '.\pduv\SKILL.md'
  $licenseFile = Get-Item -LiteralPath '.\pduv\LICENSE'
  $dir = Join-Path $base 'pduv'
  if (Test-Path -LiteralPath $dir) { throw 'Stopped. Folder already exists.' }
  [void][IO.Directory]::CreateDirectory($base)
  [void](New-Item -ItemType Directory -Path $dir)
  [IO.File]::Copy($src.FullName, (Join-Path $dir 'SKILL.md'), $false)
  [IO.File]::Copy($licenseFile.FullName, (Join-Path $dir 'LICENSE'), $false)
  Write-Output "Installed: $dir\SKILL.md"
}
```

<a id="hosts"></a>
## Paseo, Orca and Herdr

No separate wrapper installer is needed. Identify the underlying tool and the machine running it. An existing installation can be shared only when the process reads the same user or project path. These are **suggested workflows** based on official documentation. PDUV invocation and automated delivery in each wrapper are untested.

| App | Setup and first use |
|---|---|
| [Paseo](https://paseo.sh/docs/providers) | Identify Claude Code or Codex on the [daemon host](https://paseo.sh/docs/supported-providers). Install for that provider there. If you connect from a phone and the agent runs on a Mac, install on that Mac. In an authorized session, say “Use full PDUV before starting. [Task]”. Where users choose sessions, use only those they designate. |
| Orca [Claude Code](https://api.onorca.dev/docs/agents/claude-code) · [Codex](https://api.onorca.dev/docs/agents/codex) | Check the agent in the worktree terminal. Install in its project copy or actual user home. Use the underlying CLI invocation. Recheck the location when switching accounts, worktrees, SSH or WSL. In a plain chat tab, start by pasting the text. |
| [Herdr](https://herdr.dev/tui/docs/quick-start/) · [Integrations](https://herdr.dev/tui/docs/integrations/) | Install for the Claude Code or Codex process running in the pane. Enter `/pduv` or `$pduv` with the task in that assistant. For a remote pane, check the remote installation. |

Without creation or messaging tools, use the [manual relay example](README.md#team). Installing PDUV does not change session permissions.

<a id="remove"></a>
## Troubleshooting and removal

- **Missing from the list.** Check the execution location and `skills/pduv/SKILL.md`. Look for accidental nesting such as `pduv/pduv`. Restart the app and check once in a fresh conversation. Still missing? Paste the text instead.
- **Appears twice.** Remove only a duplicate you added under user or project scope. Preserve preexisting files.
- **Remove.** Move just the `pduv` folder you added outside the skill search path. In chat apps, disable or delete your personal entry in the skill list. Leave shared workspace copies alone. For pasted instructions, start a new chat.
- **Verification scope.** The folder, ZIP layout and Mac user copy procedure were checked in temporary storage. Official links document host behavior. Live installation, sign-in, model invocation and session linking were not tested across those apps.
