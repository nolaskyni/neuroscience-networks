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
- **Scaffolding**: Use collaborative coding for the project setup around the
  network code, as the "Scaffolding" section lists. You write this work, and the
  person reviews it.

When work doesn't clearly belong to one mode, use scientific coding and ask the
user which mode applies. Don't change these modes unless the user explicitly
requests that policy change.

## Scientific coding

For network code, use the
[`scientific-coding`](https://github.com/nolaskyni/science-stack/blob/main/skills/scientific-coding/SKILL.md)
skill and read its full instructions before starting. Use an installed copy when
available; otherwise, read the linked source. If neither is accessible, tell the
user and follow the "Fallback practices" section.

## Scaffolding

For scaffolding, use the
[`collaborative-coding`](https://github.com/nolaskyni/skills/blob/main/skills/programming/collaborative-coding/SKILL.md)
skill and read its full instructions before starting. Use an installed copy when
available; otherwise, read the linked source. If neither is accessible, tell the
user before proceeding.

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
  report which files the commit includes. Don't add agent co-author trailers.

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

Propose a plan or a change to a plan in chat. After the user agrees to a
decision, record it in the relevant plan. Mark proposals that the user hasn't
confirmed as open questions, not as decisions. A change in the code doesn't
establish a design decision unless the user confirms it.

For work that spans sessions, or when another agent needs a handoff, you can
create or update a plan in the project's existing planning directory. If the
project has no such convention, use `plans/<descriptive-topic>.md`. Keep it to
requirements, boundaries, user decisions, milestones, completed work, checks and
their results, what remains unverified, and the next step. Tell the user which
plan file you created or updated. Don't create a plan for a short task that can
finish in the current conversation.

## Fallback practices

If `scientific-coding` is unavailable, follow these practices for network code:

- Before implementing, agree with the user on the scientific question, the
  inputs, the steps, the assumptions that could change the result, and the check
  that would show the code follows the method.
- Settle decisions that affect the scientific meaning of the results with the
  user before implementing the work that depends on them. Explain how each
  option would change the output, and recommend one when the evidence supports
  it.
- Set expected results independently of the implementation, using a hand-worked
  case, a trusted reference, or a property the method must satisfy.
- At handoff, connect the implemented behavior to the scientific question, and
  state the assumptions and limitations that matter for interpreting the
  results.
