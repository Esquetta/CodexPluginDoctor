# Changelog

All notable changes to `codex-plugin-doctor` are documented here.

This changelog groups the shipped work into product-level release blocks instead of repeating every low-level git diff in isolation.

## [1.92.2] - 2026-12-10

### Security

- `fast-xml-parser` must be 5.12.1 or later instead of 5.11.0 or later, which fixes GHSA-7cfw-w2rf-f3jc: with 5.12.0 and earlier, an SVG branding asset with a long run of whitespace and stray `=` signs in a tag made the XML check in `doctor submission` and `doctor submission archive`, and so in the GitHub Action's `submission` and `submission-archive` inputs, take time that grows with the square of its size (a 160 KB tag took 7 seconds), so a crafted asset up to the 5 MB limit could stall the command; it also fixes GHSA-474x-hrwr-fgx4, which needs a parser option Doctor does not use. A fresh install already got 5.12.1, so this matters where a lockfile pins an older parser. `npm audit` reports no other known vulnerability in the runtime or development dependencies

## [1.92.1] - 2026-11-20

### Fixed

- `plugin.manifest.default_prompt_ignored` warns only about a default prompt longer than 512 characters after Codex collapses its whitespace, instead of 128, because Codex 0.169.0 raised its limit to 512 characters; a prompt of 129 to 512 characters no longer gets a warning. `doctor submission` still checks the OpenAI directory's own limit of 128 characters per starter prompt

## [1.92.0] - 2026-11-07

### Changed

- a missing or blank `name`, `version`, or `description` in `.codex-plugin/plugin.json`, or a `null` `version` or `description`, is a warning instead of a failure, because Codex 0.167.0 loads such a plugin and names it after its folder when `name` is blank; the finding IDs are unchanged, and a policy such as `codex-publish` still fails on them, as on any warning
- a `SessionEnd` hook timeout over 3 seconds is reported as `plugin.hook.timeout_clamped`, a warning, instead of `plugin.hook.invalid_shape`, because Codex shortens it to 3 seconds; the same warning now covers an `Interrupt` timeout over 3 seconds, which Codex also shortens and which was accepted without a finding
- `fix` plans a missing skills directory at the path the manifest names, once for each missing directory in a `skills` list and never below a link that leads out of the package, instead of always at `skills`, and plans `SKILL.md` and frontmatter fixes in each listed directory instead of only for a single `skills` path; a listed path outside the plugin root is skipped without stopping the other plans

### Added

- `plugin.manifest.default_prompt_ignored` warns about each default prompt Codex ignores: one that is empty or longer than 128 characters after Codex collapses its whitespace, and, in a list, everything after the first three prompts Codex uses
- `plugin.hook.additional_context_ignored` warns about `additionalContextLimit` on a command hook for an event other than `PreToolUse`, `PostToolUse`, `SessionStart`, `UserPromptSubmit`, and `SubagentStart`, which Codex ignores because the event cannot add context

### Fixed

- a `name`, `version`, or `description` that is not a string, such as `"version": 1` or `"name": null`, fails as `plugin.manifest.invalid_field`, because Codex then does not load the manifest; before, a truthy value passed and a falsy one failed as missing
- a hook configuration, in a hook file or inline in the manifest, with a top-level key other than `description` and `hooks` fails with `plugin.hook.invalid_shape` and the key as its `field`, because Codex skips every hook in it; it was accepted before

## [1.91.1] - 2026-11-05

### Fixed

- `check` no longer fails plugins that Codex 0.164.0 and later load: the `PreModelRequest`, `PostModelRequest`, and `Interrupt` hook events are accepted (matchers on the three are reported as ignored, as Codex ignores them), as are `mcp_tool` hook handlers, which need non-empty `server` and `tool` strings and an optional `input` object without `null` values
- `async: true` on a command hook is accepted, since Codex runs command hooks asynchronously; it is still reported on `SessionEnd`, which runs hooks synchronously, and on `mcp_tool`, prompt, and agent handlers, which have no `async` field, so a non-boolean `async` on those is no longer a failure; `mcp_tool` handlers on `SessionEnd`, which Codex skips, are reported as unsupported
- `interface.defaultPrompt` can be a single string, and `skills` can be a list of package paths; each listed skills directory gets the same path, missing-directory, and `SKILL.md` checks as a single path, once even if it is listed twice, with the list position in the finding's `field`, such as `skills[1]`

### Not changed

- an inline `mcpServers` object still fails as an invalid field, because runtime probing and the MCP commands read `mcpServers` as a file path; support is planned for a later minor release

## [1.91.0] - 2026-11-03

### Security

- the workflow that `init-ci <path>` writes runs `runtime: "true"` and `policy: codex-publish`, which execute the package's code, with `permissions: contents: read` and `persist-credentials: false` on `actions/checkout`; before 1.91.0 it set neither, so on a push to `main` or a pull request from the same repository, for example, that code could read the workflow's token from the checkout, with the repository's default permissions. Add both settings to a workflow written by an earlier version, or run `init-ci` again, which replaces the file, including any edits to it; the recommended workflow in the GitHub Action guide now has both

### Changed

- `doctor mcp-snapshot-diff --changelog` also notes a list with changes when its definition warnings grew, and counts them in place of "The tool lists have input warnings": `The tool list has 2 definition warnings (1 before)` under Needs review, as it does for any warnings in a list without changes

## [1.90.1] - 2026-11-01

### Changed

- the README, which is also the npm page, starts with the command to run and a real report and is about 140 lines instead of 740; the details of each check, the commands, and the examples moved to the new `docs/guides/cli-reference.md`, with example output regenerated from the current CLI, and the product direction section is gone
- the README's Action example keeps a read-only token with `permissions: contents: read` and `persist-credentials: false`, because `runtime: "true"` runs the package's code

## [1.90.0] - 2026-10-31

### Added

- the workflow that `init-ci --tools-diff-server <name> --snapshot-baseline-dir <dir>` writes also runs when a release is published: with the read-only token, a `release-notes` job finds the newest earlier release whose tag the new tag was built on (a stable release skips prereleases), extracts its committed baseline with `git archive`, and compares it with the baseline at the new tag into `doctor mcp-snapshot-diff --changelog` release notes; a `publish-release-notes` job with `contents: write`, which runs no package code, adds them below the release's own notes under a marker that a rerun replaces, cut to fit GitHub's limit; neither starts a server, a release with no earlier release or no baseline at either tag is left as it is, the jobs fail without editing the release when it is not among the 100 newest releases, the comparison writes no notes, or its notes leave no room, and the `capture` job no longer runs for a release

## [1.89.0] - 2026-10-29

### Added

- the GitHub Action input `snapshot-diff-changelog: "true"` also writes the snapshot diff as `doctor mcp-snapshot-diff --changelog` release notes to `mcp-snapshot-diff-changelog.md`, with the output `snapshot-diff-changelog-path` and `snapshotDiffChangelog` in the action manifest, for example for `gh release create --notes-file`; the notes name tools, prompts, and templates, so they reach neither the step summary nor a pull request comment, and the comparison's exit code still sets the status; it needs `snapshot-diff-before-dir` and CLI 1.87.0 or later, and records status `2` otherwise
- the Action end-to-end workflow checks the release notes of its unchanged comparison

## [1.88.0] - 2026-10-28

### Changed

- the `update-baseline` job that `init-ci --tools-diff-server <name> --snapshot-baseline-dir <dir>` writes describes its pull request with the `doctor mcp-snapshot-diff --changelog` release notes instead of the Markdown summary, so the description names each added, removed, or changed tool, prompt, and template and each list the server started or stopped offering, which the pull request's diff of the baseline files already shows; in an existing workflow, change `--markdown` to `--changelog` in that job and its `DOCTOR` pin to 1.87.0 or later, or run `init-ci` again, which rewrites the whole file

## [1.87.0] - 2026-10-27

### Added

- `doctor mcp-snapshot-diff --changelog` prints the comparison as release notes for the server's maintainer: every change under Breaking, Needs review, or Compatible, with tool, prompt, and template names and the reasons of changed entries, after what could not be compared when the comparison is incomplete; it implies `--show-names`, cannot be combined with `--json` or `--markdown`, and keeps the comparison's exit codes

## [1.86.0] - 2026-10-26

### Added

- the server surface of `doctor mcp-snapshot` records a SHA-256 hash and the length of the server's `instructions` from `server/discover` or `initialize`, or `null` when it sends none; the text itself is never written to a report or the manifest
- `doctor mcp-snapshot-diff` reports instructions that were added, removed, or changed as `instructions-added`, `instructions-removed`, or `instructions-changed`, all unclassified, with the hash prefix and length as the value; surfaces recorded before 1.86.0 have no instructions to compare and report no change
- the `doctor.mcp-snapshot.json`, `doctor.mcp-snapshot.manifest.json`, and `doctor.mcp-snapshot.diff.json` contracts describe the instructions hash and the new change kinds

### Changed

- runtime probing of a native stdio server gives `initialize` 10 seconds instead of 400 milliseconds, so a server that starts slowly, for example on a cold start or a busy machine, is no longer reported with `plugin.runtime.initialize.timeout`; every later request still has 400 milliseconds, and the Docker sandbox keeps its 60 seconds
- the Action end-to-end baseline snapshot records that the example server sends no instructions

## [1.85.0] - 2026-10-25

### Added

