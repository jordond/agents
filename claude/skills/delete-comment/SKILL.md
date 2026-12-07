---
name: delete-comment
description: "Sweep code comments out of a repo: classify each as tautology, stale, excuse or decision record, move decisions into ADRs, file excuses as their own files, delete them all, and shrink the repo's comment baseline if it has one. Use for 'delete comments', 'clean up comments in X', 'shrink the comment baseline', /delete-comment <path>."
argument-hint: "[path prefix, comma separated, or empty to pick the worst files]"
---

Code should speak for itself. A comment either restates it, has gone stale, excuses a hack, or records a decision
that belongs in an ADR. This skill sorts every comment in scope into one of those and deletes it.

## Find the repo's setup

Read the repo's CLAUDE.md or AGENTS.md first. Their rules override the defaults below.

- **Comment rule**: look for a lint task or check that bans comments (a Gradle, npm or make target, a lint config,
  a baseline file such as `comment-baseline.txt`). If there is one, its report is the list of comments in scope and
  its delete task, if any, does the deleting. If there is none, the comments in scope are every `//`, `#`, `/* */`
  and doc comment in the files you were given.
- **Kept comments**: doc comments on public API the repo documents for consumers, and anything the repo's rule
  exempts, stay. So do comments a tool reads: license headers, shebangs, encoding lines, `# type:` and `@ts-` or
  `eslint-`/`noqa`/`nolint` style directives, `//go:` and build tags, `// region` or snippet markers that docs pull
  from, and anything inside a string. When unsure whether something reads a comment, grep for the marker.
- **ADR folder**: `docs/adr`, `doc/adr`, `adr` or `docs/decisions`, whichever exists. None → `docs/adr` with a
  `README.md` index table.
- **Excuse folder**: where the repo keeps loose todos if CLAUDE.md names one, else `scratchpad/excuse/`. Never a
  GitHub issue unless the owner asks.

## Scope

- `$ARGUMENTS` is one or more path prefixes, comma separated. Empty → take the files with the most banned comment
  lines (from the baseline, or a count) until about 300 lines, and say which.
- Work on a branch, in a worktree if the repo's workflow uses them.

## Classify

Read every comment in scope with the code it sits on. Adjacent line comments are one comment. Give each exactly one
category:

- **Tautology**: says what the code already says. A name, a type, a parameter list or an obvious step restated in
  prose. Most test doc comments that restate the test name fall here.
- **Stale**: names a symbol, file, flag, version or behaviour that no longer exists or no longer matches the code.
  Grep for the name before calling it stale.
- **Excuse**: lets a hack stand. "for now", "workaround", "good enough", "approximation", "until X", "TODO",
  "fallback because", "we can't easily", a magic number or a sleep justified by a shrug. The code under it is what is
  wrong, not the comment. A platform or dependency limit that is named, clamped and tested is a decision record.
- **Decision record**: a non-obvious why a maintainer needs: a platform bug worked around on purpose, a measured
  alternative rejected, a dependency's own limit, an ordering or precision rule that breaks silently if changed.

When torn between tautology and decision record, ask whether a maintainer who deleted the code it explains would
reintroduce a bug. Yes → decision record.

For a sweep too big for one context, split the comments into batches of a few thousand digest lines and give each
batch to a subagent that only classifies and writes ADR drafts and excuse files, never source. Use a cheaper model
for test-only batches. Merge the ADR drafts in one final pass. Only do this when the owner allows subagents.

## Act

- **Tautology, stale**: nothing to write.
- **Decision record**: add it to an ADR. One ADR per topic, never one per comment. Extend an existing ADR when one
  covers the topic, as a dated note. Otherwise take the next number, follow the shape of the newest ADR (or Title,
  Status, Date, Context, Decision, Consequences) and add a row to the index. Name the code it governs by file and
  symbol, never by line number. Keep the reasoning faithful and the prose plain.
- **Excuse**: one file per hack, `excuse_<kebab-slug>.md`. An existing file for the same hack gets extended. Shape:

  ```markdown
  # <what is hacky, in a few words>

  **Where:** `<file>`, `<symbol>`
  **Comment:** <the comment, verbatim>

  <what the code does today and why that is a hack>

  <what the proper fix is>
  ```

- **Delete** every comment in scope. Use the repo's delete task when it has one. Otherwise delete by hand: a comment
  alone on its line takes the line, a trailing comment takes itself and the space before it, and a run of deleted
  lines leaves at most one blank line behind.

## Verify and commit

1. Check the diff removed nothing but comments: every removed line is a comment or blank, or has an added twin that
   is the same code with its trailing comment gone.
2. Run the repo's formatter, then compile or type-check the touched modules. Deleting comments cannot change
   behaviour, so tests can wait for the repo's normal run.
3. If the repo has a comment baseline, lower it with its update task and run the check. The baseline may only shrink.
4. One commit in the repo's commit style, such as `refactor: delete comments in <scope>`.

## Report

```
deleted: <N> lines in <F> files (tautology T, stale S, excuse E, decision D)
adr: <new or extended ADRs>
excuse: <files written>
baseline: <before> → <after>
```

## filmstrip

- No comment check. Scope is every `//` and `/* */`, plus KDoc anywhere but public declarations of published modules
  (test source sets, unpublished modules and `.kts` count as not public).
- Kept: public KDoc in published modules, and all of `internal/docs-samples`, whose comments render on the website.
- ADRs in `docs/adr` (gitignored). Excuses in `scratchpad/excuse/`.
- Verify with `./gradlew spotlessApply -q` on the Mac (spotless on cerebro does not sync back), then compile only.
