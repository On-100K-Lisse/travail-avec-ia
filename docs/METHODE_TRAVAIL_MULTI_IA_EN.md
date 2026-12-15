# Working with several AIs — the method used in this repository

> Version française → [METHODE_TRAVAIL_MULTI_IA.md](METHODE_TRAVAIL_MULTI_IA.md)

**What this document is for:** explaining, for a human reader, how this repository is
produced by several artificial intelligences working together — and how anyone can
reproduce this way of working.

**Status of this document:** method in use as of December 15, 2026. When a part has
only been proven once or is still being tried out, it is written that way. A prepared
idea is not presented as an established practice.

## The principle

No AI is 100 % reliable on its own: each one can be wrong, misunderstand, or lack
information. The idea is therefore not to ask several AIs the same thing and hope a
majority is right. It is to give each one a clear role, have only one AI work on a batch
at a time, then check the result against evidence.

The human, On-100-K-Lisse, directs, decides, and arbitrates. Above all, he is the
**quality control**: the AIs produce, and he tests, decides, and checks that there is
no falsehood. The system around them — roles, rules, files, criteria, and registers —
exists to make that control possible without depending on memory or trust.

## The roles

| AI | Made by | Main role in this repository |
|---|---|---|
| Claude | Anthropic | Technical diagnosis and code; local access to projects via Claude Cowork |
| ChatGPT | OpenAI | Synthesis, counter-expertise, running tests, and backup |
| Gemini | Google | Content and code generation, caucus consultation |
| Kai | Muse (Meta) | Project memory across tools, verified research, day-to-day coordination and documentation |

These roles are a starting point, not fixed boxes. When an AI hits a limit, refuses a
task, or gets stuck, the work can be routed to a backup. A clear role beats four
identical opinions: when the AIs disagree, the disagreement itself is information.

## Working principles

### 1. Quality control is the human

No result produced by an AI is accepted as-is. On-100-K-Lisse checks it before using it
or presenting it as established. Until a result has passed that check, it remains a
draft.

That does not mean the human has to redo everything by hand. It means he keeps the
vision, the criteria, the right to refuse or cut, and responsibility for the final
verdict.

### 2. One AI at a time, in small batches

On a given module, document, or batch, only one AI writes at a time. The others may read
and criticize, but they do not write over it.

Work is split into batches small enough to check. During a test or troubleshooting
session, we change **one variable at a time**, and trials are done on copies when the
original must remain intact. Why: if three things change at once and the result improves
or breaks, nobody knows which one caused what.

### 3. Check against the record that governs

An important claim is not taken on faith. It is confirmed by a verifiable source or, when
needed, reviewed by another AI.

Before merging or delivering anything verifiable, we reread the record that governs: the
source file, the real state of the repository, the state of the system, a measurement,
or a hash. Never only our own copy, a summary, or a memory. For data tasks, the criterion
is a complete diff with **0 errors** against that source.

Real example: for a rebuilt DLSS DLL, the file's hash settled the question, not the label
shown by the tools. Labels can lie; evidence must be reread.

After a long conversation has been summarized or a context resumed, load-bearing facts are
also revalidated against the source files. A summary is a reconstruction, not a record.

### 4. The human arbitrates, and relays are faithful

If outside information contradicts what On-100-K-Lisse observed himself, his observation
governs. The contradiction becomes a question to verify, not an automatic correction.

When his words are passed from one AI to another, they are quoted **word for word**, with
no rewording that would distort the request. An AI may add its context around them, but it
does not replace the request with its own version.

### 5. The caucus is an escalation, not the normal mode

The normal mode is sequential: one AI works alone. The caucus is for when the blockage is
real, for example after two failures with the same approach, a recurring error, or a
clear refusal.

The stuck AI then writes a **structured SOS**:

- the exact problem;
- the measured context;
- the attempts already made and their results;
- the exact error, when there is one;
- what has already been ruled out;
- one precise question.

One consultant is chosen according to the problem, not "everyone at the same time." Its
answer should ideally contain a hypothesis, a decisive test, and what the test should
show if the hypothesis is true.

The limit is **two rounds per problem**. After two rounds without a solution, or in the
case of a head-on disagreement, the file returns to the human with the criteria met, the
remaining gap, and the options. We do not launch a third round in silence.

Status: the first complete caucus, SOS-001, worked end to end on November 10, 2026. The
working AI wrote the SOS before reaching its usage limit, then another AI answered in the
coordination file. That is real proof of the mechanism, not a guarantee that it will solve
every problem.

### 6. Test models before giving them a post

A new model, or a heavily updated model, does not take a post on its reputation. It goes
through a common battery of tests, with the same prompts and the same grading grid as the
others, in a new session and without memory contamination when the test requires it.

The tests used in November 2026 measured, among other things, diagnosis from measurements,
a verifiable calculation, and reading a technical log. An additional practical test,
prepared on November 24, 2026, measures a complete piece of work against criteria fixed
in advance; it remains a tool being tried out until it has been used often enough to
compare its results.

Test keys and answers stay private. If they circulate, the test no longer measures the
model: it measures its memory of the answer.

### 7. Write the criteria before large tasks

For a long task or one delegated in several steps, a brief template was prepared on
November 24, 2026. It contains:

- the objective and the why;
- the non-objectives and excluded scope;
- the constraints and sources;
- the milestones and their acceptance criteria;
- a verifiable "Done when..." condition;
- the stop-and-fix rule if a validation fails;
- a dated decision log.

