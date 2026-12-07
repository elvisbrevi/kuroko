<p align="center"><img src="https://raw.githubusercontent.com/elvisbrevi/kuroko/main/site/public/assets/icon.png" width="120" height="120" alt=""></p>

<h1 align="center">Kuroko</h1>

<p align="center"><em>Personal Teams Assistant</em> · You on stage. Kuroko handles the rest.</p>

> **Formerly `personal-teams-assistant`.** From 0.18.0 the product is the crate `kuroko`, with the commands `kuroko` and `kuroko-host`; `pta` and `personal-teams-assistant` stay as aliases of them. Copies of 0.17.0 move to it with their own updater, keeping the profile, the credentials and the Microsoft session. To move an older copy by hand, run `cargo install kuroko --locked --force` (`--force` lets it take over the two old command names). See [the rename plan](docs/rename-kuroko.md).

<p align="center"><strong>Answers in Teams as you, and only with what you authorize.</strong><br>
<a href="https://kuroko.elvisbrevi.cl/">Website</a> · <a href="https://crates.io/crates/kuroko">crates.io</a> · <a href="docs/architecture.md">Architecture</a> · <a href="#security-and-privacy">Security</a> · <a href="desktop/skills/kuroko/SKILL.md">Agent skill</a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/elvisbrevi/kuroko/main/site/public/assets/app-overview-dark.jpg">
    <img src="https://raw.githubusercontent.com/elvisbrevi/kuroko/main/site/public/assets/app-overview-light.jpg" width="640" alt="Home: the assistant's face shows it is running in observation mode, with recent outcomes, setup and the status of each part.">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/elvisbrevi/kuroko/main/site/public/assets/app-phone-home-dark.jpg">
    <img src="https://raw.githubusercontent.com/elvisbrevi/kuroko/main/site/public/assets/app-phone-home-light.jpg" width="190" alt="The same Home on a phone, with the floating tab bar.">
  </picture>
</p>

<p align="center"><a href="https://kuroko.elvisbrevi.cl/#demo"><img src="https://raw.githubusercontent.com/elvisbrevi/kuroko/main/site/public/assets/demo-poster.jpg" width="640" alt="Watch the 24-second demo on the website: a test chat finds work no task records, then Messages, Activities, Workflows and the message style."></a><br>
<a href="https://kuroko.elvisbrevi.cl/#demo">▶ Watch Kuroko in 24 seconds</a></p>

A personal Microsoft Teams assistant written in Rust. It reads and answers **as you** (delegated Microsoft Graph OAuth, no bot) when someone writes to you directly, mentions you in a group or asks it in your personal chat. It answers only with evidence from sources you authorized for that conversation — files from Git repositories, URLs, Azure DevOps (activity and Wiki), your own Teams messages and other read-only tools — and writes with the language model you choose: Codex, Claude Code or OpenCode 2 through their installed CLIs, or the DeepSeek API, in a configurable fallback order. Code checks references, links and sensitive data; if an answer cites something that cannot be verified or contains sensitive data, it is not sent (in your personal chat you get a notice) and it stays visible in the Messages tab.

Ask it, for example, which work you did in the last two weeks that no task records: it compares your commits, pull requests, pipeline runs, releases, Wiki edits and (if you authorize them) your Teams messages with your Azure DevOps work items, and answers briefly with each unregistered piece of work, its verified link and the work items where it could go. Activities keeps daily lists of your existing Azure tasks, with verified links and hours, so questions about what you did can be answered concisely from the saved record. These activity operations do not create, link or change Azure tasks.

To-Do cards and work item details also offer **Implement**. Choose an enrolled machine, working directories, context and an installed Codex, Claude Code or OpenCode V2 agent, model and effort. HUs, backlog bugs and GitHub epics propose children for you to review and create; tasks (any task-category type) and ordinary GitHub issues implement the selected item. Every execution retains its real agent session, state and start/end times in SQLite, with app links where supported. Machines connect to your account's portal; Settings selects the single machine allowed to read and reply through Teams. See the [implementation workflow](desktop/skills/kuroko/references/tools-and-todo.md#implement-work-items-and-inspect-agent-sessions) for enrollment, permissions and supported session links.

