# dsh-wsl-kit

> **DSH 0.4.1-alpha.2:** verified against DeepSeek Harness `0.4.1-alpha.2` (`engines.dsh: ^0.4.1-alpha.2`).

**One line:** DeepSeek Harness agent in WSL, chat in a Windows browser — install this kit when paths, proxy, clipboard, and “open that file” must cross the OS boundary.

This is a **meta-repo** (docs + install script + [`cordis.patch.yml`](./cordis.patch.yml)). It does not ship plugin runtimes. Each plugin repo ships a homepage `README.md` (often Chinese-first for newer plugins) plus `README.en.md` / `README.zh.md` as needed.

[中文说明 → README.zh.md](./README.zh.md)

---

## How the pieces fit

The kit is not a runtime. `install.sh` loads **Daily / GitHub / LLM / Full** plugins into the dsh `web` profile. Chat stays on Windows; the agent and tools stay in WSL. A second tier of **Linux/local capability** plugins (inference, search, media, read-only DevOps, …) is **not** in `install.sh` — use [`link-linux-plugins.sh`](./scripts/link-linux-plugins.sh) or `dsh plugin add` as needed. IM / Obsidian / Jev are likewise off `install.sh`.

```mermaid
flowchart TB
  subgraph win [Windows]
    browser["Browser :3081/?token="]
    host["Clipboard / Explorer / default browser"]
    vault["Obsidian vault (NTFS)"]
    localLLM["Ollama / llama.cpp / vLLM"]
  end
  subgraph wslbox [WSL]
    relay["port relay"]
    dsh["dsh web :3080"]
    subgraph kitPlugins ["install.sh suites · package.json bundle (npm-gated)"]
      daily["Daily: env net fetch open clipboard path browser launch"]
      guards["repeat-stop + tool-budget"]
      more["GitHub / LLM / Full doctors"]
    end
    subgraph winread [Windows read-only diagnostics · not in install.sh]
      wdiag["defender · eventlog · perf · power · registry · service"]
    end
    revive["dsh-wsl-revive — installs and reports the UI resident"]
    subgraph linuxOpt [Optional Linux local · not in install.sh]
      infer["ollama · llamacpp · vllm · vecmem"]
      media["media · search · secret · struct"]
      devops["git · tmux · compose · k8s · helm · terraform · …"]
      desk["playwright · mail · cal · pkg · rclone · db · glab"]
    end
    im["dsh-wsl-im — optional"]
    obsidian["dsh-wsl-obsidian — optional"]
    jev["dsh-wsl-jev — optional"]
  end
  api["DeepSeek API"]
  chats["Feishu / WeCom / DingTalk / QQ / Slack / Discord / Telegram"]

  browser --> relay --> dsh
  dsh --> kitPlugins
  dsh --> linuxOpt
  dsh --> api
  linuxOpt --> localLLM
  kitPlugins --> host
  chats --> im --> dsh
  obsidian --> vault
  dsh --> obsidian
  dsh --> jev
```

| Boundary | Who owns it |
|----------|-------------|
| Windows UI | Browser on `:3081` with a one-shot `?token=` (bare `:3081` is 401; `:3080` is WSL-only) |
| Agent | `dsh web` inside WSL, tools via plugin `ctx` |
| Cross-OS Daily | `path` / `open` / `clipboard` / `browser` / `launch` / `net` / `fetch` (`KIT_SET=daily`) |
| Linux local optional | Inference, media, sandboxed search, secrets, read-only DevOps — see [`docs/OPTIONAL_PLUGINS.md`](./docs/OPTIONAL_PLUGINS.md); `bash scripts/link-linux-plugins.sh` |
| IM | `dsh-wsl-im` outbound WS/Stream/Gateway → `ctx.agents`. One workspace per IM, one session per chat |
| Obsidian | `dsh-wsl-obsidian`: WSL agent ↔ Windows NTFS vault + `obsidian://` |
| Jev | `dsh-wsl-jev`: System One (`jev_ask` / `check` / `rank`) via OpenRouter or TypeSafe |

### The bundle package, and why `install.sh` is still the way in

There is a `package.json` here that describes the same 31 plugins as one bundle
(`dsh.bundle.patch` → `cordis.patch.yml`, which carries their `config`). **It does not install today**, and
the reason is worth knowing before you try it:

```
pnpm add github:173787247/dsh-wsl-kit
  → ERR_PNPM_EXOTIC_SUBDEP: Exotic dependency "dsh-wsl-tray-launcher" (resolved via
    git-repository) is not allowed in subdependencies when blockExoticSubdeps is enabled
```

pnpm refuses a git-resolved dependency inside another git-resolved package. A `github:` bundle therefore
cannot depend on `github:` plugins — so the bundle only becomes installable once the plugins are **on npm**,
at which point its dependencies become ordinary version ranges.

Until then: **use [`install.sh`](./install.sh)** (or `dsh plugin add` per plugin). The `package.json` is the
description of the destination, not a second route to it.

## Plugin versions

> **Three plugins install under a different name than their repository.** npm already had
> `dsh-wsl-tray`, `dsh-wsl-expose` and `dsh-wsl-workspace` taken by other authors' plugins, so these
> three publish under `dsh-wsl-tray-launcher`, `dsh-wsl-portproxy` and `dsh-wsl-workspace-check`.
> The repositories are unchanged — only `dsh plugin add` needs the package name. Everything else on
> this page links to the repository, which is what you clone or read.


Sibling checkout versions on **2026-09-18**. Floors enforced by [`scripts/check-plugin-versions.sh`](./scripts/check-plugin-versions.sh) are the minimum, not this snapshot.

Local dsh line: **`0.4.1-alpha.2`** (release tag, 2027-01-01). Node **24.22.3+ or 26.13.1+** is required; scripts still assume dsh **≥0.4.1-alpha.2**.

### Daily

