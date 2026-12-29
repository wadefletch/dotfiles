# dotfiles

GNU Stow-based dotfiles for macOS (with Linux support for the CLI packages). Each top-level directory is a stow package whose contents are symlinked into `~`.

## Packages

| Package | What it configures |
|---------|--------------------|
| agent-config | Shared personal agent skills and user-scoped instructions |
| aws | AWS CLI profiles and Identity Center session |
| claude | Claude Code settings and runtime helpers |
| codex | Codex portable defaults and service launchers |
| display-brightness | LaunchAgent that sets external display brightness and white point over DDC when the appearance changes: full brightness and neutral white in Dark mode, 65 and a warmer white in Light (macOS; needs BetterDisplay running) |
| docker | Docker daemon config |
| gh | GitHub CLI config (XDG) |
| ghostty | Ghostty terminal |
| git | Git config (XDG) |
| git-auto-ff | Fast-forwards chosen checkouts to origin/main daily at 05:00 when safe, via a systemd user timer (Linux) or LaunchAgent (macOS); enable per host with `./enable-git-auto-ff.sh REPO...` |
| grok-build | Grok Build editor settings, keybindings, and MCP servers (macOS) |
| linearmouse | LinearMouse scrolling for mice: native stepped wheel scrolling at 0.7× acceleration (macOS) |
| mise | Mise tool versions (node, python, …) |
| nightly-maintenance | LaunchAgent for nightly maintenance script (macOS) |
| nvim | Neovim config and markdownlint |
| office-tv-relay | Fire TV relay and Cloudflare Tunnel LaunchAgents for beam's `office_tv` tool (arrakis only) |
| pi | Pi settings and MCP configuration |
| ssh | SSH and mosh between the Macs over the personal tailnet: client config, authorized keys, pinned host keys, and port-forwarding and browser helpers (arrakis and corrino only) |
| starship | Starship prompt |
| terraform | Terraform CLI config |
| utiluti | Default app associations (macOS) |
| wallpapers | Desktop wallpaper images (macOS) |
| zsh | Shell config, aliases, functions |

Window management is Raycast's, configured in the app itself.