The app and its answers to Teams follow the configured language, Spanish or English (`llm.language`); the CLI and audit log are in English. The interface is a web page: on your computer it opens in the system browser, and your web portal serves it on any other device. On phones the portal has a floating tab bar, follows the system's light or dark mode (or the one you choose in Settings › General) and installs on the home screen with its own icon.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/elvisbrevi/kuroko/main/site/public/assets/app-chat-dark.jpg">
    <img src="https://raw.githubusercontent.com/elvisbrevi/kuroko/main/site/public/assets/app-chat-light.jpg" width="640" alt="Test chat: a review of the work done in the last two weeks that no task records, with the user story each piece could go under.">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/elvisbrevi/kuroko/main/site/public/assets/app-phone-activities-dark.jpg">
    <img src="https://raw.githubusercontent.com/elvisbrevi/kuroko/main/site/public/assets/app-phone-activities-light.jpg" width="190" alt="Activities on a phone: review a day, the hours registered against the daily target and the activities that need your input.">
  </picture>
</p>

Activities can save the user's existing Azure tasks on a daily or interval schedule. These snapshots are read-only: they never create or modify work items. Only the separate, explicitly confirmed implementation flow creates reviewed children.

## Installation

One package, `kuroko`, installs everything: the host `kuroko-host` with its web interface, the `kuroko` CLI and the agent skill built into it (`personal-teams-assistant` and `pta` are the same programs under their former names). It is the same build on macOS, Windows and Linux, with no window, tray or GTK/WebKit packages: launching `kuroko-host` starts the host and opens its interface in the system browser.

### One command, no Rust

To add a computer to your account, copy the command from your portal (Settings › Machines › **Connect this computer**) and run it on that computer. It looks like this, with your portal's address:

```sh
# macOS and Linux
curl --proto '=https' --tlsv1.2 -fsSL https://github.com/elvisbrevi/kuroko/releases/latest/download/install.sh | sh -s -- --origin https://your-portal.example
```

```powershell
# Windows (PowerShell, no administrator rights)
Invoke-RestMethod -UseBasicParsing https://github.com/elvisbrevi/kuroko/releases/latest/download/install.ps1 -OutFile "$env:TEMP\kuroko-install.ps1"; powershell -NoProfile -ExecutionPolicy Bypass -File "$env:TEMP\kuroko-install.ps1" -Origin https://your-portal.example
```

The script downloads the release's prebuilt archive for this computer, checks it against its published SHA-256 (and its build provenance when the GitHub CLI is signed in) before running anything, installs the binaries for your user (`~/.local/share/kuroko/bin`, or `%LOCALAPPDATA%\Programs\kuroko\bin`; an earlier installation in `personal-teams-assistant` is upgraded where it is), puts `kuroko` on the path of new terminals, starts the host at login (`kuroko service install`) and opens your portal's sign-in page, where you check the code and choose **Trust this machine**. The command holds no secret; trust grants no directories, Teams responsibility or assistant start. An existing profile is kept as it is, and running the command again repairs or upgrades the same installation. Such an installation also updates from the application (`kuroko update`, Settings › Advanced › Updates), which downloads the newer release's archive for that computer and checks its SHA-256; add `--unattended-updates` (`-UnattendedUpdates`), or later `kuroko update unattended on --confirmed`, to let that computer install new releases by itself when nothing would be interrupted (off by default, per computer, never synchronized). Without `--origin` it only installs. Add `--integrations` (`-Integrations`) to also install the skill and register `kuroko mcp` with Claude Code or Codex; otherwise it prints those commands. `--uninstall` (`-Uninstall`) removes the service, the binaries and the path entry and keeps the profile. If the computer already has a Cargo installation, the script stops and says how to switch. Details in the [architecture](docs/architecture.md#one-command-installation).

### With Cargo

```sh
cargo binstall kuroko                             # prebuilt on macOS, Windows and Linux
cargo install kuroko --locked                     # from crates.io, compiled here
cargo install --path . --locked                   # from this checkout
```

