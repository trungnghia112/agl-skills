# Changelog

What changed in agl-skills, written for people who install it — grouped by
impact, newest first. This is not `git log`; the commit history has the
mechanics.

Versions follow [semver](https://semver.org): the bump reflects what you can
observe, not the size of the diff. Each release is the `vX.Y.Z` tag on `main`.

## [1.10.1] - 2026-12-11

### Fixed
- **`/agl-env-bundle`: a bare `pack` no longer drops secrets that are not named
  `.env*`.** The inventory only sees `.env*` files. A service-account JSON or an
  rclone config packed once from an explicit list therefore disappeared from the
  next no-argument repack, while `verify` said VERIFIED and `drift` said no drift
  ([#2](https://github.com/trungnghia112/agl-skills/issues/2)).
  - A bare `pack` now packs the inventory **plus every entry the current archive
    already holds**. Entry names are read without the password.
  - Any `pack` that would lose an entry, whether a bare `pack` (the file is gone
    from disk) or an explicit list (the file is left out), fails before touching
    the archive, unless `ENV_BUNDLE_EXCLUDE` declares the drop. This includes a
    rotation.
- **`drift`** no longer reports an archive entry as "not on disk" when the file
  is on disk but outside the `.env*` inventory.
- **`inventory`** ignores everything under the archive's own folder.
  Double-clicking the zip in Finder extracts a copy right beside it, which the
  next bare `pack` used to nest into the bundle. `inventory` now also names any
  file in that folder that git would commit, whatever its name: an extracted
  service-account JSON was committable in plaintext.
- **`preflight`** accepts a tracked `.env.<name>.example` template
  (placeholders only). Before, it failed with "Rotate those secrets at the
  provider"; only `.env.example` was recognised.

## [1.10.0] - 2026-11-18

Synced with [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)
from `be42637` (2026-08-11) to `39b723c` (2026-11-13): 427 upstream commits,
reviewed and compressed into the existing commands rather than copied. Hooks and
upstream-only tooling were left out (nothing here auto-activates).

### Added
- **`/agl-gate` guards the bar itself.** Five "cheapest road to green" moves
  are now named and treated as the owner's call, never the agent's: a lowered
  threshold, an easier test, a silenced checker **or a regenerated baseline**,
  unfinished work, an undiscussed exception. `audit` mode writes
  `.agl/CONSTRAINTS.md` (floor, enforced checks with their command, ratchets
  with today's value, exceptions with an owner and an expiry). Checks are placed
  by cost, external checkers are preferred, and a crashed tool counts as a
  failure, not as clean.
- **`/agl-review`**: a "did the bar move?" lens (the same five moves, compared
  against `.agl/CONSTRAINTS.md`); test strength proven by experiment (invert one
  condition, run, restore); a UI lens (WAI-ARIA patterns, loading / empty /
  error / success / no-permission states, contrast never rounded up);
  pre-existing defects reported apart from regressions.
- **`/agl-audit`**: destructive file operations resolve symlinks and require an
  allowlisted root and ownership evidence; trust follows who wrote a value, not
  the channel; privacy (purpose, retention, real deletion, vendor agreements);
  shared-store rate limits; a secret scan that never prints values; OWASP Top 10
  cited with its year; CI inputs through `env:`; query plans, connection pools,
  caching and a performance regression guard; idempotency keys derived from the
  intent and claimed with a unique insert.
- **`/agl-spec`**: a capability map when one ask bundles several modules; a
  delta spec for changes to shipped features; a version label and a deferred list.
- **`/agl-plan` / `/agl-build`**: a plan names its `Source spec:`, and build stops
  on a mismatch; crash and rollback criteria are tested at the real boundary;
  no tool is installed just to verify; a resumed `auto` run needs an approval
  recorded in an artifact.
- **`/agl-test`**: a gap is closed only when a mutant goes red.
- **`/agl-save`**: a restart handoff records the exact verification commands and
  their last outcome.
- **Core behaviors and Definition of Done**: an approval from an earlier
  conversation is memory, not consent; spend context on purpose; doc drift
  judged by git order; append-only change logs; `entryPoint` on shared logs;
  runbook-linked alerts; a rollback that has actually been run; an SLO
  error-budget gate.

### Changed
- `/agl-audit` no longer recommends lexical path normalization everywhere: it
  stays right for reads, and deletes, moves and overwrites now resolve the real
  path first.

## [1.9.0] - 2026-11-18

### Added
- **`/agl-gate` — every correction becomes a check the build runs.** When you
  correct an agent, or a CLAUDE.md rule keeps being broken, the command moves it
  into the repo instead of adding more prose: log it in `.agl/corrections.md`,
  pick the cheapest check (an existing lint rule, `no-restricted-syntax`, a gate
  script, a test), **measure with the real tool first** (grep said zero where
  ESLint found 45), drop a rule that reports correct code, enable at zero or
  freeze existing findings with ESLint bulk suppressions (the file can only
  shrink), plant a violation to prove the check fires, wire it into `prebuild`,
  and ship one PR that names what in-flight branches will hit. `audit` mode
  classifies every rule in the agent config as gated / candidate / verify /
  prose; `fork-lint` mode lints a fork's own code with fork-owned files only.
  Built from a real rollout across a framework repo and three forks; the
  playbook, templates and the gotchas met on the way are in
  `references/gate.md`.

## [1.8.1] - 2026-09-29

### Fixed
- **`/agl-env-bundle` assumed one password per workspace; passwords are per
  project.** It took the first `auth-info/zip.env` found above the repo as THE
  password, and in a workspace of several projects that file usually belongs to
  a sibling. Measured on a real workspace: that one file opened 3 of 20 bundles.
  Three things followed from it, now fixed:
  - **`pack` could silently change a bundle's password.** In a repo with its
    own password, a repack re-encrypted the archive with the sibling project's,
    and `verify` reported VERIFIED — it checked with the same string that had
    just packed it. Everyone holding the real password was locked out, with no
    error anywhere. `pack` now uses the password that OPENS the current archive,
    refuses when none it finds does, and changes a password only when asked by
    name: `ENV_BUNDLE_ROTATE=1 ENV_BUNDLE_PASS=<new>`.
  - **A failed `restore` left every env file behind EMPTY**, and the next
    restore — with the right password — skipped them all as "already existed"
    and reported OK: a repo with an empty configuration and a green message.
    The password is now tested before anything is written, extraction goes
    through a private temp directory, and an empty file whose archive copy is
    not is treated as debris and replaced (and reported).
  - **The doc told the agent to recommend one password for the whole
    workspace.** It now says the opposite: never suggest unifying passwords.
- Every password candidate is collected and tested — `$ENV_BUNDLE_PASS`, the
  repo's `.env.bak`, then upwards `auth-info/zip.<repo-folder>.env` (new: this
  project's own) and `auth-info/zip.env` (a group's) — and the report names the
  one that opened the archive and lists the ones that did not.

## [1.8.0] - 2026-09-11

### Added
- **`/agl-env-bundle` — a clone that brings its own configuration.** Commits an
  AES-256 encrypted archive of a private repo's gitignored `.env` files, so a new
  machine restores the whole configuration instead of collecting six files over
  Slack. Three modes (restore / setup / repack), detected from the repo state.

  What it refuses to do is the point. `pack` takes the **whole inventory** by
  default, because the way this pattern really fails is a new env file missing
  from a hand-typed list: the pack succeeds, the archive verifies, and the next
  clone is quietly short one secret. An undeclared gap between the archive and
  disk now **fails the pack** — leaving a file out has to be declared
  (`ENV_BUNDLE_EXCLUDE`), and the declaration is still printed. It also refuses
  to pack without a resolved password (never invents one, and there is no weak
  default to fall back to), refuses a path that escapes the repo root, deletes
  any archive that fails verification, and hard-fails preflight on a public repo.

  `restore` **skips files that already exist** rather than overwriting them —
  env files are gitignored, so a clobbered local edit is not recoverable with
  git. `--force` is the explicit opt-in. `secrets/README.md` is generated from
  the archive's real contents instead of a hand-filled template, so the doc
  cannot drift from the file list.

  Doctrine (password menu, threat model, when to move to SOPS or a secret
  manager): `references/env-bundle.md`. `scripts/test-env-bundle.sh` holds one
  regression case per defect above, so a later edit cannot quietly bring one
  back; it is separate from `validate.sh` because it needs 7-Zip and CI has none.

## [1.7.1] - 2026-09-10

### Fixed
- **1.7.0 could not be installed.** Its `plugin.json` declared
  `"agents": "./agents"` — a directory string — and Claude Code's manifest
  schema wants a list of agent **files**, so `plugin update` failed with
  `agents: Invalid input`. The key is now the explicit file list, and
  `scripts/validate.sh` checks it **both ways**: a listed file that doesn't
  exist ships a dead entry, and an agent sitting in `agents/` that nobody listed
  silently never reaches users. Install 1.7.1 directly; 1.7.0 has no usable
  build.

## [1.7.0] - 2026-09-10

### Added
- **Delegation — cross-vendor implementation lanes.** `/agl-delegate` (one-off)
  and `/agl-build delegate` (inside the TDD loop) turn the session into an
  architect: it writes a six-part spec, names a reasoning-effort rung, and hands
  the typing to GPT through the `codex` CLI on your real working tree. You keep
  the RED test, the full suite, and the commit — delegation changes who types,
  never what "done" means. Opt-in; `/agl-build` still runs its own loop by
  default. Doctrine in `references/delegation.md`.
- **`agents/`** — the plugin ships subagents for the first time.
  `agl-codex-lane` delivers the spec, supervises codex, verifies independently,
  and reports with evidence; `agl-advisor` gives a read-only ship / fix-first /
  rethink verdict under 300 words at commitment boundaries and once at the end
  of a deliverable. Both are invoked only by `/agl-delegate` and
  `/agl-build delegate` — nothing auto-activates (constitution P1).
- **`scripts/delegate/run_codex_lane.sh`** — the lane runner. Sandboxed to
  `workspace-write` (never full access), capped by `AGL_LANE_TIMEOUT` (900s) on
  a stock-macOS perl timeout, and it fingerprints the working tree before and
  after so **an empty diff is caught mechanically**: `codex exec` returns 0 when
  it declines the work, so exit status alone cannot tell "done" from "refused".
- **The hijacked-lane defense.** A global `~/.codex/AGENTS.md` that mandates its
  own workflow makes codex decline politely — exit 0, empty diff, nothing in the
  status to reveal it. The runner prepends a scoped opt-out for this lane only,
  leaving every other instruction in that file in force.

### Changed
- The lane **never** falls back to implementing a task itself. No `codex` means
  `STATUS: unavailable` and a stop: a cross-vendor lane that quietly becomes a
  same-vendor lane defeats the only reason it exists.
- Escalation is a **reasoning-effort rung** the spec names (`low` → `ultra`),
  never a hardcoded model slug — the lane runs on whatever `codex` is configured
  to use, so upgrading the CLI's default silently upgrades us. Same rule fusion
  has always followed.
- `scripts/validate.sh` now gates `agents/` too: frontmatter must carry a name
  and a description, reference links from agents must resolve, a declared-but-
  missing `agents` path in plugin.json is an error, and the no-pinned-model-
  version check covers `agents/` alongside commands, references, and the README.

## [1.6.0] - 2026-08-12

### Added
- **Definition of Done** (`references/definition-of-done.md`) — one standing
  bar for the whole project, kept separate from per-task acceptance criteria.
  `/agl-plan` stops restating "tests pass" on every task, `/agl-build` grants a
  task its ✅ only when both bars are met, `/agl-ship` uses it as the release gate.
- `/agl-ship` now tells you which semver bump to pick — by what consumers can
  observe, never by diff size — requires a tag, and treats the changelog as
  curated by impact rather than generated from commits.
- `/agl-audit` triages dependency findings by whether the vulnerable code is
  actually reachable, detects the package manager from the lockfile instead of
  assuming npm, and covers supply-chain risk the audit tool cannot see:
  typosquats, provenance, install scripts as code execution, and forced
  remediation. Dependency upgrades are reviewed as code changes, one at a time.
- `/agl-review` gains real depth on the architecture axis — bolted-on
  conditionals, missing dispatchers, refactors that relocate complexity instead
  of reducing it, feature logic in shared modules, implicit type boundaries,
  and total file size rather than diff size. Every structural finding must
  carry a named remedy, and findings are ordered by leverage.
- Escape hatches for the `/agl-fusion` GPT panelist sandbox: `FUSION_NO_COPY=1`
  runs against your live working directory, `FUSION_SOURCE_ROOT=<path>` picks
  the copy root explicitly.

### Fixed
- **`/agl-fusion` no longer hangs when the GPT panelist's sandbox copy is slow.**
  The copy ran before any timeout applied, so `FUSION_TIMEOUT` never reached it;
  from a large non-git folder the run could stall indefinitely. The copy is now
  bounded by `FUSION_COPY_TIMEOUT` (60s) and exits 124, so the panel degrades to
  the remaining models instead of blocking. A non-git directory too large to
  sandbox fails immediately with an actionable message.
- The sandbox copy skips `node_modules`, `dist`, `.next`, `target`, `.venv` and
  friends — and inside a git repo, everything `.gitignore`'d — so the GPT
  panelist starts faster while still seeing your uncommitted edits.
- Leftover `fusion-codex.*` scratch directories from hard-killed runs are swept
  at startup instead of accumulating in your temp directory.
- `preflight.sh` shows which directory the GPT panelist would copy and roughly
  what it costs, so an oversized source root is visible before the run.

### Changed
- Three new anti-rationalization entries in the core behaviors: refactors that
  only look cleaner, patch-bumping an observable behavior change, and treating a
  dependency bump as "just a version bump".

## [1.5.5] - 2026-07-25

### Added
- `scripts/release.sh` — one command to publish a release (tag `v<version>`,
  push `main` and the tag). This repo is its own marketplace, so that push
  *is* the publish step.

### Fixed
- `/agl-help` listed a pinned model name in the fusion-opus row, which went
  stale as soon as the CLI's default moved on.

## [1.5.4] - 2026-07-17

### Added
- Freshness scoped per command: `/agl-plan` checks technology currency before
  recommending a dependency, `/agl-audit` takes CVE and fixed-version facts
  from live sources as of today rather than from training memory, whose cutoff
  hides anything disclosed since.

## [1.5.3] - 2026-07-17

### Added
- `/agl-fusion` injects a freshness constraint for time-sensitive questions, so
  panelists answer as of today from primary sources instead of from memory.

## [1.5.2] - 2026-07-15

### Changed
- Fusion panelists run whatever model each CLI is configured to use instead of
  a hardcoded one — upgrading a CLI's default now silently upgrades fusion, with
  nothing to change here.
- The project constitution is injected only for project-scoped questions, so
  general questions are not narrowed by rules that do not apply to them.

---

Releases before 1.5.2 predate tagging; their history lives in the commit log.
