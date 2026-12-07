---
name: deslopify
description: Remove AI slop from code and docs - em-dashes, smart quotes, AI prose, mannered prose, vague transitive UI copy, useless comments, structural and markdown slop. Use when the user wants to deslopify, clean AI anti-patterns, strip robotic language, or de-AI changed files. Argument is a path, a scope description, or blank for uncommitted changes.
---

# Deslopify

Clean AI anti-patterns ("slop") from code, documentation, and user-facing copy.

Argument (`$ARGUMENTS`): a path, a description of scope, or blank for uncommitted changes.

## Determine Scope

BEFORE ANYTHING ELSE, resolve the file list from `$ARGUMENTS`:

- **No arguments**: default to uncommitted changes. Run `git diff --name-only HEAD` to get the file list. If empty, tell the user there's nothing to deslopify and stop.
- **A file or directory path**: use that directly. If it's a directory, recursively include all text files in it.
- **A description** (e.g. "the doc files in docs/", "recent changes", "everything in src/components"): resolve to a concrete file list using `git diff`, `glob`, or directory listing as appropriate.

If the resolved file list is empty, stop early. Otherwise, read every file in scope.

## What to Fix

Work through each file and fix ALL of the following anti-patterns. They are ordered from mechanical (safe to fix on sight) to rhetorical (needs a rewrite with judgment).

### 1. Punctuation, Typographic & Markup Slop

Fix on sight. No judgment needed.

- **Em-dashes** (`—`, `–`): replace with hyphens or rewrite the sentence
- **Curly/smart quotes** (`"` `"` `'` `'`): replace with straight quotes (`"`, `'`)
- **Ellipses as unicode** (`…`): replace with three dots (`...`) or rewrite
- **AI-tool citation artifacts**: `oaicite`, `contentReference`, `turn0search0`, `[cite: 1]`, `ppl-ai-file-upload`, stray `†` markers. Leftovers from pasting model output. Always strip.
- **Decorative markup**: `---` horizontal rules used as section decoration, Title Case Headings In Body Docs, skipped heading levels

### 2. AI Prose (in comments, docs, READMEs, docstrings)

Every model produces this, not just one vendor, and the vocabulary drifts between model generations. So match the **patterns** below, not only the example words. For each hit, ask: is this word doing plain technical work, or is it filler? Then rewrite the sentence around the plain version. Never bare find-and-replace.

**Filler and hedge phrases**

- "This ensures that..." / "This allows you to..." / "This enables..."
- "It's worth noting that..." / "It's important to note..."
- "In order to..." (just say "to")
- "As mentioned earlier" / "As previously discussed"
- "Feel free to..." / "Don't hesitate to..."
- "Let's" / "Let's dive in" / "Let's take a look"
- Sentences that restate what the code already says

**AI vocabulary** (swap for the plain word, or cut)

- Leverage, utilize -> use
- Delve, delve into -> look at, cover, or just cut
- Robust, seamless, streamline, comprehensive, cutting-edge, intricate, pivotal, crucial, vibrant, meticulous
- Tapestry, testament, landscape, realm, synergy, journey
- Underscore, showcase, foster, garner, enhance, elevate, empower, align with
- "Boilerplate" used outside of actual template/scaffold contexts

**Copula avoidance**: "serves as", "stands as", "represents a", "functions as", "boasts a", "offers a" where "is" or "has" would do. Use "is".

**Significance inflation**: "is a testament to", "underscores the importance of", "plays a crucial role in", "marks a turning point", "reflects a broader trend". Manufactured importance for a mundane fact. State the fact.

**Negative parallelism**: "It's not just X, it's Y", "not only X but also Y", "This isn't about X. It's about Y." Say Y.

**Rule of three**: three adjectives, three examples, or three clauses imposed for rhythm when the content has one or two real items, or four. Keep the real items. A genuine list of three is fine.

**Participial tack-ons**: a sentence that ends with "..., enabling X, supporting Y, and fostering Z" to sound analytical without adding information. Cut the tail or make it its own claim.

**Sycophantic openers and formulaic closers**: "Great question!", "In this guide, we will explore...", "In conclusion...", "Despite these challenges, X continues to...", "Happy coding!", "And that's it!", "Voilà!". Cut them.

**Marketing register**: flowery or promotional language in technical docs. Describe what it does.

### 3. Mannered Prose

Mannered prose substitutes metaphor and flourish for direct statement. Instead of "a parameter worth varying," the mannered writer produces "a dial worth turning." Instead of "this point still matters," they write "this point earns its keep." The phrases exist to display the writer, not to convey the idea, and readers can tell. That is why mannered prose irritates: it makes the reader work harder so the writer can perform. It is also imprecise. Metaphors drag in connotations the writer did not choose and cannot control. The fix is to say what you mean. When a literal phrase is available, use it.

Related tells:

