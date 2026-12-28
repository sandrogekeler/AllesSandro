# Conventions

## What belongs here

Anything every project should have, the same way: workflows, the label gate,
agent-doc skeletons, Claude Code settings floor, the health runner. Anything
true of one project or one product family belongs in that project. If a locked file needs to differ between
projects, it becomes a question in `copier.yml` or moves to the seeded tier.

## Changing a rule

A rule states what holds in general, never the one fault that prompted it. When
something goes wrong, first look for the rule that should have covered it and
reword that one. Add a rule only when none does.

- One rule, one file, and only always-loaded when every session needs it.
- Short enough to follow, concrete enough to check. An example stays only where
  the rule is misread without it.
- A rule keeps a design from being broken or generic. It never picks the design.

## Labels

Every PR needs at least one `area:` label and either a `## Changelog` section
(see Pull requests) or one `type:` label; `pr-labelled` stays pending until it
has both halves. A PR with a `type:` label and no section passes with a warning
that the release notes will use its title, so a branch rule requiring
`pr-labelled` still lets it merge. The taxonomy is seeded as
`.github/labels.json` and applied by the `labels` workflow, which also deletes
GitHub's default labels that the file does not keep and nothing carries.

| Label | Meaning |
|---|---|
| `type:feature` | The project can now do something it never offered. |
| `type:bug` | Existing behaviour was wrong, even if the fix adds code or UI. |
| `type:chore` | No user-visible change: refactors, tests, CI, dependencies. |
| `type:docs` | Documentation only. |
| `area:*` | What the change touches. Projects add their own. |
| `p0`–`p3` | Issue priority. |
| `changelog:skip` | Leave a merged PR out of the release notes, section and all. |

Which type, for a Changelog line or a `type:` label: ask "can a user tell?"
(no: chore/docs), then "was it meant to work already?" (yes: bug, written
`fix` in a Changelog line), else feature.

## Priority

Every issue carries exactly one of `p0`-`p3`:

| Label | Means |
|---|---|
| `p0` | Drop everything. |
| `p1` | High priority, next up. |
| `p2` | Medium priority, normal queue. |
| `p3` | Low priority, nice to have. |

The seeded issue forms ask "How urgent is this for you?" and the locked
`issue-priority` workflow turns the answer into a label when the issue opens:
*Blocking* is `p1`, *Significant* is `p2`, *Minor* is `p3`. `p0` is never
offered; it is a triage call, and triage may move any of the others. An issue
opened through the API has no form answer, so whoever files it, usually an
agent, sets the label in the same call. When none does, the workflow comments
instead of guessing. Unclear means `p2`, never nothing.

The dropdown's label and options must keep the heading and leading words the
workflow matches (`HEADING`, `PRIORITY_MAP`). A project that rewords its forms
keeps those.

## Pull requests

One PR per piece of work, not per tweak.

The body has two parts. The first, about ten lines, is what someone reads
before merging: what changed and why, what is left or needs a decision, and
what failed or was not checked. One `<details>` below it holds the rest for a
reviewer or the next session: the Changelog, each check and its result,
assumptions, sources and follow-ups. A failed or suppressed check always stays in
the first part. The pull request template has this shape and is locked, so it cannot
drift from the rule in `working.md`.

The `## Changelog` section lists each change on its own line, and the release
notes list each line under the section its type names:

```markdown
## Changelog

- feature: Add a compact sidebar
- fix: Keep the macOS header clear of the traffic lights
- chore: Build with Go 1.26.10
```

Types: `feature` (or `feat`), `fix` (or `bug`), `chore`, `docs`, `skip`.
`chore` and `docs` lines are counted in the notes' footer, not listed; `skip` lines are left out.
A line the gate cannot read (unknown type, no text) holds `pr-labelled` pending
and names the line. Split a PR only when a part is risky on its own, has to be
revertable on its own, or ships at a different time.

Without a section, the PR is one change: its `type:` label files it and its
title is the line. That is how Dependabot and Renovate PRs are filed.

Each Changelog line and every title is release-notes copy: imperative, sentence
case, no trailing period, no em dashes.

`.github/scripts/changelog-section.py` is the one parser. The release-notes
generator loads it from beside itself and `pr-labelled` fetches it from the base
branch, so the gate and the notes read a line the same way. It is locked and
ships whether or not a project generates release notes, because the gate needs
it either way.

## Agent files

