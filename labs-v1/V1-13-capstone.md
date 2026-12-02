# Lab 13: Capstone, your own problem

**Time:** 90 min, then 5 min per person to share  **You will:** write a problem statement from your own work, pick the OpenCode features that fit it, build a small working version on synthetic data, and show what changed.

Use only synthetic or approved data. No program code, program data, or credentials. If your real task needs those, build the workflow on SkyRoute and say how it would map.

## Steps

1. **Write the problem statement (15 min).** Create `capstone/PROBLEM.md` at `labs/skyroute`:

   ```markdown
   # Problem: <one line>

   ## Today
   - Who does it, how often, how long it takes:
   - Inputs (documents, code, tools):
   - Output and who checks it:
   - What goes wrong or is slow:

   ## Goal
   - What "better" looks like, as something you can check:

   ## Constraints
   - Data, tools, and approvals that limit the solution:
   ```

   Ideas: turn a change request or SoW into requirements, review a diff against a coding standard, write a test plan, triage a log, keep a traceability matrix current, onboard to a legacy module, draft release notes from commits.

2. **Pick the features (10 min).** Choose one or more and say why in `PROBLEM.md` under `## Approach`:

   | If the problem is... | Try |
   |---|---|
   | The agent keeps missing project rules | `AGENTS.md` (Lab 2) |
   | The output format varies | Few-shot prompt, or a skill (Labs 3, 11) |
   | You type the same prompt every week | A command (Lab 6) |
   | A repeatable procedure or checklist | A skill, with a script if it needs one (Labs 6, 11) |
   | A role that must not edit or must stay in its lane | A custom agent with permissions (Lab 7) |
   | Risky commands or data | Permission rules (Lab 8) |
   | The agent needs data from another system | An MCP server (Lab 9) |
   | Every tool call must be checked or logged | A plugin (Lab 10) |
   | It should run without a person, in CI | `opencode run` (Lab 10) |
   | Research and build are separate jobs | A thread handoff (Lab 12) |

3. **Capture a baseline (10 min).** In a new session, ask for the task with a plain prompt, before you build anything. Save the answer: `capstone/before.md`.

4. **Build it (40 min).** Put files where OpenCode reads them: `AGENTS.md`, `.opencode/agents/`, `.opencode/commands/`, `.opencode/skills/`, `.opencode/plugins/`, `opencode.json`. Restart OpenCode after each change. Keep it small: one task done well beats three half done.

5. **Run it again (10 min).** Same task, same inputs, new session. Save `capstone/after.md`.

6. **Write the result (5 min).** Add `## Result` to `PROBLEM.md`: what changed between before and after, what still needs a person, and what you would build next.

7. Commit: `git add capstone .opencode AGENTS.md opencode.json && git commit -m "Capstone: <problem>"`.

## Share (5 min each)

- The problem in one sentence.
- The features you used and why.
- Before and after, side by side.
- What you will try on real work, and what approval you need first.

## Done when

`PROBLEM.md` has Today, Goal, Constraints, Approach, and Result; `before.md` and `after.md` exist; and the after run is closer to the goal in a way you can point to.