- Stock flourish phrases: "earns its keep", "carries the argument", "does the heavy lifting", "load-bearing" outside actual engineering, "the quiet part", "a north star"
- Inanimate subjects staged for a reveal: "The real story here is...", "What this really reveals is..."
- Performative hedges: "honestly", "frankly", "to be clear", "if I'm being honest"
- Rhetorical questions used as headers or transitions: "So what does this mean?" -> state what it means

Leave dead metaphors and real domain terms alone: "bottleneck", "race condition", "boilerplate" for actual scaffolding, "hot path". The target is live, writer-displaying flourish, not established vocabulary.

### 4. Vague Transitive UI Copy

In user-facing strings: labels, helper text, tooltips, empty states, onboarding, paywalls, store listings, string resource files. The tell is a short subject-verb-object sentence where all three slots are vague:

- "Preview plays it."
- "Membership unlocks it."
- "Your subscription powers it."
- "Continue takes you there."
- "The button reveals it."

What to match:

- **Subject** is a control name or an abstraction staged as the actor ("Preview", "Continue", "The button", "Membership", "Your subscription") instead of the user.
- **Verb** is a generic transitive that names no concrete action: unlocks, powers, reveals, plays, takes, brings, handles, drives, makes, keeps, opens up.
- **Object** is a pronoun or placeholder with no referent inside the string: "it", "this", "that", "there", "everything", "the rest". The reader has to guess what "it" is.

Two or three of these in one sentence is a hit. The sentence scans as copy but tells the user nothing they can act on.

Fix by naming the thing and the outcome, addressed to the user:

- "Preview plays it." -> "Tap Preview to hear the track."
- "Membership unlocks it." -> "Members can download episodes."
- "Your subscription powers it." -> "Your subscription pays for cloud sync." or cut
- "Continue takes you there." -> "Tap Continue to open Settings."

Find the referent from the surrounding screen code before rewriting. If you cannot tell what "it" is, flag the string in the summary instead of inventing a meaning. If the sentence only restates what the adjacent control already says, delete it.

Leave alone sentences with a concrete verb and object ("Delete removes the file from this device") and pronouns whose antecedent is in the same string ("Save your draft. You can edit it later.").

When editing strings: keep resource keys, format placeholders, and plural forms intact. Update tests that assert the old text. List other-locale copies of a changed string in the summary; do not translate them.

### 5. Useless Comments

Remove comments that add no information:

- `// Constructor` above a constructor
- `// Initialize variables` above variable declarations
- `// Return the result` above a return statement
- `// Handle error` above a catch block
- Comments that literally restate the next line of code
- `// region` / `// endregion` / `// #region` / `// #endregion` blocks
- `// ----------` separator lines
- `// TODO: implement` with no useful context
- `// Added by [AI tool name]`

Preserve comments that explain **why** something is done, document non-obvious behavior, or contain genuinely useful context.

### 6. Structural Slop

- **Over-abstraction**: single-use wrappers that add indirection without value - note these in the summary but don't refactor (out of scope)
- **Excessive blank lines**: more than one consecutive blank line between sections
- **Trailing whitespace**: remove it
- **Overly verbose names**: e.g., `getAllUsersThatAreCurrentlyActive` - flag but use judgment; don't rename if it would break things

### 7. Markdown & Documentation Slop

In `.md`, `.mdx`, `.rst`, and similar files:

- Remove filler intro/outro paragraphs ("In this guide, we will explore...")
- Remove "Overview" sections that just restate the title
- Remove bold/italic used for emphasis on every other word, and bolded lead-ins on every bullet
- Remove emoji used as structure (bullet markers, header prefixes)
- Fix headings that are questions when they should be statements ("What is X?" -> just "X" if it's a reference doc)
- Remove "Table of Contents" sections that duplicate what the sidebar already provides (use judgment)
- Collapse bullet lists and header stacks that fragment what should be a paragraph. Keep lists where the content is genuinely list-shaped (steps, options, parallel items). Do not flatten structure that aids clarity.

## Procedure

1. Resolve the file list (see Determine Scope above). Stop if empty.
2. Read each file.
3. Apply all applicable fixes from the categories above. For categories 2, 3, and 4, read the surrounding paragraph or screen before rewriting; the tells are pattern-level, not line-level.
4. Show a summary of what changed. Omit clean files.

   | File | Changes |
   |------|---------|
   | `path/to/file` | _what was cleaned_ |

## Principles

- **Sound human.** Read like a competent person wrote it - not sterile, not casual, just normal.
- **Say what you mean.** When a literal phrase exists, use it. Plain beats clever.
- **Preserve meaning.** Never change what code does. Never alter the meaning of documentation. UI string rewrites change wording only, never behavior.
- **Tells are evidence, not verdicts.** "Ensure thread safety" and "robust error handling" are real technical claims. Not every em-dash is wrong. The test: would a competent human write this here?
- **Stay in scope.** Don't touch files outside the resolved file list.
- **Don't over-correct.** Terse and cryptic is worse than slightly verbose. Stripping useful structure is worse than leaving a bullet list. Clear and human is the target.
