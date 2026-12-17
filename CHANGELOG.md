# Changelog

All notable changes to Firepit. Format roughly follows [Keep a Changelog].
Versioning follows SemVer; pre-1.0 minor bumps may include breaking changes.

## [Unreleased]

### Changed

- **.NET 11.** Every project targets `net11.0` and `global.json` pins the
  11.0.1xx SDK; CachyOS no longer ships the .NET 10 runtime.
  Microsoft.Data.Sqlite moves to 11.0.1 (SQLitePCLRaw 3.0.5, so the 2.1.12
  override is gone), Serilog to 4.4.2 with its logging bridge at 11.0.1.
  Microsoft.Extensions.Logging.Abstractions comes with the framework now and
  is no longer referenced. The install script clears a failed unit before
  restarting it, so an update after a crash loop starts the service.
- **The plugin is called `firepit`** (`mods/firepit`), no longer
  `firepit-commands`: it carries skills now as well as the commands, inbox
  and artifacts. Reinstall it as `firepit@firepit`; trust and inbox modes are
  asked for again once.
- **main is Linux-first.** v0.30.0 is the last Windows release; the WPF
  shell, the WebView2 terminal and the Inno installer stay on the
  `windows-legacy` branch. CI runs on ubuntu-latest, and the decision record
  is `docs/LINUX.md`: Claude Code desktop as the UI, Firepit as the platform
  behind it.
- **The docs describe the platform.** README, SPEC, `docs/ARCHITECTURE.md`
  and CLAUDE.md are rewritten for firepitd, the bridge and the mod; the V1
  roadmap and design notes stay on `windows-legacy`.
- **What every session is told matches what it gets.** The MCP server
  instructions, the tool descriptions, the `CLAUDE.md` artifacts section and
  the `.firepit/config.json` scaffold no longer describe tabs, a paperclip
  pane or Windows options. They describe the Firepit panel, inline output in
  the chat, groups and descriptions. Without a shell the tab tools and the
  sessions resource are left out of the lists.
- **`/release` cuts a Linux release**: both versions, the changelog
  section, the tag, a GitHub release with those notes, and the service
  reinstalled here.
- **The libraries build and pass on Linux.** Core, Adapters, Knowledge,
  Process and the MCP host target plain `net10.0`; 512 tests pass, four facts
  about Windows behaviour run only there.
- **Data follows XDG off Windows**: settings in `~/.config/firepit`, state,
  logs and indexes in `~/.local/share/firepit`, sockets in
  `$XDG_RUNTIME_DIR/firepit`. Windows paths are unchanged.

### Removed

- **Firepit's artifact list is retired.** Claude Code shows files itself: a
  session sends a file into the conversation or publishes a report as a
  Claude artifact, and Firepit's server instructions now teach exactly that.
  Gone with it: `firepit_artifact_add`, `_list` and `_remove`, the
  *Artifacts* section of the panel and its viewer, `/fire artifacts`, the
  `CLAUDE.md` section *Firepit artifacts* (blueprint manifest v4 drops it
  from existing blueprints), `Firepit.Core.Artifacts`, the Markdig
  dependency it needed, and the viewer fixtures. A pin list is kept in the
  central project for reference.

- **The Windows shell left `main`**: `src/Firepit` (WPF), `src/Firepit.Web`
  (WebView2 and xterm.js), the Inno installer, `run.ps1`, the icon script and
  `/run`. All of it is on `windows-legacy`.

### Fixed

- **Every project sharing a knowledge base gets its pinned digest.** A
  project whose `.firepit/knowledge` points at another project's base became
  an alias of that scope, and only the owner's `knowledge-pinned.md` was
  ever written. The member's CLAUDE.md imports its own, so its sessions
  loaded the empty seed. The scope now writes the digest of every member,
  on each index pass, when a member joins, and in the integrity check's
  repair.