| Plugin | Version | Set |
|--------|---------|-----|
| [dsh-wsl-env](https://github.com/173787247/dsh-wsl-env) | 0.3.0 | daily |
| [dsh-wsl-net](https://github.com/173787247/dsh-wsl-net) | 0.5.2 | daily |
| [dsh-wsl-fetch](https://github.com/173787247/dsh-wsl-fetch) | 0.1.2 | daily |
| [dsh-wsl-open](https://github.com/173787247/dsh-wsl-open) | 0.2.0 | daily |
| [dsh-repeat-stop](https://github.com/173787247/dsh-repeat-stop) | 0.1.2 | daily |
| [dsh-tool-budget](https://github.com/173787247/dsh-tool-budget) | 0.1.2 | daily |
| [dsh-wsl-clipboard](https://github.com/173787247/dsh-wsl-clipboard) | 0.1.0 | daily |
| [dsh-wsl-path](https://github.com/173787247/dsh-wsl-path) | 0.2.0 | daily |
| [dsh-wsl-browser](https://github.com/173787247/dsh-wsl-browser) | 0.1.0 | daily |
| [dsh-wsl-launch](https://github.com/173787247/dsh-wsl-launch) | 0.1.0 | daily |

### GitHub add-on and optional

| Plugin | Version | Set |
|--------|---------|-----|
| [dsh-wsl-github](https://github.com/173787247/dsh-wsl-github) | 0.2.0 | github |
| [dsh-wsl-cred](https://github.com/173787247/dsh-wsl-cred) | 0.2.0 | github |
| [dsh-wsl-notify](https://github.com/173787247/dsh-wsl-notify) | 0.1.0 | github |
| [dsh-wsl-im](https://github.com/173787247/dsh-wsl-im) | 0.3.8 | not in `install.sh` |
| [dsh-wsl-obscura](https://github.com/173787247/dsh-wsl-obscura) | 0.1.0 | not in Daily |
| [dsh-wsl-obsidian](https://github.com/173787247/dsh-wsl-obsidian) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-jev](https://github.com/173787247/dsh-wsl-jev) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-ollama](https://github.com/173787247/dsh-wsl-ollama) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-media](https://github.com/173787247/dsh-wsl-media) | 0.2.0 | not in `install.sh` (optional) |
| [dsh-wsl-search](https://github.com/173787247/dsh-wsl-search) | 0.2.0 | not in `install.sh` (optional) |
| [dsh-wsl-vecmem](https://github.com/173787247/dsh-wsl-vecmem) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-k8s](https://github.com/173787247/dsh-wsl-k8s) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-secret](https://github.com/173787247/dsh-wsl-secret) | 0.2.0 | not in `install.sh` (optional) |
| [dsh-wsl-llamacpp](https://github.com/173787247/dsh-wsl-llamacpp) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-vllm](https://github.com/173787247/dsh-wsl-vllm) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-struct](https://github.com/173787247/dsh-wsl-struct) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-git](https://github.com/173787247/dsh-wsl-git) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-tmux](https://github.com/173787247/dsh-wsl-tmux) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-compose](https://github.com/173787247/dsh-wsl-compose) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-systemd](https://github.com/173787247/dsh-wsl-systemd) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-helm](https://github.com/173787247/dsh-wsl-helm) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-terraform](https://github.com/173787247/dsh-wsl-terraform) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-rclone](https://github.com/173787247/dsh-wsl-rclone) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-db](https://github.com/173787247/dsh-wsl-db) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-glab](https://github.com/173787247/dsh-wsl-glab) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-playwright](https://github.com/173787247/dsh-wsl-playwright) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-mail](https://github.com/173787247/dsh-wsl-mail) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-cal](https://github.com/173787247/dsh-wsl-cal) | 0.1.0 | not in `install.sh` (optional) |
| [dsh-wsl-pkg](https://github.com/173787247/dsh-wsl-pkg) | 0.1.0 | not in `install.sh` (optional) |

### Full-set extras

| Plugin | Version | Plugin | Version |
|--------|---------|--------|---------|
| [gpu](https://github.com/173787247/dsh-wsl-gpu) | 0.2.2 | [port](https://github.com/173787247/dsh-wsl-port) | 0.2.2 |
| [distro](https://github.com/173787247/dsh-wsl-distro) | 0.2.0 | [workspace](https://github.com/173787247/dsh-wsl-workspace) | 0.2.0 |
| [picker](https://github.com/173787247/dsh-wsl-picker) | 0.1.0 | [tray](https://github.com/173787247/dsh-wsl-tray) | 0.2.4 |
| [expose](https://github.com/173787247/dsh-wsl-expose) | 0.2.2 | [hostsvc](https://github.com/173787247/dsh-wsl-hostsvc) | 0.4.3 |
| [clock](https://github.com/173787247/dsh-wsl-clock) | 0.2.0 | [dns](https://github.com/173787247/dsh-wsl-dns) | 0.2.0 |
| [mnt](https://github.com/173787247/dsh-wsl-mnt) | 0.2.0 | [editor](https://github.com/173787247/dsh-wsl-editor) | 0.1.0 |
| [shot](https://github.com/173787247/dsh-wsl-shot) | 0.1.0 | [docker](https://github.com/173787247/dsh-wsl-docker) | 0.2.2 |
| [ssh-agent](https://github.com/173787247/dsh-wsl-ssh-agent) | 0.2.0 | [encoding](https://github.com/173787247/dsh-wsl-encoding) | 0.2.0 |
| [wslconfig](https://github.com/173787247/dsh-wsl-wslconfig) | 0.2.0 | [download](https://github.com/173787247/dsh-wsl-download) | 0.2.0 |

Shared helper [dsh-wsl-common](https://github.com/173787247/dsh-wsl-common) `0.1.0` is a library, not a `KIT_SET` entry.

---

## Compatibility (2026-09)

| Piece | Status |
|-------|--------|
| **dsh** | Verified against **`0.4.1-alpha.2`** (release tag, 2027-01-01). Requires Node **24.22.3+ or 26.13.1+**; the live `web` profile boots with the WSL suite and serves the UI. 0.4.1 simplifies session modes to Agent Mode and migrates Cordis to `ctx.use()`, `FiberError`, lifecycle `id` / `isLive` / `isReady` / `isDisposed`, and `ctx.agentPresets.select()`; 0.4.1-alpha.2 makes `fiber.inject` read-only (use `fiber.setInject()` for dynamic dependency updates); this suite pins every WSL plugin to `^0.4.1-alpha.2`. Kit scripts assume dsh **≥0.4.1-alpha.2** UI launch tokens (`?token=` on `:3081`). The `{{cwd}}` placeholder in [dsh-wsl-env](https://github.com/173787247/dsh-wsl-env) is gone. |
| **DeepSeek V4.1 Flash** | Official API model id is **`deepseek-flash`**. Legacy `deepseek-v4-flash` / `deepseek-v4-flash-vision-exp` temporarily route to V4.1 Flash. **Not configured by this kit** — set under `llm-deepseek` / default model in `~/.dsh/settings.yaml`. |
| **Agent Teams** | Core support in rc.2 (named subagents + shared task board). The old `@deepseek-ai/dsh-experimental-agent-team-profile` is **retired**: remove it from profile dependencies and bundles, keep `agent-team` config at `maxTasks` only, and enable Team mode per Session. Expect longer “Deep diving” turns; use a fresh non-Teams session to smoke-test models. |
| **Plugins** | Snapshot: [Plugin versions](#plugin-versions) (sibling checkouts 2026-09-16). Floor: [`scripts/check-plugin-versions.sh`](./scripts/check-plugin-versions.sh). Daily includes [dsh-wsl-fetch](https://github.com/173787247/dsh-wsl-fetch) **≥0.1.1**. |

### DSH 0.4.1-alpha.2 notes (2027-01-01)

- **New:** web search supports image search by text or by an existing image and shows thumbnails; sessions can be deleted together with their subagents, side conversations, and scheduled tasks; sidebar files can be edited and saved in place (UTF-8); long drafts expand and collapse in the composer; MCP servers with long instructions connect again; fixed Windows Chinese IME selection replacement, the archive dialog for sessions with active background jobs, and Computer Use window activation on Windows.
- **Check custom extensions:** Cordis `fiber.inject` is now a read-only accessor — plugins that write `fiber.inject = ...` or mutate it must switch to `fiber.setInject(next)`; static declarations and read-only access need no change. Upstream also adds `fiber.settle()` / `fiber.snapshot` / `Fiber.then`, makes `Fiber.await()` reject with the original thrown value and clear failures on dispose, and adds the `session/before-append` validation event that can reject appends. See the upstream upgrade guide.
- **This suite:** every plugin pins `engines.dsh: ^0.4.1-alpha.2`; the WSL plugins do not mutate `fiber.inject`, so no code changes were needed. Update plugins together with the core.

### ⚠️ Breaking changes in dsh 0.2.1-alpha.2 (released 2026-10-09)

These hit things in this kit. **Read this before upgrading**, not after the UI stops working.

| Change | Impact | What to do |
|---|---|---|
| **`{{cwd}}` is no longer a prompt variable** | The official `dsh-system-prompt` README states the loop does not register it. Leaving it in a prompt makes assembly **fail** — every message reports `unknown prompt variable` and the UI looks dead | Use plain prose. The working directory now comes from runtime context and the new `working_directory` tool. [dsh-wsl-env](https://github.com/173787247/dsh-wsl-env) is fixed (`a674c70`) |
| **`agent-instructions` drops per-line `dshHome` config** | Instruction directories now come from the process's `DSH_HOME` or the default | Check the profile patch for a `dshHome` entry under `agent-instructions` and remove it |
| **Tool display `both` mode removed** | Only `native` and `ptc` remain | Update old configs and API calls |
| **Agent Team messages go straight to the target Inbox** | The standalone outbox, auto-retry and resend dedup are gone | Config and result fields need migrating |
| **Python PTC now uses the session sandbox policy** | Custom compositions must provide `sandbox` and `sandboxPolicy` services | Add them to hand-made compositions |
| **Default SDK profile is now a general AI Agent** | No longer a fixed coding Agent | Compositions relying on the old default identity must state it |

**What you gain**: the `working_directory` tool, shared `AGENTS.md` from an agents directory (`DSH_AGENTS_HOME`), an experimental Git Worktrees plugin, session state-record APIs, Web binding to a chosen address with native HTTPS, pi-ai 1.0.2.

**One habit**: read the release notes' "Other changes" section before upgrading — every breaking change lives there. We upgraded first and read afterwards, and paid for it with a night of debugging.

### ⚠️ Breaking changes in dsh 0.2.1-alpha.3 and 0.2.1-alpha.4

Read from the upstream release notes on 2026-10-16, after upgrading to alpha.4 without
reading them first. The one change that mattered was a single line under **Other changes**.

| Version | Change | Impact | What to do |
|---|---|---|---|
| **alpha.4** | Plugin compatibility is decided by **`engines.dsh`** when a plugin declares it | A plugin declaring a range narrower than the core is **disabled outright**: `disabling profile plugin row "<id>": Plugin <pkg>@<old> is incompatible with dsh <new>`. It is not an error you see — the tools and panels are simply absent | Keep pinned `@deepseek-ai/*` plugins on the **same version track** as the core: `dsh plugin --profile <name> add <pkg>@<version>` |
| **alpha.3** | Credential precedence changed: Web and Desktop prefer **saved** credentials; headless uses environment and `.env` and **no longer reads saved keys** | A headless profile that relied on a saved key stops authenticating | Give headless an explicit key through the environment or `.env` |
| **alpha.3** | The Azure provider is now named **`azure`** | Provider configs still using `azure-openai-responses` stop resolving | Rename the provider |
| **alpha.3** | `--from-default-profile` now **replaces** the target custom profile, including its plugins and settings | Running it against a profile you care about destroys that profile's plugin set | Back the profile up first; do not use it to "refresh" a working profile |
| **alpha.3** | Fixes *"some sessions cannot be continued after a restart"* and *"history compatibility errors when switching to DeepSeek"* | Both symptoms are fixed upstream from alpha.3 | If they still happen on alpha.3 or later, the cause is local rather than the version |

**How to check the second row for yourself**

```sh
grep 'disabling profile plugin row' /tmp/dsh-web.log     # a plugin was disabled at startup
```

The log is appended across restarts, so count the lines **before** upgrading and compare
afterwards — a bare `grep -c` reports every past start as well.

### ⚠️ dsh 0.2.1-alpha.5 (released 2026-10-16)

**No breaking change.** Its "Other changes" adds one slot,
`conversation.input.model.label`, for plugins that relabel the composer's model
selector. Nothing in this kit is affected.

Recorded so the next upgrade does not have to re-derive it — and because the two
releases before it *did* break things.

### Upgrading, and what keeps the UI reachable

Use `scripts/upgrade-dsh-full.sh`; it reads the target release's notes before it
installs anything, and `docs/UPGRADE.zh.md` describes the layers and the traps.

Two scripts exist so a broken UI does not need a person at the keyboard:

| | |
|---|---|
| `scripts/dsh-web-watchdog.sh` | Probes the port on a timer and revives only when it is down; anything already answering is left alone |
| `scripts/dsh-rescue.sh` | Last resort. Assumes neither systemd nor the rest of this kit is intact, falls back to starting dsh directly |

### Plugin README policy### Plugin README policy

- **This Compatibility section is the suite matrix.** Each plugin README has a matching **Compatibility** table (EN + ZH): minimum dsh **≥0.4.1-alpha.2**, pointer here for **latest verified**, kit set, and notes that cloud Flash / Agent Teams are not owned by WSL plugins.
- When dsh ships a new line (e.g. `0.1.5` GA or `0.1.6`), **update this kit table first**, then refresh plugin “currently …” lines (or re-run the suite doc sync). Do not invent per-plugin “verified” dates without a smoke pass.
- API-sensitive plugins (`net`, `fetch`, `port`, `expose`, `tray`, `hostsvc`) carry an extra **Scope** paragraph; thinner Daily tools keep the shared table only.

No kit code change is required solely for V4.1 Flash — update model ids in settings if you still default to retired names.

---

## 60-second start (recommended: Daily set)

**Prereq:** `dsh` works inside WSL (profile usually `web`). Prefer `0.4.1-alpha.2` or newer from the same train.

```sh
curl -fsSL https://raw.githubusercontent.com/173787247/dsh-wsl-kit/master/install.sh \
  | KIT_SET=daily bash
```

Then:

1. Restart via [`scripts/restart-dsh-web.sh`](./scripts/restart-dsh-web.sh) (starts dsh on `:3080` **and** the Windows relay on `:3081`)
2. In Windows open the **URL printed by `restart-dsh-web.sh`** (dsh ≥0.4.1-alpha.2 includes `?token=`; bare `:3081` is 401. Not `:3080`). Token is also written to `/tmp/dsh-ui-url` (WSL).
3. Open a **new** session (old sessions keep the old toolset)
4. Optionally merge [`cordis.patch.yml`](./cordis.patch.yml) into your profile (a later plugin `config` **replaces** the whole object — restate every key you still need)

| Want | Command |
|------|---------|
| **Daily (recommended)** | `KIT_SET=daily bash install.sh` |
| Daily + GitHub App / credentials | `KIT_SET=github bash install.sh` |
| **Local LLM + network doctor** | `KIT_SET=llm bash install.sh` |
| Everything | `KIT_SET=full bash install.sh` (or omit `KIT_SET` — same as before) |

From a local clone: `KIT_SET=daily bash install.sh`

### What `restart-dsh-web.sh` loads

- `NODE_USE_ENV_PROXY=1`, `OLLAMA_API_KEY` default `ollama`
- `NO_PROXY=127.0.0.1,localhost` only (do **not** inherit Clash RFC1918 `NO_PROXY` globs — they make Node skip the proxy and timeout on `api.deepseek.com`)
- Optional: `source "$HOME/.dsh/dsh-wsl-github.env"` yourself before start when using GitHub App plugins

---

## What you get immediately

| Pain | Tool | Plugin |
|------|------|--------|
| Proxy / Node 24 blocks DeepSeek or npm | `net_doctor` | [dsh-wsl-net](https://github.com/173787247/dsh-wsl-net) |
| `web_fetch` `TypeError: fetch failed` (API works) | Install [dsh-wsl-fetch](https://github.com/173787247/dsh-wsl-fetch) ≥0.1.1 + `restart-dsh-web.sh` | [dsh-wsl-fetch](https://github.com/173787247/dsh-wsl-fetch) |
| Open a Linux path from chat on Windows | (clickable paths) | [dsh-wsl-open](https://github.com/173787247/dsh-wsl-open) |
| Path convert / slow `/mnt/c` | `path_convert` | [dsh-wsl-path](https://github.com/173787247/dsh-wsl-path) |
| Windows clipboard | `wsl_clipboard` | [dsh-wsl-clipboard](https://github.com/173787247/dsh-wsl-clipboard) |
| Open a PR / docs URL in Windows | `win_open_url` | [dsh-wsl-browser](https://github.com/173787247/dsh-wsl-browser) |
| Agent forgets it is in WSL | (system prompt inject) | [dsh-wsl-env](https://github.com/173787247/dsh-wsl-env) |

**Daily** = table above + `win_launch` + `dsh-repeat-stop` + `dsh-tool-budget` + **`dsh-wsl-fetch`**.

Smoke: in a new session ask “run `net_doctor`” and “copy this path to the Windows clipboard”. Prefer model **`deepseek-flash`** for cloud; keep Agent Teams off for first smoke.

---

## Install sets (short list)

| Set | Includes | Who |
|-----|----------|-----|
| **Daily** | env, net, **fetch**, open, repeat-stop, tool-budget, clipboard, path, browser, launch | Most WSL + Windows-browser users |
| **GitHub day** | Daily + [github](https://github.com/173787247/dsh-wsl-github) + [cred](https://github.com/173787247/dsh-wsl-cred) + notify | Also need PR/Actions status and `git push` credential hints |
| **LLM** | env, net, **fetch**, hostsvc, docker, dns, clock, gpu, port, expose, tray, open, path, browser | Local Ollama / vLLM / Unsloth + connectivity |
| **Full** | Everything in [`install.sh`](./install.sh) — Daily + GitHub extras + doctors, plus read-only Windows host observation (perf, service, eventlog, registry, defender, power) | GPU/Docker/clock doctors, tray, portproxy, etc. |
| **Desktop** | uia, winshot, winctl, wininput — `KIT_SET=desktop` | Want the agent to read **and drive** the Windows desktop |

**Do not** start with Full — get Daily working, then add plugins for specific pains.

**Desktop is a separate set on purpose.** `dsh-wsl-wininput` types and clicks,
`dsh-wsl-winctl` moves and closes windows; `dsh-wsl-uia` and `dsh-wsl-winshot`
are the observation half of the same pair. That is a different power level from
reading counters and an event log, so `full` never pulls it in.

### Optional: GitHub day

GitHub from WSL is credentials + API + browser open + proxy — not one mega-plugin. After `KIT_SET=github`:

1. Create the App per [dsh-wsl-github](https://github.com/173787247/dsh-wsl-github#readme) (read-only Metadata / PRs / Actions; webhooks off)
2. Before start: `source "$HOME/.dsh/dsh-wsl-github.env"`
3. New session → `github_app_hint` / `github_repo_status`; **never** paste PEM / PAT into chat

---

## Node 24 + Windows proxy

```sh
export HTTP_PROXY=http://127.0.0.1:7890   # or Clash mixed port, e.g. 16006
export HTTPS_PROXY=http://127.0.0.1:7890
export NODE_USE_ENV_PROXY=1
# Prefer restart-dsh-web.sh so NO_PROXY stays loopback-only
```

Still failing → ask the agent to run `net_doctor`.

- **API works, `web_fetch` fails** → [dsh-wsl-fetch](https://github.com/173787247/dsh-wsl-fetch) (Daily already installs it).
- **Third-party Workers / Cloudflare 403 (1010) via Clash** → add a **DIRECT** rule for that host (plugin cannot override site WAF).

Local OpenAI-compatible backends on Windows: add [dsh-wsl-hostsvc](https://github.com/173787247/dsh-wsl-hostsvc), run `host_reach`, merge [`examples/local-llm-providers.settings.yaml`](./examples/local-llm-providers.settings.yaml).

---

## Troubleshooting

Connectivity, UI token 401, Ollama ctx, and fetch faults: **[docs/TROUBLESHOOTING.md](./docs/TROUBLESHOOTING.md)** (中文: [TROUBLESHOOTING.zh.md](./docs/TROUBLESHOOTING.zh.md)).

Order of play: `host_reach` → `net_doctor` → `dns_doctor` → `clock_doctor` → workspace/mnt → expose (LAN only).

---

## Maintaining this kit

Which file is generated and which is handwritten, what each of the thirty-two
scripts does and when to run it, and the invariants that keep twenty-six plugin
copies from drifting: **[docs/MAINTENANCE.zh.md](./docs/MAINTENANCE.zh.md)**.

---

## Full catalog (reference)

<details>
<summary>Expand all plugins</summary>

### Daily (`KIT_SET=daily`)

| Plugin | Role |
|--------|------|
| [dsh-wsl-env](https://github.com/173787247/dsh-wsl-env) | Inject WSL/Windows facts into the system prompt |
| [dsh-wsl-net](https://github.com/173787247/dsh-wsl-net) | `net_doctor` |
| [dsh-wsl-fetch](https://github.com/173787247/dsh-wsl-fetch) | Proxy-aware `web_fetch` (undici `ProxyAgent`) |
| [dsh-wsl-open](https://github.com/173787247/dsh-wsl-open) | Open Linux paths from chat on Windows |
| [dsh-repeat-stop](https://github.com/173787247/dsh-repeat-stop) | Hard-stop identical tool loops |
| [dsh-tool-budget](https://github.com/173787247/dsh-tool-budget) | Cap tool calls per session |
| [dsh-wsl-clipboard](https://github.com/173787247/dsh-wsl-clipboard) | `wsl_clipboard` |
| [dsh-wsl-path](https://github.com/173787247/dsh-wsl-path) | `path_convert` |
| [dsh-wsl-browser](https://github.com/173787247/dsh-wsl-browser) | `win_open_url` |
| [dsh-wsl-launch](https://github.com/173787247/dsh-wsl-launch) | `win_launch` (allowlisted) |

### GitHub add-ons

| Plugin | Role |
|--------|------|
| [dsh-wsl-github](https://github.com/173787247/dsh-wsl-github) | `github_app_hint` / `github_repo_status` |
| [dsh-wsl-cred](https://github.com/173787247/dsh-wsl-cred) | `cred_hint` (no secrets) |
| [dsh-wsl-notify](https://github.com/173787247/dsh-wsl-notify) | `win_notify` |

### Doctors / UI / tier 2

| Plugin | Role |
|--------|------|
| [dsh-wsl-gpu](https://github.com/173787247/dsh-wsl-gpu) | `gpu_doctor` |
| [dsh-wsl-port](https://github.com/173787247/dsh-wsl-port) | `port_doctor` |
| [dsh-wsl-distro](https://github.com/173787247/dsh-wsl-distro) | `distro_info` |
| [dsh-wsl-workspace](https://github.com/173787247/dsh-wsl-workspace) | `wsl_workspace` |
| [dsh-wsl-picker](https://github.com/173787247/dsh-wsl-picker) | `wsl_picker` |
| [dsh-wsl-tray](https://github.com/173787247/dsh-wsl-tray) | `wsl_tray` |
| [dsh-wsl-expose](https://github.com/173787247/dsh-wsl-expose) | `wsl_expose` |
| [dsh-wsl-hostsvc](https://github.com/173787247/dsh-wsl-hostsvc) | `host_reach` |
| [dsh-wsl-clock](https://github.com/173787247/dsh-wsl-clock) | `clock_doctor` |
| [dsh-wsl-dns](https://github.com/173787247/dsh-wsl-dns) | `dns_doctor` |
| [dsh-wsl-mnt](https://github.com/173787247/dsh-wsl-mnt) | `mnt_doctor` |
| [dsh-wsl-editor](https://github.com/173787247/dsh-wsl-editor) | `win_editor` |
| [dsh-wsl-shot](https://github.com/173787247/dsh-wsl-shot) | `win_shot` |
| [dsh-wsl-docker](https://github.com/173787247/dsh-wsl-docker) | `docker_doctor` |
| [dsh-wsl-ssh-agent](https://github.com/173787247/dsh-wsl-ssh-agent) | `ssh_agent_hint` |
| [dsh-wsl-encoding](https://github.com/173787247/dsh-wsl-encoding) | `encoding_doctor` |
| [dsh-wsl-wslconfig](https://github.com/173787247/dsh-wsl-wslconfig) | `wslconfig_hint` |
| [dsh-wsl-download](https://github.com/173787247/dsh-wsl-download) | `win_download` |

Related: [session-contract](https://github.com/173787247/session-contract). Awesome listing snippet: [`awesome-wsl-kit.md`](./awesome-wsl-kit.md).

**Awesome status (2026-09-24):** ~**35** Daily/tool plugins on awesome main (including jev / obsidian). The **22** Linux-optional plugins are in PRs [#5783](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/5783)–[#5790](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/5790) (CI green, awaiting merge). Queue: [`docs/AWESOME_QUEUE.zh.md`](./docs/AWESOME_QUEUE.zh.md). This **kit meta-repo is not** submitted to awesome — install via this repo / `install.sh`.

</details>

---

## Beyond the kit

Do not reopen work that already shipped (`fetch` 0.1.2, `obscura`, version floors, 401 health, `hostsvc` `apiReady`, `:3081` token relay). A new repo only for a new product. DingTalk does not get one.

**Plan (2026-09-24):** Keep Daily stable; ship new products as **optional Linux/local** plugins (Chinese homepage + `README.en.md`; read-only / double-gated by default). Full catalog + batch link → [`docs/OPTIONAL_PLUGINS.md`](./docs/OPTIONAL_PLUGINS.md) · `bash scripts/link-linux-plugins.sh`. Awesome queue → [`docs/AWESOME_QUEUE.zh.md`](./docs/AWESOME_QUEUE.zh.md).

| Track | Plan | Status |
|-------|------|--------|
| Feishu / WeCom / DingTalk / QQ / Slack / Discord / Telegram / Mattermost | Deepen [dsh-wsl-im](https://github.com/173787247/dsh-wsl-im); **not** in `install.sh`. | **0.3.8**; queue [`docs/ENHANCEMENT_QUEUE.zh.md`](./docs/ENHANCEMENT_QUEUE.zh.md) |
| Obsidian / Jev | [obsidian](https://github.com/173787247/dsh-wsl-obsidian) · [jev](https://github.com/173787247/dsh-wsl-jev); **not** in `install.sh`. | On awesome main; deepening |
| Local inference | ollama · llamacpp · vllm · vecmem | Repos open; see OPTIONAL_PLUGINS; deepening |
| Media / search / secrets / struct | media · search · secret · struct | Same |
| Read-only DevOps | git · tmux · compose · systemd · k8s · helm · terraform · rclone · db · glab | Deepening (not “repo-only”) |
| Desktop helpers | playwright · mail · cal · pkg | Deepening |
| Remote bridges | [remote-ssh](https://github.com/173787247/dsh-remote-ssh) · [mac-companion](https://github.com/173787247/dsh-mac-companion) · [device-bridge](https://github.com/173787247/dsh-device-bridge) | awesome [#5873](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/5873) |
| MCP / OpenClaw / Agent Teams | Upstream or separate runtimes | Out of kit |
| Thin UX | editor / shot / notify / picker | **Deepening** (ENHANCEMENT_QUEUE Wave M) |

## Security

- Plugins share your Harness permissions (files, network, Windows via PowerShell/`cmd`).
- `win_launch` is allowlisted; `cred_hint` / GitHub App never dump secrets into chat.
- `win_notify` blocks on a MessageBox — keep text short and secret-free.
- Keep `*.env` under `~/.dsh/` at `chmod 600`; never commit API keys.

## Topics

`deepseek-harness` · `dsh-plugin` · `wsl` · `windows` · `github-app`

## License

MIT — same as the individual plugins.