[`cargo binstall`](https://github.com/cargo-bins/cargo-binstall) downloads the archive attached to the GitHub release instead of compiling, which takes seconds instead of minutes. Each archive has a `.sha256` and GitHub build provenance (`gh attestation verify FILE --repo elvisbrevi/kuroko`). The binaries are not signed by Apple: one downloaded with a browser needs `xattr -d com.apple.quarantine` on macOS. The in-app update compiles from crates.io for an installation made with `cargo install`, runs `cargo binstall` again for one made with it, and downloads the release archive for one made with the install command.

If an older package of this product is installed with Cargo (`personal-teams-assistant`, or `personal-teams-desktop` 0.4.0 and earlier), it owns `pta` and Cargo does not overwrite another package's binary: replace it with `--force`, or uninstall it first. Your profile, credentials and account are kept.

```sh
cargo install kuroko --locked --force
kuroko status
```

Requirements: Rust (version pinned in `rust-toolchain.toml`, with a C compiler and linker to compile), Git and `~/.cargo/bin` in `PATH`. To receive Teams messages you also need a stable HTTPS URL that reaches the local port (e.g. `cloudflared` with a token) and the computer on.

On a server, install it the same way, run the host in the foreground and operate it with `kuroko` or the portal:

```sh
kuroko-host --start    # foreground; `--start` starts the assistant; fits a systemd service
```

Its credentials are stored with `kuroko credentials set` in private profile files or come from `NAME`/`NAME_FILE` variables. The Microsoft login is completed from any device with `kuroko auth microsoft finish --redirect 'URL'`. Details in the [architecture](docs/architecture.md#headless-host). Never keep two instances of the same account active.

Each assistant account can also keep **stored variables** (a name, a description and an encrypted value) for its own use: add, edit, reveal, copy and delete them in Settings > Credentials > Variables (reveal and copy are human-only) or with `kuroko variables create NAME --description TEXT` / `kuroko variables update ID --expected-version N` (value on a protected stdin pipe), and let an agent discover them by name and description without ever seeing a value (`kuroko variables list|search`, MCP `variable_*`). A computer signed in to the account keeps a metadata-only copy of the catalog in step with the coordinator (`kuroko variables sync|status`, Synchronize now in the GUI); values are never copied. Operators back up and rotate their keys with `kuroko variables key backup|restore|rotate`; see the [architecture](docs/architecture.md#account-variables) and the [skill reference](desktop/skills/kuroko/references/variables.md).

The account's **configuration** (preferences, model choices, sources with their audiences, contexts, questions and verified notes) also follows the account: a freshly installed computer that signs in restores it, and `kuroko account status|sync` shows which revision is loaded. Folders, credentials, sign-ins and tunnels stay on each computer, restoring starts nothing, and new sources still start disabled.

GUI and CLI share the same profile, Keychain/Credential Manager credentials and service. Reinstalling does not ask for credentials again: the `dev.personalteams.assistant` profile, the data directory and the connected Microsoft account are kept.

### Web and phone access

This is self-hosted software, not a shared hosted service. Installing the crate gives you your own local installation. Configure your own Microsoft application, provider credentials and, for web access, your own domain, Cloudflare account, Access GitHub OAuth app, tunnel and always-on machine. No maintainer infrastructure, credentials or remote machine is included or selected by default. The maintainer's private portal is not a public login service.

Each portal accepts only its locally configured GitHub owner (`owner_github_id`), verified through that installation's Cloudflare Access provider. Associate the owner's verified identity locally with `kuroko web users bind USER`; `--current-profile` preserves the existing desktop profile and Microsoft session. Legacy additional profiles are retained, but other identities cannot use the portal or its execution machines.

To connect another computer you own, enter your portal's HTTPS address on that computer (the sign-in screen the app shows at start, or Sign in in the sidebar; or `kuroko auth machine login URL`), sign in in the browser and choose Trust this machine once; the computer then finishes connecting with its own revocable credential. Alternatively, authorize its machine ID locally on your coordinator with `kuroko web machines authorize MACHINE_ID --output PRIVATE_FILE`, transfer that private file securely and feed it to `kuroko tools call machine_connect` on the intended machine's stdin within ten minutes. Both are single-use and tied to that machine and installation; a GitHub token cannot enroll a machine. See the [web setup guide](desktop/skills/kuroko/references/web-access.md) and [security policy](SECURITY.md).

### Security and privacy

- **Private web access.** Each portal admits its configured GitHub owner through that installation's Cloudflare Access provider. Signed identity assertions, expiring and revocable sessions, protected cookies, and Origin/CSRF checks guard browser operations.
- **Machines you approve.** A new machine needs your explicit approval: Trust this machine after signing in, or local authorization on your coordinator. Each sign-in request and pairing file expires in ten minutes, works once and is bound to that machine, installation and account version; signing into the portal alone never adds a machine. Older hosts cannot fall back to GitHub-token enrollment.
- **Credentials under your control.** Use the platform credential store or private profile files on Linux. Stored Microsoft OAuth tokens use AES-256-GCM-SIV encryption. Keep credentials and deployment records outside the public repository.
- **Sources and model boundaries.** New sources start disabled, without audiences or external processing. Code enforces audiences, paths and URLs; model decisions grant no access. Answer generation runs without tools, and configured redaction masks known secrets and sensitive patterns before model processing.
- **Controlled actions.** Daily activity records are read-only. Separate work-item creation workflows require your confirmation. Teams sends are never automatically retried; uncertain results need review.
- **Checks before delivery.** Required CI scans source/history for secrets and dependencies against RustSec and GitHub advisories. GitHub push protection and Dependabot complement the checks, with scheduled weekly audits.

Operators configure their own Cloudflare Access/Tunnel, HTTPS and edge HSTS, SSH keys and host firewall. The app sends hostname-only HSTS on HTTPS origin responses. Installing the crate does not provision or harden a server.

Profiles share the trusted operator's OS account. Selected coding directories and provider permissions are not OS isolation for untrusted code. The [security policy](SECURITY.md) documents these limits, upstream dependency notices and private vulnerability reporting; the [web setup guide](desktop/skills/kuroko/references/web-access.md) covers deployment.

### Update

Versions 0.7.25 to 0.7.27 give the app a new look: a «sticker sheet» with ink
outlines, one color per section and the assistant's face, which shows its state on
Home (awake while it runs, reading aside while it observes, asleep when stopped).
Home leads with outcome tiles that open Messages filtered; on phones the sections
sit in a floating tab bar. Settings › General › Appearance chooses Light, Dark or
the system's mode on each device. The web portal now has an icon and a web app
manifest: on an iPhone, remove the home-screen shortcut and add it again from
Safari to get the new icon. Nothing changes in the assistant's behavior,
configuration or CLI.

Version 0.10.48 lets each device choose its look in Settings › General ›
Appearance: three styles (Stickers, the default; Soft; Minimalist) and ten color
palettes (Paper, Catppuccin, Monokai, Dracula, Nord, Solarized, Gruvbox, Tokyo
Night, Rosé Pine and Graphite), each in light and dark. It also shortens several
Settings explanations and folds rarely changed fields under Advanced.

Version 0.10.49 puts things where they are used: Home's status shows what needs
attention and folds the rest into one line; Agent history and the work item guides
with the agent instructions open from To-Do, whose list grows with «Show more»;
Settings has a Machines category with the one list of machines; Cloud storage keeps
the next step in sight and folds its maintenance; and the public URL panel folds
once it is configured.

Version 0.7.13 answers status rounds from the work item itself: an HU named in
the question is read even after it was handed over (its state, since when and
who holds it now, its tasks, linked code and comments), and your own recent Wiki
pages, such as a production deployment plan, give commitments and blockers. A
withheld or observed answer can now be improved with your context and sent by
hand from the Messages tab or with `kuroko answer refine|send`. Version 0.7.14 also
recognizes «PAP» deployment pages and keeps their installation date and pending
production items in the answer, describes a named HU only when you took part in
it, never looks back more than five weeks, and adds the work recorded in the
Activities section, by day, to status answers and activity reviews.

Version 0.7.15 drops the «Fuentes» and «Páginas consultadas» sections: each work
item, pull request, pipeline, stage or Wiki page is linked on the words of the
answer that name it («[#41477 — PR Pipeline Template](…)», «[PR !7348](…)»),
and a pull request named in a status question is read so it can be linked. The
full list of cited references and Wiki pages read stays in the message history
(Messages tab and `kuroko audit show`).

Questions replace Cases in Knowledge. Add a question and choose its sources; the assistant recognizes equivalent requests by meaning while preserving the requested dates. The initial question is “What did you do today?”, using the activity record. Unknown messages remain unanswered for review, with an action to associate them to an existing question or create a new one with sources. Good and bad ratings guide future answers to the same question, using fresh evidence. Sources can also contain exact public URLs or selected authenticated Azure DevOps Wiki page URLs. See [Questions and evaluations](docs/questions.md).

Version 0.7.23 adds an MCP server for agents: `kuroko mcp` exposes every operation of
the app — messages, answers, sources, contexts, questions, notes, people, ratings and
activity registration — to Claude Code, Codex or any MCP client (`kuroko mcp config`
prints how to add it). Sending to Teams, writing to Azure DevOps, authorizing sources
and changing the mode need your confirmation, asked by the client itself when it
supports it.

Version 0.7.22 lets the assistant improve from what you approve. In Messages,
rate an answer (good or needs work, with a comment), keep a good one as an example
for similar requests (it guides structure and tone, never facts), or save it as a
verified note. Knowledge › People says how you address each person; the assistant
follows it only when answering them. Agents can do the same with `kuroko answer
feedback` and `kuroko people`.

Version 0.7.21 makes the kinds of request configurable. In Knowledge › Cases (or
`kuroko cases`), each built-in case — every answer, status round, what you did,
activity review, documentation, request for you, informational message — shows how
the model recognizes it and how it is answered; you can change those texts, add
words that identify it, choose the sources it reads or turn it off. The rules on
evidence, links and sensitive data stay. A context with a description is now also
recognized by meaning.

Version 0.7.20 adds a knowledge index. A whole repository can be a source of its
own, with its description: each answer reads the sections that best match the
request. Verified notes (Knowledge › Notes, `kuroko notes`) are searched the same way,
and contexts such as «billing» group the sources, keywords and instructions of one
subject: a request that names it reads that context's sources. Search is full-text
(SQLite FTS5), and also by meaning with an optional embeddings endpoint (Settings ›
Advanced › Semantic search).

Version 0.7.19 makes the activity record a source of its own: in Knowledge,
**Add activity record** lists what you approved in Activities as a source you
enable, authorize for chosen chats and pick on its own when answering a message.
Answers about what you did, status rounds and activity reviews read it from that
source (maps without one keep reading it through Azure DevOps activity). The
Azure DevOps catalog (organizations, projects and your author email) can now live
in the map itself (`catalog`), so no knowledge repository is required.

Version 0.7.18 lets you answer what the assistant left unanswered: an informational
message or a request for you shows **Generate answer** in Messages. The assistant
writes your reply from the conversation (and the sources you choose, or those of
the chat); then you can add context and **Regenerate answer**, or **Send answer**
once. Any held answer can use chosen sources too (`kuroko answer refine RESOURCE
--source ID`).

Version 0.7.17 answers «¿qué hice ayer?», «del 5 al 9 de octubre» or "what did I
do last week?" from the work you approved in Activities: a short day-by-day reply
with each task, its HU and hours. Activities adds a History view of that record,
grouped by day between two dates (`kuroko activity history FROM..TO`). On phones the
page no longer scrolls sideways or bounces, Settings sections are a grid instead
of a sideways strip, controls are at least 44 px and the colors were retuned for
contrast in both themes.

Version 0.7.16 reorganizes the GUI around daily work: Home, Messages and
Activities first, then Knowledge and Test chat, with Settings at the bottom and
split into categories (General, Microsoft Teams, Language models, Activity
registration, Credentials, Advanced). Home's status rows open the setting each one
depends on, Messages can be searched, fields that do not apply stay hidden, and
the interface meets WCAG 2.2 AA contrast. Nothing changes in the assistant's
behavior, configuration or CLI.

Version 0.7.12 reviews explicitly mentioned activity even when its artifacts have
a different date. Such work stays pending until you explain why it belongs to the
selected day, through the GUI or `date_attribution` in the CLI. Existing task links
and saved decisions still prevent duplicate registration. For Chilean work days on
a server, select `America/Santiago` instead of the server's local time zone.

Version 0.7.0 replaces the web portal's password login with Cloudflare Access
and a dedicated GitHub OAuth App. Before updating a password-based portal,
prepare Access using the [migration guide](desktop/skills/kuroko/references/web-access.md),
update the host and CLI together, then associate existing users with their
verified GitHub identities.
The host, CLI, Microsoft session and existing profiles are preserved.

```sh
cargo install kuroko --locked --force
kuroko status
```

Cargo runs nothing after installing, so the previous version keeps running until the new one is first used. The first `kuroko` command (any; `kuroko status` will do) or launching `kuroko-host` detects that the installed binary changed, stops the previous host (assistant and tunnel) and, if the assistant was running, asks on the terminal whether to keep it running with the new version. Without an interactive terminal (`--non-interactive`, `--json`, systemd) it keeps the previous state.

From 0.6.1 on, a profile saved by the app no longer has the `[jev]` section that older versions require: do not go back to an older version with the same profile.

## Quick use

```sh
kuroko-host                       # starts the host and opens the GUI in the browser (or kuroko app open)
kuroko help                       # every command, with its description
kuroko status                     # running? host, assistant, mode, Teams and models
kuroko start                      # starts the assistant
kuroko stop                       # stops it
kuroko auth microsoft login       # OAuth PKCE with the system browser
kuroko auth microsoft finish --wait  # waits for you to finish the consent
kuroko mode active                # turns real sends on after reviewing the proposals
kuroko test simulate <<< '{"session":"demo","text":"What work did I do that is not registered?","sources":["azure-devops-status","azure-devops-wikis"]}'
kuroko activity status            # scheduled/manual activity process
kuroko activity run               # review today's work with the saved settings
kuroko activity pending           # activities needing context or an HU
kuroko activity history 2026-10-08   # completed tasks and process outcomes by day
kuroko activity history 2026-10-01..2026-10-15   # the activities of every day in a range
```

`kuroko help` (or `kuroko`, `kuroko --help`) lists every command with its description; `--json` returns the full result as JSON. `kuroko skill show` gives the operating manual for agents.

## Minimal setup

1. Credentials (on stdin, never as an argument): `DEEPSEEK_API_KEY` if you use DeepSeek and the ones your sources reference, e.g. `kuroko credentials set DEEPSEEK_API_KEY < file`. `GRAPH_WEBHOOK_SECRET` and `STATE_ENCRYPTION_KEY` are generated.
2. Language models: in the GUI (Settings → Language models) add and order models from Codex, Claude Code, OpenCode 2 and DeepSeek (providers may repeat, up to 16 entries), with their model and effort. Codex, Claude and OpenCode use the installed CLI (`codex`, `claude`, `opencode` version 2) with its own login. Default: Codex `gpt-6.1-sol` (medium) → Claude `claude-opus-5-5` (medium) → DeepSeek `deepseek-flash` (maximum). Every call starts with the first and moves to the next only if it fails (e.g. out of credits). From the CLI: `kuroko llm providers` and `kuroko config set llm.chain JSON`.
3. An Entra registration with the *Mobile and desktop* platform (`http://localhost`) and the delegated permissions `User.Read`, `Chat.Read`, `ChatMessage.Send`, `offline_access`. Set `graph.tenant_id` and `graph.client_id`.
4. Public URL (`server.public_url`) and tunnel: `kuroko tunnel configure token|file PATH|external`.
5. Knowledge: add repositories (`kuroko repos add`, or GitHub with `kuroko auth github login`), register sources with `kuroko sources add` (they start disabled and without audiences) and authorize them per conversation with `kuroko sources audience`.

## Documentation

- Project site: [kuroko.elvisbrevi.cl](https://kuroko.elvisbrevi.cl/) (`teams-assistant.elvisbrevi.cl` redirects to it), HTML and CSS in [`site/`](site/) published as a Cloudflare Worker.
- [Security policy](SECURITY.md): access boundaries, deployment responsibilities, upstream notices and private vulnerability reporting.
- [Private portal](docs/private-deployment.md): running it on macOS and verifying a deployment.
- [Architecture](docs/architecture.md): components, pipeline, data, security, CLI contract, change recipes, decisions and known limits.
- [Operating skill](desktop/skills/kuroko/SKILL.md) and [guide for agents](AGENTS.md).
- [Activity registration](desktop/skills/kuroko/references/activity-registration.md): scheduling, required task fields, calls, clarification and CLI commands.

## License

MIT.
