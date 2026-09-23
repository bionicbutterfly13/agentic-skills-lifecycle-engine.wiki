# Agentic Skills Lifecycle Engine

Lifecycle is an independently installable, open-source plugin that helps supported AI
runtimes acquire, test, retain, revise, and retire skills.

Its core rule: no skill is treated as improved unless a reproducible, controlled
evaluation shows that it helps without violating correctness or safety.

## Method

Lifecycle implements the WikiSkill method described in Tang, Rashtchian, Ferng, Tomkins,
Juan, and Vu, "WikiSkill: Compiling Agent Experience into Persistent Knowledge for Skill
Evolution" ([arXiv:2608.27454](https://arxiv.org/abs/2608.27454), CC BY 4.0).

The paper's own prompts are kept verbatim and separate from local instructions, so a run
can be labelled paper-comparable only when it uses them unchanged.

## Pages

- [Additions beyond the paper](Additions-beyond-the-paper): every place Lifecycle
  deviates from or extends the published method, what each change does, and why.

- [Engineering journal](Engineering-Journal): dated obstacles met while building Lifecycle,
  the evidence for each, and the commit that resolved it.

## Status

The engine runs the paper's loop against a live model and records digest-bound evidence
for every step. Reproduced experimental results are not claimed. Working software,
defined contracts, live-runtime evidence, and reproduced results are tracked as separate
categories, and public writing keeps them distinct.
