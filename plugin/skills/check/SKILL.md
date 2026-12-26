---
name: check
description: Check finished work against the AllesSandro or AllesGlatt conventions (working, writing, copy, typography, simplicity, the repo's own rules and its health checklist) and fix what breaks one. Use when the user asks for this check or to check work against the template's conventions.
---

# Check work against the conventions

Check what the user names. If they name nothing, check everything this work
changed: the branch against its merge base with the default branch, plus
uncommitted and untracked files. Outside a repo, check the files made in this
session.

## 1. Open the rules

Open each file again with the Read tool, even if it was loaded earlier. A rule
recalled from memory does not count.

- In a repo with `.claude/rules/`: `AGENTS.md`, every rule without `paths:`,
  every rule whose `paths:` match a changed file, and
  `agent_docs/HEALTH_CHECKLIST.md`. Where `.claude/suite-check.py` exists, run
  it.
- Anywhere else: clone `https://github.com/sandrogekeler/AllesSandro` into a
  temporary folder and use `template/.claude/rules/`. For Houdini, Maya,
  Blender, Resolve or ComfyUI work, clone `sandrogekeler/AllesGlatt` instead.
  Say which one you used.

## 2. Check every rule against every file

Go rule by rule, not file by file: take one bullet, search all changed files
for what breaks it, then take the next. Read the changed files in full. Use a
search for what a search can find: dashes, separators, font names, literals.

- Every string a user reads is checked against `copy.md` and `writing.md`,
  also in code and data files.
- A fact in copy or docs is compared with its source, never with memory.
- Every health checklist item is judged on the changed code, server code as
  closely as the interface: read what happens when a call fails, what the tests
  leave out, what a request costs. A budget nobody set or measured is reported
  as not checked.
- Run what changed as its users or callers will, with bad input too. If anything
  visible changed, open it in Chromium, Firefox and WebKit at 390 px and 1280 px
  wide. Use it the way a visitor would, several times without reloading, take
  screenshots and look at them. Motion needs a strip of frames.

Only a break of a written rule or checklist item counts. Taste in design or
layout does not.

## 3. Fix

- Fix every break in the changed files, then run the repo's checks and use
  the result again in the same way.
- Leave and report: what the user explicitly asked for, a fix that would change
  the design or behaviour they approved, and breaks in files this work did not
  touch.

## 4. Report

Lead with the number of breaks found and fixed. Then list:

- each break: the rule or checklist item, `file:line`, and the fix
- what was left, and why
- each rule file opened, what was run, and the browsers and widths looked at
- what was not checked

If a pull request is open for this work, push the fixes to it and put the same
list in its description.