`.deprecated/` holds packages kept only for reference: `alacritty/`, `vscode/`, and `yabai/` and `skhd-zig/`, whose configs document the workarounds they needed (yabai's scripting addition, the PAC ABI loader patch, the Ghostty native-tab relayout signal). Dot-directories aren't stow packages, so nothing in there is deployed.

## Setup

```sh
git clone https://github.com/wadefletch/dotfiles ~/.dotfiles
cd ~/.dotfiles
./bootstrap.sh
```

`bootstrap.sh` installs cross-platform dependencies (stow, zsh, neovim, ripgrep, gh, starship, mise, and Claude Code), updates mise to its latest release, installs FFF's MCP server through Homebrew when available, macOS brew formulae (fontTools, mosh, the RWX CLI, utiluti), and macOS brew casks (BetterDisplay, Ghostty, Helium, LinearMouse, Zed, and the JetBrains Mono Nerd Font). It then stows all packages, creates machine-local `~/.zshenv`, `~/.zprofile`, `~/.zshrc`, and `~/.gitconfig` that load the tracked config and take installer appends (see AGENTS.md for why they are not stowed), runs the tractorbeam mise plugin's shell setup when the plugin is installed, adds the portable Claude Code MCP servers when missing, reconciles Codex plugins, installs the locked Mise toolset (including the Fleetctl version matching the Fleet server), configures git hooks, pins the Macs' SSH host keys, and turns off Tailscale DNS on them so WARP stays the only system resolver. Safe to re-run. On macOS it also sets system defaults: scroll bars show only while scrolling, as with a trackpad. macOS-only packages (display-brightness, grok-build, linearmouse, nightly-maintenance, teams-link, utiluti, wallpapers) are skipped on Linux. `office-tv-relay` is stowed and enabled only on arrakis.

Each harness owns its settings in its conventional Stow package. Claude Code settings live at `claude/.claude/settings.json`. The `grok-build` package tracks the Grok Build desktop app's MCP servers and editor settings at the paths the app reads, `~/.cursor` and `~/Library/Application Support/Cursor`. The Grok Build CLI (`grok`) reads the same `~/.cursor/mcp.json`; its own settings (`~/.grok/config.toml`) stay host-local. Pi's live `settings.json` is stowed deliberately, so preference and package changes made from Pi update the dotfiles checkout. Runtime caches, account metadata, UI state, credentials, Pi sessions, and installed package contents stay out of Git.

The `aws` package tracks the managed AWS CLI profiles. Bootstrap stows the package without folding so `~/.aws` stays a real directory (SSO cache and credentials are host-local), then `sync-aws-config` writes `~/.aws/config` as a regular file from the tracked profiles plus optional host-local `~/.aws/config.local`, so it is never a symlink into the repo. The tracked profiles include the `agent-*` profiles the AWS MCP proxy signs as, each chained from a direct Identity Center profile in its account, because the agent roles trust no other workstation source. Account IDs mirror the infra repo's `data/accounts.json`, which is their source of truth. `aws-login` (also in this package) refreshes the shared Identity Center session.

Claude Code, Codex, Grok Build, Pi, and Zed use the [hosted Exa MCP server](https://exa.ai/docs/get-started/exa-mcp) for web search and page fetching, including current library and framework documentation. Pi reads its API key from `EXA_API_KEY`. Set it in Pi's launch environment on each host, such as from the untracked `~/.zshenv.local` for zsh-launched sessions. Restart Pi after setting or rotating the key. The other clients use Exa's keyless rate limit by default.

FFF, WorkOS, and the X API (`xapi`) are configured for Claude Code, Grok Build, Codex, and Pi; Claude Code takes WorkOS from its claude.ai connector. Okta, Secureframe, and Better Stack are not registered here, and Tractorbeam's AWS MCP only for Codex (see below): the infra repository defines all four for every harness, and the handbook defines Secureframe, so they load only in sessions there and stay out of every other project's context. Infra and Constellation enable Better Stack's own plugin (`betterstack@betterstack`), which carries its server, for Claude Code. Pi uses built-in MCP (`~/.pi/agent/mcp.json`) for its servers and the native `@ff-labs/pi-fff` package for FFF; Pi loads the Tractorbeam skills as a git package that tracks `tractorbeamai/skills` on `main`. Codemode is on so classifier models such as TypeSafe Jev can run from scripts once a Jev provider is authenticated (`CLOUDFLARE_API_KEY` + `CLOUDFLARE_ACCOUNT_ID`, or `TYPESAFE_API_KEY`). FFF inherits each harness's working directory and refuses to index the home or filesystem root by default. Cloudflare is a remote server that each harness signs in to once; Pi lists it twice, as `cloudflare` for the Tractorbeam accounts and `cloudflare-personal` for the personal one, and signs in to each separately. The X API server uses the app credentials and token that `xurl` keeps in `~/.xurl/auth.yml` (`npx -y @xdevplatform/xurl auth apps add` and `auth oauth2` once per machine).

The `aws-core`, `cloudflare`, and `workos` plugins come from their vendors' marketplaces, `aws/agent-toolkit-for-aws`, `cloudflare/skills`, and `workos/skills`; bootstrap installs them in Codex, and `cloudflare` in Claude Code. Claude Code turns `aws-core` and `workos` off at user scope: the infra and Constellation repositories enable them in their committed `.claude/settings.json`, along with Better Stack, Aikido (infra), and PostHog and Mobbin (Constellation), so those skills load only in sessions there. Cloudflare's MCP server arrives with its plugin (Grok Build and Pi list it directly); the WorkOS plugin carries only skills, so Claude Code takes its server from the claude.ai connector and Codex, Pi, and Grok Build register it alongside the other shared servers. The `aws-core` plugin bundles an `aws-mcp` server that signs with whatever AWS credentials are in the environment, so no harness runs it. Claude Code denies the plugin's copy (`deniedMcpServers`) and Codex's system config entry replaces it by name with the `mcp-proxy-for-aws-cli` that bootstrap installs at a pinned version, restricted to the read-only `agent-read-*` profiles through `AWS_MCP_PROXY_PROFILES`. Claude Code, Pi, and Grok Build otherwise get `aws-mcp` only from the infra repository's configuration, which is the only place write profiles are exposed. The plugin's `signing-in-to-aws` skill contradicts Tractorbeam's `aws-access` rule that agents never authenticate, so it is turned off in Claude Code (`skillOverrides`) and Codex (`skills.config`).

Agents wait on CI with the [gh-watch](https://github.com/justincampbell/gh-watch) extension, following the Tractorbeam git skill, which installs it when it's missing.

Repository instructions use `AGENTS.md`. User-scope skills are declared in `agent-config/skills-lock.json`, and bootstrap installs each one with the open [`skills`](https://github.com/vercel-labs/skills) installer into `~/.agents/skills`, linked into `~/.claude/skills`. Upstream skills name their GitHub repository; personal workflows live under `agent-config/skills/` and are declared as `local` sources.

User-scoped instructions for every harness live in one file, `agent-config/.agents/AGENTS.md`. Each harness reads it through a symlink at its own user-scope path: `~/.claude/CLAUDE.md` for Claude Code, `~/.codex/AGENTS.md` for Codex, and `~/.pi/agent/AGENTS.md` for Pi. The Grok Build CLI reads `~/.claude/CLAUDE.md`. The desktop app has no file-based user instructions, so it is not covered.

Codex portable defaults live in `codex/system/config.toml`, and bootstrap links `/etc/codex/config.toml` to it, which needs root only the first time on each machine; bootstrap runs it when sudo is already authorized and otherwise prints the command. Codex owns `~/.codex/config.toml` as host-local mutable state for project trust, UI preferences, local runtimes, connectors, and plugin metadata; dotfiles never links or edits it. Bootstrap reconciles its managed marketplaces and plugins from `codex/system/plugins.txt`.

Tractorbeam read-only service credentials live in the macOS login Keychain. The
`fleetctl-readonly` launcher reads the API-only Observer token from the
`fleet-observer-api-token` service and builds a mode-0600 disposable Fleet
config for each invocation; it never reads the ordinary `~/.fleet/config`. The
infra repository's Okta MCP launcher (`mise run mcp:okta`) reads the Okta
service app private key from the `okta-mcp-private-key` Keychain service when
it is there; its `okta` skill covers storing it. Credential values are
host-local and never stowed.

Add the Fleet token interactively so it does not enter shell history:

```sh
security add-generic-password \
  -a "$USER" \
  -s fleet-observer-api-token \
  -U \
  -w
```

To stow manually:

```sh
stow git zsh ghostty      # individual packages
stow --no-folding <pkg>   # packages in bootstrap.sh's NO_FOLDING
sync-aws-config           # assemble ~/.aws/config (managed + config.local)
./bootstrap.sh            # everything
./bootstrap.sh deploy     # restow and reload only; no installs or sudo
```

## Office TV relay

The `office-tv-relay` package runs on arrakis only: bootstrap stows it there, installs `cloudflared` and the `android-platform-tools` cask (adb), and loads its two LaunchAgents; every other host skips it. `com.wadefletcher.office-tv-relay` is a Bun (TypeScript) relay, `~/.local/share/office-tv-relay/relay.ts` run with mise's `bun`, that serves a fixed allowlist of Fire TV adb actions (status, screenshot, open the sign or a URL, remote keys) on `127.0.0.1:8765` and drives `/opt/homebrew/bin/adb`. The first time it starts, macOS asks whether bun may find devices on the local network; allow it (or turn bun on later under System Settings → Privacy & Security → Local Network). Without that permission the relay still answers but cannot reach the TV. `com.wadefletcher.office-tv-tunnel` runs the `office-tv` Cloudflare Tunnel (account tractorbeam-nonprod), which carries beam's Workers VPC Service to the relay.

Both read a secret from the login Keychain when they start. `office-tv-relay-secret` is the bearer secret beam sends as `OFFICE_TV_RELAY_SECRET`; `office-tv-tunnel-token` is the tunnel's run token. Add each interactively so it stays out of shell history:

```sh
security add-generic-password -a "$USER" -s office-tv-relay-secret -U -w
security add-generic-password -a "$USER" -s office-tv-tunnel-token -U -w
```

Bootstrap warns when either is missing and loads the agents anyway; launchd retries them every 30 seconds until the items exist. Logs go to `/tmp/office-tv-relay.log` and `/tmp/office-tv-tunnel.log`.

Nightly maintenance restarts the tunnel when `brew upgrade` replaces `cloudflared`, so a security release takes effect the same night instead of at the next reboot.

The other side lives in `tractorbeamai/beam`: the `office_tv` tool in `agents/beam/office-tv.ts`, and the Fire TV sign app in `firetv/`.

## Deploying changes

Changes land on machines by merging to `main`, then running `git pull --ff-only && ./bootstrap.sh deploy` on each. `deploy` restows every package and reloads the background agents stowed on that host without installing anything or asking for sudo. The steps for arrakis and corrino are in `AGENTS.md` under Deploying, so an agent asked to "deploy dotfiles" follows them.

## Other scripts

**`check-brew-availability.sh`** — Lists apps installed in `/Applications` and `~/Applications` and searches Homebrew formulae/casks for matches, to find apps that could be managed by brew.