`AGENTS.md` at the repo root is the one agent file: what the project is, its
structure, rules and commands (keep under ~200 lines, per Claude Code's
guidance). Codex reads it directly. `CLAUDE.md` is the single line
`@AGENTS.md`, and `GEMINI.md` imports it together with the three always-loaded
rules below, because only Claude Code loads `.claude/rules/` by itself.
`AGENTS.md` tells any other agent to read those three first. Project text goes
in `AGENTS.md`, never in the other two. Path-specific guidance goes in
`.claude/rules/*.md` with `paths:` frontmatter so it loads only when relevant.

Three rules have no `paths:` and load in every session:

- `working.md`: how an agent works. Where it finds what is wanted, where it
  looks for something to reuse, when it plans first, when it asks, what it never
  does without a yes, when it needs a graphics card, how it briefs another
  agent, how it reports.
  A session with nobody watching records its question in the pull request
  instead of guessing.
- `writing.md`: how anything written for a reader reads.
- `simplicity.md`: the code limits.

The others load with the files they are about:

- `copy.md`: the words a user reads. Loads with markup, component and Markdown
  files.
- `interface.md`: what a user sees and operates: screens, inputs, controls,
  spacing, decoration. Loads with markup, style and component files.
- `typography.md`: fonts and type treatments to avoid. Loads with markup, style,
  component, font and brand files.

`working.md` sends an agent to the first two for user text and UI in any other
file, such as Kotlin or Rust.

A rule with `paths:` reaches Claude only when it opens a matching file with its
Read, Write or Edit tool or a plain one-file command such as `cat file`. A
piped, chained or multi-file shell command skips it, and compaction summarizes
it away until a matching file is opened again. So `working.md` asks for the Read
tool, and `suite-check.py` ends with the rules that match the changed files plus
`agent_docs/HEALTH_CHECKLIST.md`. The list is a reminder, not a gate: a rule
that must hold is a check in `.claude/suite.json`.

The template ships no hooks. A cloud session in a project, or one with several
repositories, does not run a repo's hooks or apply its permission rules
([settings](https://code.claude.com/docs/en/settings)).

Decided work lives in issues. The roadmap holds direction and, under "Ideas",
what is not decided yet. An agent files a defect it finds as an issue and lists
an idea under "Follow-ups" in its pull request; it does not add to the roadmap
on the side.

Anything an agent must always see is a file in the repo, not a plugin:
declaring a plugin in `.claude/settings.json` does not install it in cloud or
unattended sessions.

The length limits (test names 60 characters in `simplicity.md`, scanned labels
20 and messages beside controls 140 in `copy.md`) are the convention. A project
gates them with its own tests where it has the surface.

Docs describe what is on disk, in the present tense. Intent goes in the roadmap.

## Claude plugin

`plugin/` is a Claude plugin for what the user types by hand, and
`.claude-plugin/marketplace.json` lets Claude install it from this repo.
`/allessandro:check` checks finished work against the rules and the health
checklist, fixes what breaks one and reports the evidence. The skill holds only
the steps. The rules stay in `template/.claude/rules/`, so there is one copy of
them.

To have it in every cloud session, open
[claude.ai/customize/plugins](https://claude.ai/customize/plugins), choose Add >
Add marketplace, enter `sandrogekeler/AllesSandro`, turn on Sync automatically
and add the `allessandro` plugin. It loads in sessions started after that. On a
computer: `/plugin install allessandro --marketplace sandrogekeler/AllesSandro`.

The manifests carry no `version`, so every commit on `main` that changes
`plugin/` is a new version, without a template tag. A skill joins the plugin
when the same instruction keeps being typed by hand: its name and description
load into every session. A skill here never sets `disable-model-invocation`:
in a project thread Claude starts the skill the user typed, and that setting
blocks it.

## Cloud setup script

A project whose Claude Code cloud sessions need a tool installed keeps the
environment's setup script in the repo, as `scripts/cloud-setup.sh`, and pastes
it into the environment's Setup script field when it changes. The copy in the
repo is the reviewable one.

- It installs, it does not build. The clone is fresh every session; building
  is the session's job.
- It fails loudly: it exits non-zero when anything it installed is not runnable
  afterwards, checked on a standard `PATH`. A half-provisioned environment is
  snapshotted and every later session inherits the gap in silence.

## Verifiable release artefacts

A project that publishes a binary somebody downloads carries three things:

- `checksums.txt` beside the binaries. It proves the download arrived intact,
  not that it came from the project.
- A build provenance attestation from `actions/attest`, in the job that
  uploads the exact bytes, with `id-token: write` and `attestations: write` on
  that job. No signing key exists to leak.
- A download page that shows the `gh attestation verify` command and the
  checksum fallback, and says which question each answers.

OS code signing and notarisation are a separate problem. Release workflows stay
per project; this is a requirement, not a shared workflow.
