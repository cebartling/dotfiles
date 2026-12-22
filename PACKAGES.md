# Tracked Homebrew Packages

This file documents every package tracked in [`Brewfile`](Brewfile) and
[`Brewfile.k8s`](Brewfile.k8s). It's hand-maintained — when you add or
remove a package, update the table here too. The single source of truth
for *what gets installed* is still the Brewfile; this document is just a
human-readable reference for *why* each thing is on the list.

To install everything: `brew bundle --file=$DOTFILES/Brewfile`
To check drift:        `brew bundle check --file=$DOTFILES/Brewfile`

**On Linux there is no Homebrew** — see
[Linux equivalents](#linux-equivalents) at the bottom of this file for where
each of these comes from on Ubuntu.

---

## Brewfile

### Taps

| Tap | Purpose |
|---|---|
| [`azure/azd`](https://github.com/Azure/azure-dev) | Azure Developer CLI distribution |
| [`derailed/k9s`](https://github.com/derailed/homebrew-k9s) | k9s Kubernetes TUI distribution |
| [`hashicorp/tap`](https://github.com/hashicorp/homebrew-tap) | Hashicorp tools (Terraform, Vault) |
| [`heroku/brew`](https://github.com/heroku/homebrew-brew) | Heroku CLI distribution |
| [`manaflow-ai/cmux`](https://github.com/manaflow-ai/homebrew-cmux) | cmux terminal cask |
| [`oven-sh/bun`](https://github.com/oven-sh/homebrew-bun) | Bun JavaScript runtime |
| [`productdevbook/tap`](https://github.com/productdevbook/homebrew-tap) | portkiller and related tools |
| [`steveyegge/beads`](https://github.com/steveyegge/homebrew-beads) | bd issue tracker |
| [`teamookla/speedtest`](https://www.speedtest.net/apps/cli) | Ookla speedtest CLI |
| [`tednaleid/montty`](https://github.com/tednaleid/montty) | montty terminal cask |
| [`tednaleid/muto`](https://github.com/tednaleid/homebrew-muto) | Muto GIF maker cask |

### Core CLI

| Package | Description | Source |
|---|---|---|
| `bash` | GNU Bourne-Again SHell — newer than the macOS-shipped 3.2 | [gnu.org/software/bash](https://www.gnu.org/software/bash/) |
| `curl` | Command-line HTTP/FTP/etc client; brew version is newer than system curl | [github.com/curl/curl](https://github.com/curl/curl) |
| `git` | Distributed version control system | [github.com/git/git](https://github.com/git/git) |
| `openssl@3` | TLS/SSL/crypto toolkit; many other formulas depend on it | [github.com/openssl/openssl](https://github.com/openssl/openssl) |
| `tmux` | Terminal multiplexer (windows, panes, detachable sessions) | [github.com/tmux/tmux](https://github.com/tmux/tmux) |

### Modern CLI replacements

| Package | Description | Source |
|---|---|---|
| `bat` | `cat` clone with syntax highlighting and Git integration | [github.com/sharkdp/bat](https://github.com/sharkdp/bat) |
| `eza` | Modern, maintained `ls` replacement (was `exa`) | [github.com/eza-community/eza](https://github.com/eza-community/eza) |
| `fd` | Simple, fast user-friendly alternative to `find` | [github.com/sharkdp/fd](https://github.com/sharkdp/fd) |
| `ripgrep` | Recursive grep that respects `.gitignore`; very fast | [github.com/BurntSushi/ripgrep](https://github.com/BurntSushi/ripgrep) |
| `dust` | More intuitive `du` written in Rust | [github.com/bootandy/dust](https://github.com/bootandy/dust) |
| `procs` | Modern replacement for `ps` written in Rust | [github.com/dalance/procs](https://github.com/dalance/procs) |
| `fzf` | Command-line fuzzy finder; powers `Ctrl-R` history search | [github.com/junegunn/fzf](https://github.com/junegunn/fzf) |
| `tree` | Recursive directory listing as a tree diagram | [oldmanprogrammer.net](https://oldmanprogrammer.net/source.php?dir=projects/tree) |
| `zoxide` | Smarter `cd` that learns from frecency; jump with `z <name>` | [github.com/ajeetdsouza/zoxide](https://github.com/ajeetdsouza/zoxide) |
| `git-delta` | Syntax-highlighting pager for `git` and `diff` output | [github.com/dandavison/delta](https://github.com/dandavison/delta) |
| `difftastic` | AST-aware structural diff that ignores formatting noise | [github.com/Wilfred/difftastic](https://github.com/Wilfred/difftastic) |
| `starship` | Minimal, blazing-fast cross-shell prompt | [github.com/starship/starship](https://github.com/starship/starship) |
| `zsh-autosuggestions` | Fish-like history-based autosuggestions for zsh | [github.com/zsh-users/zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions) |
| `zsh-syntax-highlighting` | Live syntax highlighting for zsh commands as you type | [github.com/zsh-users/zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting) |

### Dev tooling

| Package | Description | Source |
|---|---|---|
| `ast-grep` | Structural code search/replace using AST patterns; CLI is `sg` | [github.com/ast-grep/ast-grep](https://github.com/ast-grep/ast-grep) |
| `atuin` | Magical shell history with full-text search and optional sync | [github.com/atuinsh/atuin](https://github.com/atuinsh/atuin) |
| `beads` | `bd` — issue tracker with first-class dependency support | [github.com/steveyegge/beads](https://github.com/steveyegge/beads) |
| `cargo-binstall` | Install Rust binaries from prebuilt artifacts (no compile) | [github.com/cargo-bins/cargo-binstall](https://github.com/cargo-bins/cargo-binstall) |
| `direnv` | Per-directory environment variables via `.envrc` files | [github.com/direnv/direnv](https://github.com/direnv/direnv) |
| `gh` | Official GitHub CLI (PRs, issues, releases, gists) | [github.com/cli/cli](https://github.com/cli/cli) |
| `gitleaks` | Specialized scanner for accidentally-committed secrets | [github.com/gitleaks/gitleaks](https://github.com/gitleaks/gitleaks) |
| `glow` | Terminal Markdown renderer with style themes | [github.com/charmbracelet/glow](https://github.com/charmbracelet/glow) |
| `hyperfine` | Statistical command-line benchmarking tool | [github.com/sharkdp/hyperfine](https://github.com/sharkdp/hyperfine) |
| `jq` | Lightweight and flexible JSON processor | [github.com/jqlang/jq](https://github.com/jqlang/jq) |
| `yq` | YAML processor with `jq`-like syntax (Mike Farah's Go version) | [github.com/mikefarah/yq](https://github.com/mikefarah/yq) |
| `fx` | Interactive JSON viewer/explorer for the terminal | [github.com/antonmedv/fx](https://github.com/antonmedv/fx) |
| `just` | Handy command runner; modern Make alternative | [github.com/casey/just](https://github.com/casey/just) |
| `lazygit` | TUI for git: stage hunks, amend, rebase, view diffs | [github.com/jesseduffield/lazygit](https://github.com/jesseduffield/lazygit) |
| `miller` | `mlr` — like awk/sed/cut/jq for CSV, TSV, JSON tabular data | [github.com/johnkerl/miller](https://github.com/johnkerl/miller) |
| `pre-commit` | Framework for managing multi-language pre-commit git hooks | [github.com/pre-commit/pre-commit](https://github.com/pre-commit/pre-commit) |
| `semgrep` | Lightweight static analysis for many languages | [github.com/semgrep/semgrep](https://github.com/semgrep/semgrep) |
| `tokei` | Fast, accurate code statistics (lines, files, languages) | [github.com/XAMPPRocky/tokei](https://github.com/XAMPPRocky/tokei) |
| `typescript-language-server` | LSP server for TypeScript wrapping `tsserver` | [github.com/typescript-language-server/typescript-language-server](https://github.com/typescript-language-server/typescript-language-server) |
| `vale` | Syntax-aware linter for prose (markdown, asciidoc, etc.) | [github.com/errata-ai/vale](https://github.com/errata-ai/vale) |
| `watchexec` | Execute commands when watched files change | [github.com/watchexec/watchexec](https://github.com/watchexec/watchexec) |
| `xcodegen` | Generate Xcode projects from a YAML spec and folder structure | [github.com/yonaskolb/XcodeGen](https://github.com/yonaskolb/XcodeGen) |

### Runtimes / package managers

| Package | Description | Source |
|---|---|---|
| `mise` | Polyglot tool version manager (not activated by `zshrc`) | [mise.jdx.dev](https://mise.jdx.dev/) |
| `nvm` | Node version manager (lazy-loaded by `zshrc`) | [github.com/nvm-sh/nvm](https://github.com/nvm-sh/nvm) |
| `poetry` | Python dependency management and packaging | [github.com/python-poetry/poetry](https://github.com/python-poetry/poetry) |
| `uv` | Extremely fast Python installer/resolver written in Rust | [github.com/astral-sh/uv](https://github.com/astral-sh/uv) |

### HTTP / network

| Package | Description | Source |
|---|---|---|
| `caddy` | Powerful, enterprise-ready web server with automatic HTTPS | [github.com/caddyserver/caddy](https://github.com/caddyserver/caddy) |
| `dnsmasq` | Lightweight DNS forwarder and DHCP server | [thekelleys.org.uk/dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html) |
| `doggo` | Modern, colorful command-line DNS client | [github.com/mr-karan/doggo](https://github.com/mr-karan/doggo) |
| `grpcurl` | Like `curl` but for gRPC services | [github.com/fullstorydev/grpcurl](https://github.com/fullstorydev/grpcurl) |
| `httpie` | User-friendly HTTP client (`http`, `https` commands) | [github.com/httpie/cli](https://github.com/httpie/cli) |
| `mosh` | Roaming remote shell; survives sleep, IP changes and flaky links | [mosh.org](https://mosh.org) |
| `xh` | Friendly and fast HTTP client; faster httpie clone in Rust | [github.com/ducaale/xh](https://github.com/ducaale/xh) |
| `sniffnet` | Cross-platform application to monitor network traffic | [github.com/GyulyVGC/sniffnet](https://github.com/GyulyVGC/sniffnet) |
| `tailscale` | Tailscale CLI (the daemon side; GUI is the cask) | [github.com/tailscale/tailscale](https://github.com/tailscale/tailscale) |

### Containers

| Package | Description | Source |
|---|---|---|
| `colima` | Container runtimes on macOS with minimal setup (Docker, Containerd) | [github.com/abiosoft/colima](https://github.com/abiosoft/colima) |
| `podman` | Daemonless container engine compatible with Docker | [github.com/containers/podman](https://github.com/containers/podman) |

### Cloud CLIs

| Package | Description | Source |
|---|---|---|
| `awscli` | Official Amazon AWS command-line interface | [github.com/aws/aws-cli](https://github.com/aws/aws-cli) |
| `awslogs` | Simple tool to read AWS CloudWatch logs from the terminal | [github.com/jorgebastida/awslogs](https://github.com/jorgebastida/awslogs) |
| `azure-cli` | Microsoft Azure CLI | [github.com/Azure/azure-cli](https://github.com/Azure/azure-cli) |
| `doctl` | DigitalOcean command-line tool | [github.com/digitalocean/doctl](https://github.com/digitalocean/doctl) |
| `heroku/brew/heroku` | Heroku CLI | [github.com/heroku/cli](https://github.com/heroku/cli) |

### Hashicorp

| Package | Description | Source |
|---|---|---|
| `hashicorp/tap/terraform` | Infrastructure as code | [github.com/hashicorp/terraform](https://github.com/hashicorp/terraform) |
| `hashicorp/tap/vault` | Secrets management and encryption | [github.com/hashicorp/vault](https://github.com/hashicorp/vault) |

### Document / image processing

| Package | Description | Source |
|---|---|---|
| `imagemagick` | Image creation, conversion, and manipulation toolkit | [github.com/ImageMagick/ImageMagick](https://github.com/ImageMagick/ImageMagick) |
| `tednaleid/muto/muto` | Turn part of a video or an existing GIF into an animated GIF (cask: app + `muto` CLI) | [github.com/tednaleid/muto](https://github.com/tednaleid/muto) |

### Data

| Package | Description | Source |
|---|---|---|
| `duckdb` | Embeddable in-process SQL OLAP database | [github.com/duckdb/duckdb](https://github.com/duckdb/duckdb) |
| `mongodb-atlas-cli` | CLI to manage MongoDB Atlas clusters | [github.com/mongodb/mongodb-atlas-cli](https://github.com/mongodb/mongodb-atlas-cli) |
| `pgcli` | Postgres CLI with autocompletion and syntax highlighting | [github.com/dbcli/pgcli](https://github.com/dbcli/pgcli) |
| `playwright-cli` | Playwright record/codegen, selector inspection, screenshots | [github.com/microsoft/playwright](https://github.com/microsoft/playwright) |
| `specify` | GitHub's toolkit for Spec-Driven Development | [github.com/github/spec-kit](https://github.com/github/spec-kit) |

### Local LLM

| Package | Description | Source |
|---|---|---|
| `ollama` | Run large language models locally; exposes localhost API on port 11434 | [github.com/ollama/ollama](https://github.com/ollama/ollama) |

### Misc

| Package | Description | Source |
|---|---|---|
| `azure/azd/azd` | Azure Developer CLI; opinionated app templates and deploy workflows | [github.com/Azure/azure-dev](https://github.com/Azure/azure-dev) |
| `cheat` | Create and view interactive cheat sheets for *nix commands | [github.com/cheat/cheat](https://github.com/cheat/cheat) |
| `cliclick` | Emulate mouse and keyboard events from the command line | [github.com/BlueM/cliclick](https://github.com/BlueM/cliclick) |
| `fastfetch` | System info / neofetch successor written in C | [github.com/fastfetch-cli/fastfetch](https://github.com/fastfetch-cli/fastfetch) |
| `figlet` | Print ASCII-art banners from text | [figlet.org](http://www.figlet.org/) |
| `lolcat` | Pipe text through this for rainbows and unicorns | [github.com/busyloop/lolcat](https://github.com/busyloop/lolcat) |
| `oven-sh/bun/bun` | Incredibly fast JavaScript runtime, bundler, transpiler, package manager | [github.com/oven-sh/bun](https://github.com/oven-sh/bun) |
| `pandoc` | Universal document converter (Markdown ↔ LaTeX ↔ Word ↔ HTML ↔ …) | [github.com/jgm/pandoc](https://github.com/jgm/pandoc) |
| `teamookla/speedtest/speedtest` | Ookla Speedtest CLI for measuring internet bandwidth | [speedtest.net/apps/cli](https://www.speedtest.net/apps/cli) |
| `whisperkit-cli` | On-device speech recognition with Whisper, optimized for Apple Silicon | [github.com/argmaxinc/WhisperKit](https://github.com/argmaxinc/WhisperKit) |

---

### Casks

#### Fonts (nerd fonts for terminals/editors)

All four nerd fonts are patched versions distributed by the
[Nerd Fonts](https://github.com/ryanoasis/nerd-fonts) project. `monaspace`
is GitHub's superfamily, separately maintained.

| Cask | Description | Source |
|---|---|---|
| `font-3270-nerd-font` | Patched IBM 3270 mainframe font with Nerd Font glyphs | [github.com/ryanoasis/nerd-fonts](https://github.com/ryanoasis/nerd-fonts) |
| `font-hack-nerd-font` | Patched Hack monospace font with Nerd Font glyphs | [github.com/ryanoasis/nerd-fonts](https://github.com/ryanoasis/nerd-fonts) |
| `font-jetbrains-mono-nerd-font` | Patched JetBrains Mono with Nerd Font glyphs | [github.com/ryanoasis/nerd-fonts](https://github.com/ryanoasis/nerd-fonts) |
| `font-liberation-nerd-font` | Patched Liberation Mono with Nerd Font glyphs | [github.com/ryanoasis/nerd-fonts](https://github.com/ryanoasis/nerd-fonts) |
| `font-monaspace` | GitHub's Monaspace coding font superfamily | [github.com/githubnext/monaspace](https://github.com/githubnext/monaspace) |

#### Terminals / shells

| Cask | Description | Source |
|---|---|---|
| `ghostty` | Terminal emulator using platform-native UI and GPU acceleration | [github.com/ghostty-org/ghostty](https://github.com/ghostty-org/ghostty) |
| `warp` | Rust-based terminal with AI command suggestions | [warp.dev](https://www.warp.dev/) (proprietary) |
| `tednaleid/montty/montty` | macOS terminal app with vertical tabs, splits, session persistence | [github.com/tednaleid/montty](https://github.com/tednaleid/montty) |
| `manaflow-ai/cmux/cmux` | Ghostty-based terminal with vertical tabs and notifications for AI agents | [github.com/manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) |

#### Cloud CLIs (cask form)

| Cask | Description | Source |
|---|---|---|
| `1password` | Password manager desktop app | [1password.com](https://1password.com/) (proprietary) |
| `1password-cli` | Command-line interface for 1Password (signed installer) | [1password.com/downloads/command-line](https://1password.com/downloads/command-line) (proprietary) |
| `secretive` | Stores SSH keys in the Secure Enclave and serves them through its own agent socket | [github.com/maxgoedjen/secretive](https://github.com/maxgoedjen/secretive) |

#### AI / coding agents

| Cask | Description | Source |
|---|---|---|
| `claude` | Anthropic's Claude desktop app | [claude.com](https://claude.com/) (proprietary) |
| `chatgpt` | OpenAI ChatGPT desktop app | [openai.com/chatgpt/desktop](https://openai.com/chatgpt/desktop/) (proprietary) |
| `copilot-cli` | Brings GitHub Copilot coding agent to the terminal | [github.com/github/copilot-cli](https://github.com/github/copilot-cli) |

> **`claude-code` is deliberately absent from this table, and from every
> Brewfile.** The cask exists, but Homebrew is the wrong channel for it. Claude
> Code ships several releases a week and updates itself in place; the cask
> pins a version and lags — at the time of writing the cask was on `2.1.236`
> while the release channel was on `2.1.263`, **27 patch releases behind**.
>
> Homebrew also adds nothing in exchange. The cask downloads the *same* binary
> from `downloads.claude.ai/claude-code-releases/<version>/darwin-arm64/claude`
> that the native installer does, then puts it in `$HOMEBREW_PREFIX/bin` instead
> of `~/.local/bin`.
>
> On **both** platforms Claude Code therefore comes from Anthropic's own
> installer at `claude.ai/install.sh`, landing as `~/.local/bin/claude` →
> `~/.local/share/claude/versions/<version>`. It updates with `claude update`,
> never `brew upgrade`. Linux has a wrapper for it
> ([below](#claude-code-opt-in-no-package-manager)); macOS runs the upstream
> script directly.
>
> Do not install the cask alongside it. Its `zap` stanza trashes
> `~/.local/bin/claude`, `~/.local/share/claude` and `~/.claude.json*` — so
> `brew uninstall --zap claude-code` would remove a native installation that
> Homebrew never created.

#### Editors / IDEs

| Cask | Description | Source |
|---|---|---|
| `zed` | High-performance multiplayer code editor written in Rust | [github.com/zed-industries/zed](https://github.com/zed-industries/zed) |

#### Productivity / window management

| Cask | Description | Source |
|---|---|---|
| `raycast` | Launcher and keyboard-driven productivity tool | [raycast.com](https://www.raycast.com/) (proprietary) |
| `keepingyouawake` | Menu bar tool that prevents the system from going to sleep | [github.com/newmarcel/KeepingYouAwake](https://github.com/newmarcel/KeepingYouAwake) |
| `moom` | Window mover/zoomer with custom layouts | [manytricks.com/moom](https://manytricks.com/moom/) (proprietary) |
| `witch` | Window-level switcher (cycle windows of any app) | [manytricks.com/witch](https://manytricks.com/witch/) (proprietary) |
| `flashspace` | Native macOS workspaces / virtual desktops manager | [github.com/wojciech-kulik/FlashSpace](https://github.com/wojciech-kulik/FlashSpace) |
| `maccy` | Lightweight clipboard history manager | [github.com/p0deje/Maccy](https://github.com/p0deje/Maccy) |
| `lookaway` | Eye break / 20-20-20 reminder app | [lookaway.info](https://lookaway.info/) (proprietary) |

#### Dev utilities

| Cask | Description | Source |
|---|---|---|
| `devutils` | All-in-one developer toolbox (JSON formatters, regex tester, etc.) | [devutils.com](https://devutils.com/) (proprietary) |
| `gitkraken` | Cross-platform Git GUI client | [gitkraken.com](https://www.gitkraken.com/) (proprietary) |
| `polypane` | Browser for developers — multiple synchronized viewports | [polypane.app](https://polypane.app/) (proprietary) |
| `postman` | API client for HTTP, GraphQL, gRPC, WebSocket | [postman.com](https://www.postman.com/) (proprietary) |
| `ngrok` | Reverse proxy for exposing localhost over secure tunnels | [ngrok.com](https://ngrok.com/) (proprietary) |
| `productdevbook/tap/portkiller` | Menu bar app to find and kill processes on open ports | [github.com/productdevbook/portkiller](https://github.com/productdevbook/portkiller) |
| `sloth` | GUI for `lsof`; shows open files and sockets per process | [sveinbjorn.org/sloth](https://sveinbjorn.org/sloth) |
| `wave` | Open-source terminal with graphical widgets and AI features | [github.com/wavetermdev/waveterm](https://github.com/wavetermdev/waveterm) |

#### Networking GUI

| Cask | Description | Source |
|---|---|---|
| `tailscale-app` | Tailscale GUI app (mesh VPN over WireGuard) | [github.com/tailscale/tailscale](https://github.com/tailscale/tailscale) |

#### Notes / 3D

| Cask | Description | Source |
|---|---|---|
| `obsidian` | Markdown-based knowledge base / note-taking app | [obsidian.md](https://obsidian.md/) (proprietary) |
| `blender` | Free and open-source 3D creation suite | [github.com/blender/blender](https://github.com/blender/blender) |

#### Data GUIs

| Cask | Description | Source |
|---|---|---|
| `mongodb-compass` | Official GUI for analyzing and querying MongoDB data | [github.com/mongodb-js/compass](https://github.com/mongodb-js/compass) |

---

## Brewfile.k8s

Optional Kubernetes toolchain. Installed separately via
`scripts/macOS/install_k8s_tools.zsh` because not every Mac needs k8s.

### Taps

| Tap | Purpose |
|---|---|
| [`skyhook-io/tap`](https://github.com/skyhook-io/homebrew-tap) | Radar and other Skyhook tools |
| [`sozercan/kubectl-ai`](https://github.com/sozercan/kubectl-ai) | AI-powered kubectl assistant |
| [`weaveworks/tap`](https://github.com/weaveworks/homebrew-tap) | eksctl and related Weaveworks tools |

### Formulas

| Package | Description | Source |
|---|---|---|
| `helm` | Kubernetes package manager (charts and releases) | [github.com/helm/helm](https://github.com/helm/helm) |
| `kubectl-ai` | Use natural language to interact with Kubernetes via kubectl | [github.com/sozercan/kubectl-ai](https://github.com/sozercan/kubectl-ai) |
| `kubernetes-cli` | `kubectl` — the official Kubernetes command-line client | [github.com/kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) |
| `kubeshark` | API traffic analyzer for Kubernetes; "Wireshark for k8s" | [github.com/kubeshark/kubeshark](https://github.com/kubeshark/kubeshark) |
| `skyhook-io/tap/radar` | Kubernetes UI (topology, issues, Helm, GitOps) with a built-in MCP server; installs as `kubectl-radar` plus a `radar` link | [github.com/skyhook-io/radar](https://github.com/skyhook-io/radar) |
| `stern` | Multi-pod and container log tailing for Kubernetes | [github.com/stern/stern](https://github.com/stern/stern) |
| `weaveworks/tap/eksctl` | Official CLI for Amazon EKS clusters | [github.com/eksctl-io/eksctl](https://github.com/eksctl-io/eksctl) |

### Casks

| Cask | Description | Source |
|---|---|---|
| `freelens` | Free, community-maintained fork of OpenLens | [github.com/freelensapp/freelens](https://github.com/freelensapp/freelens) |
| `openlens` | Open-source build of the Lens Kubernetes IDE | [github.com/MuhammedKalkan/OpenLens](https://github.com/MuhammedKalkan/OpenLens) |
| `radar-desktop` | Desktop app build of Radar; the GUI counterpart to the `radar` CLI | [github.com/skyhook-io/radar](https://github.com/skyhook-io/radar) |

---

## Other tracked items

The Brewfile also tracks one non-Homebrew toolchain via `brew bundle`:

- **Cargo binaries** (`cargo-leptos`, `cargo-make`, `leptosfmt`,
  `linear-cli`, `sqlx-cli`, `trunk`). Installed via `cargo install`
  triggered by `brew bundle`. The Rust toolchain itself must be present
  separately (e.g., via `rustup`).

---

## Linux equivalents

Ubuntu has no Homebrew in this setup. The Brewfiles remain the macOS source of
truth; [`scripts/Ubuntu/install_tools.sh`](scripts/Ubuntu/install_tools.sh) is
the Linux counterpart. Ubuntu 24.04+ carries most of the CLI list in apt.

### From apt

`zsh` · `zsh-autosuggestions` · `zsh-syntax-highlighting` · `starship` ·
`eza` · `bat` · `fd-find` · `ripgrep` · `fzf` · `zoxide` · `git-delta` ·
`du-dust` · `procs` · `tree` · `tmux` · `jq` · `yq` · `direnv` · `atuin` ·
`lazygit` · `glow` · `hyperfine` · `just` · `tokei` · `pre-commit` ·
`gitleaks` · `httpie` · `mosh` · `xh` · `gh` · `pipx` · `python3-poetry` · `weston` ·
`wayland-utils` · `nmap` · `miller` · `pgcli` · `pandoc` · `imagemagick` ·
`ffmpeg` · `fastfetch` · plus base
packages (`build-essential`, `git`, `git-lfs`, `curl`, `wget`, `unzip`,
`openssl`, `fontconfig`, `net-tools`, `ufw`)

Note `gh` and `lazygit` resolve from the Ubuntu Pro ESM apps pocket on 26.04.

### From snap

`vale` · `difftastic`

### From upstream releases (into `~/.local/bin`, no sudo)

| Tool | Source |
|---|---|
| `uv` | `astral.sh/uv/install.sh` |
| `watchexec` | `watchexec/watchexec` GitHub release `.deb` |
| `ast-grep` | `ast-grep/ast-grep` GitHub release zip |
| `bd` (beads) | `steveyegge/beads` GitHub release tarball |
| `rtk` | `rtk-ai/rtk` GitHub release `.deb`, unpacked |
| `acli` | `acli.atlassian.com/linux/latest/acli_linux_<arch>/acli` — a stable path, not a release feed, so there is no JSON to query |
| `bun` | `oven-sh/bun` GitHub release zip (plus a `bunx` link) |
| `pnpm` | `pnpm/pnpm` GitHub release tarball, unpacked to `~/.local/lib/pnpm` |
| `rustup` | `sh.rustup.rs` with `--no-modify-path`; toolchain lands in `~/.cargo` |
| `pyenv` | `pyenv.run` (writes no profile itself); clones into `~/.pyenv` with the virtualenv/update/doctor plugins |
| `fx` · `doggo` · `grpcurl` · `duckdb` · `cheat` · `cargo-binstall` · `trivy` · `caddy` · `mise` | Latest GitHub release of each, through one helper, `install_release` in `install_tools.sh`. It handles a bare binary, `.gz`, tarball or zip and checks for an ELF before installing. `duckdb` is the glibc build, `cargo-binstall` the slim one |

`caddy` is the release binary, **not** Ubuntu's `caddy` package: that one is
years older and enables a `caddy.service` listening on `:80`. Here it is the CLI
only; run a server deliberately.

### From `uv tool` (into `~/.local/bin`, no sudo)

`semgrep` · `hf` (from `huggingface_hub`) — each in its own uv-managed
environment. `uv tool install` writes no shell profile.

### From pnpm, global (into `$PNPM_HOME/bin`, no sudo)

`tsc` (`typescript`) · `typescript-language-server` · `ccusage` ·
`playwright-cli` (`@playwright/cli`). pnpm's global store rather than `npm -g`:
the system npm needs root, and nvm's is per node version, so a node upgrade
would silently drop them. pnpm 11+ puts global bins in `$PNPM_HOME/bin` and
refuses `add -g` unless that is on `PATH` — zshrc has it; `pnpm setup`, pnpm's
own fix, would edit `~/.zshrc` and is never run. These need a node, so on a
fresh box `install_tools.sh` skips them and `bootstrap.sh` runs
`install_tools.sh --node-clis` once nvm's node exists.

Note `acli` is the one entry here whose URL cannot 404: a bad path returns an
XML error body, so the installer checks for the ELF magic before installing.

### From cargo (into `~/.cargo/bin`)

| Tool | Source |
|---|---|
| `linear-cli` | `cargo install linear-cli` — the same crates.io crate the Brewfile installs, built from source because upstream ships no binaries |

This runs after `rustup` and resolves `cargo` from `~/.cargo/bin` directly,
since a freshly installed toolchain is not yet on the installer's own `$PATH`.

### Claude Code (opt-in, no package manager)

`scripts/Ubuntu/install_claude_code.sh` — not wired into bootstrap, and the only
installer here that needs **no sudo at all**. Everything lands under `$HOME`:
`~/.local/bin/claude` → `~/.local/share/claude/versions/<version>`, which
`zshrc` already has on `$path`.

It wraps Anthropic's installer at `claude.ai/install.sh` rather than
reimplementing it — that script verifies its download against a SHA256 manifest
and distinguishes musl from glibc and x64 from arm64. The wrapper exists for two
things upstream does not do: it keeps the installer away from the tracked
`zshrc` (see [above](#installers-that-would-write-into-the-tracked-zshrc)) by
putting `~/.local/bin` on `$PATH` first and then checksumming that file, and it
checks `MemAvailable` up front because the install needs roughly 512MB and
upstream only reports that after the OOM killer has already fired.

This is the same channel macOS uses — see the note under
[AI / coding agents](#ai--coding-agents) for why neither platform takes it from
Homebrew. Updates come from `claude update`.

Note that the *configuration* is a separate, manual install:
`ai-tools/claude-code/install.sh` symlinks skills, hooks and settings into
`~/.claude`. The CLI and its config are installed independently.

### Third-party apt sources

All opt-in except NodeSource and 1Password, which bootstrap runs. Each is here because the thing it
installs is **not** a single static binary that could drop into `~/.local/bin`
without root — the bar everything under
[From upstream releases](#from-upstream-releases-into-localbin-no-sudo) clears.

| Source | Installs | Why root is unavoidable |
|---|---|---|
| `pkgs.tailscale.com` | `tailscale` | `tailscaled` opens a TUN device and needs a systemd unit |
| `dl.google.com/linux/chrome` | `google-chrome-stable` | a browser package, into `/opt` and `/usr/bin` |
| `download.docker.com/linux/ubuntu` | `docker-ce` and friends | a privileged daemon plus systemd units |
| `deb.nodesource.com` | `nodejs` | a *system* node at `/usr/bin/node`, for sudo, systemd and cron — contexts that never load nvm |
| `downloads.1password.com/linux/debian` | `1password-cli` (`op`), and the `1password` desktop app on amd64 | a desktop app package into `/opt` and `/usr/bin`, and the only Linux channel 1Password documents for it; `op` comes from the same repository. Written as the deb822 `1password.sources` with the key at `/usr/share/keyrings/1password-archive-keyring.gpg` — exactly the file the app package's postinst manages (on install it comments out any `1password.list` and writes that `.sources` itself), so there is one source and nothing left over |

Once root is in play for any of them, a signed vendor repository beats a
hand-rolled unit or a side-loaded `.deb`: it verifies signatures and keeps a
network-exposed service on the unattended-upgrade path.

Count the rows above rather than trusting prose elsewhere — an earlier pass
asserted the total in three separate places and all three went stale the moment
Docker was added (`dotfiles-95o`).

### Tailscale (opt-in, a third-party apt repository)

`scripts/Ubuntu/install_tailscale.sh` — not wired into bootstrap, mirroring
`Brewfile.tailscale` on macOS. One of the
[third-party apt sources](#third-party-apt-sources) above, because Tailscale is
not a single static binary: `tailscaled` is a privileged daemon that opens a TUN
device and needs a systemd unit, so root is unavoidable, and once it is, the
signed vendor repo beats a hand-rolled unit and keeps a network-exposed daemon
on the unattended-upgrade path. Ubuntu's own
`tailscale` in universe lags upstream by a release cycle.

| Item | Where it lands |
|---|---|
| repository key | `/usr/share/keyrings/tailscale-archive-keyring.gpg` |
| apt source | `/etc/apt/sources.list.d/tailscale.list` (suite = this box's `lsb_release -cs`) |
| `tailscale`, `tailscaled` | `/usr/bin`, from `pkgs.tailscale.com/stable/ubuntu` |
| tailscaled operator | `tailscale set --operator=$USER`, so the tray client needs no sudo |
| tray client (`tailscale systray`) | `scripts/Ubuntu/desktop/tailscale-systray.desktop`, linked by `link.sh` into `~/.config/autostart/` and `~/.local/share/applications/` |
| HTTPS cert renewal | `scripts/Ubuntu/tailscale-cert-renew` (→ `~/.local/bin`) and `scripts/Ubuntu/systemd/tailscale-cert-renew.{service,timer}` (→ `~/.config/systemd/user/`), linked by `link.sh`; the timer is enabled by `install_tailscale.sh` |
| linger | `loginctl enable-linger $USER`, set by `install_tailscale.sh` so the timer fires while nobody is logged in |

The renewal timer runs daily as this user, since the operator may request
certificates without sudo. It re-runs `tailscale cert --min-validity 720h`, so a
new Let's Encrypt certificate is issued only in the last 30 days of the old one.
It writes to `~/.local/share/tailscale/certs/`, and exits cleanly on a tailnet
without HTTPS certificates enabled. `install_tailscale.sh` enables it, running
as the invoking user even under `sudo`. It re-runs `link.sh` first, because
bootstrap links before Tailscale exists and so skips these entries. That step
needs no sudo, so it runs even when the rest of the script is skipped. Nothing
reloads a service that uses the certificate yet.

The tray client is the Linux counterpart to the `tailscale-app` cask. It is built
into the `tailscale` CLI, so there is no extra package; GNOME shows it through the
stock `ubuntu-appindicators` extension.

The script stops after `systemctl enable --now tailscaled`. Joining the tailnet
is a manual step because it opens a browser login: `sudo tailscale up --ssh
--accept-routes`.

### Installed by bootstrap, not by the package manager

`oh-my-zsh` (unattended installer) · `sdkman` · `nvm` (installed proper, since
there is no Homebrew formula to lean on) · node LTS (via `nvm install --lts`) ·
system `nodejs` 24 (NodeSource apt repository, via `install_nodejs.sh`) ·
JetBrainsMono Nerd Font

### Renamed binaries

Debian renames two of these to avoid file clashes. `install_tools.sh` shims
them back to their upstream names in `~/.local/bin`:

| Brewfile name | Debian binary | Shim |
|---|---|---|
| `bat` | `/usr/bin/batcat` | `~/.local/bin/bat` |
| `fd` | `/usr/bin/fdfind` | `~/.local/bin/fd` |
| `git-delta` | `/usr/bin/delta` | none needed |

`ast-grep` also ships an `sg` alias which collides with the setgid binary from
the `login` package on some systems; it is only installed if nothing else owns
that name.

### Installers that would write into the tracked zshrc

Two upstream installers append their own init block to `~/.zshrc`, which on a
linked machine **is** `$DOTFILES/zshrc` — so they would commit themselves into
this repo. Both are handled:

- **nvm** — installed with `PROFILE=/dev/null`, since the tracked `zshrc`
  already has a lazy loader that finds `$NVM_DIR/nvm.sh`.
- **sdkman** — `scripts/Ubuntu/bootstrap.sh` records whether `~/.zshrc` existed
  beforehand and deletes the one sdkman conjures up, letting `link.sh` own that
  path. The tracked `zshrc` lazy-loads `sdk` already.
- **bun** — the reason `install_tools.sh` uses the release zip rather than
  `curl bun.sh/install | bash`.
- **pnpm** — `get.pnpm.io/install.sh` runs `pnpm setup`, which appends a
  `PNPM_HOME` block. The tracked `zshrc` already exports `PNPM_HOME` and puts
  it on `$path`, so the standalone release tarball is used instead.
- **rustup** — installed with `--no-modify-path`. `zshrc` prepends
  `~/.cargo/bin` itself when that directory exists.
- **uv** — installed with `INSTALLER_NO_MODIFY_PATH=1`. It appends to
  `.zshrc .zshenv` only when its install dir is not already on `PATH`, so it
  stayed quiet here by luck rather than by design; the flag makes it
  deterministic.
- **oh-my-zsh** is the one that actually bit. `KEEP_ZSHRC=yes` preserves an
  *existing* `~/.zshrc` but does not stop it creating one, and sdkman then
  appends to that template. `scripts/Ubuntu/bootstrap.sh` snapshots whether
  `~/.zshrc` existed before any installer ran and discards a generated one
  before linking, so no stray `.backup` file is left behind.

**pyenv is the exception that writes nothing** — `pyenv.run` only prints shell
instructions. But it needs a compiler toolchain, since it builds CPython from
source; `install_tools.sh` installs the
[suggested build environment](https://github.com/pyenv/pyenv/wiki#suggested-build-environment)
(`libssl-dev`, `libreadline-dev`, `libsqlite3-dev`, `libffi-dev`, …) alongside
it. Without those, `pyenv install` fails deep in `configure` with errors like
`GNU readline is not installed`.

Two of these are not lone binaries and cannot simply be dropped into
`~/.local/bin`:

- **pnpm**'s archive is a tree — a launcher that resolves its own realpath to
  find a sibling `dist/`. It is unpacked to `~/.local/lib/pnpm` with only the
  launcher symlinked onto `PATH`. (Modern pnpm ships no `pnpx`; use `pnpm dlx`.)
- **bun**'s default `linux-x64` build requires AVX2; `install_tools.sh` falls
  back to the `-baseline` build when `/proc/cpuinfo` lacks it.

### Headless Wayland, and why there is a script for it

`weston` supplies the headless *compositor* — the `xvfb` half. The `xvfb-run` half
is unpackaged in Debian and Ubuntu and had to be written:
[`scripts/Ubuntu/wlheadless-run`](scripts/Ubuntu/wlheadless-run), symlinked onto
`PATH` by `link.sh`. Wayland has no `-displayfd`, so a wrapper has to poll for the
compositor's socket in `$XDG_RUNTIME_DIR` before running the command.

`wayland-utils` is pulled in for `wayland-info`, which is the only convenient way
to confirm a headless display actually came up.

None of this deprecates `xvfb` — see the note in the README. Alternatives that
would also have worked: `cage`, `sway`, `labwc`, `mutter --headless`.

### Google Chrome (opt-in, a third-party apt repository)

`scripts/Ubuntu/install_chrome.sh` — not wired into bootstrap; a GUI browser is
a desktop decision. Ubuntu packages no Chrome at all, and its `chromium` is a
snap wrapper around a different browser, so this is one of the
[third-party apt sources](#third-party-apt-sources) above.

The signed repo is preferred over the standalone `.deb` because
`apt-get install ./google-chrome-stable.deb` verifies no signature, and an apt
source keeps a network-facing browser on the unattended-upgrade path. Google
publishes one `stable main` suite for every Ubuntu release, so there is no
codename to resolve the way Tailscale needs. **amd64 only** — there is no arm64
Chrome for Linux, and the script stops with that message rather than letting apt
fail obscurely.

| Item | Where it lands |
|---|---|
| repository key | `/usr/share/keyrings/google-chrome.gpg` |
| apt source | `/etc/apt/sources.list.d/google-chrome.list` (`signed-by`) |
| `google-chrome-stable` | `/opt/google/chrome`, symlinked into `/usr/bin` |

The package's `postinst` re-adds its own `trusted.gpg.d`-keyed sources list, so
the script reconciles after installing and sets `repo_add_once="false"` in
`/etc/default/google-chrome` to stop it recurring on upgrade.

### Docker (opt-in, a third-party apt repository)

`scripts/Ubuntu/install_docker.sh` — offered by `install_all.sh` (and so at the
end of bootstrap), never run unasked, and the third of the
[third-party apt sources](#third-party-apt-sources) above. It used to live in
`scripts/Ubuntu/bin/` as `install-docker.sh`, symlinked to `~/bin`; provisioning
notes that quote that path predate the move.

Engine, CLI, containerd, buildx and compose come from Docker's own repository
rather than Ubuntu's `docker.io`, which is an older Engine and ships neither
`docker buildx` nor `docker compose` as plugins. The convenience script at
`get.docker.com` is declined for the usual reason: it pipes a remote shell
script into root.

| Item | Where it lands |
|---|---|
| repository key | `/etc/apt/keyrings/docker.asc` (armored) |
| apt source | `/etc/apt/sources.list.d/docker.sources` (deb822, `Signed-By`) |
| packages | `docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-buildx-plugin`, `docker-compose-plugin` |
| services | `docker.service`, `containerd.service` |

Like Tailscale and unlike Chrome, Docker publishes a suite per Ubuntu codename,
so the script probes `dists/<codename>/Release` and falls back to `noble` rather
than writing a sources list apt would fail on. Architecture comes from
`dpkg --print-architecture` — Docker builds amd64 and arm64 alike.

> **Docker bypasses ufw, and installing it is the moment that opens up.** Its
> `FORWARD` rules sit ahead of ufw's, so a published container port reaches the
> LAN whether or not ufw agrees. `install_docker.sh` applies
> `bin/docker-user-firewall.sh` as soon as dockerd is up; prove it from an
> off-box client with `sudo ~/bin/ufw-docker-test.sh`. The `docker` group is also root-equivalent — the
> daemon socket will bind any host path into a container.

### Obsidian (a vendor `.deb`, needs sudo)

`install_obsidian` in `scripts/Ubuntu/install_tools.sh` installs the `.deb` that
Obsidian attaches to its `obsidianmd/obsidian-releases` GitHub releases, into
`/opt/Obsidian` (symlinked into `/usr/bin`, with a desktop entry). The installer
takes the newest release that actually carries a `.deb`, not
`releases/latest` (some releases ship only the Android `.apk`), and verifies it
against GitHub's per-asset sha256 digest, since Obsidian publishes no checksum
file. **amd64 only.** It is skipped without non-interactive sudo, like freelens.

The official snap was the first choice. It was dropped because a Snap Store
outage blocked installs; the `.deb` has no store in the path. The trade-off is
updates: Obsidian updates itself in-app, but apt never sees a new `.deb`.

### Obsidian Sync, headless (opt-in)

`scripts/Ubuntu/install_obsidian_headless.sh` is not wired into bootstrap,
because it needs an Obsidian Sync subscription. It keeps vaults syncing on a box
reached over SSH, where the desktop app is never open.

| Item | Where it lands |
|---|---|
| `ob` (npm `obsidian-headless`, from `obsidianmd`) | `~/.local/lib/node_modules/obsidian-headless`, `ob` in `~/.local/bin` |
| `obsidian-sync@.service` | `scripts/Ubuntu/systemd/`, linked by `link.sh` into `~/.config/systemd/user/` |
| linger | `loginctl enable-linger $USER` (needs sudo), so sync survives logout |

It installs with the **system** node (`install_nodejs.sh`, `/usr/bin/node`),
not nvm's: the unit runs `/usr/bin/node`, and the native `better-sqlite3`
module is built for whichever node ran the install. `ob` typed in a shell runs
under nvm's node, which works while both are on the same major version (24).

The unit is a template: one instance per vault, named by the vault's escaped
path. The script enables an instance for every vault that `ob sync-list-local`
reports as set up. `ob login` and `ob sync-setup` prompt for passwords, so the
script prints them as next steps; re-running it afterwards enables the new
vault's unit:

```sh
ob login
ob sync-setup --vault "My Vault" --path ~/vaults/my-vault
~/.dotfiles/scripts/Ubuntu/install_obsidian_headless.sh
```

> **`systemctl --user disable` deletes the link, not just the enablement.** The
> repo's user units (`obsidian-sync@.service`, `tailscale-cert-renew.service`,
> `tailscale-cert-renew.timer`) reach `~/.config/systemd/user/` as symlinks into
> this repo. systemd treats those as *linked* units, so disabling one removes
> the symlink itself (`Removed '…/tailscale-cert-renew.timer'`), and the unit
> then reports as `not-found`. For an `obsidian-sync@` instance it removes only
> that instance's link, created when it was enabled; the template link stays. A
> running service keeps running. Re-run
> `link.sh`, or the installer that enables the unit, to restore it; both are
> idempotent. To pause a unit without losing the link, use
> `systemctl --user stop` instead.

### Not available on Linux

`mole` · `cliclick` · `whisperkit-cli` · every `cask` entry except those with a
Linux route above (Zed via `install_zed.sh`, 1Password via its apt repository).

**Deliberately not installed on Linux** (PIN-243): `ollama` — its installer
needs root, creates a system user and enables a service; not wanted on these
boxes. The `Brewfile.k8s`/`Brewfile.cloud` gaps (`k9s`, `eksctl`, `kubeshark`,
`kubectl-ai`, the cloud CLIs) are tracked separately in beads
`dotfiles-m4i`. `Brewfile.cloud` is only partly covered on Linux: `terraform`,
`tofu`, `vault` and `awscli`, by `scripts/Ubuntu/install_cloud_tools.sh`;
`Brewfile.k8s` and `Brewfile.tailscale` do (`scripts/Ubuntu/install_k8s_tools.sh`
and `scripts/Ubuntu/install_tailscale.sh`), and `netbird` still does not. Google
Chrome has no `cask` entry on either side; on Ubuntu it comes from
`scripts/Ubuntu/install_chrome.sh`. The `obsidian` cask is the exception: see
[Obsidian](#obsidian-a-vendor-deb-needs-sudo) above.

### Finding a Linux build for a Brewfile formula

Query the Homebrew core API rather than guessing at GitHub orgs — it gives the
real homepage, source URL, and which platforms have bottles:

```sh
curl -fsSL https://formulae.brew.sh/api/formula/rtk.json | jq '{desc, homepage, urls, bottle: .bottle.stable.files | keys}'
```

This matters: `rtk` was initially and wrongly written off as macOS-only after
searching plausible-looking GitHub orgs turned up nothing. The formula API
points straight at `rtk-ai/rtk`, which publishes Linux bottles and a `.deb`.
It also disambiguates name collisions — the npm package called `rtk` is
[cliffano/rtk](https://github.com/cliffano/rtk), an unrelated changelog tool.