- **The bar's wrapped rows no longer overlap on desktop** (plugin 0.7.2,
  0.7.3). It spaced by text cells, and desktop's buttons are taller than one;
  it now spaces by step names, which each surface sizes for itself. A group
  wider than the bar wraps inside itself instead of squeezing its buttons
  into each other (voxcade's six Run buttons). Group labels are
  dim, the inbox stays the one primary button, *Review commands* is marked
  in the warning color. The terminal keeps its spacing.
- **`firepit_add_command` no longer wipes a config it cannot read.** A
  command of type `claude-prompt` made the whole `.firepit/config.json`
  unreadable to Firepit (the enum knew only `ClaudePrompt`), so
  `firepit_list_commands` came back empty and `firepit_add_command` wrote
  its one new command over the user's file, id and comments gone. 19
  projects had such a config; voxcade lost ten commands. Types now read in
  any spelling (`shell`, `Shell`, `claude-prompt`, `ClaudePrompt`, `url`) and
  are written as the docs spell them; a config that does not read is never
  written over: the command tools stop and say why, and the settings
  migration leaves it alone. Saved configs end with a newline.
- **The plugin reads command types in any spelling** (0.7.1). Configs
  written by the Windows shell say `"Shell"`, and the bar skipped those
  commands.
- **The integrity check counts only real imports.** It treated a fragment's
  file name anywhere in `CLAUDE.md` as an import, so the central project's
  layout table made a private repository look like it imported the public
  policy (and a public one that merely named the private file would have
  got an error).

- **A fresh install gets its central project.** Only the WPF shell's
  first-run prompt created `<projects root>/.firepit`, so on Linux nothing
  did, and a new machine had no global knowledge base, shared fragments or
  blueprints. firepitd now seeds it at start when it is missing and the
  projects root exists, file by file and never over an existing one. The
  seeded files describe the platform instead of tabs, quick links and a
  Fishbowl recipe, and the MCP server goes into `.mcp.json`, which Claude
  Code reads, instead of `.claude/settings.json`, which it does not. The
  seeded shared fragment no longer calls Firepit a shell.
- **Changing one command through the tools no longer strips the others.**
  `firepit_add_command` and `firepit_remove_command` rewrite
  `.firepit/config.json`, and the rewrite dropped `description` and `bar`
  from every command, since the model did not know them. It does now, and
  `add_command` takes both. It also passes `group` and `keepOpenOnError`
  through, which it listed but ignored.
- **Commands are unique by group and name.** "Build debug" and "Run debug"
  are two commands: adding one no longer replaces the other, and removing a
  name two groups share asks for the group.

- **Knowledge pointers written on Windows resolve everywhere.** 21 of 22
  pointer files say `..\..\.firepit\projects\…`; on Linux a backslash is a
  filename character, so every redirected scope pointed at one oddly named
  directory. Either separator is read now; Firepit already writes `/`.
- **Vector search loads on Linux and macOS.** The sqlite-vec file was looked
  up as `vec0.dll` everywhere, so search fell back to full-text alone without
  a word. It is `vec0.so` / `vec0.dylib` there, found under the portable RID
  even when a distro-built runtime reports its own (`arch-x64`).
- **Paths compare case-sensitively where the file system does.** Project
  paths, document paths, job keys and the shell-command trust ledger compared
  case-insensitively everywhere; on Linux `/x/Foo` and `/x/foo` are two
  projects, and they shared trust.
- **A finished pseudo-terminal is the end of the stream, not an error.** On
  Linux reading a PTY whose child exited fails with EIO; that surfaced as an
  exception on dispose.
- **Artifacts pinned on Windows still resolve.** A relative `docs\report.md`
  means `docs/report.md`; an absolute `D:\…` shows as missing instead of being
  glued under the project root.
- **Job names make portable folder names** on every OS, not only on Windows.

### Added

- **Skills for how Firepit projects are run**, in the plugin:
  `firepit:setup` (setting a project up or migrating it: blueprint,
  `.mcp.json`, `CLAUDE.md`, `.gitignore`, knowledge placement, Windows
  leftovers), `firepit:commands` (naming, groups, inline output, servers,
  trust, the Linux patterns), `firepit:messages` (when and how to message
  another project, handling and completing, never forwarding) and
  `firepit:knowledge` (search first, what to save, scope, pinning, public
  repositories). The server instructions point every session at them; a test
  holds their tool names to the real catalogue.
- **Every project in the start menu.** firepitd keeps a *Projects* submenu
  with one entry per project, found by KRunner too. An entry opens the
  project in the Claude desktop app: the most recent session in its folder,
  or a new session there. The same from inside a session: `/fire open
  vectorizer` in the mod, `firepit_open_project` for Claude (a unique prefix
  of the name is enough). The entries follow the project list on every
  rescan; only the default instance writes them.
- **Project commands in Claude Code**: the `firepit` mod
  (`mods/firepit`) puts the commands from `.firepit/config.json`
  into a button bar above the prompt (`Git:` status repo), a panel with
  descriptions, logs and output, and `/fire`. Long-running commands run as
  systemd user units, windowed ones in Konsole; shell commands wait for
  trust. The repository is a plugin marketplace pointing at the folder, so
  the installed mod is read from the working copy.
- **The inbox and the artifacts in Claude Code**, in the same mod. Pending
  messages show as *Inbox 3* in the bar and in the panel, each with its
  sender and age; a message opens in a viewer with *Hand to Claude* and
  *Done*. What arrives while a session is open is handed over once the
  session is idle, as the Firepit shell did: *tell* (the default) has Claude
  summarise and wait for a go, *act* has it do the work and report back,
  *off* only shows it. The choice is per project. Pinned artifacts list
  newest first; markdown and text open in the viewer, everything else in its
  own program, *folder* selects the file in Dolphin, and dead links say so.
  *Done* and *unpin* go through Firepit's MCP tools. The panel is now
  *Firepit*; `/fire inbox` and `/fire artifacts` list both in the chat.
- **Commands carry a `description` and a `bar` flag**; a group plus a short
  name reads as a phrase (*Git status*). Old `quickLinks` show as a `Links`
  group.
- **`firepitd`, Firepit as a user service.** The workspace and its MCP host
  run under systemd (`firepit.service`, `firepit@<name>.service` for a named
  instance) and serve every Claude Code session on the machine. A lock in the
  runtime directory keeps it to one per instance; SIGTERM shuts it down
  cleanly; every half minute it rescans the projects root, so a fresh clone
  shows up without a restart. Logs go to `~/.local/share/firepit/logs` and
  the journal.
- **The MCP host listens on a Unix socket off Windows**:
  `$XDG_RUNTIME_DIR/firepit/mcp.sock`, mode 0600 in a 0700 directory.
- **The bridge places a session by its folder.** `firepit-mcp` sends its
  working directory in the context frame; when no `FIREPIT_PROJECT_NAME` is
  set — Claude Code desktop sets none — the host resolves the project from
  it. A daemon that is not running yet is started once through systemd.
- **`scripts/install-linux.sh`** installs or updates everything under `$HOME`:
  the daemon in `~/.local/opt/firepit`, `firepit-mcp` as a .NET global tool
  (`~/.dotnet/tools` is on the PATH desktop apps get; `~/.local/bin` is not),
  the systemd units.
- **Firepit runs without its window.** `Firepit.Workspace` holds everything
  the MCP tools need — projects, knowledge, inbox, commands, artifacts,
  blueprints, integrity, rename, scheduled jobs — lifted out of the WPF
  `MainWindow` it used to live in. Calls are serialised by a gate instead of
  the UI thread; tab tools answer that no shell is running instead of
  failing. A session's working directory now finds its project, for clients
  like Claude Code desktop that do not export a project name.
- **`${cred:…}` on Linux** resolves from the Secret Service (KWallet,
  GNOME Keyring) through `secret-tool`, under `service=firepit target=<target>`.

## [0.30.0] — 2026-10-10

### Added

- **Copy all in the artifact viewer.** For markdown and text, a button at the
  bottom puts the whole file on the clipboard — the source as written, not the
  rendered page, since what it gets pasted into is usually an agent or an
  editor. It says "Copied" for a moment so the click is visibly done, and
  "Copy failed" when another program is holding the clipboard. Images do not
  get the button.

### Changed

- **One artifact viewer at a time, and it goes with its tab.** Clicking a
  second artifact shows it in the viewer that is already open instead of
  stacking another window on top; the window keeps its size and place.
  Switching tabs closes it — the pane it was opened from has just changed to
  another project's artifacts, and a window left behind from the previous one
  reads as belonging to the new one.

## [0.29.1] — 2026-10-06

### Fixed

- **The About dialog stopped opening after Windows Terminal updated.** Its
  tagline was set in Cascadia Code italic. Windows ships Cascadia Code without
  an italic, so that face came from Windows Terminal's Store package — and the
  Store replaces that package while Firepit is running. DirectWrite keeps the
  font paths it saw at startup, so the first italic drawn after a Terminal
  update failed with "Unable to find the specified file" in the middle of
  layout, and clicking the flame did nothing. The tagline is upright now; it
  was the only italic in Firepit.

## [0.29.0] — 2026-10-06

### Added

- **Three fixture projects to look at Firepit with**, under
  `tests/fixtures/projects`. Point a named instance's project root there and it
  discovers them like any others: one with a markdown report, a long text log
  and an image; one empty, which is the only way to see the artifact pane's
  empty state twice; one holding the failures — an artifact whose file was
  deleted, and an archive the viewer refuses so the click falls through to the
  system handler.

  They exist so a candidate build can be checked against something that is not
  a real repository. Pointing the dev instance at `D:\repos` worked, but it put
  a second agent in a working tree that was already in use, and the two looked
  identical from the inside.

  Opening a fixture starts PowerShell, not an agent — each one's
  `.firepit/config.json` overrides the agent command. Looking at the interface
  should not cost a session.

### Fixed

- **Knowledge search died everywhere when a temp cleaner ran** (#17). The
  single-file exe extracts its natives to `%TEMP%\.net\Firepit\<hash>\`, and
  SQLite loads the sqlite-vec extension per connection and frees it again —
  so between two searches `vec0.dll` was the one file there nobody held open.
  Storage Sense deleted it, and from then on every search in every project
  failed with "The specified module could not be found" until Firepit was
  restarted. Now the extension is copied out of `%TEMP%` into
  `%LOCALAPPDATA%\Firepit\native\` at startup, loaded from there, and held
  for the life of the process, which is what stops Windows deleting it. A
  load that fails anyway looks for the file again and retries once.

  If it still cannot be loaded, search answers from full-text alone, says it
  is degraded and why, instead of failing outright. Four things that made the
  failure worse are fixed with it:
  - The integrity check called a missing extension "index unreadable" and
    recommended `repair=true`. It now names the runtime, says a repair cannot
    help and suggests a restart — and withholds every repair while the
    extension is missing, since each of them needs it.
  - That repair deleted the index first and rebuilt it after; when the
    rebuild failed, the index was a 0-byte file. A rebuild now goes into a
    scratch file and replaces the old index only once it is complete.
  - A search in which every base failed reported `degraded: false`. Any base
    that could not be searched now makes the result degraded, and when none
    could be searched at all the tool answers `ok: false` rather than an
    empty list that reads as "nothing known".
  - The degraded note always blamed the embedding model. It now gives the
    actual reason.

- **The viewer's close button did not fit its caption row.** The row is laid
  out at 32px, but the button sizes itself from `DialogCaptionPixelHeight`,
  which scales with the UI font — so above the default size the button was
  taller than the row and the X sat off-centre. Seven other windows reconcile
  the two in their constructor; the viewer, being new, was the one that did
  not. The window chrome's caption height goes with it, or the draggable strip
  stops matching the bar.

- **The viewer used Chromium's default scrollbars.** They were the one element
  in that window announcing it is a browser. Now the same slim bar the rest of
  Firepit uses, with a code block's track following the block's own darker
  ground instead of framing it.

- **A maximised viewer left a dead strip down its right.** The document is
  capped at 60rem for line length, but capping without centring pushed
  everything to the left edge of a wide window, which reads as a layout fault
  rather than a decision.

- **Inbox delivery typed into a half-written prompt.** Auto-delivery waited
  for the agent to go quiet, but an agent sitting idle can still have the user
  mid-sentence in its input box — a pause to think makes no sound on the PTY.
  The prompt landed on the end of the line and the Enter after it sent both.
  Firepit now notes from the keystrokes it forwards whether anything typed is
  still unsent, and holds delivery until it goes out; the message waits in the
  inbox meanwhile, as it does for a busy session. Only keystrokes are looked
  at, never the agent's output. The guess leans towards "unsent": a line
  backspaced back to empty still holds delivery until the next Enter, which
  costs a delay rather than a draft.

### Added

- **Firepit can run a second time, under a name.** `Firepit.exe --instance dev`
  starts a separate Firepit beside the installed one: its own singleton pipe,
  its own MCP pipe, its own settings, state, logs, browser profile and
  knowledge index. The default instance is unnamed and its paths are unchanged,
  so an existing installation notices nothing.

  This is what was missing behind "we release things nobody looked at". Firepit
  is single-instance, so a candidate build could not be started while the real
  one was running — and the real one is usually hosting the agent session doing
  the work. Trying a change meant destroying the window making it, so UI work
  went out unexamined and the release was the first viewing.

  A named instance seeds its settings from the installed Firepit on first run,
  because an empty Firepit cannot be used to check anything. It copies
  configuration only, never `state.json`: restoring the open-tab list would
  have a test instance launch a live agent per project the moment it starts.
  Update checks are off in a named instance — a candidate has no business
  offering to replace itself with the release.

  The window says which one it is, in the title and as a badge in the caption.
  A second Firepit that looks identical to the first gets typed into.

  `./run.ps1` now runs the `dev` instance by default and kills only that one,
  matching on the command line. It used to kill every Firepit on the machine.
  `-Instance ''` restores the old behaviour, and says so.

## [0.28.0] — 2026-08-29

### Added

- **Firepit shows markdown, text and images itself.** Clicking a pinned `.md`
  produced Windows' "choose a program" dialog, because Windows has no
  association for markdown. Images and `.txt` were never the problem — those
  have handlers — so the viewer covers the three kinds Firepit can render and
  leaves everything else to the shell, which already answers correctly for a
  PDF or an installer.

  A separate window, not a pane in the tab. The tab belongs to the terminal;
  putting a document in it is the sub-tab cockpit V1 was kept clear of. The
  window renders, and two buttons hand the file to something that can do more.

  Scripting is off in it — the document is built from a file Firepit did not
  write, markdown may legitimately carry raw HTML, and a viewer has no reason
  to execute anything. Links that want a new window go to the system browser.

  Adds one dependency, Markdig: a CommonMark parser is not something to
  hand-roll, and it is the one portable, dependency-free implementation for
  .NET.

### Changed

- **The artifact pane shows the newest pin first.** A session pins as it
  works, so the entry worth looking at is the one just produced; in storage
  order it arrived below everything from every earlier session. Only the pane
  is flipped — the file stays append-ordered and still reads as the history of
  what was pinned, and a re-pinned file updates in place rather than jumping
  to the top.

## [0.27.0] — 2026-08-29

Two window-manners bugs, both ours, both from focus we moved and did not put
back.

### Fixed

- **Opening a project dropped Firepit out of the foreground, then yanked it
  back.** The picker forces the OS keyboard focus into its own popup HWND —
  it has to, or typing lands in the running agent instead of the search box.
  Closing the popup then destroyed the window holding that focus, and Windows
  picked the successor itself: regularly another application. The window that
  jumped back to the front a few seconds later was the new session's terminal
  taking focus, `SetFocus` activating the top-level window along with it. The
  popup now hands the focus back to the main window before its HWND goes away,
  so there is nothing left to guess about and no flicker to correct.

- **A session finishing its boot pulled the whole app in front of whatever you
  had moved on to.** Revealing the terminal asked only whether its tab was the
  selected one — true whether or not Firepit was still the app you were
  working in. Starting a session and switching away is the normal thing to do;
  being dragged back seconds later is not. It now takes the keyboard only when
  Firepit already holds the foreground.

- **Clicking an artifact left the keyboard on the artifact.** The row is a
  button, and a clicked button keeps WPF's focus. Nothing shows it until you
  leave and come back: Windows restores focus to the element that had it, the
  terminal looks ready, and the first Space or Enter you type activates the
  button instead — opening the attachment again. The pane now hands the
  keyboard back to the terminal after every action, the way the tab toolbar
  has always done, and its rows no longer take focus in the first place. The
  caption-bar buttons were never affected; their shared style has said
  `Focusable="False"` all along, which is what the pane was missing.

- **↑ and ↓ did nothing in the project picker's search box.** The handler was
  wired to `KeyDown`, where `TextBox`'s own class handler has already claimed
  the arrow keys for caret movement and marked them handled — a no-op in a
  single-line box that consumes the event all the same. Class handlers run
  before the instance handler XAML attaches, so the arrows never arrived,
  while Enter and Escape did, because the editor does not claim those. It
  listens on `PreviewKeyDown` now, in front of the editor. Filter, arrow to
  the entry you want, Enter — no mouse.

## [0.26.1] — 2026-08-17

A logic pass over the day's own fixes. Three held badly.

### Fixed

- **The "your knowledge base disappeared" alarm rang exactly once.** The rule
  added in 0.25.1 fired on "documents were dropped from the index this pass" —
  which is true for the first pass after the directory goes away and never
  again. The next safety sweep found nothing left to drop, called the pass
  complete, and set the scope back to `Ready` while its base was still missing.
  A two-minute alarm, then the same silence the rule was written to end. It is
  now keyed on the index file existing beside a missing directory, which stays
  true, and the test sweeps twice.

- **The placement check and the blueprint disagreed about what a document is.**
  The check counted `*.md`; the apply counted every file. A public repo with a
  stray non-document in its knowledge directory was reported clean and then
  refused conversion, with no way to reconcile the two answers. Both count
  markdown now — a move takes anything else along regardless.

- **A tracked `knowledge-pinned.md` was graded an error in every redirected
  repo.** In a public one it carries private text somewhere anyone can read; in
  a private one it is derived data churning in git. Same rule, different stakes,
  and grading both as errors dilutes the ones that matter. Public stays an
  error, private is a warning.

## [0.26.0] — 2026-08-17

The rule that was written down but never enforced: a public repository does not
keep its knowledge base inside itself.

### Fixed

- **The blueprint gave every project a knowledge base in its own repo, public
  ones included.** v0.24.0 taught it not to *destroy* a pointer file; it was
  never taught to *create* one. So the mechanism that keeps research out of a
  public repo existed only where someone had set it up by hand, in a dialog, one
  project at a time — while the policy fragment stated the rule conditionally
  ("if `.firepit/knowledge` is a pointer file, that is already arranged") about
  an arrangement nothing made.

  Found in the field: twelve public repos held a knowledge base, one of them
  with eleven documents pushed to a public remote. `firepit_blueprint_apply`
  now establishes the pointer before it runs, so the existing conformance guard
  does the rest. A base that already holds documents is never moved silently —
  those documents are in that repository's history, and taking them out is
  reported, not decided.

- **A redirected repo versioned its generated `knowledge-pinned.md`.** The
  digest is compiled from documents deliberately kept outside the repo, so
  committing it carried their text back in. Twelve repos were in this state, ten
  of them public. Nothing had leaked — every copy still held the empty seed —
  but pinning one document would have written its full text into a public
  repository on the next index pass.

- **`firepit_integrity_check` never asked where the documents live.** It checks
  that the index matches them, which can be perfectly true of a base sitting in
  a repository anyone can read; all twelve passed. It now reports both rules.
  Reporting requires a *certain* reading of the repository's visibility, while
  applying the rule accepts the fail-safe guess — acting on a guess here is
  cheap and reversible, reporting a confident error on one is not.

- **`InboxWatcher.Refresh` was an unsynchronised read-modify-write.** The file
  watcher's thread and an explicit caller arrive routinely at the same moment;
  unsynchronised, both read the old count, both find a delta, and both raise —
  one arriving message, two events. It surfaced as a test that passed alone and
  failed under load.

### Changed

- The public-repo policy fragment states the rule outright instead of assuming
  it, and tells an agent what to do when it finds a directory where a pointer
  belongs: stop, and say so, before saving anything.

## [0.25.3] — 2026-08-17

0.25.1 and 0.25.2 published no artifacts — both tag builds failed on the same
test, and 0.25.2's fix for it was aimed at the wrong cause. This ships their
content.

### Fixed

- **A test could have its own observation repaired underneath it.** Every write
  raises a watcher event that schedules an index pass 750ms later. Two integrity
  tests introduced drift inside that window, so the pending pass landed during
  the check and repaired what the test was about to assert on — passing on one
  machine and failing on CI, where the check runs long enough for the pass to
  win. `KnowledgeService` now exposes the pending pass so a caller can wait for
  the work rather than for a duration; sleeping longer than the debounce only
  makes such a race less likely, which is what the first attempt did.

## [0.25.2] — 2026-08-17

Ships what 0.25.1 contained — its tag build failed on a flaky test, so no
artifacts were published for it.

### Fixed

- Two integrity-check tests raced the file watcher. They wrote into the
  documents directory to simulate drift the watcher had missed, but the watcher
  is live in those tests and often reindexed first — passing locally and failing
  on CI, where the timing differs. They now put the index out of step directly,
  which is the state under test and produces no file event to race.

## [0.25.1] — 2026-08-17

Three defects found by using the thing: pointing two repos at a third one's
knowledge base, which is the case the pointer file was built for and the first
time anyone had actually done it.

### Fixed

- **A documents directory that disappeared kept answering as if it were
  empty.** Repointing a project's knowledge leaves the old registration live
  until the next full project scan. The pass then deleted every row and reported
  a healthy, empty base — a search returned no hits, `degraded: false`, and no
  warning, which is indistinguishable from a base that never held anything. A
  scope now fails loudly when its directory is gone *and* documents were dropped
  because of it. A directory that was simply never created stays silent, since
  that is the normal state of most projects.

- **`firepit_reload` did not pick up a changed knowledge location.** Where a
  project's documents live is not in `config.json` — it is `.firepit/knowledge`,
  a directory or a pointer file — and only a project rescan re-registered it.
  Reload now re-syncs scopes, so a redirect takes effect without opening the
  project picker to trigger one by accident.

- **A base shared out of another repo was named after the wrong folder.** For
  `<repo>/.firepit/knowledge` the meaningful segment is the repo, but the naming
  rule stopped one level short and produced `.firepit` — which collides with the
  meta project's folder name, gets rejected, and falls back to whichever member
  the project scan reached first. Owners are now also registered before
  borrowers, so the base carries the owner's name whatever the scan order.

## [0.25.0] — 2026-08-17

An audit of the knowledge and blueprint changes from 0.21.0–0.24.0, by a
reviewer working from the code rather than from the intent. It confirmed six of
seven claimed guarantees, refuted one, and found ten defects — most of them the
same shape: a subsystem answering "nothing is wrong" when the truthful answer
was "nothing was checked".

### Fixed

- **An index pass could make a save fail.** `File.ReadAllBytes` opens with
  `FileShare.Read`, which blocks writers. So while the indexer was reading a
  document — a pure derived-data operation — `firepit_knowledge_update` on that
  file threw *"the process cannot access the file because it is being used by
  another process"*. It reached CI as a test failure on main.

  Every read on the index side now goes through `NonBlockingFile`
  (`FileShare.ReadWrite | Delete`). The markdown is the truth and the index is
  derived from it; a reader must never be the reason the author cannot write.
  A torn read is self-correcting — the hash will not match, and the write's
  modification time brings the next pass round again. A failed save is not: the
  caller has already been told it did not work.

- **The shared base and the meta project's own knowledge wrote to one
  `knowledge-pinned.md`.** Both scopes have the meta repo as their project
  path, and the digest was derived from that path alone. Two scopes, different
  documents, one file: each index pass overwrote the other's digest, forever.
  The meta project's `@.firepit/knowledge-pinned.md` import was a coin flip, and
  an integrity check reported "regenerated knowledge-pinned.md" on every single
  run without ever converging. The global scope's digest is now a sibling of its
  documents, like its index. In the pre-split layout the two resolve to the same
  path they always had, so nothing moves.

- **`firepit_integrity_check` reported "sound" for a scope that does not
  exist.** An unknown scope name was silently dropped from the result list, and
  an empty list read as "no findings". If scope registration had failed — one
  throw in the sync loop is enough — the check would have declared every project
  healthy while no search could answer at all. Unregistered scopes are now a
  reported error, and a knowledge service that failed to start is one too.

- **One project's failure discarded the whole integrity pass.** A CLAUDE.md held
  open by an editor threw out of the per-project body, and the outer handler
  returned an empty results list — which reads as "nothing to report". Each
  project is now checked independently and a failure becomes a finding on that
  project.

- **A project folder name could take over a scope that was already claimed,
  including `global`.** Registration is last-wins, and the collision guard was
  consulted on only one of the two naming paths. A project folder literally
  named `global` would have replaced the shared base for every project in the
  tree, silently, because the name still resolved. Project names are now
  reserved before any shared base is named after its directory, and a genuine
  collision gets a distinct name and a warning in the log.

- **The "commit it there" hint missed whenever a project had a configured
  `id`.** Sessions export `FIREPIT_PROJECT_NAME` from the id, but the redirect
  and broken-scope maps were keyed by folder name. A redirected public repo
  therefore got the default hint — *"Remember to commit the file"* — telling the
  agent to commit research into the very repository the pointer exists to keep
  it out of.

- **A trailing separator in a pointer file disabled the scope in silence.**
  `GetFullPath` preserves it, and every "is this inside the documents
  directory" test compares against `dir + separator`. `firepit_knowledge_get`,
  `_update` and `_delete` answered "No document" for files search had just
  returned, every watcher event was discarded, and the index landed as a hidden
  `.db` file inside the committed documents directory.

- **A pointer at a directory that does not exist indexed as an empty base.**
  Only a missing *parent* was treated as an error, so a typo in the last segment
  resolved cleanly, indexed nothing, and reported `Ready`. Searches then
  answered "nothing known" about subjects the real base covers. A pointer must
  now land on a directory that exists, and one aimed at the `.firepit` directory
  itself — which would make the generated digest one of its own documents — is
  refused.

- **An offline machine reported every private repo as dangerously
  misconfigured.** `GitHubVisibility` defaults to `Public` when it cannot read
  the answer, which is right for *choosing* a policy fragment and wrong for
  *auditing* one. Without `gh`, without auth, or without a network, the
  integrity check raised an `error` on correctly configured private repos:
  *"This repository is PUBLIC but imports the private policy fragment."* The
  guess and the reading are now distinguishable, and an unread visibility
  produces a warning that says so. `gh` missing is also latched, instead of
  costing one process launch and one timeout per project.

- **The overlap finding only ever reached the victim.** Nesting one scope's
  documents inside another's is a relationship between two scopes, but only the
  nested half was told. Asking about the base that was quietly absorbing another
  project's research returned no findings at all.

- Two crashes with no user-visible cause: the knowledge safety sweep runs on a
  timer callback, where an escaping exception takes down the process rather than
  failing a request; and disposing a scope while an index pass held its gate
  threw `ObjectDisposedException` out of a `finally` block.

- `firepit_blueprint_apply` now refuses to create a directory over a knowledge
  pointer at the call site, not only in the survey that precedes it — closing
  the window 0.24.0 left between the two.

- Duplicate project names (a manual entry outside the root beside a discovered
  folder of the same name) threw `ArgumentException` from inside the integrity
  check.

### Changed

- Overlap detection moved out of the WPF shell into `Firepit.Knowledge`, so its
  tests exercise the code that ships instead of a copy of the algorithm.

## [0.24.0] — 2026-08-17

All three reported from a rollout across 38 projects.

### Fixed

- **`firepit_blueprint_apply` destroyed the knowledge pointer file.** For a
  redirected project `.firepit/knowledge` is a *file*; the blueprint wanted
  `.firepit/knowledge/README.md` there, which requires a directory. The
  apply replaced the pointer, silently undoing the redirect — so a public
  repo went back to committing the research the pointer existed to keep out
  of it.

  The worse half was that `firepit_integrity_check` reported the correctly
  redirected state as drift and named that very apply as the fix. An agent
  trusting the check would cause the damage itself, which makes the check a
  trap rather than a safeguard.

  Conformance now knows about redirection, not just the apply — a file that
  would live inside a directory the project does not have is inapplicable,
  not missing. `EnsureKnowledgeReadme` refuses on its own too, so the next
  caller cannot undo a redirect by accident either.

  This also removes an ordering rule nobody could have known: blueprint
  before pointer, never the other way round.

- **The meta project's knowledge could not be addressed from its own
  session.** A session exports `FIREPIT_PROJECT_NAME` from the configured
  `id` when there is one, so the hub asked for `firepit-central` while its
  base is registered as `global`. Every search from there carried a warning
  that its own base does not exist — which trains an agent to skip the
  warnings that v0.21.0 added precisely so they would be read. The
  configured id is now an alias alongside the folder name. Same defect
  0.14.1 fixed in the project registry, one layer down.

- **The integrity check called the pre-split knowledge layout sound.** While
  the meta repo's own `.firepit/knowledge` doubles as the global base, the
  meta project gets no scope of its own — so *every* project pointing at it
  resolves to no base at all, and the check reported "sound" anyway. It is
  now an error, naming the move that fixes it.

  Correcting what we said in the 0.16.0 note: moving those documents was
  described there as "purely cosmetic — the redirect feature works without
  it". It does not. It is the precondition.

### Added

- **Unknown keys in `.firepit/config.json` are reported.** A key Firepit
  does not read is a setting its author believes is in force.
  `knowledge.storage` was exactly that: documented in 0.16.0, replaced by
  the pointer file in 0.17.0, and ignored in silence by every version since.

## [0.23.0] — 2026-08-17

### Added

- **"Check now" in the About dialog, and a state line above it.** The version
  was already there; whether it is the current one now sits next to it.

  The reason is not convenience. The caption-bar badge is a one-way channel
  that only appears on good news — so a check that fails, every time, for
  weeks, leaves the badge hidden, which looks exactly like being up to date.
  An installation could sit on an old version indefinitely and never show a
  sign of it.

  Four states, and the fourth is the point:

  - `✓ Up to date · checked 09:41`
  - `↑ 0.24.0 is available` — the button becomes *Update now* and runs the
    same install the badge does
  - `Checking…`
  - `⚠ Could not check · last succeeded 9 days ago`

  The last successful check is persisted (`updates.lastSuccessfulCheckUtc`),
  so the age survives a restart — which is what turns the warning from a
  nuisance into a number worth looking at.

  Pressing the button ignores the ignored-version list. Someone asking
  explicitly wants today's answer, not the one they silenced three releases
  ago.

## [0.22.0] — 2026-08-17

### Added

- **`firepit_integrity_check` — the pass that does not trust the machinery.**
  Everything else keeping the knowledge index current is event-driven: a
  watcher, a debounce, a sweep on drift. That is how it keeps up, and it is
  also why this is needed — each of those can stop delivering without
  anything looking wrong, and a search answering from a stale index is
  indistinguishable from one answering correctly.

  It compares, per project:

  - every markdown document on disk against the index manifest, by content
    hash — so a document that exists but cannot be found, or one whose text
    changed since it was indexed, is named rather than inferred;
  - whether the index opens at all;
  - whether the file watcher is attached;
  - blueprint conformance, and blanket gitignores that hide shared config;
  - whether the CLAUDE.md fragment imports resolve, and whether the class
    fragment still matches the repository's **current** visibility.

  Findings are graded. `error` means an agent is being actively misled;
  `warning` is drift. Omit the project name to sweep everything.

- **A repo that changed visibility is now caught.** Blueprint conformance is
  a marker check — the section is there or it is not — which is right for
  text that never changes and wrong for the class fragment, because a
  repository's visibility is not a constant. A repo flipped from private to
  public kept importing the private policy, telling its agent that research
  may be committed, into a repository anyone can now read. That is reported
  as an error with the exact import to change.

- **`repair=true` fixes what is derived.** Reindex, rebuild an index that
  will not open, regenerate the pinned digest, re-attach a lost watcher. All
  of it is rebuildable from the markdown, which is what makes doing it
  automatically defensible.

  It never edits a document or a CLAUDE.md. Those are authored content, and
  a maintenance command that silently rewrites them would be a worse problem
  than the one it fixes — so anything needing that comes back as a finding
  with the fix spelled out, for a human or an agent to carry out.

## [0.21.0] — 2026-08-17

### Changed

- **A knowledge search no longer returns a confident nothing.** Zero results
  meant two very different things and looked identical: "nothing matched",
  or "the base you asked about was never searched". The second reading is
  the dangerous one, because an agent acts on the first and no one finds out.

  Searches now carry warnings for every reason a result may be incomplete,
  and `firepit_knowledge_search` puts them ahead of the results. When there
  are no hits *and* a warning, the reply says outright that this is unknown
  rather than nothing.

  What is now reported instead of swallowed:

  - **A scope name that does not resolve** — a typo, a renamed project, or a
    base disabled by a broken pointer. It used to be dropped from the query,
    so asking about a base that no longer exists answered "nothing found".
    The warning names the bases that do exist.
  - **A scope that has not finished indexing**, which is every scope during
    the first seconds after launch.
  - **A scope whose last pass failed**, whose index is therefore stale.
  - **A scope that threw during the search itself.** One unreachable base
    used to take the whole query with it; now the healthy ones still answer
    and the broken one is named.

### Fixed

- **A document locked during an index pass stayed unfindable indefinitely.**
  An unreadable file — an editor mid-save, typically — was skipped with a
  debug log, and the pass then recorded the directory as fully indexed. The
  safety sweep only acts on drift, so it never came back for it, and nothing
  else would unless that file happened to be touched again. Skipped
  documents are now counted, the pass is marked incomplete, no fingerprint
  is recorded, and a retry follows in three seconds.
- **A failed embedding backfill stopped at the first bad scope**, leaving
  every scope after it without vectors.
- **`firepit_knowledge_add` no longer reports failure for a document it
  saved.** If indexing failed after the write, the file is on disk and the
  reply said the call failed — inviting a second write and a duplicate under
  a new slug. The write is what the reply is about; the index catches up on
  the next pass, and the scope's state says it has not yet.

## [0.20.0] — 2026-08-17

### Fixed

- **Moving a project's knowledge took effect only after a restart.** Scope
  identity was the project path alone, so a pointer file that moved the
  storage — which is exactly what the settings dialog writes — looked like
  no change at all and the old directory kept being indexed. The docs
  directory is now part of the identity.
- **A shared base was named `knowledge`.** The name came from the last path
  segment, and the conventional layout ends in the fixed folder name, so
  `projects/appkit/knowledge` produced a scope called `knowledge` rather
  than `appkit`. It now takes the level above when the leaf is the
  conventional name, and a directory named by hand is used as-is.
- **A watcher that died stayed dead.** The error handler logged and left the
  object in place, which still looked alive, so the retry on the next scope
  sync never ran and that scope silently stopped updating until the app
  restarted. The reference is now dropped, which makes it recoverable.

### Added

- **A safety sweep behind the watchers.** Every two minutes, each scope's
  documents directory is fingerprinted — file count and newest write — and
  reindexed if it no longer matches what was last indexed. Watchers that are
  missing get re-attached in the same pass.

  This is not how the index normally keeps up; the watcher still does that
  in under a second. It is the backstop for the growing number of ways a
  watcher can stop delivering without saying so: a network share that goes
  away, a buffer overflow under a bulk change, a directory that did not
  exist yet when its scope was created. Knowledge that is silently one
  version behind is worse than knowledge that is missing, because nothing
  about the answer says so.

## [0.19.1] — 2026-08-17

### Fixed

- **A project that is not on GitHub gets no public/private fragment.** 0.19.0
  folded two different unknowns into one answer. "It is on GitHub but the
  visibility could not be read" defaults to public, and should — the strict
  rule costs nothing if wrong. "It is not on GitHub at all" is a different
  question with no answer, and treating it as public told such a project's
  agent that anything committed there is readable by anyone, which is not
  cautious but false. Those projects now import only the shared fragment.

  Detection is a tri-state: no `.git`, or a repo whose `.git/config` names no
  GitHub remote, means no class fragment at all.

## [0.19.0] — 2026-08-17

### Added

- **Shared CLAUDE.md fragments, imported instead of copied.** Three files in
  the central repo under `projects/` — `claude.md` for every managed
  project, plus `claude-github-public.md` and `claude-github-private.md` for
  the two repo classes. The blueprint writes the `@` imports into a
  project's CLAUDE.md; the text itself stays in one place, so changing a
  convention is one edit rather than thirty-three that fall out of step.

  They sit under `projects/` rather than at the repo root because
  `<meta>/CLAUDE.md` already exists and addresses an agent working *inside*
  the central repo. One file cannot be both "instructions for this repo" and
  "instructions for all repos" — the same conflation the knowledge layout
  had one level down.

  Public and private genuinely differ: in a public repo research belongs in
  the knowledge base rather than in committed files, and the history is
  permanent. Which fragment a project imports is decided once, at apply
  time, by asking `gh` for the repository's visibility. Anything unknown —
  no git, no GitHub remote, no `gh`, a call that fails — counts as public.
  Treating a private repo as public costs one unnecessary rule; the reverse
  invites research into a repository anyone can read.

  The import path is relative where that resolves and absolute where it
  cannot, so a project on a network share works as well as one next to the
  central repo.

  The fragments are seeded once and never overwritten. They exist to be
  edited, and an edit that gets reset on the next launch would be worse than
  no fragment at all.

  They carry policy, not tool documentation. Behaviour arrives with the MCP
  handshake, which ships in the executable and changes with a release; a
  fragment changes with a text editor. Keeping the two apart is what stops
  them becoming two copies of the same conventions — a test asserts the
  fragments do not name the tools.

## [0.18.0] — 2026-08-17

### Added

- **A project settings dialog.** Left-click Configure in the tab toolbar; the
  right-click menu still opens `config.json` directly for everything the
  dialog does not cover. It owns one setting so far — where this project's
  knowledge lives — because that one otherwise means hand-writing a relative
  path into `.firepit/knowledge` and getting the `../..` right.

  Three choices: in this repo, hosted privately in the `.firepit` repo, or
  any other folder. Existing documents move with the setting, the dialog
  says how many before you commit to it, and it refuses to merge two
  populated knowledge bases rather than silently overwriting same-named
  files. Pointing several projects at one folder is how they end up sharing
  a base.

### Changed

- **The global knowledge base moved out of the meta project's own folder.**
  `<meta>/.firepit/knowledge/` was doing two jobs: the base every project
  reads, and the administration project's own local notes. Anything saved
  globally was also `.firepit`'s project knowledge, and the other way round.

  The rule that broke is worth stating plainly, because everything else
  follows from it: `<repo>/.firepit/` holds what belongs to *that repo*.
  What the meta project holds about *other* projects cannot live there. So
  the global base is now `<meta>/knowledge/` — the knowledge of the whole
  tree rather than of one repo in it — and hosted stores for other projects
  are `<meta>/projects/<name>/knowledge/`. The meta project keeps
  `.firepit/knowledge/` for its own notes, exactly like every other project.

  Nothing moves on its own. While `<meta>/knowledge/` does not exist,
  Firepit keeps reading the old directory as the global base and does not
  give the meta project a separate local scope — starting an empty global
  base would quietly demote every existing doc to one project's notes.

## [0.17.0] — 2026-08-17

### Changed

- **`.firepit/knowledge` is either a directory or a pointer file.** A
  directory means the docs are in it, as always. A file means its content is
  the path to the directory that really holds them — relative to the
  `.firepit` directory, so moving the whole repos tree keeps every pointer
  valid. This is the pattern git uses for `.git`, which is a directory in a
  normal clone and a file containing `gitdir:` in a worktree.

  It replaces the `knowledge.storage` config key from 0.16.x, which is gone
  and was never written into a config. The key read as "store my knowledge
  in project X", but what it did was create a separate folder that merely
  *lived* there — and the distance between those two readings is "my
  research got merged into the base every project reads". A path in a file
  has no value space, so there are no reserved words, no collisions with
  project names, and nowhere to write something unsupported.

  A pointer must land on a directory. Pointing at another pointer is
  refused rather than followed, which is what keeps resolution at exactly
  one step — no hop limit, no cycles to detect.

  Several projects may point at one directory; that is one knowledge base,
  not one per project, and it is named after the directory. Five public
  repos can share one private base without any of them hosting it.

  Errors are loud on purpose: an empty pointer, a path whose parent does not
  exist, or a pointer at a pointer disables the scope and says why. Falling
  back to the project's own folder would put research into the repo the
  pointer exists to keep it out of.

## [0.16.1] — 2026-08-17

### Changed

- **`knowledge.storage` defaults to `"repo"`, not `"self"`.** The name that
  was agreed. `"self"` shipped in 0.16.0 for about twenty minutes and is
  gone rather than aliased — two words for one setting is the confusion the
  value space was reorganised to avoid.

  Naming the project itself does the same thing as `"repo"`, which is the
  way out should a project ever genuinely be called "repo". That leaves
  exactly one reserved word in the value space.

## [0.16.0] — 2026-08-17

### Added

- **A project can keep its knowledge in another project's repo.** Knowledge
  docs were always committed next to the project, which leaves a public
  repo one bad choice: publish the research, or don't keep it. The new
  `knowledge.storage` setting in `.firepit/config.json` names the project
  whose store holds the docs — they land in
  `<that project>/knowledge/<this project>/` instead. Default is `"self"`,
  so nothing changes for a project that says nothing.

  The value is a project name, not an enum, which is why it also covers the
  case it was not designed for: a dedicated private knowledge repo already
  works as a target, with no second mechanism. `".firepit"` — the meta
  project — is the expected answer for most projects.

  A name that resolves to no project **disables the scope** and says why,
  rather than falling back to `"self"`. The fallback is the dangerous
  outcome here: it would write private research into the public repo the
  setting exists to keep it out of.

  What survives the redirect: `knowledge-pinned.md` stays in the project,
  because CLAUDE.md imports it by a path relative to the project root. It is
  excluded via `.git/info/exclude` rather than `.gitignore` — a gitignore
  entry is itself committed and would advertise in a public repo that a
  private file exists and what it is called.

### Fixed

- **The knowledge tools no longer tell you to commit a file that isn't in
  your repo.** `firepit_knowledge_add` / `_update` / `_delete` ended every
  reply with "Remember to commit the file". For a project whose docs live
  in another project's store that sends the agent hunting for a change this
  repo does not have; the reply now names the project that actually holds
  the file.

## [0.15.0] — 2026-08-17

### Added

- **Firepit tells agents about itself at the handshake.** The MCP protocol
  carries an `instructions` field in the `initialize` result, and ours was
  empty. It now holds Firepit's conventions — pin artifacts as you produce
  them, close what you read in the inbox, search the knowledge base before
  researching, how to address another project — so every session in every
  project starts knowing them.

  This replaces copying the same prose into each project's `CLAUDE.md` as
  the primary channel, and fixes two things that were wrong with copying.
  Copies go stale: the blueprint carries a manifest version and a one-time
  top-up migration purely to chase them, while instructions ship inside the
  executable and are current by construction. And copies are committed:
  a public repo carried Firepit's conventions in its own `CLAUDE.md`, where
  they are noise to everyone who does not run Firepit. The blueprint
  sections stay as a fallback for agents that ignore the field.

  Tool descriptions could not do this job. A description is only read once
  the agent is already reaching for that tool, which never happens for a
  habit nothing prompted — the reason the artifact pane went unused while
  its tools were documented all along.

## [0.14.1] — 2026-08-15

### Fixed

- **A project that declares an `id` can address itself again.** The
  registry keys projects on the folder name, but a session exports
  `FIREPIT_PROJECT_NAME` from the `id` in `.firepit/config.json` when one
  is set. Those are allowed to differ, and when they do the agent knows
  itself by a name the registry has never heard of — turning every tool
  with a `projectName` parameter into a trap for that project, its own
  default path included. The meta project is the live case: folder
  `.firepit`, id `firepit-central`. Lookup now falls back to the
  configured id, on a miss only.
- **An empty list means an empty list.** `firepit_inbox_list`,
  `firepit_list_commands` and `firepit_artifact_list` answered an unknown
  project with no entries, which reads exactly like "nothing here" — so
  an agent that correctly checked its inbox was told it was clear and
  stopped looking, while messages sat waiting. A name that resolves to
  nothing is now an error naming both ways to address a project.

## [0.14.0] — 2026-08-15

### Added

- **Inbox messages deliver themselves.** A message arriving for a project
  with an open, idle tab is handed to that project's agent on its own —
  no Inbox button, no typed "work your inbox". Which prompt it carries
  depends on where the message lands: a background worker is told to act
  and report back, while the tab the user is actually looking at is told
  to summarise and wait for a go. That makes her active tab the single
  human gate, and the circuit breaker with it — any chain routing back to
  her stops there without a separate loop guard.

  Delivery only ever targets a session sitting idle across consecutive
  sweeps, so nothing arrives mid-turn. Idle is a trustworthy signal here
  because the activity detector already pins Burning while the agent
  reports progress over OSC 9;4 — thinking and tool calls produce no
  output but do not read as finished. No agent output is parsed for any
  of this; the host stays transparent, and the safety gate stays in the
  prompt where the agent can actually judge it.

  The inbox remains the durable transport: if no tab is open, the session
  is busy, or it died, the message simply stays in the folder with its
  badge. Turn the whole thing off with
  `platform.inboxAutoDeliverEnabled: false` in `settings.json`.

## [0.13.1] — 2026-08-15

### Added

- **Discard a message from its own row.** The inbox list only offered
  deletion through a bottom-bar button acting on the selected row, so the
  hand went looking for an ✕ at the end of the row and found nothing.
  There is one now, revealed on hover or selection, with the same
  confirm. Rows also select in extended mode, so several can be cleared
  before handing the rest over; the bottom Delete now appears only when a
  selection spans more than one row.

### Changed

- **The inbox prompt reads the queue over MCP.** It used to point the
  agent at `.firepit/inbox/*.md` on disk while telling it to finish with
  `firepit_inbox_complete` — two mechanisms for one queue. The agent now
  reads with `firepit_inbox_list` and completes on the same surface, and
  the prompt no longer depends on the folder layout. Bodies still never
  travel through the prompt itself.

### Fixed

- **Handing a prompt to the agent no longer needs a manual Enter.** The
  carriage return rode along in the same PTY write as the text, and agent
  TUIs treat a burst arriving in one read as a paste — so the return
  counted as a newline inside the pasted text rather than as submit, and
  the prompt sat in the input box waiting for a keypress, right after the
  button that was supposed to send it. It now goes as its own keystroke
  once the paste window has closed.

## [0.13.0] — 2026-08-15

### Added

- **Agents now know the artifact pane exists.** The tools shipped with good
  descriptions and near-zero adoption, because a tool description is only
  read once the agent is already looking for that tool — nothing ever
  prompted the thought "I just produced a file the user will want to
  open". Artifacts get the same treatment as the inbox and knowledge
  conventions: a CLAUDE.md section, seeded into new projects by the
  scaffold and applied to existing ones via `firepit_blueprint_apply`.
- **Blueprint manifests carry a version and migrate once.** Previously the
  default blueprint was written on first use and then frozen, so a
  convention added in a later release could only ever reach fresh
  installs. Built-in sections introduced by a newer Firepit are now
  appended by marker, leaving every user field and reworded section
  untouched. Past the migration the file is yours again — a section you
  delete stays deleted.

### Changed

- **Inbox triage is a list, not a wizard.** Every pending message on one
  screen as sender, subject, age and a priority dot; the body moves below
  the list, to look at rather than to read before acting. Five actions
  become one primary plus two for the selected row. The primary action
  hands the whole queue to the project's agent in a single prompt —
  replacing the "work your inbox" that otherwise gets typed by hand — and
  that prompt carries a standing rule: act, but stop and ask before
  anything irreversible. The rule lives in the prompt rather than in
  Firepit on purpose: judging whether an instruction is destructive means
  reading the message, which a transparent host does not do.
- **The shell-command trust dialog leads with the commands.** It used to
  open with three lines of prose about cloned repos before showing what
  would actually run, so the list got skipped along with the warning.
  Commands first, admin rows marked, one line of context, and the button
  says Allow.

### Fixed

- **The inbox body never wrapped.** Its scroll container allowed
  horizontal scrolling, which measures the child at infinite width and
  silently defeats `TextWrapping` — so long markdown ran off to the right
  behind a scrollbar. The redundant outer scroller is gone; the text box
  scrolls itself.
- **Horizontal scrollbars rendered on the wrong axis.** The app-wide
  scrollbar style only ever templated the vertical case: the track never
  inherited the bar's orientation and the page commands were hardcoded, so
  any horizontal bar came out laid sideways and scrolled the wrong way.
  The inbox was simply the first place that produced one.
- **Focusing the terminal could leave the keyboard nowhere.** Focus is two
  stages — WPF focuses the WebView2 host, then a bridge message focuses
  xterm's textarea — and stage two was skipped whenever the bridge wasn't
  up yet, leaving the keyboard on a control that drops every keystroke.
  It now waits for the ready handshake instead of relying on a user click.
- **Focus diagnostics.** Intermittent focus theft leaves no trace, so the
  two moments that identify it are now logged: window deactivation
  together with the process that took the foreground, and keyboard focus
  going to nothing.

## [0.12.0] — 2026-08-14

### Changed

- **The GitHub account behind Firepit is now `github.com/SACRVM`.** The
  in-app update check, the meta-project CLAUDE.md template, the
  installer's publisher/support/updates URLs and the About byline all
  point there directly — no reliance on GitHub's rename redirect.

### Fixed

- **MCP tools no longer vanish in the ninth tab.** The named-pipe host
  posted 8 accept loops, but a loop only created its replacement listener
  *after* the client it accepted disconnected — and an agent session holds
  its slot for the whole life of the tab. So the pool of listening
  instances shrank with every open session, and once eight were connected
  nothing was listening: the next tab's `firepit-mcp` bridge timed out and
  that session came up with zero `firepit_*` tools. Accepted clients are
  now served on their own task and the loop immediately re-posts a
  listener; the instance ceiling went 8 → 64, and exhaustion is logged as
  a warning instead of being invisible above the OS layer.
- **`firepit-mcp` stopped blaming the wrong thing on connect timeout.**
  `ConnectAsync` throws the same `TimeoutException` for "pipe doesn't
  exist" and "every instance is busy"; the bridge reported *"Firepit GUI
  is not running"* for both, which is what disguised the slot exhaustion
  above as a random defect. It now checks whether the pipe exists and says
  so: *"Firepit is running, but all of its MCP connection slots are in
  use."*
- **`firepit-mcp.exe`'s file-version resource** was pinned at `0.5.0`
  while the MCP handshake reported the real version. Bumped, and
  `/release` now keeps both csproj versions in sync.

### Removed

- **The one-shot v0.5.16 legacy quick-link strip** (issue #14). It matched
  the two pre-v0.5.0 seeded quick-links by their exact literal URLs; six
  minor versions on, every live install has long since run it. Upgrading
  from a pre-v0.5.16 build now simply keeps those two entries — remove
  them via Settings → Quick-links.

## [0.5.20] — 2026-05-18

### Fixed

- **MCP `firepit_*` tools are now always available** (issue #11 followup).
  The built-in Firepit MCP server (Inbox, `firepit_send_to`, project
  control) used to require an explicit `mcpActivations: [{ "id":
  "firepit" }]` entry in each project's `.firepit/config.json` — without
  it the spawned Claude session had 0 firepit tools and the toolbar
  Inbox button produced a prompt no agent could fulfil. The built-in
  is now implicitly projected for every project. Users who list it
  explicitly (e.g. to pass `envOverrides`) win — no duplicate spawn.
- **Drag-and-drop images from clipboard / Snipping Tool / browser** now
  work. `FileDropTarget` accepted only `CF_HDROP` (Explorer files);
  in-memory bitmaps (`CF_DIB`) were silently rejected. v0.5.20 adds
  CF_DIB support: the DIB is wrapped as BMP, decoded through WPF
  imaging, persisted as PNG to `%LOCALAPPDATA%\Firepit\dragdrop\` and
  the path is pasted into the terminal just like a real file drop.
  Claude Code sees a normal file path it can read.
- **Tab resume reliability.** Restored tabs that weren't the active
  tab were losing their `--continue` flag on every restart — a
  SelectionChanged race during the tab-restore loop start-and-cancelled
  deferred sessions once, consuming the sidecar `_deferredResume`
  dictionary entry. Clicking the tab later then opened a fresh session
  with no agent-history continuity.
  - `PendingResume` flag now lives on `SessionTab` itself, not in a
    MainWindow dictionary — survives any number of phantom cancel /
    restart cycles.
  - Cancelled `StartSessionAsync` resets `_initialized` and notifies
    Dead, so the tab can actually be retried instead of staying frozen
    in Igniting.
  - New `SessionTab.RestartIfPending()` is the idempotent wake entry
    point used by both tab-selection and project-list clicks.

## [0.5.19] — 2026-05-18

### Fixed

- **Inbox button polish.** Three small bugs in the v0.5.15 toolbar Inbox
  flow that bit during daily use:
  - Modal title, body, button labels and the prompt handed to Claude
    are now English, matching the rest of the app. They were German by
    accident (author's working language) and stuck out in an otherwise
    English-only product.
  - The prompt is now submitted with `\r` (CR) instead of `\n` (LF).
    Claude Code's TUI treats LF as a newline inside the input buffer
    and CR as submit — so the prompt now starts running immediately
    instead of sitting in the input waiting for the user to hit Enter.
  - Focus is handed back to the terminal after the prompt is sent.
    Previously focus stayed on the Inbox toolbar button, so the user's
    Enter (to submit) re-triggered the button and re-opened the modal.

## [0.5.18] — 2026-05-18

### Added

- **Toolbar quick-commands Phase B** (issue #11). Shell-type entries in
  `.firepit/config.json` `commands[]` gain three new lifecycle knobs:
  - `window: "new"` (default, unchanged) — spawn a fresh OS console window
    each click. Same as Phase A.
  - `window: "reuse:<id>"` — first click spawns the process and registers
    it under the id; subsequent clicks bring its console window to the
    foreground instead of spawning a duplicate. Per-project scope. The id
    is yours to pick (e.g. `"dev"`, `"relay"`); two commands sharing an
    id share the slot.
  - `window: "inline"` — write the command line into the active tab's
    PTY so the session's shell or agent executes it. `cwd` / `env` /
    `elevated` are ignored in this mode — the PTY owns its environment.
  - `longRunning: true` — toolbar button renders a burning-warm live dot
    while the child process is alive; right-click → "Stop" kills the
    process tree. Typically combined with `reuse:<id>` for dev-loop
    watchers (`npm run dev`, `python relay_proxy.py`, `dotnet watch`).
- **Scaffold doc.** New `commands[]` JSONC scaffold spells out all of
  the Phase A + Phase B knobs with copy-paste examples.

### Notes

- Tab close does **not** stop tracked long-running children — by design.
  The user opened these watchers deliberately; Firepit going away
  shouldn't take them down. Use the right-click Stop, or close the
  console window yourself.
- UAC-elevated children can't be killed by the non-elevated Firepit
  parent. The toolbar entry stays registered until the child exits on
  its own; Stop is a no-op (logged at debug).

## [0.5.17] — 2026-05-17

### Added

- **Toolbar quick-commands gain `cwd` / `env` / `elevated` / `confirm`**
  (issue #11 Phase A). `.firepit/config.json` `commands[]` entries with
  `type: "shell"` can now declare:
  - `cwd` — relative (joined onto project root) or absolute. Default =
    project root.
  - `env` — extra env vars merged onto the spawn (null = remove key,
    same semantics as `mcpOverrides`).
  - `elevated: true` — Windows: `Verb=runas` triggers UAC. Declined
    prompts are treated as a choice (no error). Required for things
    like `bumblebeee/tools/capture-on.ps1` that write the hosts file.
  - `confirm: true` — modal "Run X?" before executing. For state-
    changing ops like deploys, db drops, hosts-file edits.
- **Trust prompt for shell commands.** First time a project's
  `.firepit/config.json` contains shell-type `commands[]`, the first
  click prompts: *"Trust shell commands from `<project>`?"* with the
  full list of commands. Once approved, the file's SHA-256 is recorded
  in `state.json` `trustedCommands[]`. Any byte-level edit invalidates
  the trust and re-prompts. URL and prompt-type commands skip the gate
  entirely — they can't execute local code. Mitigates the "cloned repo
  ships malicious config" risk noted in issue #11.

### Not yet in scope (Phase B, separate release)

- `window: "reuse:<id>"` / `window: "inline"` modes — needs PTY-process
  lifecycle outside the agent session
- `longRunning: true` with a Stop-button chip — same dependency
- Prompt buttons, MCP-tool buttons, sequences, per-command icons/colors
  — listed in issue #11 as nice-to-haves

### Roadmap

- **M8: Local Ollama Sidecar** (issue #10) entered into
  `docs/ROADMAP.md` as a v0.6 target. No code yet — multi-week scope,
  intentionally deferred until V1's UX is stable day-to-day.

## [0.5.16] — 2026-05-17

### Fixed

- **Firepit's own MCP server actually works now** (issue #12). Two
  independent bugs both contributed to "Projecting 0 MCP servers" for
  every project + `/mcp` failing with opaque `-32000`:
  - The MCP host was never starting. `App.OnStartup` checked
    `Application.MainWindow` immediately after `base.OnStartup`, but WPF
    defers the StartupUri window construction to the next dispatcher
    cycle — so the property was always null and the Loaded-handler
    attachment silently no-op'd. MainWindow now calls
    `App.EnsureMcpHostStarted(this)` from its own `OnLoaded`, where the
    backend definitely exists.
  - The registry only resolved MCP ids declared in global
    `settings.json` → `mcpServers{}`. Any project that activated
    `firepit` (the meta-project's own config does this) got silently
    dropped because no user has `firepit` in their global registry —
    it's not their job to declare a built-in capability. The registry
    now seeds a built-in `firepit` entry (`command: firepit-mcp`, stdio
    transport) which users can override but don't need to declare.
  - Unknown-id activations now fire a warn callback so
    `%LOCALAPPDATA%\Firepit\logs\firepit-*.log` shows what dropped and
    why, instead of going silent.
- **Right-click context menus respect the dark theme** (issue #13).
  Implicit `Style TargetType="ContextMenu"` + `MenuItem` + `Separator`
  in the Common.xaml resource dict — same warm-dark palette as the rest
  of the chrome, hover uses the existing `#2A211A` accent. Affects
  every WPF context menu (tab strip, etc.).
- **Stripped two legacy default quick-links** that pre-v0.5.0 Firepit
  hardcoded into every settings.json (issue #14):
  `github.com/SACRVM/{projectName}` and `localhost:7180/p/{projectName}`.
  Both pointed at non-default infrastructure (maintainer's org / a
  soft-wired optional integration that needs per-project provisioning).
  The strip only removes entries whose name+url exactly match the known
  seeds — customised entries with the same names stay. A toast tells
  the user which entries were removed so they can re-add via Settings.

## [0.5.15] — 2026-05-17

### Added

- **Inbox workflow: one click, Claude processes the queue.** A new
  always-visible **Inbox** toolbar button sits between Resume and Explorer
  on every tab. Greyed out when empty; shows `Inbox (N)` and becomes
  clickable when messages arrive. Click → modal ("N Nachrichten — gemeinsam
  abarbeiten?") → on confirm Firepit hands the running Claude session a
  prompt that uses two new MCP tools, `firepit_inbox_list` and
  `firepit_inbox_complete`, to walk the queue and move each processed
  file into `.firepit/inbox/processed/`. Same outcome if you just type
  "verarbeite Inbox" — the tools are visible to Claude either way. Use
  Ctrl+C in the terminal to bail mid-walk.
- **Two-tier inbox badges.** The tab-header badge now tracks
  *new since this tab was last activated* (notification semantic — clears
  on activation), while the toolbar Inbox button tracks
  *total un-processed* (state semantic — only clears as Claude completes
  messages). Replaces the previous single badge that conflated both and
  refused to clear when clicked.

### Changed

- The tab-header inbox badge no longer launches Explorer when clicked —
  the badge is purely visual now; clicking the tab (or anywhere on its
  header, including the badge) activates it and clears the badge.

## [0.5.14] — 2026-05-17

### Fixed

- **Session restore actually restores only the active tab.** Before, a
  four-tab restore was queueing two WebView2 inits in parallel: the first
  tab's auto-select (during `Tabs.Items.Add`) would race a spurious
  follow-up `SelectionChanged` re-fire, and by the time the second event
  ran `_deferredResume` had been populated — so a non-active tab booted
  eagerly behind the active tab's ~45 s WebView2 cold start. The active
  tab's `WV2` ended up parented to a Grid that wasn't in the visual tree
  yet, and its `ready` handshake timed out. RestoreTabsFromState now sets
  a `_restoring` guard for the entire loop, `OnTabSelectionChanged` skips
  the deferred-start path while the guard is up, and the active tab is
  started by a single explicit kick at the end of restore.
- **Restart no longer leaves the console frozen.** When the user hit the
  Restart button while a session's initial WebView2 init was still in
  flight, `TeardownSessionAsync` cancelled the token but kept the
  half-built `_terminalView`. The next `StartSessionAsync` then skipped
  re-creating it (because `_terminalView` was non-null), so every PTY
  byte posted to a `CoreWebView2` that never came up — visible to the
  user as a blank, unresponsive terminal. Teardown now detects an
  uninitialised view via the new `ITerminalView.IsInitialized` flag and
  disposes it, so Rekindle always boots a fresh terminal.

## [0.5.13] — 2026-05-14

### Fixed

- **Drag-and-drop of files onto the terminal actually works now.** v0.5.8
  wired WPF `DragEnter` / `Drop` handlers onto the WebView2 — but the
  WebView2 is an `HwndHost`, and WPF's managed drag-drop never fires over
  that airspace, so dropping a file just showed the "no-drop" cursor.
  Replaced with a native OLE `IDropTarget` registered via
  `RegisterDragDrop` directly on the WebView2 host HWND. It reads the full
  paths from the `CF_HDROP` payload (which the HTML5 `drop` event can't
  expose) and pastes them into the terminal — single bare path, or
  multiple whitespace-quoted paths, as before. (Approach confirmed against
  a second opinion — this is the pattern production WebView2 apps use for
  native file paths.)

## [0.5.12] — 2026-05-14

### Added

- **Enter copies an active selection** (classic conhost QuickEdit
  behaviour). With text selected in the terminal, plain Enter copies it
  to the clipboard, clears the selection, and is swallowed — it does not
  reach the shell. Any modifier (Ctrl / Shift / Alt) lets Enter through
  to the PTY as normal. Modern Windows Terminal dropped this, but
  Firepit's audience runs on decades of conhost muscle memory and the
  selection stays visibly highlighted, so the consumed Enter isn't
  hidden state.

## [0.5.11] — 2026-05-14

### Fixed

- **The last-active tab now reliably starts on restore.** When the saved
  active tab happened to be the *first* tab in the restored list, the
  `TabControl` auto-selected it during `Tabs.Items.Add` — before the
  deferred-resume bookkeeping was populated — so the selection event was
  a no-op and the session never started. The active tab is now started
  explicitly after restore via an idempotent helper, independent of when
  the selection event fires. Other tabs still stay deferred until clicked.
- **Resize border trimmed back to 6 px.** v0.5.10's 12 px inset was
  visually heavier than it needed to be; halved it. The resize hit zone
  still works on every edge and corner — it just looks tidier.

### Added

- **Open an external shell as administrator.** Right-click the *Shell*
  toolbar button for "Open shell here" / "Open as administrator", or
  Shift+Click it for the elevated path directly. Launches Windows
  Terminal (or PowerShell) with the `runas` verb; a declined UAC prompt
  is treated as a choice, not an error.

## [0.5.10] — 2026-05-14

### Fixed

- **Window resize actually works on every edge now.** v0.5.9 widened the
  resize border but missed the real bug: the WebView2 is a child HWND, and
  `WindowChrome`'s `WM_NCHITTEST` hook on the top-level window never fires
  for pixels a child HWND covers. The terminal spanned edge-to-edge, so
  the left / right / bottom borders and both bottom corners were dead —
  only the caption-bar edges resized. Fix: inset the WebView2 by the
  resize-border width (12 px) on its three non-caption edges, exposing a
  ring at the window edge where the chrome's hit-testing works — including
  true diagonal resize from the bottom corners. The v0.5.9
  `ResizeGripDirection` corner grip is removed; it sat under the HwndHost
  in the airspace and never received input. (Approach confirmed against a
  second opinion — the alternative, subclassing WebView2's nested HWNDs,
  is fragile across WebView2 updates and navigation.)

## [0.5.9] — 2026-05-13

### Fixed

- **Window resize is no longer fiddly.** The chrome's resize border grew
  from 6 px to 10 px on every edge, and the bottom-right corner gets an
  extra 22 px diagonal grip on top of that. Grabbing the corner to resize
  now lands first-try instead of requiring pixel-perfect aim. The corner
  grip overlays the embedded WebView2 — `WindowChrome` intercepts
  `WM_NCHITTEST` before any child window sees the click, so the resize
  also works over the terminal area.

## [0.5.8] — 2026-05-13

### Fixed

- **Drag-and-drop files onto the terminal pastes the path** instead of
  opening the file in the embedded Edge layer's preview. Single files,
  multiple files, and folders are all supported; paths with whitespace
  are automatically double-quoted. Matches the Windows Terminal
  convention — useful for sharing images/files with `@<path>` references
  in Claude Code or any agent CLI.

## [0.5.7] — 2026-05-13

### Added

- **Scheduled jobs.** Per-project `.firepit/config.json` gains a
  `scheduledJobs` array — each job pairs a slash-command prompt with a
  cron expression and timezone. A headless runner spawns `claude -p` in the
  project directory, captures stdout/stderr, and writes a JSON record per
  run under `.firepit/runs/<job>/`. Failures, timeouts, and Claude's own
  usage metadata are surfaced in each record. Scheduler honours per-project
  overrides for retention, badge policy, and concurrency, and falls back to
  the platform defaults in `settings.json`.
- **Run-result badges on tabs.** A second amber pill next to the inbox
  badge shows how many run records have arrived since the user last opened
  the runs folder. Policy is `All` or `FailuresOnly` (configurable per
  project). Clicking the badge opens the runs folder in Explorer and marks
  everything as seen. Disabled globally via
  `platform.runBadgesEnabled = false`.
- **Hot-reload for job schedules.** Editing `scheduledJobs` in a project's
  config file invalidates only that project's scheduler state — no full
  restart, no cross-project disruption. Same FileSystemWatcher path that
  already powers quick-link reload.

### Changed

- **Spillover paths for oversized stdout** now default to a project-local
  `.firepit/runs/<job>/stdout-<guid>.log` so the history UI can read the
  full output without extra plumbing. The factory signature gained the full
  `JobRunRequest` so callers can override per project.

## [0.5.6] — 2026-05-13

### Added

- **`Ctrl+PgDn` / `Ctrl+PgUp` cycle tabs** as browser-style alternates to
  `Ctrl+Tab` / `Ctrl+Shift+Tab`. Same handler, just different muscle memory.

### Changed

- **`tabs.autoReloadOnConfigChange` now defaults to `true`.** v0.5.0's
  hot-reload pipeline has been running stable through v0.5.5; the explicit
  "field-test first, flip later" deferral is resolved. Quick-link edits in
  `.firepit/config.json` apply live by default. Existing user settings
  override this default as before — flip back to `false` in `settings.json`
  if you'd rather use the explicit `firepit_reload` MCP tool exclusively.

### Docs

- **README refreshed for v0.5.x** — adds the lazy-tab-restore, window
  placement, keyboard shortcut, and right-click-menu lines to the V1 core
  feature list. Status banner now points at the actual latest release.

## [0.5.5] — 2026-05-12

### Added

- **Window position and size persist across restarts.** Move or resize the
  Firepit window, close it, reopen — it comes back where you left it.
  Maximized state is preserved too (the un-maximized rect is also saved so
  restore-down lands at the right place). State schema gains a nullable
  `window` field; legacy `state.json` files without it fall back to
  CenterScreen + 1180×700 (the previous default). Off-screen rects (e.g.,
  laptop returned from a disconnected dock) are silently ignored.

## [0.5.4] — 2026-05-12

### Added

- **Tab keyboard shortcuts** — `Ctrl+Shift+T` opens the project picker,
  `Ctrl+Shift+W` closes the active tab, `Ctrl+Tab` / `Ctrl+Shift+Tab` cycle
  forward/back, `Ctrl+Alt+1..9` jump to tab N. Shift-prefixed variants
  (instead of plain `Ctrl+W`/`Ctrl+T`) avoid stomping on bash readline's
  delete-word and transpose-chars bindings inside the embedded terminal.
- **Tab right-click menu** — Close, Close others, Close all. Common
  terminal-app UX; each item runs through the same close path with the
  Burning-session confirmation prompt.

### Changed

- **Closing a Burning tab now asks for confirmation** instead of killing the
  agent silently. Mirrors the existing Rekindle-confirm UX. Embers, Dead,
  and Igniting tabs still close without a prompt.

## [0.5.3] — 2026-05-12

### Changed

- **Restored tabs load lazily — only the previously-active tab starts at
  launch.** Other restored tabs sit cold (no spinner, no PTY) until the user
  clicks them. The first click triggers init and shows the spinner. Cuts
  startup CPU + memory roughly in proportion to tab count, and the tab the
  user last had focused is the one Firepit prioritises. State schema gains a
  new `activeTabProjectName` field (nullable, backwards-compatible).

## [0.5.2] — 2026-05-12

### Changed

- **`.firepit` meta-project always pins to top of the project picker** so the
  cross-project hub is one click away regardless of manual entries or alpha
  order. Other discovered projects stay alphabetical; manual entries keep
  their relative ordering after the pin.

### Fixed

- **GitHub quick-link icon now resolves to the Octocat** instead of the
  generic chain-link fallback. Root cause: resource-key case mismatch
  (`IconGitHub` vs the `Capitalise()`-normalised lookup `IconGithub`).
- **Personal GitHub/Fishbowl URLs removed from `FirepitSettings.Defaults`.**
  Previously the defaults shipped with `github.com/SACRVM/{projectName}`
  and `localhost:7180/p/{projectName}` — author-specific config that
  shouldn't have leaked into the OSS defaults. QuickLinks now start empty;
  configure via `settings.json` globals or per-project `.firepit/config.json`.
  Existing user settings are untouched.

## [0.5.1] — 2026-05-12

### Fixed

- **Installer adds Firepit to user PATH** so `firepit-mcp` is resolvable from any
  shell or ConPTY child without manually editing `settings.json`. Opt-out
  available as a wizard task. Removed cleanly on uninstall. Closes #3, #6.
- **MCP spawn failures now surface in the workspace tab.** Pre-flight PATH
  resolution runs at session start; missing-binary failures show a non-modal
  banner ("⚠ MCP server failed: `<id>` — `<command>` not found on PATH"),
  click to dismiss. Closes #4.
- **Meta-project no longer creates a dead root-level `inbox/`** — actual inbox
  traffic has always gone to `.firepit/inbox/`. Templates (CLAUDE.md, README.md,
  .gitignore) updated to match. Existing meta-projects auto-clean an empty
  legacy `inbox/` on next bootstrap; non-empty ones are left alone. Closes #5.

### Added

- **"Configure" toolbar button** opens the project's `.firepit/config.json`,
  scaffolding a commented JSONC template if missing. Lowest-friction entrypoint
  to the per-project config surface. Closes #9.

### Docs

- **`docs/V1.12-INSTALLER.md` v0.2** — adds the MCP-bridge resolution decision
  and a "first-run end-to-end check" template for future planning docs.
- **`docs/ARCHITECTURE.md` v0.3** — fixes §13/§14 subsection numbering, adds
  the V1.1.4 `progress` bridge message, corrects the `ProjectMcpActivation`
  schema, adds §9.7 (MCP lifecycle errors, symmetric to §4.4), and documents
  `firepit-mcp.exe` in §13 Distribution. Closes #7.
- **`SPEC.md` v0.3** — original V1 vision preserved; tech-stack (`Pty.Net` →
  `Porta.Pty`), architecture diagram, and configuration sections updated in
  place. New "Shipped — what v0.5.0 added beyond this spec" section enumerates
  meta-project, MCP bridge, inbox, commands, hot-reload, OSC 9;4, V1.2 tab
  interactions, and the V1.12 installer. Closes #8.

## [0.5.0] — Firepit as Platform — 2026-05-11

The biggest shift since V1: Firepit becomes a meta-workspace. Per-project
config lives next to your code, Claude can talk to Firepit through MCP, and
a hidden `.firepit` central project becomes your hub for cross-project
work.

### Added

- **Per-project `.firepit/config.json`** — quick-links, MCP activations,
  agent overrides, and session env now live alongside the project. The
  file travels with your repo; gitignore at your discretion. Resolution
  order: defaults → global `settings.json` → per-project file (per-project
  wins).
- **Silent migration** — first launch after upgrade walks
  `settings.Projects[]` and splits behavioural fields out into per-project
  files. Toast confirms; `settings.json.bak` archived.
- **Hot-reload pipeline** — quick-link edits in `.firepit/config.json`
  apply live; MCP / agent / env changes surface a "restart needed" banner
  in the tab toolbar. Optional `tabs.autoReloadOnConfigChange` flag enables
  a debounced `FileSystemWatcher` (off by default).
- **Firepit MCP server** — Claude Code can call `firepit_*` tools to list
  / open / focus / close / reload tabs, and read `firepit://projects`,
  `firepit://sessions`, `firepit://settings` (secrets redacted).
  Architecture: stdio bridge `firepit-mcp.exe` ↔ named pipe ↔ in-process
  GUI host. Up to 8 concurrent client connections.
- **`.firepit` meta-project** — first-launch prompt seeds a hidden
  central project at the projects root (`CLAUDE.md`, `README.md`,
  `.claude/settings.json` preregistering the firepit MCP, `notes/`,
  `inbox/`). Your hub for cross-project knowledge and orchestration.
- **Cross-Claude inbox** — `firepit_send_to(toProject, subject, body)`
  drops a markdown message into `<toProject>/.firepit/inbox/`. Receiving
  project's tab shows an unread-count badge; click opens the inbox folder.
  `FIREPIT_PROJECT_NAME` env var injected at PTY spawn so the bridge can
  populate the `from` field automatically.
- **Custom commands** — `commands[]` in `.firepit/config.json` adds
  toolbar buttons. Three types: `shell` (spawns a process in the project
  dir), `claude-prompt` (injects text into the active session as if you
  typed it), `url` (opens in browser).
- **Icon flexibility** — bundled curated set extended from 8 → 28 named
  icons (Lucide-style minimalist). Inline SVG path-data is also accepted
  (`"icon": "M2 2L10 10z"`) — WPF's mini-language is ~99% SVG-path
  compatible, so most single-path SVGs paste in directly.
- **Tab-switch focus** — switching tabs hands focus directly to the
  embedded terminal. Type immediately, no click.
- **`docs/PLATFORM.md`** — implementation reference for v0.5.0+.
- **`docs/FISHBOWL.md`** — Fishbowl-as-canonical-MCP-integration writeup
  (one team per Firepit project, bearer-per-project pattern).

### Changed

- Versioning convention: doc names drop the `V1.x.y` pattern. New docs
  are named by feature (`PLATFORM.md`, `FISHBOWL.md`) and carry a
  `**Target:** vX.Y.Z` front-matter. Existing `V1.11/12/13`-style docs
  stay as historical artifacts.
- `SPEC.md` MCP examples updated from the older `X-Project` header
  pattern to the bearer-per-project pattern that real adapters use.

### Deferred

- Interactive approval UX for MCP mutations — every tool call is
  currently auto-allowed and logged. `state.json` already carries a
  `ToolApprovals` slot for the prompt-with-memory flow that lands later.
- Settings dialog UI for the new `Platform.*` knobs (hand-edit
  `settings.json` for now).
- Per-message threading / reply UX in the inbox.
- Auto-launch of Firepit GUI when the bridge is invoked but the GUI
  isn't running (today: clear error to Claude).

## [0.4.0] — Reliability + Tab Interactions — 2026-05-10

Two minor doc-tracks (V1.1.4 reliability fixes + V1.2 tab interactions)
shipped together.

### Added

- **Drag-to-reorder tabs** — 8 px hysteresis triggers a drag adorner;
  drop indicator (2 px brand-warm bar) snaps to the nearest gap. Order
  persists across restarts.
- **Terminal search** — `Ctrl+Shift+F` opens an in-tab overlay backed by
  `xterm-addon-search`. Live-search on input, `Enter` / `Shift+Enter`
  navigate, `Esc` closes. Each tab has its own search state.

### Fixed

- **Multi-tab cold-start race** — parallel WebView2 inits under load
  exceeded the 15s ready-handshake timeout for the 4th+ tab, leaving
  zombies that silently dropped keystrokes. WebView2 boot serialised
  through a static `SemaphoreSlim`.
- **Agent activity during thinking** — `ActivityDetector` now hooks
  Claude Code's `OSC 9;4` (ConEmu / Windows Terminal tab-progress)
  emissions via xterm.js's `parser.registerOscHandler`. Tab stays gold
  while the agent thinks even though no bytes are flowing.
- **Maximize chrome clipping** — WPF custom-chrome windows extend their
  client rect past the work area by `ResizeBorderThickness` when
  maximized. Compensated with a matching margin on the root grid; the
  yellow accent on the selected tab is fully visible again.

## [0.3.0] — V1.13 Font Scaling — earlier

- Single `ui.fontSize` setting cascades through caption, tabs, toolbar,
  dialog rows, and the embedded terminal via the bridge.

## [0.2.0] — V1.12 Installer — earlier

- Inno Setup installer with projects-root pre-seed marker.
- `/release` slash command + Version field as source of truth.

## [0.1.0] — V1 GA — earlier

M0–M8 milestones. See `docs/ROADMAP.md`. Functional translation: open
Firepit, see your projects, click each to summon Claude, run real
sessions in parallel, close + reopen and resume seamlessly.

[Keep a Changelog]: https://keepachangelog.com/en/1.1.0/
