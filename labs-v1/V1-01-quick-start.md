# Lab 1: Quick start, first prompt

**Time:** under 10 min  **You will:** confirm OpenCode works on your laptop and see one basic prompt from start to finish.

## Steps

1. In T2, at the course repository root:

   ```bash
   opencode --version
   cd labs/skyroute
   ```

   **Check:** the version starts with `1.`.

2. In T1, at `labs/skyroute`, run `opencode`.

   **Check:** the footer shows **Build** and a model name. No model? Type `/models` and pick your team's approved model.

3. Send:

   ```text
   In two sentences, what does this project do? Use only files under
   labs/skyroute. Do not change any files.
   ```

   **Check:** the session shows the files it read (lines starting with `Read` or `Glob`), and the answer mentions flight planning.

4. Send a follow-up in the same session:

   ```text
   Which file computes fuel, and what are the three parts of a fuel plan?
   ```

   **Check:** it names `skyroute/fuel.py` and trip, contingency, and reserve.

5. In T2: `git status --short .` prints nothing. The agent read files but changed none.

## Done when

You got two answers and the agent changed no files. Anything failed? Raise your hand now; every later lab needs this working.
