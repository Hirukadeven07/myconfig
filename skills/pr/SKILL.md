---
name: pr
description: "Use when opening a pull request, writing or updating a PR title or body, or splitting a feature into a stack of PRs."
metadata:
  credits: "Template shape from mattpocock-skills `pr` (MIT), visuals menu from Dex Horthy's `show-me`."
---

A PR body is for a reviewer who has not seen the conversation. It shows the change, proves it works, and says what can break.

## Steps

1. **Read the change.** `git fetch origin && git diff origin/main...HEAD` and `git log origin/main..HEAD --oneline`. Done when every changed file is accounted for in your head.
2. **Find the context.** Read `GLOSSARY.md` for the domain words. Find the spec under `docs/**/specs/` or the issue this PR serves. If the PR belongs to a stack, list its siblings: `gh pr list --state all --search "<topic>"`.
3. **Gather evidence.** Run the repo's test command and record the pass count. For UI changes, drive the changed flow in a browser and note the exact strings on screen. Where real data exists, run the change against it. Done when every claim you plan to put in **Evidence** has output behind it from this session.
4. **Write the title and body** with the template below.
5. **Open or update.** New: `gh pr create --base main --title "<title>" --body-file <file>`. Existing: `gh pr edit <n> --title "<title>" --body-file <file>`. After every later commit, rerun steps 1, 3, and 4 and edit the PR again.

## Title

Conventional Commits: `<type>(<scope>): <imperative lowercase summary>`, no trailing period. The summary states the outcome a user sees, not the mechanism: `feat(floor): replay a session on the agent floor, sub-agents and all`.

## Template

```markdown
## Summary

<one or two sentences on what is now true, using glossary words and **bold** UI names>

<diff-sketch, tree, pseudocode, or Mermaid>

<stack line, when part of a stack>

## Evidence

- **Before:** <what happened, with the exact output or on-screen text>
  **After:** <what happens now, same terms>
- <real-data run: what was run, a short output block>
- `<test command>`: <N> passed. <New test file> covers:
  - <case>
  - <case>

## Merge Danger

**Door:** <one-way or two-way>

**Blast Radius:** <the area, in one or two words>

- <a concrete thing that changes for users or consumers>
- <what is deliberately unchanged>
```

## Summary

Lead with the outcome in plain words, then the smallest visual that makes the shape clear. Use one or two, and place each next to the sentence it supports.

- **Diff-sketch**, the default: a `diff` block over a call tree, class outline, or component tree, showing only the lines that changed plus enough context to place them.

  ```diff
   class Simulation
  -  constructor(data)
  +  constructor(data, driver = scripted)
  +  add(agent, station)
  +  remove(id)
     advance(dt)
  +    driver.tick?(sim)
  ```

- **Pseudocode** for an algorithm or a mapping rule, aligned into columns when it is a table in disguise.
- **Shallow file tree** for a refactor or a new module layout.
- **Mermaid `sequenceDiagram`** when several parts talk to each other over time.
- **Bulleted UI list** for new buttons, bars, and labels, each named in **bold** exactly as rendered.

**Stack line**: a PR in a stack names its position, its spec, and its merge order:
`Step 3 of 5 in docs/superpowers/specs/<date>-<topic>.md. Merge #77 first.`
A design PR lists the whole stack in order. A final-review PR names the PRs it follows up.

## Evidence

Every bullet is something observed this session. A claim with nothing behind it goes in a **Not verified** line.

- **Screenshots or a browser walkthrough** rank highest for visual changes: the steps taken, the exact strings seen, and "No console errors" once checked.
- **Execution output** comes next: a short code block from a real run, trimmed with `…` and a count of what was cut.
- **Tests**: the command, the pass count, and the cases the new tests cover, as a list. A bug fix names the test that failed before and passes now.
- **Performance**: before and after numbers from the same measurement, plus how it was measured.

## Merge Danger

- **Door**: two-way if reverting the merge fully restores the old behavior. One-way if it migrates data, deletes anything, changes a public API or a stored format, or sends something outside the repo. A one-way door says what cannot be walked back.
- **Blast Radius**: the area a regression would land in, named by its glossary or UI word (`agent floor`, `AI evals`, `build`).
- **Bullets**: the concrete side effects a reviewer should know about (slower paths, changed defaults, new limits), then what is deliberately unchanged.

## Voice

Short sentences, impersonal, no preamble, no emoji. Write a fact once: when Summary already says it, Evidence proves it rather than restating it.
