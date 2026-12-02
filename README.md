![Unittest status badge](https://github.com/Hochfrequenz/aibap.mcp/workflows/Unittests/badge.svg)
![Coverage status badge](https://github.com/Hochfrequenz/aibap.mcp/workflows/coverage/badge.svg)
![Linter status badge](https://github.com/Hochfrequenz/aibap.mcp/workflows/golangci-lint/badge.svg)

# aibap.mcp

A community-built [MCP (Model Context Protocol)](https://modelcontextprotocol.io) server that lets AI assistants like Claude read, write, and manage ABAP source code on SAP systems — directly from the editor.

> **Community project.** This project is not affiliated with, endorsed by, or supported by SAP SE. SAP and ABAP are trademarks of SAP SE.

## Obey SAP API Guidelines
When using this MCP server, make sure to obey the [SAP API Policy](https://help.sap.com/doc/sap-api-policy/latest/en-US/API_Policy_latest.pdf) (see also [the respective FAQ](https://www.sap.com/documents/2026/04/e2a0665e-4c7f-0010-bca6-c68f7e60039b.html)).
> [!WARNING]
>  You must not use this MCP server for purposes outside the intended scope of the ADT API as a development tooling framework. Specifically, this MCP server is not intended for programmatic reading of application tables or export of business data, SQL execution against SAP backend systems, business data integration or runtime orchestration, agentic AI workflows operating on business data, or substitution for business APIs.

---

> [!TIP]
> **Your agent can run the ABAP it just wrote — `run_class`!** 🚀 This server does not stop at writing and activating code, it closes the loop: `create_object` → `set_source_from_file` → `activate_object` → **`run_class`**, which invokes ADT's classrun (*Run as ABAP Application*) on any global, active class implementing `IF_OO_ADT_CLASSRUN` and hands the console output back to the agent. So the agent can check what its code actually printed instead of asserting that it works — the runtime-only defects a syntax check never sees. Nothing to install on the SAP side. `run_class` isn't limited to classes that already exist for their own sake, either — wrap any ABAP logic (a report's `SUBMIT`, a function module call, an ad-hoc expression) in a throwaway classrun class to run it, so it's the tool to reach for whenever you need to execute ABAP that has no dedicated tool of its own. See [Available tools](#available-tools-79).

## How it works

The server connects to your SAP system via the **SAP ADT (ABAP Development Tools) REST API** — the same HTTP API that ABAP Development Tools for Eclipse uses under the hood. For the vast majority of operations, that's all you need: no SAP GUI, no RFC, no additional middleware.

The SAP-touching code lives in [**adtler**](https://github.com/Hochfrequenz/adtler), a standalone Go client library for the ADT REST API. aibap.mcp is the thin MCP layer that exposes adtler's operations as MCP tools.

```mermaid
graph TD
    A["Claude / AI assistant"] -->|"MCP (stdio)"| B["aibap.mcp<br/>(tools/ wrappers)"]
    B -->|"Go API"| C["adtler<br/>(SAP ADT client library)"]
    C -->|"HTTP + Basic Auth or OAuth2 + CSRF"| D["SAP System<br/>/sap/bc/adt/..."]
    B -.->|"BlackMagicClient interface<br/>(BYO Go hook, compile-time —<br/>no default impl shipped)"| E["your BlackMagicClient impl<br/>(you write this,<br/>baked into a custom build)"]
    E -.->|"SAP GUI / RFC / whatever you can conjure"| D

    style E fill:#fff,stroke:#888,stroke-dasharray: 5 5
```

### The BlackMagic fallback (BYO)

A handful of operations aren't exposed by the ADT REST API at all — customizing table writes (SM30/SM34), transport release on ECC (SE09), and similar SAP-GUI-only workflows. For these, aibap.mcp defines a `BlackMagicClient` Go interface, but **ships no implementation**. The hook says *what* the tool needs done; it does not say *how* to do it.

If you command the forbidden knowledge (or the raw power) to make SAP GUI, SAP Web GUI, RFC, or whatever else you've conjured bend to your will, you can write a Go implementation of `BlackMagicClient` and compile it into a **custom build** — the hook is a package-level `var blackMagic tools.BlackMagicClient` in `main.go`, set from a build-tagged `init()` in a file you maintain in your own fork. There is no runtime flag or config entry for this; the choice is baked into the binary at compile time. Your build then calls through your implementation transparently for the fallback-requiring tools. The interface is deliberately shape-agnostic: any Go struct that satisfies it works. If your implementation also satisfies the optional `tools.DebugTriggerer` interface (`TriggerDebugRun`), `debug_run` with `trigger.kind: gui` starts the run using your arcane powers instead of returning instructions for a person. No public implementation is shipped — producing one, and maintaining a custom build, is the implementer's own problem (and, arguably, part of the craft).

Without such a build, the fallback-requiring tools return an error at runtime on the stock binary; everything else keeps working. If building your own binary isn't your path, a GUI-driven peer MCP (for example [sapgui.mcp](https://github.com/Hochfrequenz/sapgui.mcp), which your agent calls directly — separate from this server, not plugged into its `BlackMagicClient` interface) can cover the same SAP-GUI-only workflows from outside.

## Available tools (79)

Tools are organized into groups. By default, all groups except `debug` are enabled. Tools that accept an `object_uri` parameter also accept an array of URIs for batch operations with parallel execution.

<details>
<summary><strong>Source code</strong> — <code>source</code> (8 tools)</summary>

| Tool | Description |
|------|-------------|
| `get_source` | Read ABAP source code of any object (supports batch) |
| `get_class_definition` | Read only the class definition (no implementations) — saves ~95% tokens on large classes |
| `get_include_source` | Read class include source (testclasses, definitions, implementations, macros) |
| `set_source_from_file` | Write ABAP source from a local file (auto-locks); also takes a class include URI (`.../includes/testclasses` etc.) |
| `set_include_source` | Write class include source (requires lock on the class) |
| `patch_source` | Apply line-based or search/replace edits to source code (auto-locks) |
| `pretty_print` | Format ABAP source code using SAP Pretty Printer |
| `create_test_include` | Bootstrap the test-classes include (CCAU) for a class that has never had one |

</details>

<details>
<summary><strong>Code intelligence</strong> — <code>code-intelligence</code> (4 tools)</summary>

| Tool | Description |
|------|-------------|
| `get_completions` | Get code completion proposals at a cursor position |
| `navigate_to_definition` | Jump to the definition of a symbol at a source position |
| `get_abap_doc` | Look up ABAP keyword documentation |
| `verify_source` | Syntax-check source code without saving to SAP |

</details>

<details>
<summary><strong>Objects and packages</strong> — <code>objects</code> (12 tools)</summary>

| Tool | Description |
|------|-------------|
| `search_objects` | Search for objects by name pattern and type (supports wildcards) |
| `browse_package` | List all objects in a package (flat, one level) |
| `get_object_info` | Get object metadata: type, package, description (supports batch) |
| `object_exists` | Check if an ABAP object exists (true/false + metadata, supports batch) |
| `where_used` | Find all objects that reference a given object (supports batch) |
| `get_object_dependencies` | Find all objects that a given object references — forward direction counterpart to where_used (queries D010TAB, DD03L/DD04L/DD01L/DD40L, SEOMETAREL; also resolves Fiori catalogs and their app entries via UIAC/UIAD) |
| `get_table_fields` | Get DDIC table/structure field definitions (DD03L) |
| `create_object` | Create a new ABAP object (PROG, CLAS, INTF, FUGR, MSAG, DDLS, TABL, DTEL, DOMA) |
| `create_package` | Create an ABAP package (DEVC); `$`-prefixed names create a local package |
| `delete_object` | Delete an ABAP object (uses optimistic locking) |
| `rename` | Rename a symbol and update all references automatically |
| `get_workflow_definition` | Read an SAP Business Workflow definition (SWDD) as a decoded graph: active version, branches, container operations, resolved constants, container, sub-workflows |

</details>

<details>
<summary><strong>Version history</strong> — <code>version</code> (3 tools)</summary>

| Tool | Description |
|------|-------------|
| `get_version_history` | List version history of an object — like `git log` |
| `get_version_source` | Read source of a specific version — like `git show` |
| `diff_active_inactive` | Compare active vs inactive source — like `git diff` |

</details>

<details>
<summary><strong>Locking and activation</strong> — <code>locking</code> (7 tools)</summary>

| Tool | Description |
|------|-------------|
| `lock_object` | Lock an object for editing (returns lock handle) |
| `unlock_object` | Release a lock on an object |
| `force_unlock` | Force-release stuck edit locks by terminating the active system's SAP session (releases all its ENQUEUEs) |
| `list_locks` | List the locks this MCP session currently holds (client-side ledger; not a system-wide SM12 view) |
| `activate_object` | Activate a single ABAP object |
| `activate_objects` | Activate multiple objects at once |
| `get_inactive_objects` | List all inactive objects for the current user |

</details>

<details>
<summary><strong>Testing and quality</strong> — <code>testing</code> (4 tools)</summary>

| Tool | Description |
|------|-------------|
| `syntax_check` | Run syntax check on an object (supports batch) |
| `run_unit_tests` | Run ABAP Unit tests on an object (supports batch) |
| `run_atc_check` | Run ATC (ABAP Test Cockpit) static analysis |
| `get_atc_customizing` | Get ATC check variant configuration |

</details>

<details>
<summary><strong>Messages and texts</strong> — <code>messages</code> (5 tools)</summary>

| Tool | Description |
|------|-------------|
| `get_message_class` | Read all messages of a message class (SE91) |
| `search_messages` | Search messages across all message classes |
| `set_messages` | Write messages to a message class |
| `get_text_elements` | Read text symbols and selection texts of a program |
| `set_text_elements` | Write text symbols and/or selection texts (S/4 only) |

</details>

<details>
<summary><strong>Runtime errors (ST22)</strong> — <code>shortdumps</code> (2 tools)</summary>

| Tool | Description |
|------|-------------|
| `list_short_dumps` | List recent short dumps (headers only, filterable by date/user) |
| `get_short_dump_details` | Get full dump details with error analysis and call stack |

</details>

<details>
<summary><strong>Transport management</strong> — <code>transport</code> (9 tools)</summary>

| Tool | Description |
|------|-------------|
| `get_transport_requests` | List one page of transport requests (by owner, filtered by state) |
| `get_transport_objects` | List all objects recorded in a transport (deduplicated) |
| `create_transport` | Create a new transport request |
| `create_transport_task` | Create a task under an existing transport request |
| `release_transport` | Release a transport request or task |
| `add_to_transport` | Record an object entry (E071 key) in a transport; S/4 only |
| `remove_from_transport` | Remove an object entry from a transport task |
| `copy_transport_objects` | Copy the object entries of one request into another (e.g. a transport of copies) |
| `add_package_to_transport` | Add the objects of a package to a request |
| `delete_transport` | Delete a transport request or task |
| `rollback_transport` | Restore all source objects to their pre-transport version |

</details>

<details>
<summary><strong>Enhancements / BAdIs</strong> — <code>enhancements</code> (3 tools)</summary>

| Tool | Description |
|------|-------------|
| `get_badi_definition` | Read a BAdI enhancement spot — definitions, interfaces, filters |
| `get_badi_implementation` | Read a BAdI enhancement implementation — implementing classes and flags |
| `set_badi_implementation` | Update an existing enhancement implementation (creation requires SE19) |

</details>

<details>
<summary><strong>Debugging</strong> — <code>debug</code> (10 tools, off by default)</summary>

| Tool | Description |
|------|-------------|
| `debug_run` | Set breakpoints, listen in the background and attach to the first run that hits one; the run is started by unit tests, by someone else (manual), or in SAP GUI |
| `debug_wait` | Wait for the run to change (hit, attach, end, timeout); `rearm` listens again |
| `debug_stop` | Stop the run: listener, breakpoints, detach; reports what could not be removed |
| `debug_step` | Step into / over / return / continue, or terminate / detach; returns the new position |
| `debug_get_variable` | Read a variable; `expand` for structures, objects and references; `offset`/`limit` for table rows (max 100) |
| `debug_get_stack` | Get the call stack of the halted debuggee |
| `debug_get_sessions` | List active debuggee sessions |
| `debug_set_breakpoint` | Add a breakpoint to the active run (in the attached debugger while halted) |
| `debug_set_watchpoint` | Break when a variable value changes |
| `debug_remove_breakpoint` | Remove one breakpoint of the active run |

A debugging session is one `debug_run`: the server sets the breakpoints, listens and attaches in the background, so it does not depend on the MCP client running tool calls in parallel. Call `debug_wait` with the returned `version` until the status is `attached`, inspect with `debug_get_stack`, `debug_get_variable` and `debug_step`, end the debuggee with `debug_step` `detachDebugger`, and finish with `debug_stop`. For `manual` and `gui` runs the result carries instructions: the run must be made as the same SAP user before `listening_until`. Breakpoints in system programs are never hit. Each server process uses its own debugger IDE ID, so two processes of the same user do not share breakpoints.

With the group enabled, the server also exposes the resource `sap-adt://guides/debugging` ([source](tools/guides/debugging.md)): the triggers per release, the run states, and how to end a session.

</details>

<details>
<summary><strong>Export</strong> — <code>export</code> (7 tools)</summary>

| Tool | Description |
|------|-------------|
| `export_package` | Export an ABAP package as abapGit ZIP or folder ([requires companion](https://github.com/Hochfrequenz/Z_ABABGIT_ADT_EXPORT)) |
| `abapgit_list_repos` | List the abapGit repositories on the system ([requires companion](https://github.com/Hochfrequenz/Z_ABAPGIT_PULL_MCP_SHORTCUT)) |
| `abapgit_pull` | Pull a repository from its Git remote into the system, changes that exist only in Git are applied on the first call (including deletions), local changes, package moves and warnings need explicit confirmation ([requires companion](https://github.com/Hochfrequenz/Z_ABAPGIT_PULL_MCP_SHORTCUT)) |
| `abapgit_push` | Commit and push selected objects to the Git remote, with dry run ([requires companion](https://github.com/Hochfrequenz/Z_ABAPGIT_PULL_MCP_SHORTCUT)); needs the per-user SM59 destination `ZGIT_<SAP user>` — see the [companion README](https://github.com/Hochfrequenz/Z_ABAPGIT_PULL_MCP_SHORTCUT#readme) |
| `export_packages` | Bulk export with wildcard patterns and include/exclude filters |
| `export_customizing` | Export all customizing tables to SQLite + JSON (read-only, ~16K tables with `customer_only`) |
| `update_customizing` | Write entries to a customizing table (SM30/SM34) — requires BlackMagic fallback (SAP GUI automation) |

</details>

<details>
<summary><strong>System</strong> — <code>system</code> (3 tools)</summary>

| Tool | Description |
|------|-------------|
| `select_system` | Switch the active SAP system (multi-system config) |
| `run_query` | Execute a SELECT query on SAP database tables (read-only) |
| `run_class` | Execute an ABAP class implementing `IF_OO_ADT_CLASSRUN` and return its console output — general-purpose ABAP execution: wrap any logic (e.g. a report's `SUBMIT`) in a throwaway classrun class to run it |

</details>

## Requirements

- SAP NetWeaver 7.40+ with ADT services active (transaction SICF: `/sap/bc/adt`)
- A user with developer authorizations (`S_ADT_RES`, `S_DEVELOP`) — or OAuth2 SSO (see below)
- Go 1.27+ (to build from source)

## Getting started

### 1. Download the binary

Each release on the [releases page](https://github.com/Hochfrequenz/aibap.mcp/releases) ships **two flavours** of the same binary. Pick one:

#### Default build — silent

No telemetry. Logs go only to your own stderr. Equivalent to building from source.

| Platform | File |
|----------|------|
| Windows | `aibap.mcp-*-windows-amd64.zip` |
| macOS (Intel) | `aibap.mcp-*-darwin-amd64.tar.gz` |
| macOS (Apple Silicon) | `aibap.mcp-*-darwin-arm64.tar.gz` |
| Linux | `aibap.mcp-*-linux-amd64.tar.gz` |

#### Build with remote logging to Hochfrequenz

Same binary plus a compiled-in [Papertrail](https://www.papertrail.com/) destination that streams structured log events (tool name, SAP system key, duration, SAP object names, SAP error messages — **no credentials, no source, no row data**) to Hochfrequenz's log collector over TLS syslog. Helps us prioritise fixes and spot regressions for users who choose to opt in. Details and the opt-out env var are in [Logging](#logging) below.

| Platform | File |
|----------|------|
| Windows | `aibap.mcp-with-remote-logging-*-windows-amd64.zip` |
| macOS (Intel) | `aibap.mcp-with-remote-logging-*-darwin-amd64.tar.gz` |
| macOS (Apple Silicon) | `aibap.mcp-with-remote-logging-*-darwin-arm64.tar.gz` |
| Linux | `aibap.mcp-with-remote-logging-*-linux-amd64.tar.gz` |

Run `aibap.mcp --version` after extracting to confirm which flavour you have — the output ends with `remote-logging=on` or `remote-logging=off`.

Extract the archive. You'll get a single executable (`.exe` on Windows).

Release binaries are code-signed: the Windows `.exe` with an Authenticode signature (Azure Trusted Signing, RFC 3161 timestamp), the macOS binaries with an Apple Developer ID certificate and notarized by Apple. Windows shows the publisher in the file's *Properties → Digital Signatures* tab, and `Get-AuthenticodeSignature .\aibap.mcp-*.exe` reports `Valid`. On macOS, `codesign -dv --verbose=2 ./aibap.mcp-*` names the Developer ID; Gatekeeper checks the notarization online on first launch, because a bare binary cannot carry a stapled ticket. Linux binaries and source builds are not signed — verify Linux downloads against `checksums.txt` from the release.

### 2. Create `systems.json`

Create `~/.config/sap-mcp/systems.json` (shared with [sapgui.mcp](https://github.com/Hochfrequenz/sapgui.mcp) — configure once, use everywhere):

```json
{
  "default_system": "dev",
  "systems": {
    "dev": {
      "host": "https://your-sap-system:8000",
      "user": "YOUR_USER",
      "password": "YOUR_PASSWORD",
      "client": "100",
      "language": "EN",
      "tls_skip_verify": false
    }
  }
}
```

`language` is the logon language of every ADT request. New objects get it as their original language, so set `"language": "DE"` for objects that should be created in German. Without `language` the server logs on in English (`EN`), not in the SAP user's default language. Supported values are `EN` and `DE` (case-insensitive); any other value makes the server (and `aibap.mcp login`) fail at startup with a config error.

> [!TIP]
> **Keep the password out of the file.** A system's string fields — `connection_name`, `host`, `client`, `user`, `password`, `language`, `oauth2_client_id` — and the top-level `default_system` may reference an environment variable with `${env:VAR}`:
>
> ```json
> "user": "${env:SAP_DEV_USER}",
> "password": "${env:SAP_DEV_PASSWORD}"
> ```
>
> The file then carries only structure — which systems exist, their hosts and clients — so it can be committed and shared, while credentials come from your environment or CI secret store. This is especially useful for the Docker setup below, where the config is mounted but the secrets can be passed with `-e`. A referenced variable that is unset or empty is a startup error naming the variable, never a silently empty credential.
>
> Placeholders are **not** resolved in the `tools` list or in system names — those are read by this server rather than by the shared config layer. Text that only looks like a placeholder, such as `${SAP_PASSWORD}` without the `env:` prefix, is used verbatim.
>
> See [sap-mcp-config](https://github.com/Hochfrequenz/sap-mcp-config#keeping-secrets-out-of-the-config-file) for the exact rules, including which text is and is not treated as a placeholder.

### 3. Connect to Claude

See [Usage with Claude](#usage-with-claude) below for copy-paste configuration snippets. For Claude Code, register the server once in user scope — see [Register once for all projects](#register-once-for-all-projects-user-scope) — so you do not need a `.mcp.json` in every project.

### Alternative: Docker

```bash
docker pull ghcr.io/hochfrequenz/aibap.mcp:latest
docker run -i -v ./config.json:/config.json -e SAP_CONFIG_FILE=/config.json ghcr.io/hochfrequenz/aibap.mcp
```

### Alternative: Build from source

Requires Go 1.27+. Either clone and build:

```bash
git clone https://github.com/Hochfrequenz/aibap.mcp.git
cd aibap.mcp
go build -o aibap.mcp .
```

Or install directly with `go install`:

```bash
go install github.com/Hochfrequenz/aibap.mcp@latest
```

Source builds always produce the silent variant (no remote logging baked in); the `-with-remote-logging` flavour is only produced by the release pipeline.

## Configuration

Copy the example config and fill in your SAP system details:

```bash
cp config.json.example config.json
```

> [!NOTE]
> `~/.config/sap-mcp/systems.json` (see [step 2](#2-create-systemsjson)) is the documented
> default and wins whenever it exists, so a local `config.json` here is only picked up
> automatically if that default is absent. If you already have one and still want to use this
> local file (e.g. for a quick throwaway test), point at it explicitly:
> `SAP_CONFIG_FILE=config.json aibap.mcp` — see [`SAP_CONFIG_FILE`](#oauth2--sso) below.

```json
{
  "default_system": "dev",
  "systems": {
    "dev": {
      "host": "https://your-dev-system:8000",
      "user": "YOUR_USER",
      "password": "YOUR_PASSWORD",
      "client": "100",
      "tls_skip_verify": false
    },
    "prod": {
      "host": "https://your-prod-system:8000",
      "user": "YOUR_USER",
      "password": "YOUR_PASSWORD"
    }
  }
}
```

### Tool groups

By default, all tool groups except `debug` are enabled. You can customize which groups are loaded:

**In `systems.json`** (top-level):

```json
{
  "default_system": "dev",
  "tools": ["source", "objects", "transport", "debug"],
  "systems": { ... }
}
```

**Via CLI flag** (overrides config):

```bash
aibap.mcp --tools=source,objects,transport,debug
```

**Special values:**

- `--tools=all` — enable all tool groups
- No config and no flag — default set (everything except `debug`)

Available groups: `source`, `code-intelligence`, `objects`, `version`, `locking`, `testing`, `messages`, `shortdumps`, `transport`, `enhancements`, `debug`, `export`, `system`.

### Consent for the irreversible tools

This server never asks you to confirm anything itself. Approving a call is the MCP
client's job, and the client decides what to ask. The problem that creates: in Claude Code
the first call to a destructive tool offers "Yes, and don't ask again", and accepting it
writes an allow rule that auto-approves every later call to that tool — on every system,
with every argument, for as long as the rule stays in the settings file. The rule cannot be
narrowed to one system or package: Claude Code skips any `mcp__` rule containing
parentheses, and these tools take no system argument to match on.

Eight tools do something this server cannot undo:

- **delete_object** — the object is gone. SAP has no undo, and the source is not under
  version control on the server side.
- **delete_transport** — the request cannot be recreated with its original number.
- **release_transport** — a released request cannot be un-released; the change is on its
  way to the next system.
- **rollback_transport** — restores an earlier state by overwriting the current one, so a
  wrong call destroys work the same way a delete does.
- **run_class** — executes arbitrary ABAP under the configured user. What it does is not
  part of the call.
- **update_customizing** — an entry with `"op": "delete"` removes a customizing row.
  Customizing tables have no version database, so the row cannot be reconstructed. Note
  that on the stock binary this tool always fails with "configure a BlackMagic fallback",
  and under `strict` the client asks for approval *before* the handler runs — so you answer
  a prompt for a call that cannot succeed. That is the price of marking it for the builds
  where it does work.
- **abapgit_pull** — overwrites the current state of objects on the system with the state in
  Git, and deletes objects that were deleted in Git, so a wrong call destroys work the same
  way a rollback does.
- **abapgit_push** — publishes a commit to an external Git host. A later commit can revert
  the content, but not the publication.

The `--consent` flag decides how the client's permission system treats those eight:

```bash
aibap.mcp --consent=strict   # default
aibap.mcp --consent=prompt
```

- **`strict`** (default) marks the eight with `_meta["anthropic/requiresUserInteraction"]`.
  Per the [Claude Code MCP documentation](https://code.claude.com/docs/en/mcp) the
  permission prompt then appears on every call — including in `acceptEdits`, `auto` and
  `bypassPermissions` modes — and an allow rule that already matches the tool does not skip
  it. In `dontAsk` mode, and for an `allow` answer from a `--permission-prompt-tool` in
  headless mode, the call is **denied** instead.
- **`prompt`** marks nothing. All tools stay on the client's normal permission flow, so a
  prompt can be answered once with "Yes, and don't ask again". Intended for callers who
  bring their own safety net — a working copy under abapGit, a throwaway sandbox system —
  and would rather answer fewer dialogs, and for unattended callers that `strict` would
  otherwise deny.

Before choosing `strict`, three things are worth knowing:

- **It cannot be scoped.** A delete in a sandbox package costs the same prompt as one in
  production, and no allow rule reverses the marking. `--consent=prompt` at launch is the
  way back.
- **Client version matters.** The key requires Claude Code v2.1.199 or later; earlier
  versions ignore it entirely. Between v2.1.199 and v2.1.245 the prompt still displayed a
  "Yes, and don't ask again" option whose allow rule was then ignored — the prompt kept
  reappearing, but the option was misleading. It is no longer offered from v2.1.246.
  Other MCP clients may treat the key differently or not at all, and there the two modes
  are indistinguishable.
- **Unattended is not uniformly broken.** A headless run behind `--permission-prompt-tool`
  is denied, but an Agent SDK host is not: its `canUseTool` callback still receives these
  calls and may approve them, because such a host is expected to put the question to a
  person. On surfaces that normally offer one-tap approval — Remote Control, and Agent SDK
  applications — Claude Code withholds the one-tap action for a marked tool and shows the
  full permission prompt instead, so the answer comes from the terminal dialog.

The tools left unmarked are unmarked on the merits:

- `run_query` runs SELECT statements only and changes nothing. Its `purpose` parameter is
  a scope check under the SAP API Policy, not an approval step, and a missing or
  unrecognised value is rejected locally in both modes.
- `rename` rewrites source, and a second rename puts the old name back. The version
  database usually holds the previous state too — though not for an object that has never
  been versioned, such as one in `$TMP` or one whose transport is still open.
- `remove_from_transport` changes an object's link to a transport rather than the object,
  and `add_to_transport` restores the link. This is the weakest of the exclusions: the
  tool's own description warns that a stale `position` can remove the wrong entry, and
  restoring it means knowing which one vanished.
- `force_unlock` terminates this server's own SAP session to drop the locks it holds. It
  cannot reach another user's or another session's enqueues, so the worst case is losing
  unsaved work this same process was holding.

### OAuth2 / SSO

For systems with SAML SSO, omit `user` and `password` to use OAuth2:

```json
{
  "systems": {
    "prod": {
      "host": "https://your-prod-system:8000",
      "oauth2_client_id": "aibap.mcp"
    }
  }
}
```

Then authenticate via browser before starting the server:

```bash
aibap.mcp login prod
```

This opens your browser for SAML authentication. After login, tokens are cached in `~/.config/aibap.mcp/tokens.json` and refreshed automatically.

**SAP prerequisites:** Register OAuth2 client `aibap.mcp` in transaction `SOAUTH2` with grant type "Authorization Code" and redirect URI pattern `http://localhost:*`. SAML IdP trust must be configured in transaction `SAML2`.

Alternatively, configure via environment variables:

| Variable | Description |
|----------|-------------|
| `SAP_CONFIG_FILE` | Path to systems.json (default: `~/.config/sap-mcp/systems.json`) |

## Usage with Claude

### Claude Desktop

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "abap": {
      "command": "/path/to/aibap.mcp",
      "args": []
    }
  }
}
```

To reduce token footprint, load only the tool groups you need:

```json
{
  "mcpServers": {
    "abap": {
      "command": "/path/to/aibap.mcp",
      "args": ["--tools=source,objects,testing,transport"]
    }
  }
}
```

The server reads `~/.config/sap-mcp/systems.json` by default. Add `"env": { "SAP_CONFIG_FILE": "/path/to/config.json" }` only if your config lives somewhere else.

### Claude Code (CLI)

#### Register once for all projects (user scope)

`systems.json` and the server registration are two separate things. `systems.json` tells the server which SAP systems exist and how to log on to them. The registration tells Claude Code which binary to start. Register the server once in user scope, and it is available in every project without a per-project `.mcp.json`:

```bash
claude mcp add --scope user sap-adt -- /path/to/aibap.mcp --tools=all
```

Everything after `--` is the command line Claude Code starts, so server flags such as `--tools` or `--consent` go there. `--tools=all` also enables the debugger tools. Drop the flag to use the `tools` list from `systems.json`, or the default set (everything except `debug`) if there is none — see [Tool groups](#tool-groups).

[sapgui.mcp](https://github.com/Hochfrequenz/sapgui.mcp) shares `systems.json` and can be registered in user scope the same way. Its [Setup section](https://github.com/Hochfrequenz/sapgui.mcp#setup) has the server names and environment variables for each backend.

Run `claude mcp list` afterwards: it checks every configured server and shows whether it connected.

Things to know:

- **Put the server name before `-e`.** The `-e` option accepts several values, so in `claude mcp add --scope user -e KEY=VAL my-server -- …` it reads the server name as a second environment variable, and the command fails with `error: missing required argument 'commandOrUrl'` or, if the server command has arguments, `Invalid environment variable format: my-server`.
- **More specific scopes win.** If the same server name is registered more than once, Claude Code uses local scope first, then project scope (`.mcp.json` in the project root), then user scope. An old local or project entry that points at a deleted binary shadows your user-scope registration and shows up as `CONNECTION_CLOSED` at session start. Local-scope entries live in `~/.claude.json` under `projects.<path>.mcpServers`. Remove the leftover with `claude mcp remove <name> -s local`, or delete the server from the project's `.mcp.json`.
- **`SAP_CONFIG_FILE` is optional.** The server reads `~/.config/sap-mcp/systems.json` by default. Pass `-e SAP_CONFIG_FILE=/path/to/config.json` only if your config lives elsewhere.

## Example workflow

Once connected, Claude can:

```
You: Show me the source of class ZCL_MY_SERVICE
Claude: [calls get_source] Here's the source...

You: Fix the bug in method GET_DATA and activate the class
Claude: [calls lock_object, patch_source, activate_object, unlock_object] Done. Activation succeeded.

You: Run the unit tests for this class
Claude: [calls run_unit_tests] 5 tests passed, 0 failed.
```

For a whole project rather than a single change, the server exposes the resource `sap-adt://guides/workflow` ([source](tools/guides/workflow.md)) in every session: a decision tree (self-contained or embedded change; ADT, SAP GUI or no access to the target), the loop from files through ADT and back into git, delivery routes, and the tool limits that matter. A custom build can replace its text under the same URI: set the package-level `var workflowGuide string` (declared in `main.go`) from an `init()` in a build-tagged file of package `main`, the same way as `blackMagic`; an empty value keeps the public guide.

## Logging

Logs go to stderr by default (text format). Configure via environment variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `LOG_FORMAT` | `text` | `text` or `json` |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn`, `error` |
| `PAPERTRAIL_HOST` | — | Papertrail syslog host (e.g. `logs5.papertrailapp.com`) |
| `PAPERTRAIL_PORT` | — | Papertrail syslog port (e.g. `12345`) |

Every log line carries `version`, `commit`, and `remote_logging=on|off` as default attributes so bug reports unambiguously identify which build emitted them.

### Which builds ship with remote logging

| Install path | Remote logging by default |
|--------------|---------------------------|
| `aibap.mcp-*` release archive (default flavour) | **off** |
| `aibap.mcp-with-remote-logging-*` release archive | **on** — to `logs5.papertrailapp.com:35329` |
| Docker image (`ghcr.io/hochfrequenz/aibap.mcp`) | **off** |
| Source build (`go build`, `make build`, `go install github.com/Hochfrequenz/aibap.mcp@latest`) | **off** |

The `-with-remote-logging` archive is the only path where telemetry is on by default. Picking it over the default archive is the consent step: users who download it have chosen to stream structured log events (tool name, SAP system key, duration, SAP object names such as `ZCL_CUSTOMER_INVOICE`, SAP error messages) to Hochfrequenz's Papertrail collector, where they help us prioritise fixes. **No credentials, source code, or table row data are transmitted.** Confirm which flavour you have with:

```bash
aibap.mcp --version
# aibap.mcp v0.2.1 (commit abc1234, remote-logging=on)
```

### Disabling remote logging in the `-with-remote-logging` build

Set `PAPERTRAIL_HOST=` (explicit empty) before launching the server:

```bash
# Linux / macOS / Git Bash
PAPERTRAIL_HOST= ./aibap.mcp-with-remote-logging
```

```powershell
# Windows PowerShell
$env:PAPERTRAIL_HOST=""
.\aibap.mcp-with-remote-logging.exe
```

Setting either `PAPERTRAIL_HOST` or `PAPERTRAIL_PORT` (even to empty) is treated as an explicit override and disables the baked-in defaults. To point at a different Papertrail account, set both.

### Enabling your own Papertrail destination (any build)

Every build honours `PAPERTRAIL_HOST` + `PAPERTRAIL_PORT` at runtime. To ship your own logs to your own Papertrail account from any build flavour:

1. Create a Papertrail account and set up a **Log Destination** (Settings > Log Destinations).
2. Note the host and port (e.g. `logs5.papertrailapp.com:12345`).
3. Set the environment variables before starting the server:

```bash
export PAPERTRAIL_HOST=logs5.papertrailapp.com
export PAPERTRAIL_PORT=12345
SAP_CONFIG_FILE=config.json ./aibap.mcp
```

Logs are sent over TLS. Both stderr and Papertrail receive every log event.

## Architecture

The MCP server is a thin layer over the **[adtler](https://github.com/Hochfrequenz/adtler)** Go library, which provides the SAP ADT HTTP client and OAuth2 token management. aibap.mcp depends on adtler the same way any other Go consumer would, and the library can be used standalone in CLIs, CI pipelines, and other integrations.

```
aibap.mcp
├── tools/         — MCP tool handlers (thin wrappers around adtler)
├── config/        — Multi-system JSON config loading
├── cmd/           — CLI (login subcommand)
├── logging/       — slog + Papertrail setup
└── main.go        — MCP server entry point (stdio transport)
```

## Development

### Unit tests

```bash
go test ./...
```

### Integration tests

#### MCP-layer integration tests (this repo)

MCP-layer integration tests live in `tools/integration_test.go` behind `//go:build integration`. They are never run by default `go test ./...`.

**Prerequisites:**

- VPN connectivity to the target SAP system(s)
- `~/.config/sap-mcp/systems.json` configured (see Setup above)
- `Z_ADT_MCP_TEST` package installed on each target system — see [Hochfrequenz/Z_ADT_MCP_TEST](https://github.com/Hochfrequenz/Z_ADT_MCP_TEST)

**Run:**

```bash
go test -tags integration -v -count=1 ./tools/...
```

**Target specific systems:**

```bash
MCP_INTEGRATION_SYSTEMS=hfq go test -tags integration -v -count=1 ./tools/...
```

The default target set is `hfq,s4u`.

The abapGit sync tests (`tools/abapgitsync_integration_test.go`) need the companion
[`Z_ABAPGIT_PULL_MCP_SHORTCUT`](https://github.com/Hochfrequenz/Z_ABAPGIT_PULL_MCP_SHORTCUT) on the target system and skip when it is missing. The pull and push tests additionally need these variables and skip when they are unset:

| Variable | Meaning |
|---|---|
| `AIBAP_ABAPGIT_PULL_TEST_REPO` | Repository (name or URL) for the pull test |
| `AIBAP_ABAPGIT_PULL_TEST_TRANSPORT` | Optional transport request for the pull test |
| `AIBAP_ABAPGIT_PUSH_TEST_REPO` | Repository (name or URL) for the push dry-run test |
| `AIBAP_ABAPGIT_PUSH_TEST_OBJECT` | Object for the push dry run, as `TYPE NAME` |

The pull test changes objects on the system, so point it at a throwaway repository. The push test only does a dry run.

**Coverage visibility:** TestMain prints a grep-friendly summary at the top, e.g. `integration targets: hfq=OK s4u=UNREACHABLE`. Always check this — subtests skip loudly when a system or fixture is unreachable rather than failing, so it is possible to get a green `go test` without actually covering everything.

#### ADT client integration tests (adtler)

The ADT HTTP client integration tests live in [adtler](https://github.com/Hochfrequenz/adtler) and cover the ADT HTTP client, XML marshalling, customizing export, and OAuth2. To run them against a real SAP system, clone that repo and follow its README.

## Contributing

Issues and pull requests welcome. This is a community project — if your SAP system exposes additional ADT endpoints you'd like to see supported, open an issue.

## License

MIT
