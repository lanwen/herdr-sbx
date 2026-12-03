# Reference

See the [README](../README.md) for installation and requirements.
The plugin ID is `lanwen.herdr-sbx`.
The commands below are subcommands of the plugin binary, `herdr-sbx`.
For a local checkout, use `bin/herdr-sbx <command>`.
Run commands inside local Herdr when they need a server.
## Management model

For automatic-work permission and baseline rules, see [Status and Management](tui/status.md).
For connection choices, entry presence, and identity transitions, see [Sandboxes](tui/sandboxes.md).
Installed guest plugins and temporary policy rules have separate ownership protections described below.

## GitHub installation

Install mise and Git on the host, with `mise` and `git` available on `PATH`.
Herdr runs these manifest build commands in the downloaded plugin directory, in order:

```sh
mise trust --yes mise.toml
mise install --yes
mise run --yes build
```

The first command trusts only the plugin's `mise.toml` configuration.
mise installs the pinned Go version and runs the existing build task before Herdr enables the plugin.

## Local checkout

Use a checkout to develop the plugin or change its source.
Install [mise](https://mise.jdx.dev/) for the pinned Go version and build tasks.
Run these commands on the host:

```sh
git clone https://github.com/lanwen/herdr-sbx.git
cd herdr-sbx
mise trust
mise install
mise run deps
mise run link
```

For checkout upgrades, follow the README steps to turn Management OFF and disable the plugin.
Run `git pull --ff-only`, `mise run deps`, and `mise run link` in the checkout.
Close and reopen the manager, then accept the Start prompt or set Management to ON.

To switch from a checkout to GitHub installation, first turn Management OFF and disable the plugin as described in the README.
Unlink it before running `herdr plugin install lanwen/herdr-sbx`:

```sh
herdr plugin unlink lanwen.herdr-sbx
```

The unlink command removes the registration, not your checkout.

## Public sources

For external behavior and API contracts, consult the [Herdr documentation](https://herdr.dev/docs/) and [Docker Sandboxes documentation](https://docs.docker.com/ai/sandboxes/).
For regressions, upgrades, or new features, consult the [Herdr changelog](https://github.com/herdrdev/herdr/blob/master/CHANGELOG.md) and [Docker Sandboxes release notes](https://docs.docker.com/ai/sandboxes/release-notes/).
Record the installed Herdr and Docker Sandboxes versions before applying claims from these sources.
Distinguish features available in those versions from later releases and unreleased changes.

## Commands and panel

Run `herdr-sbx` to open the interactive sandbox manager.
The `open-status` plugin action opens the manager in a popup that requests 110 columns and 32 rows within terminal limits.
The `open-status-tab` and `open-status-split` actions open the same manager in a tab or split.
The manager detects its popup context from `HERDR_ENV=1`, `HERDR_PLUGIN_ID=lanwen.herdr-sbx`, `HERDR_PLUGIN_ENTRYPOINT_ID=status`, and an empty `HERDR_PANE_ID`.
Herdr gives tiled plugin panes a pane ID; popup pane commands have entrypoint context without a pane ID, as described in the [plugin environment documentation](https://herdr.dev/docs/plugins/#commands-and-environment).
Only Escape in the popup uses the [two-step quit prompt](tui-spec.md#popup-closing); closing it exits the manager process without closing a tiled pane or stopping the daemon.
Press `q` outside a text editor or Ctrl+C from any control to close immediately, without confirmation or waiting for active work and cleanup.
Force closing does not stop the daemon or sandbox and does not guarantee that external work or cleanup finishes or cancels.
`herdr-sbx status` reads saved daemon and sandbox observations without contacting Docker, starting work, or changing choices.
Its compact human summary includes Management, daemon health, sandbox choices, runtime, labels, status, and outstanding errors.
Use text and symbols alongside color, honor `NO_COLOR`, and disable terminal styling when redirected.
Human-readable CLI output removes terminal escape sequences and unsafe control characters from observed values and command errors.
Sandbox table fields stay on one line; diagnostic messages retain line breaks.
`herdr-sbx status --json` returns schema version 4 without terminal styling.
JSON preserves the original field values through JSON escaping.
It includes observation times, Management, daemon health, sandbox identity and enabled choices, native herdr state, stable entry associations, herdr plugin selections, and separate coded errors and warnings.
Missing observations remain explicitly unknown; retained labels are last known rather than fresh catalog facts.
Expose observation freshness instead of running slow active diagnostics.

`herdr-sbx daemon start` is idempotent, selects Management ON, clears a saved Stop choice, and starts the daemon after earlier cancellation settles.
`herdr-sbx daemon stop` selects Management OFF and waits for cancellation and exit.
If exit cannot be confirmed within one minute, it returns `D0001` and keeps Stop selected.
Herdr startup hooks call `herdr-sbx daemon start --automatic`, which respects a saved OFF choice.
`herdr-sbx daemon status` reports only daemon health and the saved On/Off choice.
Its `--json` form contains the same management, daemon fields, and daemon-scoped diagnostics as root JSON status, without sandbox or plugin data.

### CLI acceptance scenarios

- **S12** — Status output does not start the daemon or mutate setup; redirected and JSON output contain no terminal styling.
- **S19** — Daemon start and stop preserve the saved choice, and daemon status JSON matches the daemon subset of root status JSON without starting work.

The [shared interface specification](tui-spec.md) links to each feature.
Diagnostic presentation and recovery controls are defined in [Diagnostics](tui/diagnostics.md).

### Diagnostic codes

Codes contain a component letter and four digits.
The letters identify the daemon (D), sandbox inventory (S), herdr and SSH (H), registration (R), herdr plugins (P), and temporary access (T).

| Code | Meaning |
| --- | --- |
| `D0001` | A daemon control or stop-confirmation deadline expired. |
| `D0002` | A daemon start request failed. |
| `D0003` | A daemon stop request failed for a reason other than a deadline. |
| `D0004` | The saved daemon status could not be read. |
| `D0005` | The daemon event stream is reconnecting. |
| `D0006` | Saving a diagnostic dismissal failed. |
| `S0001` | The sandbox daemon or its inventory could not be read. |
| `S0002` | Sandbox deletion could not be verified, so the existing herdr entry remains. |
| `H0001` | Sandbox SSH setup failed. |
| `H0002` | A herdr label could not be changed. |
| `H0003` | The guest herdr executable lacks a required machine-API capability. |
| `H0004` | An explicit Fix herdr attempt failed. |
| `R0001` | Sandbox registration failed without a more specific outcome. |
| `R0002` | Changing the Enabled choice or removing a herdr entry failed. |
| `R0004` | An informational Re-sync outcome. |
| `R0005` | The sandbox-to-entry association is ambiguous. |
| `R0006` | Project workspace setup failed. |
| `R0007` | Sandbox or guest setup failed. |
| `R0008` | Herdr cannot safely create an offline entry. |
| `R0009` | Preparing guest Bash startup files for Docker's forwarded SSH agent timed out. |
| `P0001` | Saving a herdr plugin synchronization choice failed. |
| `P0002` | A guest herdr plugin could not be synchronized. |
| `P0003` | A guest herdr plugin inspection response was malformed. |
| `P0004` | Host herdr plugin choices or defaults could not be read. |
| `P0005` | Confirmed sandbox network policy blocked a guest herdr plugin build. |
| `T0001` | Installation with temporary download access failed. |
| `T0002` | Temporary download access cleanup failed. |

`R0004` appears only in Events, while `R0005` and `S0002` are nonblocking warnings.
Other current codes and unknown codes represent errors.
A stopped sandbox without an entry is neutral and does not produce `R0008`.

## Daemon and recovery

Herdr starts the daemon when its server starts, completes a handoff, or creates a workspace.
Linking or enabling the plugin in an existing server does not trigger startup.
The [Management specification](tui/status.md) defines startup prompts, cancellation, and baseline capture.
The daemon exits when the plugin is disabled or the final local server stays stopped.
Closing the panel does not stop it.
After a daemon crash, reopen the TUI and accept the Start prompt.

`RUNNING` means that the event stream is active, not that every sandbox is ready.
The status includes the last successful sync and any reconnect error.
Host downloads select the local Herdr CLI version and compare the release checksum before SSH transfer.
Captured Herdr, sandbox CLI, and SSH command output is limited to 16 MiB per command, including stdout and stderr.
If output exceeds this limit, the plugin stops the command and reports an error without returning a partial response.
Recovery can replace a confirmed guest executable with that version and request a live handoff, which replaces the server while preserving panes.
If the handoff fails, the plugin reports the error without forcing a restart.
Broken or ambiguous installations require user action.
After every machine-add attempt, verify the local machine catalog up to three times, separated by 150 milliseconds, with a five-second overall verification deadline.
Checks are read-only and stop promptly on cancellation; they never open a guest connection or repeat the add.
Immediately after an add, only a trusted acknowledged machine ID with the expected target and default session confirms that operation.
On a later reconciliation with Management ON, the plugin also adopts a unique unclaimed connection with the exact sandbox target and default session, even if the previous attempt had no acknowledgement.
It rechecks the exact sandbox UUID/name after reading connections, imports the actual native Enabled state and observed label, and clears the pending request without another add or native enable.
After a confirmed connection is saved, resolve its earlier explicit-add failure that specifically reported the entry absent after setup.
Keep that failure in resolved Events and retain unrelated Rename, Remove, or Disable errors.
A conflicting nonempty acknowledgement, competing owner, duplicate candidate, wrong session, or unreadable observation prevents adoption.
Management OFF permits this association change only through explicit Enable.

A complete successful inventory also resolves guest setup errors (`R0007`) for an older sandbox UUID when that UUID is absent and exactly one different UUID in the same daemon scope now has its recorded name.
Keep those errors in resolved Events; preserve current-instance errors, other scopes, ambiguous or unavailable inventory, and absence without a same-name replacement.
A UUID-only error without its daemon scope does not prove this association.

Save an unverified acknowledgement as optional `pending_profile_id`, separate from confirmed `profile_id`.
Readable final absence and unavailable final verification have distinct sandbox explanations.
An unresolved attempt never automatically repeats an add; an explicit eligible retry requires a fresh successful catalog read with unambiguous absence.
The existing recognized server-not-ready recovery is a narrow exception: successful safe guest alignment permits one add retry only after a new readable catalog check confirms absence after repair.
A candidate, unavailable catalog, changed identity, or newer disabled choice prevents that retry.
A known transient remote timeout, unavailable sandbox SSH proxy, or platform-detection failure shares the same one-retry bound, after successful readiness preparation and new same-identity, desired-choice, and absence checks.
If native add exits nonzero, supplies no trusted acknowledgement, explicitly reports `machine was not saved`, and reports a recognized transient setup failure, the final successful catalog absence can settle Pending as a known no-effect attempt. After fresh same-UUID and permission checks, clear Pending durably and retain positive registration intent for the existing 30-second cycle, including after restart. An acknowledged ID, candidate, timeout or lost response without that explicit result, unreadable check, or unknown wording retains Pending and cannot trigger replay. A failed Enable observation does not cancel an accepted registration request; explicit Disable does. This narrow text fallback matches the observed Herdr 0.9.5 failure output; the public [add-machine contract](https://herdr.dev/tui/docs/connecting-machines/#add-a-machine) does not provide a structured no-save result.

Guest observations, connection failures, and recovery outcomes follow the [sandbox specification](tui/sandboxes.md#guest-observations-and-recovery).
Successful plugin synchronization and bounded audits follow the [plugin specification](tui/plugins.md).

New guest servers start in the resolved project directory.
Existing servers reuse a matching workspace or receive one project workspace.
For installed sbx v0.45.1 on macOS/Linux, the daemon's nonempty `workspace` is already the guest's primary working directory in both direct and clone modes.
Validate and use that inventory path for project setup instead of running `sbx exec … pwd -P`.
Clone mode can be identified separately from the daemon's `source_repo_dir` or clone label; `sbx ls --json` omits those fields.
Keep the guest directory probe for worktree overrides or conflicting or invalid workspace metadata.
Reject a non-string inventory workspace as an invalid daemon response.
Do not invent a project path for a mountless sandbox.
On hosts requiring path conversion, use the guest probe unless the conversion is verified.
Keep a saved pending guest path on retry.
The plugin records completion for the saved connection, so a workspace that you close stays closed while that connection remains.
Removing the saved connection, or confirming that it is absent, invalidates project completion for its replacement.
Re-adding verifies and reuses an existing project pane or starts a fresh server in the project directory; saved plugin observations, choices, and guest files remain.
Without project metadata, workspace setup stays unchanged.

State uses `HERDR_PLUGIN_STATE_DIR`, or `${XDG_STATE_HOME:-$HOME/.local/state}/herdr/plugins/lanwen.herdr-sbx` by default.
The directory holds stable association and enabled-choice records, daemon status, `state.json.worker.log`, and `guest-plugins.json`.
Registration records bounded structured evidence at remote probe, add, failed identity check, and catalog verification boundaries.
Records identify the stage, stable sandbox ID, attempt, elapsed time, effective deadline and cancellation, acknowledged machine ID, command error, and sanitized combined output.
The concise UI explanation is separate from this evidence.
Detailed registration events retain the structured stage evidence in the bounded history inside `state.json.status`.

| Starting state | Action | Immediate feedback | External effect | Settlement and failure |
| --- | --- | --- | --- | --- |
| Registration remote probe | Record the probe result | Routine success stays out of Events | Retain structured diagnostics in the owned log | Failed probes remain in Events; saved historical events and other registration stages stay unchanged |

Inline panel actions do not write registration diagnostics to process stdout or stderr, including evidence-save failures.
The dedicated worker binds registration diagnostics to its existing owned logger in `state.json.worker.log` and its `.1` and `.2` archives below.
Each captured command output or error is limited to 16 KiB; terminal control sequences are removed, and Authorization header values and token, password, secret, or api_key assignments are redacted.
The plugin does not claim to reconstruct command output that an earlier executable did not record.

The daemon writes timestamped text events with severity and short details, including startup, reconnects, shutdown, prerequisite changes, and sandbox outcomes.
Identical prerequisite reports and sandbox outcomes are suppressed until their state or detail changes; foreground prerequisite and reconciliation tables stay unchanged.
Full command output and multiline reports are omitted from the daemon log; saved diagnostics remain separate.
The daemon retains three log files total: the active `state.json.worker.log`, the newest archive `.worker.log.1`, and the oldest archive `.worker.log.2`.
Each file has a nominal 1 MiB limit and private permissions.
Rotation checks run every 100 milliseconds, so active output can exceed the limit briefly.
Large bursts discard the oldest chunks beyond the retained history.
Rotation preserves the active file descriptor by copying and truncating the file; unsynchronized direct writes to stdout or stderr can race that final rewrite.
For a custom Herdr state location, provide its plugin state directory explicitly.
After a binary update, reopen the panel and restart the daemon to load it.
An already-running daemon keeps its earlier executable and `daemon start` alone does not replace it; use `daemon stop` followed by `daemon start`.
A mixed-version daemon can rewrite the shared status journal without fields introduced by the new binary, including diagnostic references and dismissals.
Run `mise run link` to build and relink the checkout after manifest changes.

### Sandbox daemon discovery

On macOS, observation first runs `sbx daemon status --json` using `PATH`.
If that executable is missing and no custom `HERDR_SANDBOXES_SBX_APP_NAME` is set, it reads the existing `/sandbox` API through `~/Library/Application Support/com.docker.sandboxes/sandboxes/sandboxd/sandboxd.sock`.
A successful, valid inventory response, including an empty inventory, establishes a running daemon and that socket.

| Starting state | Action | Immediate feedback | External effect | Settlement and failure |
| --- | --- | --- | --- | --- |
| PATH CLI available | Observe daemon status | Normal status or diagnostic | Run the status command | Preserve command errors, timeouts, and invalid responses |
| PATH CLI missing, default macOS socket reachable | Read `/sandbox` | Running daemon and socket after validation | Read existing inventory | Accept a valid response, including an empty inventory; retain API, permission, and timeout errors |
| Default socket missing or refusing connections | Find a Homebrew CLI | Normal status or diagnostic | Try `/opt/homebrew/bin/sbx`, then `/usr/local/bin/sbx`, skipping unavailable executables | Run the first usable CLI and preserve its errors |
| Custom app name set, PATH CLI missing | Skip the default socket and find a Homebrew CLI | Status or diagnostic for the custom app | Retain the app-name arguments | Never infer a custom daemon from the default socket |
| CLI and eligible socket unavailable | Report discovery failure | Diagnostic | No daemon is started | Later observations repeat discovery and can recover after installation |

CLI-only commands also use `PATH`, then the Homebrew locations on macOS.
Socket discovery can observe a running daemon while CLI prerequisites remain unavailable.
Discovery never starts a daemon or changes `PATH`.
Other platforms retain their existing discovery behavior.

## Sandbox SSH agent

Guest preparation installs a `herdr-sbx SSH agent` block in `~/.bashrc` and the first existing Bash login file: `~/.bash_profile`, `~/.bash_login`, or `~/.profile`.
For this preparation step, the plugin uses scoped `sbx exec` with `env -u BASH_ENV /bin/bash --noprofile --norc -c`.
This updates startup files for the sandbox's default user without reading shell startup hooks first.
On macOS and Linux, guest preparation and workspace probes unset host `SSH_AUTH_SOCK` in the outer `sbx exec` process.
This preserves Sandboxes' saved forwarding target.
The parent environment and explicit `sbx setup ssh` agent selection stay unchanged.
Windows keeps the inherited environment because an unset `SSH_AUTH_SOCK` selects the [native OpenSSH agent fallback](https://docs.docker.com/ai/sandboxes/configuration/settings/#sshagentsocketpath).
The running-sandbox eligibility check remains required because `sbx exec` can start a stopped sandbox, except during initial registration authorized by a saved `created` request or explicit Enable.
Created-event registration requests are persisted separately in the status sidecar before preparation and before the registration lock. The existing 30-second catch-up reloads them after restart, including when provisioning has not yet exposed the UUID or a usable runtime. Management OFF pauses the request; explicit Disable, deletion, or verified replacement cancels it. The final pre-add handoff is ordered with explicit cancellation under the sidecar lock. A creation-authorized attempt requires the exact saved scope, UUID, and name at every add claim, including its existing bounded safe retry. A cancelled pre-add request keeps its Disabled choice if later host observation fails. A durable pending-add record makes the request inert under the existing strict verification protocol. Keep the request until verified association or explicit cancellation. An uncertain add never authorizes automatic replay. Events that the plugin never received are outside this recovery guarantee.

With Management ON and no explicit Disabled choice, that event uses normal guest preparation and `herdr machine add` even when the new sandbox is stopped.
This may start the sandbox; ordinary stopped discovery and existing stopped entries do not authorize guest work.
Explicit Enable also saves the exact UUID/name request and prepares and adds a missing connection while running or stopped, with Management ON or OFF.
It leaves Management unchanged; later automatic retries wait while OFF.
If none of those login files exists, it creates `~/.profile`.
The block sets `SSH_AUTH_SOCK=/run/ssh-agent.sock` only when Docker's forwarded agent socket exists.
This bypasses [Herdr's rejection of root-owned agent sockets](https://github.com/herdrdev/herdr/issues/5077) for interactive Bash panes and Git or agents started from those shells.
It keeps the inherited agent address when that socket is absent.
Direct process launches and restored agents that do not read Bash startup files are outside this workaround.

| Starting state | Action | Immediate feedback | External effect | Settlement and failure |
| --- | --- | --- | --- | --- |
| Management ON, Enabled running sandbox, entry present or being prepared | Normal guest preparation | Existing preparation status | Install the shell block before creating the initial project pane or a missing project workspace | A new Bash shell uses Docker's socket when present; no guest server restart or agent-link changes |
| Prepared guest, project directory known, guest server absent, inherited `SHELL=/bin/sh` or another shell | Initial project startup | Existing preparation status | Launch the server with `SHELL=/bin/bash` and the resolved project directory | Ordinary Bash panes read the managed startup block. Startup errors retain the existing setup diagnostic |
| Guest has an explicit `terminal.default_shell` | Initial project startup | Existing preparation status | Preserve the guest configuration | The [configured shell](https://herdr.dev/tui/docs/configuration/#terminal-defaults) takes precedence over the server's Bash default |
| Existing running guest server | Prepare or Re-sync | Existing preparation status | Update shell startup files without restarting the server | Existing shells keep their environment. The Bash default applies to a later plugin-managed server launch. Bash panes can read the updated startup file |
| Prepared guest with unchanged choices | Reconcile | Retain readiness | Use the existing bounded guest audit; repeat preparation updates the same blocks | No duplicate blocks or changes to unrelated settings |
| Native Docker agent socket absent | Start a Bash shell | Normal shell startup | Leave the inherited `SSH_AUTH_SOCK` unchanged | Other agent setups continue to work |
| Guest startup file is a symlink, a special file, contains an incomplete owned block, or cannot be written | Prepare guest | Sandbox setup diagnostic `R0007` | Leave the failing file unchanged | Preparation does not claim readiness; resolve the file problem and choose Re-sync |
| Management OFF, sandbox Disabled, or sandbox stopped without fresh creation authorization | Automatic reconciliation | Existing inactive state | Do not install or update startup blocks | Previously installed blocks remain in place |

The plugin owns only the marked blocks and preserves other startup settings and file permissions.
It does not copy host shell configuration, change signing keys, or modify Docker's socket.
Remove the marked blocks from the guest startup files to remove the workaround; active Management can install them again during preparation.

## Guest agent integrations

During guest preparation, the plugin reads `herdr api schema --json` from the guest without starting a daemon.
It decodes the supported targets from `schemas.request.$defs.IntegrationTarget.enum`, available since the minimum supported Herdr version, 0.9.1.
For every supported target with a matching guest directory at `/usr/share/sandbox/kit/<target>` or an external executable with that exact name on guest `PATH`, it runs `herdr integration install <target>`.
Executable discovery excludes shell builtins and keywords and requires a regular executable file.
Herdr supplies the integration hooks through its [integration installation command](https://herdr.dev/tui/docs/integrations/).
Preparation supports multiple matches and skips targets without a matching kit directory or executable.
Executable discovery supports sandboxes without kit directories, including the default v2 templates and renamed mixins whose executable matches.
It uses exact names; differently named kits and executables do not match automatically.
For example, `cursor-agent` or `agy` alone does not match a differently named Herdr target without that target's kit directory.
It does not create kit or agent configuration directories, infer agents from sandbox names, or copy host agent configuration.
It installs or refreshes matching integrations after shell preparation and before guest plugin synchronization, for both new and existing associations.
Repeated preparation uses Herdr's installation command to update the existing integration.
It does not restart agents or guest servers.

Schema retrieval failures, malformed or empty target schemas, unsafe target names, and integration command failures show `preparation failed` with diagnostic `R0007` and preserve the machine association.
If a matching executable has no usable agent configuration, Herdr's installation error follows this same failure path; the plugin does not create the missing configuration directory.
Successful and failed preparation observations use the existing bounded readiness cache; Re-sync or a fresh lifecycle observation can retry sooner.
Automatic integration installation requires Management ON and an enabled, running sandbox with verified identity.
Turning Management OFF or disabling a sandbox leaves installed integration hooks in place.

## Guest plugins

Defaults, overrides, and visible recovery behavior are defined in [Herdr plugins](tui/plugins.md).
The daemon notices selection changes about once per second when idle.

The main herdr instance supplies each plugin's ID, version, installed root, exact manifest path, and source metadata when available.
Guest synchronization copies a source snapshot from that installed root, excluding `.git`, paths covered by its `.gitignore` rules, private state, and unsafe files.
It skips symlinks and special files without following or transferring their targets; a skipped file alone does not make the plugin Unsupported.
Source reads stay within the opened plugin directory and reject files and directories replaced after selection.
The 128 MiB source limit counts bytes actually read, including files that grow during synchronization.
It uses the snapshot digest as the guest revision instead of downloading an unpinned GitHub source archive or applying plugin-specific release recipes.
Plugins without a local source, Linux support, or safe transferable files are marked Unsupported in the Plugins tab with a reason.
An architecture mismatch found after inspecting a sandbox appears as a sync error for that sandbox.

The daemon transfers the source snapshot over SSH, runs manifest build commands that apply to Linux in their declared order inside the sandbox, then links and enables the plugin with guest herdr.
It validates the plugin manifest and copies its original bytes to the guest, because build scripts may read the manifest text.
Herdr `plugin link` does not run the build commands by itself.
An attempt is recorded before the guest build starts, so a failure or interrupted connection does not cause an automatic repeat on later reconciliation or daemon restart.
The failed source directory remains available for manual repair, and Re-sync inspects guest herdr for a matching, enabled revision before retrying the build.
For manual repair commands and failure presentation, see [Herdr plugins](tui/plugins.md).
Local or modified source cannot be reproduced by a clean GitHub install command; report its source identity and manual repair path.
Removing `.git` can prevent plugins that need Git metadata from building, in which case manual intervention is required.
Sandbox builds may need network access; a confirmed blocked policy-log entry during the attempt uses `P0005`, while ordinary timeouts or HTTP failures retain the original build error.
The plugin does not change sandbox network policy automatically.
Guest plugin inspection ignores unrelated SSH startup text and reports malformed response structure without exposing guest configuration.
Such failures use `P0002`, or `P0003` for a malformed guest response, remain in the event history, and open the affected sandbox from the Errors section.
Guest inspection applies the same ownership rules to every herdr plugin.
Canonical `<plugin-id>-<revision>` direct-child roots physically inside the private herdr-sbx guest plugin directory are managed.
Noncanonical roots and paths that resolve outside that directory are external and remain unchanged.
Guest inspection checks only the tools needed by the synchronization protocol.
Guests need `jq`, `tar`, `sha256sum`, and `base64` for synchronization.
Individual herdr plugins can have their own runtime dependencies.
Use manifest declarations, not plugin-ID-specific dependency lists.
Exclude herdr-sbx itself from guest synchronization.
Only shortcuts for the selected plugin and an absent guest prefix are copied from local Herdr configuration.
Conflicting shortcuts, different explicit prefixes, and externally managed installations require user action.
Configuration backups retain the original comments and formatting in `config.toml.herdr-sbx-<plugin-id>.bak`.
Other host configuration, environment variables, and credentials are not copied.

## Temporary download access

Host Herdr installation needs its own download access, and guest plugin builds may need sandbox network access.
Normal synchronization does not change sandbox network policy automatically.
The temporary download action is unavailable in the panel until its approval and policy flow is reworked.
All processes in that sandbox share this temporary HTTPS GET access.
The plugin removes only rules returned as newly created by its request.
Existing rules and denies stay unchanged.

Automatic cleanup runs only while Management is ON, including after installation failure or cancellation.
A crash or Management OFF can leave access active until Management resumes or an explicit eligible action handles it.
Pending cleanup blocks registration.
Cleanup records without a saved policy sandbox stay pending for manual inspection.
Changed rules and uncertain creation results require manual inspection.
Concurrent rule edits can race with removal because the policy API has no conditional delete.

Explicit Re-sync and selected reconciliation wait for existing registration work with context cancellation.
The panel keeps the request pending and does not ask the user to repeat it because a registration lock is busy.
Background duplicate catch-up is coalesced for a later tick.
Created and started lifecycle events retain distinct required work through contention or transient pre-add observation and remote-probe failures, including stopped creation intent; duplicate events do not repeat it.
A failed remote probe before an add retains the creation request for the next worker tick; it does not grant replay permission after an uncertain add.

## Development

`cmd/herdr-sbx` owns command definitions and argument handling.
The internal packages divide the work as follows:

| Package | Responsibility |
| --- | --- |
| `sbx` | Sandbox CLI and daemon communication |
| `herdr` | Herdr machine, workspace, plugin, and SSH operations |
| `precheck` | One file per prerequisite stage; `inspect.go` defines order |
| `registration` | Machine association, enabled choices, preparation, version recovery, and project workspace setup |
| `lifecycle` | Events, reconciliation, deletion, and daemon lifetime |
| `guestplugins` | Selections, local payloads, and shortcut merging |
| `store` | Durable records, locks, observations, and cooldowns |
| `panel` | Display, selection, and interactive actions |
| `process`, `version` | Command execution and tool version comparison |

Run `mise run deps` before tests.
Use `mise run fmt` to format Go files and `mise run build` to rebuild the linked binary.
Use `mise run lint` for Go, POSIX shell, and source vocabulary checks.
Run `mise run go-lint`, `mise run shellcheck`, and `mise run source-words-check` separately when needed.
Go linting uses the explicit checks in `.golangci.yml`, including correctness, ineffective assignments, unused code, global variables, `init` functions, structured logging, and selected go-critic diagnostics.
Every Go function, including tests, must pass both gocognit and revive cognitive complexity checks with a maximum of 15.
Function and method declarations, including tests, must have at most five named input parameters, excluding the receiver.
Related required values belong in a cohesive input type; optional settings can use an options type.
The revive `argument-limit` rule counts named declaration parameters; it does not count unnamed parameters or inspect anonymous functions or function types.
Structured logging uses owned loggers, capitalized messages, typed attributes, and constant attribute keys.
Use context-aware logging when a context is available.
`mise run source-words-check` rejects `legacy` in Go, Python, shell, Ruby, and Swift source, including identifiers, comments, and strings.
The source check ignores letter case and also checks nonignored files before their first commit.
Documentation and configuration files are outside that source vocabulary rule.
Use `mise run vulncheck` to check reachable Go vulnerabilities against the Go vulnerability database.
These tasks install their pinned tools on first use and need network access for installation.
The vulnerability check also needs network access to read the database and fails when it finds reachable vulnerabilities.
Development tools are scoped to these tasks, so normal plugin installation still installs only Go.
Follow the [development workflow](development-workflow.md) for assignments, contract tables, review, and artifact acceptance.

### Commit messages

New commits use [Conventional Commits](https://www.conventionalcommits.org/), for example `feat: add sandbox filtering` or `fix(panel): preserve the selected row`.
Use `!` after the type or scope for a breaking change, for example `feat!: change the status format`.
The pinned [Go commitlint](https://github.com/conventionalcommit/commitlint) checks messages without Node.js or npm.
Version 0.12.0 has an upstream parser bug: a body followed by a `BREAKING CHANGE:` footer can crash the check even for a valid message.
Until that bug is fixed, mark breaking changes with `!` in the header and omit that footer.
Its default rules allow `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, and `revert`.
Headers must contain 10–72 characters; body and footer lines must contain at most 100 characters.
Git-generated merge, revert, and fixup messages use the tool's default exceptions.

Check a message manually or enable the local hook for this checkout:

```sh
printf '%s\n' 'feat: add sandbox filtering' | mise run commitlint
mise run commitlint -- --message /path/to/commit-message
git config --local core.hooksPath .githooks
```

If you already use a custom `core.hooksPath`, add the commitlint invocation to your existing `commit-msg` hook instead of replacing that path.
The `Commit messages` GitHub workflow checks all commits introduced by a pull request, including multiline messages, and leaves earlier repository history unchanged.

### Verification

The test tasks use isolated home directories and Herdr state:

```sh
mise run test
mise run check       # Race tests and go vet
mise run test-panel  # Panel process with simulated commands
mise run test-worker # Two temporary Herdr servers and a simulated sandbox daemon
```

Repeatable verification and artifact tasks:

```sh
mise run verify-panel  # Isolated panel tests, then build bin/herdr-sbx
mise run verify # Action pins, formatting, lint, vulnerabilities, isolated race tests, vet, then build
mise run action-pins-check # Read-only GitHub Action SHA validation
mise run capture-screenshots # macOS: simulated frames into docs/screenshots
mise run capture-screenshots -- /tmp/herdr-sbx-contrast --terminal-background '#E8D8C8'
python3 -m unittest discover -s scripts -p 'test_*.py'
```

GitHub CI runs `verify` and the workflow helpers' network-free tests.
The action-pin check uses Ruby's standard YAML parser (Psych); Ruby must be available locally and on CI.
It checks workflow and tracked action metadata, rejects mutable remote references, and permits local `./` actions.
Use literal YAML mappings and sequences for this check; aliases, anchors, explicit tags, and duplicate keys are rejected.
Screenshot rendering requires macOS and Swift; worker tests require an installed Herdr binary and run separately.
Neither verification task restarts, relinks, or reloads the live plugin.
Reopen the panel after rebuilding to load the executable; daemon updates follow the recovery instructions above.

For an assigned PR publication, prepare a body containing `![alt](path)` references to every supplied image, relative to the command's working directory:

```sh
mise run publish-pr-images -- --pr 7 --repo lanwen/herdr-sbx --body-file /tmp/body.md docs/screenshots/status.png
```

The helper preserves supplied prose, uploads through `gh --attach`, and verifies the published attachment URLs and body.
It does not generate a description or select images.
An interrupted upload may have changed the PR; inspect the actual body before retrying.

Tests live beside their implementation.
For one package, run `mise exec -- python3 scripts/test-go.py test ./internal/registration -count=1`.
Worker tests require a local Herdr binary.
These tasks do not use the normal sandbox daemon.

`mise run test-real` requires a dedicated authenticated environment with exactly one disposable sandbox.
Set `HERDR_SANDBOX_TEST_ROOT` to a new path under `/tmp`.
Set `HERDR_SANDBOXES_SBX_APP_NAME` and `HERDR_SANDBOX_TEST_NAME` to dedicated names that start with `herdr-sbx-test-`.
Set `HERDR_SANDBOX_TEST_SSH_CONFIG` to its SSH configuration, with absolute key paths.
The script isolates local Herdr and SSH state but does not create the test environment.

Use `HERDR_SANDBOX_TEST_LIFECYCLE=1` only with disposable data because it stops and deletes the named sandbox.
`HERDR_SANDBOX_TEST_EXPECT_MISSING=1` requires an initially absent guest Herdr binary.
`HERDR_SANDBOX_TEST_TEMPORARY_ACCESS=1` also requires that flag and a fixture that blocks guest installer downloads with HTTP 403.
It explicitly authorizes temporary access for that fixture.
Real sandbox, Linux host, and interactive overlay validation require their own environments and remain separate from isolated tests.

## Implementation boundaries

Reuse the current Bubble Tea root model, custom expanded-row renderer, and shared layout for rendering and mouse targets.
The current dependency pins are Bubble Tea v2.1.0 and Bubbles v2.2.1.
Keep external work in commands and typed result messages, with identity and generation checks for stale responses.
Update handles input and state transitions, while View only renders stored observations and choices.
Keep persistent intent, cancellation, identity checks, and operation serialization in services shared by the daemon and explicit actions.
The panel must not reconstruct these rules from display labels.
