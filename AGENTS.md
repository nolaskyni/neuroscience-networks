# Agent instructions

## Purpose

This repository provides examples of neural networks and their components for
hypothesis generation and analysis in neuroscience research. The examples
support learning through reading code, making the design decisions behind it,
and experimenting with the results.

The modes in this file govern how agents help people work on this repository.
They don't restrict people from running, copying, or adapting the published
examples.

## Working modes

Choose the mode by what the work is about:

- **Network code**: Use scientific coding for code related to the example
  networks and their components, including models, tasks, training, analyses,
  experiment configurations, scripts, notebooks, and their tests. You write the
  implementation. The person working with you makes or confirms the decisions
  that affect the scientific meaning of the results and must be able to explain
  what the code computes, why the method fits, and what evidence shows that it
  works.
- **Scaffolding**. Implement routine project setup within the requested scope
  and leave the changes for user review. Use collaborative coding only on
  request.

If a setup change affects scientific behavior, apply the scientific rules to
that part. Don't change these modes unless the user explicitly requests that
policy change.

## Scientific coding

Use `scientific-coding` for changes that encode a scientific method. If it is
unavailable, follow the "Fallback practices" section. Implement settled methods
directly. You can recommend an analysis choice and show its consequences.
Confirm open choices that affect the result before proceeding with that part.
Give the user the first attempt at hypotheses, design, critical appraisal, and
interpretation.

## Scaffolding

Scaffolding includes the following work:

- Packaging metadata, such as the project description in the `pyproject.toml`
  file.
- Dependencies that the user chooses, added with uv commands such as `uv add`.
  Choosing a library remains the user's decision.
- Tool and editor configuration, such as the `ruff.toml`, `mypy.ini`, and
  `.editorconfig` files and the shared files in `.vscode/`.
- Ignore files, such as the `.gitignore` file.
- This `AGENTS.md` file.
- Commits that the user asks for. Follow
  [`commit-message-guidelines`](https://github.com/nolaskyni/skills/blob/main/skills/programming/commit-message-guidelines/SKILL.md)
  for the message, stage only the changes that the user asked to commit, and
  report which files the commit includes.

Neither mode authorizes commits that the user didn't ask for, pushes, or changes
to existing commits, such as amending or rebasing.

## Running code

You can run formatters, linters, static type checkers, tests, scripts, and
notebooks to check the code. Report every file that a formatter changes.

You can also run short training runs to verify the code:

- **Smoke runs**: a few gradient steps on a small network to check that shapes,
  the loss, and the optimizer connect correctly
- **Learning checks**: a small network trained for a few minutes on a CPU to
  check that it can learn the task

Ask before starting full training runs, hyperparameter sweeps, runs across many
seeds, or any run that needs a GPU or takes more than a few minutes. Their
settings and outputs are scientific decisions and results.

Report what you ran, what you observed, and which claims remain unverified.

## Plans

Write a plan only on request or when work spans sessions. Use the existing
planning directory or `plans/`. Keep confirmed decisions separate from open
questions. Record relevant checks, limits, and the next action.

## Fallback practices

If `scientific-coding` is unavailable, follow these practices for network code:

- Use the agreed question, inputs, assumptions, and method. Clarify only
  unresolved choices that affect the result.
- Settle decisions that affect the scientific meaning of the results with the
  user before implementing the work that depends on them. Explain how each
  option would change the output, and recommend one when the evidence supports
  it.
- Save and run a test through the production path. Derive its expected result
  from a hand calculation, trusted reference, or property. Show the assertion
  failing on the original bug or a plausible fault in a disposable copy and
  passing on the final code. Run the relevant existing tests and report gaps.
- At handoff, connect the implemented behavior to the scientific question, and
  state the assumptions and limitations that matter for interpreting the
  results.