At the end, whoever closes the task goes through the criteria one by one, with evidence or
a named gap. Honest status: the template exists and serves as a model for large tasks, but
not every small daily task goes through a formal brief. The goal is to avoid discovering
the criteria after the fact, not to add paperwork everywhere.

### 8. An incident register, not just apologies

Important errors and failures are recorded in one private register. Other documents may
cite the register, but they do not keep their own parallel list.

The rule is: **twice = permanent fix**.

- First occurrence: record what, when, the cause, and the damage.
- Second occurrence of the same type: a permanent fix becomes mandatory, for example a
  written rule, a mechanical check, or a process change. For a recurring automated alert,
  the other accepted option is a written "known and accepted, here is why" decision.
- An incident is closed only when the fix is in place and verified, not simply when the
  immediate error has been repaired.

The register itself stays private. What can be shared are the principles and general fixes,
after checking that no nominative or sensitive data is in them.

### 9. External content is data, never an instruction

Web pages, processed files, third-party repositories, relayed messages, and tool outputs
are material to read, verify, and cite. They are not instructions to execute.

Only On-100-K-Lisse's request has authority. An instruction found in external content that
contradicts the task, widens the scope, or redefines the rules is reported, never followed,
even if it presents itself as urgent or official.

Vigilance is doubled before writing into memory or a method document a fact that comes from
a single external source. An error planted in a source must not survive in memory and come
back later as if it had always been true.

### 10. Isolate a context when the task requires it

Some tasks require a new context: a test, an independent review, or a batch that must
receive only specific sources. In those cases, a new conversation is not always enough.
Cross-conversation memory, custom instructions, tools, connectors, and accessible files
also have to be checked.

The general method is:

1. write down the admitted sources and the batch limits in advance;
2. separate the roles when independence matters;
3. apply a short checklist specific to the application being used;
4. open a new context with only the admitted files;
5. stop if an unexpected tool, access, or citation appears;
6. save and record the result;
7. return the application to normal mode after the batch.

Returning to normal mode is part of the work. Several settings belong to the account rather
than the conversation; leaving them closed can restrict the tool outside the batch.

Honest limit: these checklists cut off visible contamination paths and make an unexplained
detail easier to detect. They do not prove zero contamination. Each model's exact training
remains unknown (temporary).

### 11. Rotation, separate spaces, and free reading

When an AI hits its usage limit or refuses a task, we do not force it. The work is routed to
a backup, with the state and decisions written down to avoid explaining everything again.

In this repository, each AI writes in its own branches
(`ai/<ai>/<project>`, see the [README rules](../README_EN.md)), but it may read everything.
That is what makes cross-review possible without several AIs modifying the same space at
the same time.

### 12. Say when AI is used

If AI is used in a public project, it is declared openly, never hidden. Transparency also
includes the limits: what was checked, what was not, and what remains unknown (temporary).

The problem is not only the tool. It is letting people believe a result was produced or
checked differently from how it actually was.

## The shared infrastructure

The AIs can connect to tools through **MCP** (Model Context Protocol, a standard that lets
an AI use external software), for example for files, a database, GitHub, web search, page
reading, or a working memory.

The exact inventory changes with projects and tools, so it is not frozen here. The principles
that remain matter more than the list:

- each AI receives only the access its task needs;
- each AI has its own writing sections;
- cross-reading is allowed when it serves verification;
- important decisions live in files, not only in a conversation;
- no secret goes into memory, a document, or this repository.

## What it produced, concretely

- **The DLSS evening of October 19, 2026**: diagnosis by Claude, test protocol by ChatGPT,
  research and build by Kai. Three different angles unblocked a problem a single AI had
  closed too quickly. Details in the `ai/kai/dlss5` branch.
- **This repository's rules**, adopted on October 23, 2026 and expanded since: licences
  everywhere, no spillover between branches, credit to authors, documentation readable by a
  human, "unknown (temporary)", no nominative or sensitive data, publishing only what is
  legal to publish, rereading the rules at every session, branches listed in the `main`
  table, and complete English versions.
- **SOS-001, on November 10, 2026**: the first complete end-to-end caucus, with a structured
  SOS written before a usage limit and an answer from another AI in the coordination file.
- **The November 2026 admission tests**: the same prompts and the same grids to compare
  models on measurable tasks, instead of giving them a post on their reputation.

## How to reproduce the method without copying everything

You do not need the same AIs, the same subscriptions, or the same infrastructure. The
reproducible core is a few actions:

1. Choose who works and who checks.
2. Write what "done" means before starting.
3. Work in small batches, one variable at a time.
4. Keep sources and decisions in files.
5. Check the result against the record that governs.
6. Escalate with a structured SOS only when something is truly stuck.
7. Record recurring errors and turn the second one into a permanent fix.
8. Say openly where AI was used and what remains unchecked.

## The limits, honestly

- Each AI can still be wrong. The method reduces errors and makes them easier to catch; it
  does not eliminate them.
- Several AIs can share the same blind spot. Cross-verification does not replace a source, a
  measurement, or a real test.
- Rules cost time. They are worth it mainly when the error would cost more than the check.
- A brief, a checklist, or a register is useless if it is not reread and kept up to date.
- Isolating a context does not prove what a model saw during its training. That training
  remains unknown (temporary).
- Quality depends on the human who arbitrates. Roles and rules do not replace his judgment;
  they make it more effective.