- added `doctor mcp-snapshot-accept --snapshot <dir> --baseline <dir>`, which makes a `doctor mcp-snapshot --save-dir` directory the baseline: it copies the list files the manifest names, each of which must pass its file check, removes baseline list files the manifest does not name, and writes the manifest last; a snapshot with a list that was offered but not saved, or whose definitions fail, is refused before anything changes
- `init-ci --tools-diff-server <name> --snapshot-baseline-dir <dir>` also runs the workflow on `workflow_dispatch`, where an `update-baseline` job with `contents: write` and `pull-requests: write` accepts the new snapshot and opens a pull request from a new `mcp-baseline-update/<run id>-<attempt>` branch into the branch the workflow ran on, with the comparison as its description (cut to GitHub's size limit); it runs no package code, pushes only the new branch, and keeps the token out of the checkout until the push

## [1.84.0] - 2026-10-24

### Added

- `doctor mcp-snapshot` records the server surface: the protocol era, the supported protocol versions, and the top-level capability names, without their values; the text and JSON reports show it as `server`, and `--save-dir` writes it to `mcp-snapshot-manifest.json`
- `doctor mcp-snapshot-diff` compares the server surface in a new `server` section: a removed protocol version or capability is breaking, an added one is compatible, a modern server falling back to legacy is breaking, and the reverse is unclassified; the `tools`, `prompts`, and `resources` capabilities stay with the list rows, and the counts and `--fail-on breaking` include these changes
- the `doctor.mcp-snapshot.json`, `doctor.mcp-snapshot.manifest.json`, and `doctor.mcp-snapshot.diff.json` contracts describe the server surface

### Changed

- a manifest written before 1.84.0 has no server surface, so the comparison reports it as `not-recorded` without failing; capture the baseline again to compare it
- the Action end-to-end baseline snapshot records the example server's surface, and the end-to-end check requires it to be compared without changes

## [1.83.0] - 2026-10-23

### Added

- the GitHub Action has `snapshot-diff-before-dir`, `snapshot-diff-after-dir`, `snapshot-diff-fail-on`, and `snapshot-diff-comment` inputs that run `doctor mcp-snapshot-diff` with CLI 1.82.0 or later: against this step's snapshot when `snapshot-server` or `snapshot-url` is set and the after directory is empty, or against another saved snapshot directory; it writes `mcp-snapshot-diff.json` and `mcp-snapshot-diff.md`, adds the summary to the step summary and the action manifest, exposes `snapshot-diff-json-path` and `snapshot-diff-summary-path`, and posts one pull request comment with the marker `<!-- codex-plugin-doctor:snapshot-diff -->`
- `init-ci --tools-diff-server <name> --snapshot-baseline-dir <dir>` writes the two-job workflow with one snapshot capture and one snapshot diff against a committed snapshot directory; it cannot be combined with the per-list baseline options

### Changed

- a snapshot that feeds the snapshot diff leaves its catalog findings to that comparison, which compares each saved list and checks a newly offered one on its own
- `doctor mcp-snapshot-diff` checks a newly offered list's definitions like the matching `-file` command and reports the result as the list's `inspection`; definitions that fail or cannot be read completely leave the comparison incomplete
- the Action skips the snapshot diff with status 2 when this step's snapshot saved no manifest, and records status 2 when the CLI writes no snapshot diff report
- the Action end-to-end workflow compares the example server's snapshot with a committed baseline snapshot in `tests/fixtures/action-e2e/snapshot-baseline` and posts one comment instead of three

## [1.82.0] - 2026-10-22

### Added

- added `doctor mcp-snapshot-diff --before <dir> --after <dir>`, which compares two `doctor mcp-snapshot --save-dir` directories offline in one report: saved lists are compared like `tools-diff`, `prompts-diff`, and `resource-templates-diff`, a list the server stopped offering is breaking (`list-removed`), a newly offered list is compatible (`list-added`), and a list that was offered but not saved leaves the comparison incomplete; `--json`, `--markdown`, `--fail-on any|breaking`, `--show-names`, and the exit codes follow `tools-diff`
- `doctor mcp-snapshot --save-dir` also writes `mcp-snapshot-manifest.json`, which records each list's status and the file this run saved for it; it removes an earlier manifest first, and `mcp-snapshot-diff` compares only the files the manifest names, so a file left from an earlier run is not compared
- the `doctor.mcp-snapshot.diff.json` and `doctor.mcp-snapshot.manifest.json` contracts describe the diff report, which embeds each compared list's diff report, and the manifest

### Changed

- the GitHub Action also removes an earlier `mcp-snapshot-manifest.json` before a snapshot, and its rejection of a `-token-env` input next to runtime probing now names `runtime: true`, `profile: publish`, and the `codex-publish` and `mcp-strict` policies
- `doctor mcp-snapshot --save-dir` reports "so no list was saved" instead of "so nothing was saved" when no list was complete, because it still writes the manifest

## [1.81.0] - 2026-10-21

### Added

- added `doctor mcp-snapshot`, which reads a server's tool, prompt, and resource template lists in one run over HTTP (`--allow-network`) or from a local stdio server (`--server <name> --runtime`, with the Docker sandbox and runtime approval options of `doctor tools`) read in one session for all three lists; lists whose capability the server does not declare are `not-applicable`, and the overall status is the most serious list status
- `doctor mcp-snapshot --save-dir <dir>` writes each complete list as `mcp-tools-current.json`, `mcp-prompts-current.json`, or `mcp-resource-templates-current.json` for the matching `-file` and `-diff` commands, and exits `2` when it writes no list
- the `doctor.mcp-snapshot.json` contract describes the report, with each list's status, catalog, enumeration, and findings
- the GitHub Action has `snapshot-url`, `snapshot-server`, `snapshot-sandbox`, `snapshot-env`, `snapshot-token-env`, and `snapshot-defer-findings` inputs that run one snapshot with CLI 1.81.0 or later and feed each saved list to its tool, prompt, or resource template comparison; they cannot be combined with the per-list capture url or server inputs

### Changed

- `init-ci --tools-diff-server <name>` with `--prompts-baseline` or `--resource-templates-baseline` writes a `capture` job that uses one snapshot instead of one capture per list; it reads and uploads every list the server offers, and only the compared lists can fail the workflow
- the Action end-to-end workflow captures the example server with one snapshot in the Docker sandbox
- the message for `--sandbox` on an unsupported command now also lists `doctor mcp-snapshot --server`

### Fixed

- the Action rejects a capture or snapshot `-token-env` input before any Doctor command runs when the package check runs with `profile: publish` or `policy: codex-publish` or `mcp-strict`, which turn on runtime probing, as it already did for `runtime: "true"`, so the token never reaches package code; run the capture in a separate step without that profile or policy

## [1.80.0] - 2026-10-20

### Added

- the GitHub Action has `resource-templates-*` counterparts of the tool and prompt inputs (`resource-templates-capture-url`, `-capture-server`, `-capture-sandbox`, `-capture-env`, `-capture-token-env`, `-capture-defer-findings`, `resource-templates-diff-before`, `-diff-after`, `-diff-fail-on`, `-diff-comment`), with the same validation and exit statuses; it captures and compares resource template lists with CLI 1.79.0 or later, writes `mcp-resource-templates-current.json`, `mcp-resource-templates-diff.json`, and `mcp-resource-templates-diff.md`, adds the summary to the step summary and the action manifest, and exposes `resource-templates-capture-path`, `resource-templates-diff-json-path`, and `resource-templates-diff-summary-path`
- `resource-templates-diff-comment: "true"` posts the comparison as its own pull request comment with the marker `<!-- codex-plugin-doctor:resource-templates-diff -->`, under the same conditions as the tool and prompt diff comments
- `init-ci --tools-diff-server <name> --resource-templates-baseline <path>` adds the same server's resource template capture and comparison to the two-job workflow; every baseline must be a different path
- the Action end-to-end workflow also captures the example server's resource templates in the Docker sandbox and compares them with a committed baseline

### Changed

- the diff comment skip warning and the `init-ci` error for options given without `--tools-diff-server` also name resource templates

## [1.79.0] - 2026-10-19

### Added

- added `doctor resource-templates`, which reads an MCP server's `resources/templates/list` over HTTP (`--allow-network`) or from a local stdio server (`--server <name> --runtime`, with the Docker sandbox and runtime approval options of `doctor tools`) without reading any resource; `--save-response` writes a complete enumeration as one `resources/templates/list` response, and legacy stdio servers are read through `initialize`
- added `doctor resource-templates-file`, which inspects a saved template list offline: names, RFC 6570 `uriTemplate` syntax, string `title`, `description`, and `mimeType`, and duplicate names, under the same file rules as `prompts-file`
- added `doctor resource-templates-diff`, which compares two saved template lists by name; a removed template, a changed URI template, and an added or removed template variable are breaking, a `mimeType` change and other fields are unclassified, and the `--json`, `--markdown`, `--fail-on`, and `--show-names` options and exit codes follow `tools-diff`
- the `doctor.resource-templates.json`, `doctor.resource-templates.file.json`, and `doctor.resource-templates.diff.json` contracts describe the new reports, which identify templates by position and never include URI templates; names and variables appear only with `--show-names`

### Changed

- the message for `--sandbox` on an unsupported command now also lists `doctor resource-templates --server`

## [1.78.0] - 2026-10-18

### Added

- the GitHub Action has a `prompts-*` counterpart for every `tools-capture-*` and `tools-diff-*` input (`prompts-capture-url`, `prompts-capture-server`, `prompts-capture-sandbox`, `prompts-capture-env`, `prompts-capture-token-env`, `prompts-capture-defer-findings`, `prompts-diff-before`, `prompts-diff-after`, `prompts-diff-fail-on`, `prompts-diff-comment`), with the same validation and exit statuses; it captures and compares prompt lists with CLI 1.77.0 or later, writes `mcp-prompts-current.json`, `mcp-prompts-diff.json`, and `mcp-prompts-diff.md`, adds the summary to the step summary and the action manifest, and exposes `prompts-capture-path`, `prompts-diff-json-path`, and `prompts-diff-summary-path`
- `prompts-diff-comment: "true"` posts the prompt diff as its own pull request comment with the marker `<!-- codex-plugin-doctor:prompts-diff -->`, under the same event, token, and package-code conditions as the tool diff comment
- `init-ci --tools-diff-server <name> --prompts-baseline <path>` adds the same server's prompt capture to the `capture` job and the prompt comparison and comment to the `compare` job
- the Action end-to-end workflow also captures the example server's prompts in the Docker sandbox and compares them with a committed baseline

### Changed

- the comment steps are now named "Skip Codex Plugin Doctor diff comments" and "Comment Codex Plugin Doctor diffs", and the skip warning mentions both lists; comment flags are read without regard to case, as the step condition reads them
- the `init-ci` error for options given without `--tools-diff-server` now also names `--prompts-baseline`
- the `doctor prompts` guide states every status and the file-level outcomes of `prompts-file`, and tests pin more of the shared stdio catalog wording for tools

## [1.77.0] - 2026-10-17

### Added

- added `doctor prompts`, which reads an MCP server's `prompts/list` over HTTP (`--allow-network`) or from a local stdio server (`--server <name> --runtime`, with the Docker sandbox and runtime approval options of `doctor tools`) without retrieving any prompt; `--save-response` writes a complete enumeration as one `prompts/list` response, and legacy stdio servers are read through `initialize`
- added `doctor prompts-file`, which inspects a saved `prompts/list` response offline: prompt and argument names, titles, descriptions, `required`, and duplicate names, under the same one MiB, symbolic link, and blocked-path rules as `tools-file`
- added `doctor prompts-diff`, which compares two saved prompt lists by prompt and argument name; a removed prompt, a removed argument, a new required argument, and an argument that became required are breaking, other argument or prompt fields are unclassified, and the `--json`, `--markdown`, `--fail-on`, and `--show-names` options and exit codes follow `tools-diff`
- the `doctor.prompts.json`, `doctor.prompts.file.json`, and `doctor.prompts.diff.json` contracts describe the new reports, which identify prompts by position and omit names unless `--show-names` is given

### Changed

- the message for `--sandbox` on an unsupported command now also lists `doctor prompts --server`; tool command output is otherwise unchanged

## [1.76.0] - 2026-10-16

### Added

- added `doctor tools-diff --show-names` for local use: each change carries the tool `name`, and each changed tool carries `locations`, the RFC 6901 JSON Pointer of the property, array item, or field where each reason was found (at most 100 per tool, pointers up to 1,000 characters); text output adds the name and `At <pointer>: <reason>` lines, and Markdown a `Tool` column and a `Locations` table, with names and pointers shown as escaped JSON strings (in code spans in Markdown)
- reports without the flag are unchanged and still omit tool and property names; the GitHub Action never passes it, so step summaries and pull request comments stay name-free
- the `doctor.tools.diff.json` contract allows the optional `name` and `locations` fields

## [1.75.0] - 2026-10-15

### Changed

- `doctor tools-diff` now compares a discriminated union, a schema that is only `oneOf` and `discriminator` with documentation keywords as Pydantic emits for a union of models, alternative by alternative like `anyOf`, when every alternative resolves to an object schema that requires `discriminator.propertyName` and fixes it to one `const` (or one-value `enum`) no other alternative uses; such alternatives cannot both match one value, so the `oneOf` accepts what an `anyOf` would
- alternatives of two such unions with the same discriminator property pair by discriminator value before `$ref` or `type`, so renamed definitions still pair; a dropped input alternative is `input-property-type-narrowed`, an added output alternative is `output-property-type-widened`, and a changed discriminator value is `input-property-enum-narrowed` (or `output-property-enum-widened`)
- `discriminator.mapping` is not compared, because JSON Schema validators ignore it; with a different discriminator property name, alternatives pair by identity, `$ref`, or `type` only; alternatives that are not shown to exclude each other, a discriminator property with a `$ref` beside its `const`, and draft-04 or draft-03 schemas stay `unclassified`; a union made nullable or no longer nullable is compared as one alternative of the `anyOf`, as for other schemas; no reason codes were added

## [1.74.1] - 2026-10-15

### Changed

- the workflow written by plain `init-ci` now uses `actions/checkout@v5`, like the tool diff workflow

### Internal

- added the `Action E2E` workflow, which runs the composite Action from the checkout on a real runner with the CLI packed from the same commit, following the two-job pattern of the workflow `init-ci --tools-diff-server` writes: a Docker-sandboxed capture of the example stdio server, then a comparison with a committed baseline and a pull request comment

## [1.74.0] - 2026-10-14

### Added

- added the GitHub Action `tools-capture-sandbox` and `tools-capture-env` inputs: `tools-capture-sandbox: docker` starts the `tools-capture-server` capture through `doctor tools --sandbox docker`, and `tools-capture-env` lists variables, separated by commas, spaces, or new lines, that are passed into the container by name with `--env`; an unknown sandbox, a sandbox without `tools-capture-server`, `tools-capture-env` without the Docker sandbox, or an invalid or repeated name is rejected with exit `2` before any Doctor command runs; the sandbox applies to the capture only
- added the GitHub Action `tools-capture-defer-findings` input: with `"true"`, catalog warnings and failures found during a capture that saved its list do not fail the step, for a later `tools-diff` such as one in another job, which re-checks only the saved list; a capture that saves nothing still records status `2`
- added `codex-plugin-doctor init-ci [path] --tools-diff-server <name> [--baseline <path>] [--sandbox docker]`, which writes `.github/workflows/codex-plugin-doctor-tools.yml`: a pull request workflow whose `capture` job starts the server, defers catalog findings, and uploads its tool list, and whose `compare` job, the only one with `pull-requests: write` and one that runs no package code, downloads it and writes its reports outside the checkout, compares it with the committed baseline, fails on breaking or unclassified changes, and comments; `init-ci` also creates the baseline directory and prints the command that captures the baseline; the baseline must be a relative path inside the repository, and values containing `${{` or starting with `-` are rejected

### Changed

- `doctor tools-diff` compares a `$ref` with an `anyOf` whose alternatives are written inline by resolving the reference when no alternative refers to the same definition, so an inline optional copy of a model is classified instead of `unclassified`
- a draft-04 boolean `exclusiveMinimum` or `exclusiveMaximum` without the `minimum` or `maximum` it modifies is `unclassified` instead of being read as no bound

### Internal

- the Release workflow waits up to ten minutes for npm to report the new version before the release sync check fails

## [1.73.0] - 2026-10-14

### Changed

- `doctor tools-diff` now compares a schema that is only `anyOf` with documentation keywords alternative by alternative, so the `anyOf: [{ "$ref": ... }, { "type": "null" }]` that Pydantic and FastMCP emit for optional models, and making a value nullable or no longer nullable, get the same reasons as other schemas instead of `unclassified`, including a `$ref` to a model made optional or required; a dropped input alternative is `input-property-type-narrowed` (`input-type-narrowed` at the root) and an added output alternative is `output-property-type-widened` (`output-type-widened` at the root), while alternatives that cannot be paired, more than 32 alternatives, and `oneOf` changes stay `unclassified`
- a schema that is only a one-element `allOf` with documentation keywords, the wrapper older Pydantic emits around `$ref`, is compared as its subschema; wrappers keep the level of the schema they wrap, more than 16 along one path are `unclassified`, and a definition that wraps a reference to itself is `unclassified`
- `exclusiveMinimum` and `exclusiveMaximum` are combined with `minimum` and `maximum` into one effective bound (a draft-04 boolean form makes the bound beside it exclusive), integer `multipleOf` changes are classified, and `uniqueItems: true` introduced on an input (or removed from an output) is a constraint change; changed fractional `multipleOf` values and changed non-boolean `uniqueItems` stay `unclassified`
- no reason codes were added

## [1.72.1] - 2026-10-14

### Security

- the GitHub Action passes every input to its shell scripts through step environment variables instead of expression interpolation, so a quote in a value such as `config` or `path` can no longer add arguments (for example `--runtime`, which turned on runtime probing without `runtime: "true"` and got around the pull request comment guard) or shell commands, and `version` is quoted in the install command
- the Action rejects with exit `2`, before any Doctor command runs, a `path` or `filter` that starts with `-` (a value such as `--runtime` would be read as an option; prefix a real name with `./`), a `signing-key-env` that is not an environment variable name when `review-bundle` is enabled (its value is expanded indirectly, where bash evaluates array subscripts as code), and an `output-dir` or `review-bundle-dir` that spans more than one line

### Changed

- input values are no longer expanded by the shell, so a value such as `$GITHUB_WORKSPACE/.codex-doctor.json` reaches the CLI literally; use `${{ github.workspace }}` in the workflow instead

## [1.72.0] - 2026-10-13

### Added

- added `--env <NAME>` (repeatable, up to 32) to `doctor tools <path> --server <name> --runtime --sandbox docker`, which passes a host variable such as an API key into the Docker sandbox as `docker run -e NAME`; Doctor never prints the value, writes it to a report, or passes it as a command argument, and each name must be set and non-empty before anything starts; `--env` without `--sandbox docker` exits `2`, because native servers already inherit Doctor's environment
- added the GitHub Action `tools-diff-comment` and `github-token` inputs: after a tool diff on a `pull_request` or `pull_request_target` event, the Action posts the diff summary as one pull request comment and updates it on later runs; only bot comments that start with the `<!-- codex-plugin-doctor:tools-diff -->` marker are edited, long summaries are cut below GitHub's size limit, and a comment that cannot be posted (forks, missing `gh`, GitHub Enterprise Server) produces a warning or message without changing the Action status

### Security

- the comment token is set only in the comment step's environment; the comment is skipped by step condition on every event, so no step receives the token, when the invocation can run package code through `runtime: "true"`, `profile: publish`, or `policy: codex-publish` or `mcp-strict`; compare and comment from a separate job that runs no package code
- the Action now clears the tool diff state left by an earlier invocation in the same job before installing the CLI and again before running it, so a failed or stopped run never publishes an earlier comparison

### Changed

- `doctor tools-diff` now follows same-document `$ref` JSON Pointers such as `#/$defs/Item`, `#/definitions/Item`, or `#/properties/a` inside each `inputSchema` and `outputSchema`, so changes inside definitions referenced directly by a property or array item (as Pydantic, FastMCP, and zod-to-json-schema emit for nested models) get the same reasons as inline schemas instead of `unclassified`; references wrapped in composition keywords, such as `anyOf: [{ "$ref": ... }, { "type": "null" }]` for optional models, stay `unclassified`; recursive definitions are compared once per reference pair, a shared definition is compared once per depth, and an unchanged schema that reaches a changed definition is compared again
- a definition no reference reaches no longer affects the result when every reference is a same-document `$ref` fragment; with `$dynamicRef`, `$recursiveRef`, URI references, or a nested `$id` (or draft-04 `id`), definitions are compared as written and their changes stay `unclassified`
- missing targets, anchors, references beside validating keywords, chains longer than eight, changed remote references, and comparisons that need more than 10,000 steps stay `unclassified`; remote references are never fetched
- `const` is classified as a one-value `enum` with the existing `input-property-enum-narrowed` and `output-property-enum-widened` reasons, and introducing a `pattern` or `format` on an input (or removing one from an output) is now `input-constraint-tightened` (or `output-constraint-loosened`); removing one from an input (or introducing one on an output) is `compatible`, and changing its value stays `unclassified`

## [1.71.1] - 2026-10-12

### Security

- the GitHub Action now rejects `tools-capture-server` combined with `tools-capture-url` or `installed: "true"` with exit `2` before any Doctor command runs; previously, with `check` and `runtime` enabled, the package check's runtime probing could start servers before the conflict was reported

### Fixed

- early Action rejections, including `tools-capture-token-env` with `runtime: "true"`, now set the `status` output to `2`, end the Action with status `2`, and clear report state left by an earlier invocation in the same job instead of leaving `status` empty

## [1.71.0] - 2026-10-12

### Added

- added the GitHub Action `tools-capture-server` input, which saves the tool list of a local stdio server from the package at `path` with `doctor tools --server --runtime --save-response`; it fills the `tools-capture-path` output and becomes the comparison's after input exactly like `tools-capture-url`

### Security

- starting the server requires `runtime: "true"` as consent; without it, or when combined with `tools-capture-url` or `installed: "true"`, no server is started and the Action records usage status `2`; with that consent, `tools-capture-token-env` is rejected before any Doctor command runs, so the capture token never reaches package code

## [1.70.0] - 2026-10-11

### Added

- added `doctor tools <path> --server <name> --runtime` to read the tool list of a local stdio MCP server from the package's manifest `mcpServers` file or `.mcp.json`, then stop it; it never invokes a tool, and `--json`, `--save-response`, `--sandbox docker`, and `--require-runtime-approval` with `--runtime-approval-digest` work as they do elsewhere
- stdio capture probes `server/discover` for `2026-07-28` first and falls back to the `initialize` handshake (versions `2024-11-05` through `2025-11-25`) when the server does not answer discovery, restarting it once if it exited; saved legacy captures use `ttlMs: 0` and `cacheScope: "private"`, so `tools-file` and `tools-diff` accept them and can compare a legacy baseline with a modern capture
- stdio reports add `transport`, `protocol` (era and negotiated version), and `execution` (native or Docker backend) to `doctor.tools.json`; HTTP reports are unchanged
- added incomplete reasons `startup-failed`, `server-exited`, and `stdout-invalid`, plus `plugin.discovery.stdio.*` and `plugin.catalog.stdio.*`, `plugin.catalog.initialize.*`, and `plugin.catalog.tools_list.method_unsupported` findings

### Security

- starting a stdio server requires explicit `--runtime` consent; the command runs without a shell, discards server stderr, and never reports the server name, command, arguments, paths, or raw output
- runtime approval covers only servers in the plugin manifest `mcpServers` file, so requiring approval for a `.mcp.json` server exits `2` without starting it

## [1.69.1] - 2026-10-10

### Security

- reject GitHub Action configurations combining `tools-capture-token-env` with `runtime: "true"` before any Doctor command runs, preventing runtime-probed package code from inheriting the capture token; use separate Action steps with the token scoped to capture

## [1.69.0] - 2026-10-10

### Added

- added `--bearer-token-env <NAME>` to `doctor discover` and `doctor tools` so protected HTTP MCP servers can be discovered, cataloged, and captured with `--save-response`; a rejected token is reported as `plugin.discovery.authorization.rejected`, and a token withheld because the endpoint is neither HTTPS nor an approved loopback target as `plugin.discovery.credentials.insecure_transport` with catalog reason `credentials-insecure-transport`
- added the GitHub Action `tools-capture-token-env` input, which passes only the variable name to the capture
- added `doctor tools-diff --markdown` with count, change, and finding tables; the Action step summary now uses it and falls back to the text report for older pinned CLI versions

### Changed

- a new property in an object whose extra keys may be governed by an `additionalProperties` schema or any other unclassified keyword (such as `patternProperties`, `dependentRequired`, `const`, composition keywords, or references) is now `unclassified` at the root as well as in nested objects; definition containers and identifiers (`$defs`, `definitions`, `$id`, `$anchor`, `$dynamicAnchor`) no longer make a nested new property `unclassified`

### Security

- bearer tokens are read only from an environment variable, validated as RFC 6750 tokens of at most 4096 characters, sent only over HTTPS or to an approved loopback target through a dedicated client option (caller headers still cannot set `Authorization`), and never printed, reported, or saved

### Internal

- the GitHub Action test harness runs the mock CLI as a single process, cutting the slowest Windows test from about 3.6 s to about 1.5 s without changing timeouts

## [1.68.0] - 2026-10-09

### Added

- added the GitHub Action `check` input; `check: "false"` skips the plugin package check and its reports so repositories that only ship an MCP server can use other Action modes, and records usage status `2` when no other mode is configured
- added the GitHub Action `tools-capture-url` input and `tools-capture-path` output to save the live tool list with `doctor tools --save-response`; with `tools-diff-before` and no `tools-diff-after`, the capture becomes the comparison's after input

### Security

- capture requires the existing `allow-network` consent (and `allow-local-network` for loopback), sends no authentication headers, and skips the comparison when no complete response was saved

## [1.67.0] - 2026-10-08

### Changed

- `doctor tools-diff` impact classification now follows nested object `properties`, `required`, and `additionalProperties` and array `items` up to eight levels below the root, so compatible nested changes such as a new optional field no longer count as `unclassified` and fail `--fail-on breaking`; a new property stays `unclassified` in a nested object whose extra keys were governed by an `additionalProperties` schema or keywords such as `patternProperties`, in a nested input object that declared no properties and did not close `additionalProperties`, or when any input object declares a key it already required; `items` and `additionalProperties` changes beside `unevaluatedItems` or `unevaluatedProperties` are also `unclassified`
- classify `minimum`, `maximum`, `minLength`, `maxLength`, `minItems`, and `maxItems` changes with the new `input-constraint-tightened` and `output-constraint-loosened` reason codes; other keywords remain unclassified

### Security

- reason codes remain a fixed enum; reports still omit tool names, property names, paths, and schema values

## [1.66.0] - 2026-10-07

### Added

- added `doctor tools --save-response <path>` to write a completely enumerated HTTP tool catalog as one `tools/list` response that `doctor tools-file` and `doctor tools-diff` accept, so baselines no longer need to be exported by hand
- added GitHub Action inputs `tools-diff-before`, `tools-diff-after`, and `tools-diff-fail-on` that run the offline tool diff, publish JSON and Markdown reports, append the step summary, and feed the Action status

### Security

- nothing is saved for incomplete enumerations; URL, UNC, and device paths, directories, final symbolic links, and responses over the one MiB `tools-file` limit are refused; writes are atomic and the saved path is never printed

## [1.65.0] - 2026-10-04

### Added

- classify each `doctor tools-diff` change as `breaking`, `compatible`, or `unclassified` with fixed reason codes covering removed tools, newly required or removed input properties, narrowed input types and enums, closed `additionalProperties`, removed output schemas, properties, and guarantees, widened output types and enums, and less safe tool annotations
- added `--fail-on breaking` so CI can fail only on breaking or unclassified changes while compatible changes and input warnings exit `0`; added `breaking` and `unclassified` comparison counts and `coverage.impactClassification: "heuristic"` to the report and output contract

### Security

- reason codes are a fixed enum; reports still omit tool names, property names, and schema values

## [1.64.0] - 2026-10-03

### Added

- added offline `doctor tools-diff --before <path> --after <path> [--json]` comparison of saved MCP tool definitions with text/JSON reports and a standalone output contract
- detect additions, removals, and structural changes while retaining per-input validation findings and numeric locators; incomplete or ambiguous inputs produce no comparison

### Security

- reuse bounded single-read file inspection and sanitized output; comparison performs no network access, tool execution, or schema reference fetching

## [1.63.0] - 2026-10-02

### Added

- added offline `doctor tools-file <path> [--json]` inspection of saved modern MCP `tools/list` responses, with bounded file reads, tool-definition findings, and a standalone output contract
- report supplied-page completion separately from untested server inventory, discovery, execution, and full conformance

### Security

- reject explicit network/device paths, final symbolic links, non-regular files, invalid UTF-8, and detected file changes; omit paths, tool names, schema content, and cursors from reports

## [1.62.0] - 2026-09-29

### Added

- added opt-in `doctor tools` HTTP MCP discovery and bounded tool-catalog inspection with text/JSON reports and a standalone output contract
- added structural tool/root-schema checks, duplicate-name warnings, and explicit partial-result handling for pagination, authentication, and resource limits

### Security

- preserve explicit network consent and URL/DNS controls for each catalog request; no tool invocation, schema fetching, authentication, fallback, or redirects
- omit remote names, schema content, cursors, and endpoint details from catalog reports; use numeric finding locators

## [1.61.0] - 2026-09-22

### Added

- added opt-in HTTP MCP 2026-07-28 protocol discovery with `doctor discover`, text and JSON reports, and explicit discovery-only coverage
- distinguish unsupported discovery/protocol and authentication-required outcomes from malformed responses and network-policy blocks

### Security

- reuse bounded HTTP requests and existing URL/DNS policies; discovery never initializes sessions, invokes tools, follows redirects, or authenticates
- omit endpoint URLs and server-supplied free text from discovery reports

## [1.60.0] - 2026-08-25

### Added

- added existing-ZIP Submission Archive Preflight reports through the CLI, JSON and Markdown output contracts, and opt-in GitHub Action archive inputs and reports
- added bounded no-extraction ZIP validation for the submission archive layout and supported skill metadata

### Changed

- archive blockers remain advisory by default and `--require-ready` enables strict readiness gating; MCP, app, and screenshot exclusions remain warnings for manual review
- kept directory submission preflight behavior unchanged

### Security

- validate stored and deflate ZIP entries with full safety passes for CRC, size, ZIP64, descriptors, paths, entry types, overlaps, and resource budgets
- keep archive preflight offline and non-executing: it performs no extraction, process execution, or network access and redacts paths and content from reports

## [1.59.0] - 2026-08-17

### Added

- added offline `doctor submission <path>` reports in text, JSON, and Markdown, with advisory defaults and `--require-ready` as the strict automatic blocker gate
- added automatic public-directory listing and classification, root `.app.json` boundary checks, bounded branding asset validation, and safe skill and `openai.yaml` identity and metadata validation
- added opt-in GitHub Action submission inputs, artifacts, and step-summary output while preserving existing defaults

### Changed

- kept portal-only review items explicit: automatic passing results still require manual review and do not submit a package or claim directory acceptance

### Security

- bounded raster, SVG, and YAML parsing; canonical containment; no process execution or network access; and redacted evidence with absolute Action paths
- added `yaml` and `fast-xml-parser` parsing dependencies without package scripts; includes the transitive `nanoid` remediation

## [1.58.0] - 2026-08-11

### Added

- added support for current official MCP layouts, including direct server maps, `mcp_servers`, and legacy `mcpServers` wrappers
- added static validation for optional manifest component fields and referenced app and lifecycle-hook definitions

### Changed

- normalized supported MCP layouts before static validation, compatibility planning, and runtime planning consume server definitions

### Security

- kept app and hook validation local, static, and non-executing while applying hook command security checks with relative, redacted evidence
- constrained MCP consumer previews to the canonical package root
- made runtime plans fail closed when security input is invalid or cannot be safely inspected
- redacted credential-bearing runtime arguments from portable plans while keeping approval digests bound to the exact arguments
- hardened lifecycle-hook detection for remote content piped into shells

## [1.57.0] - 2026-08-08

### Added

- added `doctor size --npm` to measure the real npm pack dry-run publish size and warn when local and publish sizes differ by more than 50%
- added repeatable `check --fail-on <rule-id>` so CI can promote selected warning rules to failures

## [1.56.0] - 2026-08-02

### Added

- added `doctor size <path> [--json]` with total size, file count, and the ten largest files
- added package-size findings for files larger than 1 MB, warnings above 10 MB, and failures above 50 MB
- exported the package-size analysis surfaces for programmatic consumers

## [1.55.0] - 2026-07-30

### Added

- added `registry preflight` for offline publication planning and opt-in public npm and official MCP Registry metadata verification
- added immutable Registry version availability classification for first publications, new versions, and already-published versions
- added the additive `doctor.registry.preflight.json` output contract with a fixed, non-executing publisher plan

### Changed

- distinguish first publication from a new immutable version through bounded exact-version and latest-version lookups
- accept both legacy Registry not-found responses and the official Registry's problem-details response without retaining response content

### Security

- keep preflight offline by default and require explicit `--allow-network` consent for fixed-host metadata requests
- reject ambiguous multiple npm declarations, mismatched package identity, malformed SRI metadata, and untrusted Registry response shapes
- never authenticate, publish, download tarballs, execute package scripts, or expose local paths and remote response content

## [1.54.0] - 2026-07-28

### Added

- added offline MCP Registry readiness checks for metadata, ownership, package integrity, transport readiness, and client installability
- added opt-in exact-name lookup against the official MCP Registry with lifecycle validation and a non-executing Codex configuration preview
- added optional GitHub Action Registry readiness gating and the `mcp-registry-readiness.json` artifact

### Changed

- extended the public output contract with the additive `doctor.registry.readiness.json` schema surface
- accept historical official MCP Registry schema URLs with a compatibility warning while retaining strict metadata validation

### Security

- keep local Registry checks offline and require explicit `--allow-network` consent for live inspection
- constrain live requests to the fixed official Registry endpoint through the existing bounded HTTP client without following metadata URLs
- reject literal embedded secrets and unsafe package or transport declarations while preserving supported variable templates

## [1.53.0] - 2026-07-26

### Added

- added a bounded remote MCP transport-reliability readiness check that performs a post-initialize SSE `GET`, preserves session propagation, and observes bounded resume and session-restart paths
- added `allow-session-lifecycle` and `require-remote-reliability` GitHub Action inputs for explicit session-lifecycle approval and strict reliability-result gating

### Changed

- extended remote runtime reports, scorecards, output contracts, and release evidence with additive transport-reliability results
- made `--require-remote-reliability` fail when an attempted remote reliability scorecard does not pass; the flag grants no network consent and does not affect local-only runs

### Security

- kept remote session termination opt-in: after a valid session identifier, `--allow-session-lifecycle` permits at most one bounded session `DELETE`
- hardened remote reliability diagnostics to redact response content and sensitive transport details

## [1.52.0] - 2026-07-25

### Added

- added remote Streamable HTTP initialize readiness with explicit `--allow-network` and loopback-only `--allow-local-network` consent
- added GitHub Action inputs and documentation for remote runtime consent controls

### Changed

- extended runtime plans, policy, reports, scorecards, and output contracts with remote MCP readiness results
- limited OAuth handling to bounded metadata discovery without authentication or redirect following

### Fixed

- preserved release-evidence compatibility when runtime readiness data is present

### Security

- added SSRF-safe bounded client and peer/DNS checks for remote MCP readiness probes
- remediated development-only `postcss` and `nanoid` audit findings

## [1.51.0] - 2026-07-24

### Added

- added version-aware MCP conformance profiles for legacy, `2025-11-25`, and future-compatible protocol negotiation
- added deterministic capability, task support, and schema dialect checks with stable `mcp.conformance.*` rule identifiers
- added an explicit `mcp --runtime` opt-in with safe, bounded, read-only `tasks/list` probing

### Changed

- extended runtime scorecards, text, Markdown, JSON, rule catalog, and output contracts with additive conformance results
- aligned runtime approval plans with the actual version-gated probe order

### Security

- redact task records, identifiers, cursors, statuses, and runtime error text from retained findings and reports
- enforce canonical package-root containment for runtime working directories, including symlink escape protection
- reject malformed runtime flags and bound task pagination to 100 pages with cursor-cycle detection

## [1.50.0] - 2026-07-21

### Added

- added GitHub Action inputs for private corpus metrics manifests, retained baselines, and opt-in regression failure gates
- added public-safe `corpus-metrics.json` and `corpus-metrics-diff.json` artifact outputs and Action output paths
- added corpus metrics and regression report entries to the generated GitHub Action artifact manifest

### Fixed

- support both npm 10/11 array and npm 12 keyed-object metadata from `npm pack --json`

### Security

- pass corpus metrics paths through step environment variables instead of interpolating them into the shell script
- keep snapshots, manifest contents, local paths, source material, evidence, and review notes out of uploaded quality reports
- reject incomplete corpus quality gate input combinations with exit `2`

## [1.49.0] - 2026-07-19

### Added

- added `doctor corpus metrics diff --before --after` for deterministic precision, recall, and reviewed false-positive share comparisons
- added `--fail-on-regression` so CI can block precision or recall decreases and false-positive share increases
- added stable `corpusDigest` identities and a public `doctor.validation.corpus.metrics.diff` output contract

### Security

- reject incomplete, oversized, internally inconsistent, malformed, and different-corpus report pairs with exit `2`
- recompute comparisons from integer finding counts instead of trusting rounded display metrics
- keep input report paths, private corpus paths, source contents, evidence, and reviewer notes out of diff reports

## [1.48.0] - 2026-07-17

### Added

- added `doctor corpus metrics --manifest` for deterministic precision, recall, and reviewed emitted-finding false-positive measurements
- added optional precision, recall, and false-positive thresholds with text, Markdown, JSON, and file output
- added a public `doctor.validation.corpus.metrics` output contract with sanitized per-target outcomes and immutable source provenance

### Security

- reject metrics snapshots outside the manifest directory, unsafe public IDs, credential-bearing source URLs, mutable source revisions, digest drift, and incomplete reviews
- evaluate quality gates with unrounded metrics while serializing stable six-decimal values
- keep external snapshots, local paths, source contents, raw evidence, and reviewer notes out of public reports and packages

## [1.47.0] - 2026-07-16

### Added

- added opt-in Docker isolation for supported local Node.js stdio MCP runtime probes, with a digest-pinned image, no network, read-only filesystems, dropped capabilities, bounded resources, and verified cleanup
- added offline external corpus manifests with strict schema validation, stable package digests, exact finding-fingerprint reviews, sanitized reports, and release-gating exit codes

### Changed

- run static validation and security checks before native or Docker runtime processes can start
- bind runtime execution backend and sandbox controls to approval digests, signed release evidence, and verification
- keep private validation snapshots outside the public repository while preserving a contributor-facing real-world validation workflow

## [1.46.1] - 2026-07-14

### Fixed

- made `release check` runtime probing opt-in and protected explicit probes with the existing runtime-plan approval digest
- added package, lockfile, and changelog version consistency checks to CLI and repository release readiness

## [1.46.0] - 2026-07-12

### Added

- added `release check` for combined validation, security, dependency, compatibility, and trust readiness

## [1.45.0] - 2026-07-11

### Added

- added Bash, Zsh, and Fish shell completion generation
- added `.codex-doctor.json` configuration validation

## [1.44.0] - 2026-07-10

### Added

- added fingerprint-based validation baselines for gradual CI adoption
- added new, matched, and resolved baseline summaries to text, Markdown, and JSON reports

## [1.43.0] - 2026-07-09

### Added

- added recommended follow-up commands to text and Markdown check reports

## [1.42.0] - 2026-07-08

### Added

- added a deduplicated `Next Actions` summary to Markdown check reports

## [1.41.0] - 2026-07-07

### Added

- added a deduplicated `Next Actions` summary to `check --explain` text reports

## [1.40.0] - 2026-07-06

### Added

- expanded `check --explain` text output with problem summaries, rule metadata, examples, and direct `explain <finding-id>` follow-up commands

## [1.39.0] - 2026-07-05

### Added

- added external URL warnings for packaged skill instructions
- added `--changed-since` validation for changed plugin package directories
- added cross-platform git hook generation for local validation workflows

### Fixed

- de-duplicated git hook removal candidates on non-Windows platforms

## [1.38.0] - 2026-07-04

### Added

- added child_process shell risk findings to the security audit
- added a release-check security self-scan for risky child_process usage before publish

### Changed

- removed remaining Windows shell wrappers from npm-related internal commands

## [1.37.0] - 2026-07-03

### Added

- added a release-check smoke gate for `doctor --update-check` so Node shell warnings fail before publish

### Changed

- made the full runtime template validation test more stable under loaded release runs

## [1.36.1] - 2026-07-02

### Fixed

- removed shell-based update checks so `doctor --update-check` no longer emits Node `DEP0190` warnings on Windows

## [1.36.0] - 2026-07-02

### Added

- added clearer `doctor` next commands for update checks and redacted snapshots
- expanded example guidance for static, runtime, risky, and generic MCP packages
- improved issue templates so bug and validation reports ask for the smallest useful evidence

### Changed

- documented the fresh temp install audit now covered by `npm run release-check`

## [1.28.0] - 2026-06-23

### Added

- added interactive and flag-based suppression add, list, and remove workflows
- added JSON output contracts for suppression management automation
- preserved raw config content and used same-directory replacement for safe updates
- prevented duplicate and ambiguous suppression changes, and excluded governance findings from interactive add

### Security

- kept invalid and expired suppressions from hiding active findings
- redacted invalid suppression management output

## [1.27.0] - 2026-06-20

### Added

- added exact finding fingerprint suppressions with required review reasons and expiration dates
- added `suppression.invalid` and `suppression.expired` governance warnings
- added suppression summaries and audit details to text, Markdown, JSON, and SARIF reports

### Security

- kept expired and invalid suppressions from hiding active findings
- kept SARIF results limited to active findings while preserving suppression audit metadata in run properties

## [1.26.0] - 2026-06-19

### Added

- added package-relative locator evidence for manifest, skill, MCP config, and generic MCP findings
- added runtime finding evidence with server, protocol method, selected tool, resource, prompt, and bounded content-length metadata
- added lifecycle script and dependency-section evidence so repeated trust findings receive distinct fingerprints

### Security

- removed absolute target paths from missing-manifest security audit evidence
- kept secrets, stderr, prompt bodies, resource contents, tool payloads, and encoded commands out of finding evidence

## [1.25.0] - 2026-06-18

### Added

- added deterministic SHA-256 fingerprints for validation, runtime, security, trust, and generic MCP findings
- normalized structured path evidence relative to the analyzed package root so fingerprints remain stable across machines
- surfaced finding fingerprints in text, Markdown, JSON, security scorecard, trust, generic MCP, and SARIF reports

## [1.24.0] - 2026-06-17

### Added

- added optional structured `evidence` metadata to findings
- added evidence metadata for MCP security findings, including server names, config paths, env keys, runtime arg flags, and resolved escaped paths
- surfaced finding evidence in text, Markdown, security scorecard, JSON, and SARIF reports

## [1.23.0] - 2026-06-16

### Added

- added `plugin.security.path_traversal_risk` for MCP path-like runtime args that escape the plugin root
- added `plugin.security.dangerous_env_usage` for code-loading env variables such as `NODE_OPTIONS`, `NODE_PATH`, `PYTHONPATH`, `LD_PRELOAD`, and `DYLD_INSERT_LIBRARIES`
- documented the new security rule IDs in the public rule catalog

## [1.22.0] - 2026-06-15

### Added

- added tarball metadata to `doctor npm --json` preinstall scan reports
- included tarball filename, path, integrity, shasum, size, unpacked size, file count, and extracted package root
- added `tarball` to the public `doctor.npm.json` output contract

## [1.21.0] - 2026-06-15

### Fixed

- removed shell-based npm child process calls from release verification scripts
- removed shell-based npm package scan and dependency audit calls on Windows
- kept npm command execution Windows-compatible without triggering Node `DEP0190` warnings

## [1.20.0] - 2026-06-14

### Added

- added `codex-plugin-doctor-action-manifest.json` to GitHub Action report artifacts
- added `action-manifest-path` as a GitHub Action output for follow-up workflow steps
- documented action manifest contents for CI artifact discovery

## [1.19.0] - 2026-06-13

### Added

- added GitHub Action `corpus` and `contract` artifact inputs for CI evidence generation
- added action outputs for `validation-corpus.json` and `output-contract.json` paths
- documented corpus and contract artifacts in the public action usage examples

## [1.18.0] - 2026-06-11

### Added

- added public output contract entries for `audit deps`, `watch --json`, and `init-git-hooks --json`
- added JSON output support for `init-git-hooks` setup automation
- documented workflow automation commands with CI-friendly JSON examples

## [1.17.0] - 2026-06-11

### Added

- added watch mode for continuous plugin validation
- added dependency vulnerability scanning through `audit deps`
- added git hook initialization for pre-commit and pre-push validation

## [1.16.0] - 2026-06-09

### Added

- added `doctor review-bundle verify --failures-only` for compact CI-friendly text output
- kept JSON verification output unchanged while allowing text output to omit the full pass/fail check log
- added regression coverage for failures-only review bundle verification output

## [1.15.0] - 2026-06-08

### Added

- added a deterministic `failedChecks` summary to review bundle verification JSON reports
- rendered failed review bundle checks before the full check list in text output
- added regression coverage for successful empty failure summaries, JSON failure summaries, and text failure summaries

## [1.14.0] - 2026-06-07

### Added

- added field-level explanations when review bundle manifest verification fails
- reported unexpected file map keys and malformed integrity entry fields in the manifest validity check message
- kept the existing review bundle verification JSON contract stable while making failure output more actionable

## [1.13.0] - 2026-06-06

### Added

- added strict review bundle manifest schema validation for summary, status, exit code, file map, and integrity entry shapes
- rejected review bundle manifests with unexpected bundle file keys or malformed integrity metadata during offline verification
- added regression coverage for invalid manifest summary fields, unexpected file map entries, and invalid integrity entry types

## [1.12.1] - 2026-06-05

### Fixed

- disabled Vitest file-level parallelism to prevent shared runtime and performance checks from intermittently failing during release and npm publish validation

## [1.12.0] - 2026-06-05

### Added

- added canonical path checks that reject review bundle artifacts resolving outside the bundle through symbolic links or junctions
- applied canonical path confinement to manifest, runtime plan, runtime policy, attestation, release evidence, and integrity reads
- added a Windows junction and cross-platform symlink regression test using a valid external runtime plan artifact

## [1.11.0] - 2026-06-04

### Added

- added review bundle manifest path confinement checks so declared artifact paths cannot resolve outside the bundle directory
- added integrity path binding checks so digest entries must match the declared bundle file path
- added regression coverage for escaped manifest file paths and mismatched integrity paths

## [1.10.0] - 2026-06-03

### Added

- added stricter review bundle integrity manifest coverage checks for missing bundled files
- added review bundle verification failure checks for unexpected integrity manifest entries
- kept legacy review bundle verification backward-compatible when no integrity block is present

## [1.9.0] - 2026-06-01

### Added

- added SHA-256 file integrity digests to newly generated review bundle manifests
- added review bundle verification checks that detect tampered bundle files when manifest integrity metadata is present
- kept review bundle verification backward-compatible with older bundles that do not include integrity metadata

## [1.8.0] - 2026-05-31

### Added

- added GitHub Action inputs for signed review bundle artifact generation and verification
- added GitHub Action outputs for review bundle and verification artifact paths
- added `doctor review-bundle verify --output <path>` so CI can persist verification JSON files

## [1.7.0] - 2026-05-28

### Added

- added `doctor review-bundle diff --before <dir> --after <dir>` to compare review bundle handoffs
- added risk-increase detection for status, runtime policy, release readiness, attestation, release evidence, and runtime plan digest changes
- added `doctor.review.bundle.diff` to the public output contract

## [1.6.0] - 2026-05-27

### Added

- added `doctor review-bundle verify <bundle-dir> --target <path> --sign-key-env <name>` for offline review bundle verification
- added manifest, file presence, runtime plan, runtime policy, attestation, and release evidence checks to review bundle verification
- added `doctor.review.bundle.verification` to the public output contract

## [1.5.0] - 2026-05-26

### Added

- added `doctor review-bundle <path> --output <dir> --sign-key-env <name>` to write a signed review handoff directory
- added runtime plan, runtime policy, signed attestation, release evidence, manifest, and Markdown summary files to the review bundle
- added `doctor.review.bundle` to the public output contract

## [1.4.0] - 2026-05-24

### Added

- added `doctor runtime-policy <path>` to classify runtime execution as `allow`, `review`, `sandbox_recommended`, or `deny`
- added `doctor.runtime.policy` to the public output contract for automation-friendly runtime policy decisions
- added runtime policy actions that connect approval digests, Markdown runtime plans, sandbox recommendations, and deny-level security findings

## [1.3.0] - 2026-05-23

### Added

- added `doctor runtime-plan <path> --markdown` for review-ready runtime approval artifacts
- added Markdown output writing for runtime plans so approval digest, execution boundary, checklist, servers, probes, and risk reasons can be preserved with release evidence

## [1.2.0] - 2026-05-20

### Added

- added `doctor runtime-plan <path>` to generate a non-executing runtime approval plan with a stable digest
- added `--require-runtime-approval --runtime-approval-digest <digest>` gates for runtime checks before local MCP servers are started
- added signed release evidence `runtimeApproval` metadata so release artifacts record whether runtime execution was approved
- added `doctor.runtime.plan` to the public output contract

## [1.1.0] - 2026-05-19

### Added

- added `doctor release-evidence verify <evidence.json> --target <path> --sign-key-env <name>` for offline verification of shared release evidence bundles
- added `doctor release-evidence asset <path> --tag <tag> --output <evidence.json>` for GitHub Release evidence asset preparation and optional `--upload`
- added `doctor.release.evidence.verification` to the public output contract
- added `doctor.release.evidence.asset` to the public output contract

## [1.0.3] - 2026-05-16

### Added

- added `doctor release-evidence <path> --sign-key-env <name>` to produce one signed, machine-readable release evidence bundle
- added strict release gates for git commit, exact tag, and clean worktree checks, with explicit `--allow-dirty` and `--allow-untagged` overrides for local rehearsal
- added `doctor.release.evidence` to the public output contract

### Changed

- reused redaction logic for release evidence JSON so shared artifacts mask token-like values
- documented the release evidence workflow for stable 1.0 patch releases

## [1.0.2] - 2026-05-15

### Added

- added `doctor attest verify <attestation.json> --target <path> --sign-key-env <name>` for offline signed attestation verification
- added verification JSON/text reports with package fingerprint, report digest, signature checks, and explicit unsigned metadata fields
- added deterministic digest coverage across copied package roots for signed attestation payloads

### Changed

- kept verification secret handling env-only so HMAC keys do not need to be passed through shell arguments
- updated the public output contract with the attestation verification report surface

## [1.0.1] - 2026-05-14

### Added

- added HMAC-SHA256 local attestation signing with `doctor attest --sign-key-env` and secret-safe recompute hints
- added performance budget gates with `doctor perf --max-total-ms` and `--max-stage-ms stage=ms`
- added `doctor mcp <path>` as a doctor-family alias for the static generic MCP health report
- expanded the bundled validation corpus with a generic MCP package case

### Changed

- documented the post-1.0 additive release path, signed attestation behavior, MCP static-health boundary, and performance gate usage

## [1.0.0] - 2026-05-12

### Added

- promoted Codex Plugin Doctor to the stable `1.0.0` baseline after the `1.0.0-rc.2` release-candidate smoke path
- added stable 1.0 release notes covering compatibility, known limits, and validation evidence for npm and GitHub Release consumers

### Changed

- updated public README, GitHub Action examples, release checklists, and publish decision docs from the RC lane to the stable `1.0.0` lane

## [1.0.0-rc.2] - 2026-05-12

### Fixed

- fixed npm 11 argument handling for `prepare-rc` and release sync verification scripts so documented npm-run maintainer workflows work during the 1.0 release-candidate path

## [1.0.0-rc.1] - 2026-05-12

### Added

- added release sync verification support for npm prerelease dist-tags and GitHub prereleases so the `1.0.0-rc.1` path can be checked without moving npm `latest`

### Changed

- promoted the package version to the first `1.0.0` release candidate for smoke verification, contract validation, and registry install testing
- updated release documentation and GitHub Action examples for the `1.0.0-rc.1` candidate path

## [0.21.0] - 2026-05-11

### Added

- added a 1.0 readiness checklist covering release-candidate smoke commands, contract checks, GitHub Action smoke expectations, known limitations, and stable-release exit criteria

### Changed

- refreshed public release, versioning, and publish decision docs to reflect the current npm/GitHub release state and the `1.0.0-rc.1` path
- updated README status language from early-public wording to the 1.0 readiness track and linked the active readiness checklist

## [0.20.0] - 2026-05-10

### Added

- added GitHub Action report artifacts for JSON, Markdown, and optional SARIF outputs with configurable output directory and artifact name
- added GitHub Action step summary publishing and workflow outputs for report paths and validation status
- added GitHub Action `policy` and `profile` inputs so CI can apply release gates such as `codex-publish`, `mcp-strict`, and `security`

## [0.19.0] - 2026-05-09

### Added

- added `doctor corpus [--json|--output]` for a bundled real-world-style validation corpus that checks healthy runtime, risky security, and starter skill packages against expected outcomes

## [0.18.0] - 2026-05-09

### Added

- added `doctor contract [--json|--output]` for a machine-readable output contract with public JSON schema surfaces, stable-through-1.0 metadata, and a frozen rule catalog digest

## [0.17.0] - 2026-05-09

### Added

- added `doctor attest <path> [--json|--output]` for deterministic local attestation artifacts with package fingerprints, report digests, validation/security/compatibility/trust summaries, and unsigned verification metadata

## [0.16.0] - 2026-05-08

### Added

- added `doctor inspector <path> [--server <name>] [--json|--output]` to generate a safe MCP Inspector launch command from packaged `.mcp.json` server entries without starting the Inspector proxy automatically

## [0.15.0] - 2026-05-08

### Added

- added `doctor npm <package> [--json|--output]` for preinstall npm package scans against the publish tarball with package scripts disabled
- added static prompt-injection and secret-exfiltration text detection across packaged skill, prompt, resource, JSON, and markdown surfaces
- added `doctor diff --before <path> --after <path> [--json|--output]` for risk delta reports with new findings, resolved findings, and trust score changes

## [0.14.0] - 2026-05-07

### Added

- added shared package analysis so recommendations, trust, export bundles, and future diagnostics can reuse validation, security, compatibility, and trust signals without redundant work
- added `doctor perf <path> [--json|--output]` to profile validation, config, security, compatibility, trust, recommendations, and total analysis runtime
- added `audit --installed --cache`, `--cache-file <path>`, and `--changed` to reuse unchanged installed-plugin audit results and report only changed plugin fingerprints

## [0.13.0] - 2026-05-07

### Added

- added `doctor recommend <path> [--json|--output]` for prioritized validation, security, and compatibility action plans
- added `doctor trust <path> [--json|--output]` for local supply-chain and MCP security trust scoring
- added `doctor export --bundle <path> [--json|--output]` for redacted validation, security, compatibility, recommendation, and trust evidence bundles

## [0.12.0] - 2026-05-06

### Added

- added `audit --installed [--security] [--compat]` for local ecosystem audits across installed Codex plugins
- added `--policy codex-publish|mcp-strict|security` for opinionated release, MCP, and security gates
- added `mcp <path> [--json|--output]` for generic MCP package diagnostics without requiring a Codex manifest

## [0.11.0] - 2026-05-06

### Added

- added `security <path> [--json|--scorecard]` for a focused MCP command-surface security scorecard
- added `npm run verify-release-sync` to confirm npm, git tags, GitHub Releases, and the latest release pointer after publishing
- added `doctor snapshot [--json|--output <path>]` for redacted local diagnostics bundles

### Changed

- updated GitHub Actions workflows to `actions/checkout@v5`, `actions/setup-node@v5`, and `actions/upload-artifact@v5`

## [0.10.1] - 2026-05-05

Patch release for safe-fix path hardening.

### Fixed

- prevented `fix --apply` and `fix --interactive` from creating or modifying files outside the plugin root when manifest paths contain traversal attempts

## [0.10.0] - 2026-05-05

Feature release for version awareness, local client readiness checks, installed plugin compatibility summaries, targeted starter templates, and selective safe fixes.

### Added

- added `doctor --update-check` to compare the installed CLI version with the npm latest version
- added `doctor clients` to report local Codex, Claude Desktop, Cursor, Cline, and Windsurf config readiness
- added `check --installed --compat --all-summary` for installed plugin validation plus cross-client compatibility summaries
- added `init [path] --template skill-only|mcp-stdio|mcp-http|full-runtime` for targeted plugin package scaffolds
- added selective `fix --interactive --backup` action numbers so users can apply only chosen safe fixes

## [0.9.0] - 2026-05-04

Feature release for clearer first-run guidance, all-client compatibility checks, inline explanations, interactive safe fixes, and release preflight automation.

### Added

- added explicit `compat <path> --all` for discoverable all-client compatibility and scorecard checks
- added `check <path> --explain` for inline rule explanations in text reports
- added first-run guidance to empty CLI usage and `doctor` text output
- added `npm run release-check` for release preflight automation before version tags and npm publish
- added `fix <path> --interactive --backup` for prompted safe-fix apply flows

## [0.8.0] - 2026-05-04

Feature release for machine-readable doctor/fix outputs, broader safe scaffolding, Windsurf compatibility, and CI bootstrap.

### Added

- added `fix <path> --dry-run --json` for automation-friendly safe fix plans
- added `doctor --json` for machine-readable local environment diagnostics
- added `compat --client windsurf` for Windsurf MCP config readiness checks
- added `compat --client windsurf --install-preview` for non-mutating Windsurf MCP config snippets
- added `init-ci [path]` to scaffold a pinned GitHub Actions validation workflow
- expanded safe fix scaffolding for missing `SKILL.md`, missing skill frontmatter, and missing `.mcp.json` defaults

## [0.7.0] - 2026-05-03

Feature release for safe fix automation, named validation profiles, environment diagnostics, and Cline compatibility.

### Added

- added `fix <path> --dry-run` for safe automatic fix planning without file changes
- added `fix <path> --apply --backup` for applying supported safe fixes with backups
- added `check --profile ci|strict|publish` for named CI and publish validation policies
- added `doctor` for local package, Node, npm, Codex home, and plugin cache diagnostics
- added `compat --client cline` for Cline MCP config detection
- added `compat --client cline --install-preview` for non-mutating Cline MCP config snippets

## [0.6.0] - 2026-05-02

Feature release for validation history, trend summaries, and CI regression gates.

### Added

- added `check --history <path>` JSONL snapshots and `history <path>` trend summaries for local validation history
- added `history --json` for automation-friendly validation history summaries
- added `history --fail-on-regression` so CI can fail when the latest validation run gets worse
- added a GitHub Action `history` input for writing validation history from consuming workflows

## [0.5.0] - 2026-05-02

Feature release for validation badge outputs and GitHub Action consumer guidance.

### Added

- added `check --badge-json` and `check --badge-markdown` for Shields-compatible validation badges
- added GitHub Action consumer documentation with pinned `v0.5.0` examples for runtime, SARIF, and installed-cache workflows
- added a `version` input to the composite action so consuming repositories can pin the npm CLI version independently from the action ref

## [0.4.0] - 2026-05-01

Feature release for safe MCP config apply and post-install self-test.

### Added

- added safe `compat --client claude-desktop --apply --backup` and `compat --client cursor --apply --backup` install flows with timestamped backups
- added `codex-plugin-doctor self-test` as a bundled post-install demo and runtime health check
- added BOM-tolerant JSON config parsing for local MCP config files written by Windows tooling
- included the bundled runtime example in the npm package so self-test works after global install

## [0.3.0] - 2026-04-30

Feature release for Cursor compatibility and scorecard reporting.

### Added

- added local Cursor compatibility detection for `compat --client cursor`
- added `compat --client cursor --install-preview` for non-mutating Cursor MCP config snippets
- added `compat --scorecard` for quick per-client compatibility scores

## [0.2.1] - 2026-04-30

Patch release for Claude Desktop local install readiness checks.

### Added

- added local Claude Desktop compatibility detection for `compat --client claude-desktop`
- added Claude Desktop MCP server name conflict warnings before adding a package
- added `compat --client claude-desktop --install-preview` for non-mutating Claude Desktop config snippets

## [0.2.0] - 2026-04-30

Feature release for cross-client compatibility checks and machine-readable compatibility reporting.

### Added

- added `codex-plugin-doctor compat <path>` as the first compatibility matrix command
- added initial Codex and Generic MCP compatibility adapters, with Claude Desktop and Cursor marked as planned skipped adapters
- added `compat --json --output <path>` for machine-readable compatibility reports
- added `compat --client <client>` filtering for focused client checks
- treated standalone `.mcp.json` packages as Generic MCP compatible without requiring a Codex plugin manifest

## [0.1.5] - 2026-04-29

Feature release for CI, policy configuration, rule explanations, SARIF reporting, and plugin scaffolding.

### Added

- added `codex-plugin-doctor explain <finding-id>` for focused rule explanations
- added a rule catalog document covering stable finding IDs, severity, and remediation intent
- added `check --installed --all-summary` for compact installed plugin validation summaries
- added `.codex-doctor.json` policy support for `ignoreRules` and `failOnWarnings`
- added SARIF output with `--sarif` for GitHub Code Scanning compatible reports
- added a composite GitHub Action entrypoint for repository CI validation
- added skill support asset integrity warnings for missing backticked `scripts/`, `templates/`, `assets/`, and `examples/` references
- added `codex-plugin-doctor init [path]` to scaffold a minimal Codex plugin package

## [0.1.4] - 2026-04-29

Patch release for installed Codex plugin discovery.

### Added

- added `--version` output for quick local/global CLI version checks
- added installed Codex plugin discovery with `list --installed`
- added `check --installed [filter]` so users can validate plugins from the local Codex plugin cache without knowing filesystem paths

## [0.1.3] - 2026-04-29

Patch release for smarter first-run failure messages.

### Changed

- improved the `plugin.manifest.missing` first-run guidance for users who accidentally run `check .` inside the Codex Plugin Doctor source repository
- added clearer missing-manifest guidance for normal Node projects that are not Codex plugin package roots

## [0.1.2] - 2026-04-29

Patch release for first-run npm onboarding clarity.

### Changed

- clarified that `codex-plugin-doctor check .` should be run from a Codex plugin package root, not from the Codex Plugin Doctor source repository
- updated npm quick start examples to use `path/to/plugin-package`
- documented the expected self-test command for this repository's bundled runtime example

## [0.1.1] - 2026-04-29

Patch release for the first public npm publication.

### Changed

- normalized the package `bin` path to `dist/cli.js` so npm preserves the global `codex-plugin-doctor` executable during publish
- updated README installation guidance for npm users

### Distribution

- published as a public npm package under `codex-plugin-doctor`
- kept GitHub Releases as the canonical source release surface

## [0.1.0] - 2026-04-28

First open-source-ready local release. This version is tagged as `v0.1.0` and distributed through GitHub Releases; public npm publishing remains deferred.

### Added Since `0.1.0-rc.1`

- MIT license and open-source repository documents
- GitHub issue templates for bugs, feature requests, and validation tuning
- GitHub Sponsors funding configuration
- stronger README positioning for GitHub-first distribution
- real-world validation sessions for curated cache, marketplace snapshots, YAML block scalar metadata, and media/visual metadata
- YAML block scalar parsing for `SKILL.md` frontmatter descriptions
- expanded description heuristics for concrete product, enterprise workflow, database, media, visual design, and platform terms
- regression fixtures for marketplace-style skill metadata false positives and block-scalar false negatives

### Release Focus

- reliable local validation before distribution
- reproducible release checks through `npm run prepare-release`
- GitHub-first open-source readiness without requiring a hosted website

## [0.1.0-rc.1] - 2026-04-23

First release candidate for the local Codex plugin validation workflow and deep MCP runtime validation stack.

### Foundation and Repository Setup

Grouped commits:

- `b7bd7e8` `chore: initialize Codex Plugin Doctor`
- `1c1dc58` `chore: add repository README and CI workflow`

Highlights:

- initialized the TypeScript/Node CLI repository
- added the first Vitest-based test harness
- added baseline GitHub Actions CI
- established repository documentation and packaging structure

### Static Validation and Reporting

Grouped commits:

- `cbeb1dd` `feat: validate MCP config and skill metadata`
- `91a4a19` `feat: add JSON reporting and runtime startup probes`
- `ba37891` `feat: add security heuristics and CI summaries`

Highlights:

- validates `.codex-plugin/plugin.json`
- validates skill directories and `SKILL.md` frontmatter
- validates `.mcp.json` structure
- emits text, JSON, and Markdown reports
- supports file output
- detects path traversal and hard-coded secret-like env values
- adds warn-level heuristics for verbose descriptions
- adds CI summary publishing and artifact-ready reports

### CLI Presentation and Operator UX

Grouped commits:

- `f2c1644` `docs: add CLI presentation roadmap`
- `f10d6ae` `feat: add TTY-aware CLI status rendering`
- `27df6d2` `feat: add ASCII fallback and branded CLI presentation`

Highlights:

- introduced TTY-aware status rendering
- kept machine-readable output clean while rendering live status to `stderr`
- added branded braille spinner support
- added `--ascii`
- added `--no-animations`
- improved human-facing terminal summaries
- added presentation tests and CI-safe output guarantees

### Runtime MCP Validation

Grouped commits:

- `97e4af8` `feat: probe MCP initialize and tools list`
- `bc08ac2` `feat: probe MCP tool calls`
- `d3854cd` `feat: probe MCP resources and prompts`
- `d3ca9c7` `feat: probe MCP resources/read and prompts/get`
- `50b7f57` `feat: add runtime capability scorecard and pagination`

Highlights:

- performs real stdio MCP handshake via `initialize`
- sends `notifications/initialized`
- validates `tools/list`
- validates `tools/call`
- validates `resources/list`
- validates `resources/read`
- validates `resources/templates/list`
- validates `prompts/list`
- validates `prompts/get`
- supports pagination across list operations
- emits runtime capability scorecards
- supports `--verbose-runtime` with redacted transcripts

### Local Testing and Release Prep

Grouped commits:

- `a7394f4` `docs: refresh runtime validation scope`
- `6933c5c` `docs: add local example plugin packs`

Highlights:

- refreshed README to match actual runtime validation depth
- added local example plugin packs for manual testing
- added npm release checklist
- added clean build and release dry-run workflow
- verified `npm pack --dry-run` packaging output

## Notes

This project is optimized for local testing, iterative hardening, GitHub Releases, and npm distribution. The repository uses the MIT license.
