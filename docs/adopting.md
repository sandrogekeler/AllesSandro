# Adopting AllesSandro

Requires `pipx install copier` (or `pip install copier`), version 9.4 or later.

## A new repo

1. Create the empty repo on GitHub and clone it.
2. In it: `copier copy --trust https://github.com/sandrogekeler/AllesSandro.git .` and answer the
   questions. `--trust` is not needed today (the template runs no tasks) but is
   harmless. Use the full URL, not `gh:`: Copier records it as `_src_path`,
   and Renovate cannot look up tags for the `gh:` shorthand.
3. Commit everything, including `.copier-answers.yml`, and push to the default
   branch.
4. Set up the repo on GitHub. Copier cannot do this part: these are settings,
   not files, and a personal account has no defaults that carry them to a new
   repo.
   - **Renovate** (opens a pull request when AllesSandro has a new version).
     If the [Renovate app](https://github.com/apps/renovate) is installed for
     "All repositories" of the account or organization, a new repo is covered
     but starts in **Silent** mode, which opens no pull requests and no issues.
     There is no "Interactive" button: a repo is Interactive once these
     switches are set. Sign in at [developer.mend.io](https://developer.mend.io)
     with GitHub, open the account or organization (or one repo), then
     Settings → Dependencies. Turn on Dependency Updates, turn off Silent
     mode, and under Renovate turn on Automated PRs, Require config file and
     Create onboarding PRs. Set on the organization, it covers every repo in
     it. An app installed for "Only selected repositories" needs the new repo
     added, and is Interactive by default.
   - **Actions policy for `pr-labelled`**, on a public repo only. Since
     2026-12-02 GitHub blocks the `pull_request_target` event in public repos
     unless a policy allows it
     ([changelog](https://github.blog/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/)).
     `pr-labelled.yml` runs on that event, so without the policy every run
     ends in "startup failure" and the required `pr-labelled` check below
     never turns green. It hits repos of a personal account and of an
     organization alike; private repos are not affected. On the organization
     (covers all its repos) or on each personal repo: Settings → Actions →
     Policies → New policy. Name it `pr-labelled`, Enforcement status Active.
     On an organization, Target repositories: All repositories. Target
     workflows → Add target → path `.github/workflows/pr-labelled.yml`. Tick
     Restrict events and make sure Allowed events lists `pull_request_target`
     (Add values if not). Save changes.
   - **Ruleset** (stops a pull request merging until its checks pass).
     Settings → Rules → Rulesets → New ruleset → New branch ruleset. Set
     Enforcement status to Active. Under Target branches, Add target → Include
     default branch. Tick "Require status checks to pass", then add these two
     checks by name: `pr-labelled` and `markers` (the job in the
     `template-guard` workflow; GitHub names a check after its job). Do not
     add `template-guard` or `renovate/artifacts`: no check of those names
     reports on a pull request you open, so it could never merge. Rulesets
     are free on public repos and need GitHub Pro on a private one.
   - **Secret scanning, push protection and private vulnerability reporting**.
     These are not in the ruleset or in branch protection. Settings → Advanced
     Security, in the sidebar's "Security and quality" group (it used to be
     called "Code security"). Click Enable next to "Secret Protection", "Push
     protection" and "Private vulnerability reporting".
   - **Claude secret**, only if you answered yes to `claude_action`. The
     template's `claude.yml` workflow runs Claude Code when someone writes
     `@claude` in an issue, a pull request comment or a review on GitHub.
     Nothing else uses the secret: Claude Code on your computer or in a cloud
     session signs in on its own. Install the [Claude GitHub
     App](https://github.com/apps/claude) on the repo, then Settings → Secrets
     and variables → Actions → New repository secret, named either
     `ANTHROPIC_API_KEY` (a key from the Claude Console) or
     `CLAUDE_CODE_OAUTH_TOKEN` (the output of `claude setup-token`, which bills
     your subscription). One of the two is enough.
   - **Gemini secret**, only if you answered yes to `gemini_action`. The
     template's `gemini.yml` workflow runs Gemini CLI when the owner or a
     collaborator starts a comment, a review or an issue with `@gemini-cli`.
     It reads the repo and answers in a comment; it cannot change code.
     Create a key at [Google AI Studio](https://aistudio.google.com/apikey),
     then add it as a repository secret named `GEMINI_API_KEY` (same click
     path as above). No app to install.
   - **Codex** is not in the template: connect the repo to Codex in ChatGPT
     and write `@codex review` in a pull request comment
     ([OpenAI docs](https://developers.openai.com/codex/integrations/github)).
     It needs no secret.
   - **Labels**. Actions tab → `labels` → Run workflow, once. It creates the
     labels the template uses and deletes GitHub's unused defaults.
5. Fill in the TODOs in `AGENTS.md` and `agent_docs/`. `python3 .claude/suite-check.py` fails its
   "template placeholders" check until none is left.

Or ask Claude in the Master Project: "set up <repo> with AllesSandro".

## An existing repo

Run step 2 in the existing checkout on a branch. Copier asks before
overwriting each existing file; for a seeded file you already have, keep yours.
Review the diff, then continue from step 3. Expect to move project specifics
out of locked files (a locally edited locked file will conflict on every
update until it matches the template or the change moves into AllesSandro).

A workflow of the project's own that the template does not ship (a build, a
release, a deploy) is not touched by Copier and stays the project's.

## A private repo, or one made public later

Answer `public: false` and the repo gets no `codeql.yml` or `scorecard.yml`:
both need GitHub Advanced Security on a private repository. When it goes
public, `copier update --data public=true --skip-answered --defaults` adds them.
