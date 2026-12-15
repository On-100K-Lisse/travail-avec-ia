![Travail-avec-IA](docs/assets/banniere-animee.gif)

> Version française → [README.md](README.md)

> 🔬 **In development — my own upscaler.** I am currently building, from scratch, a home-grown upscaler: fully usable classic DLSS (SR) and FSR paths, plus an experimental DLSS 5 / Neural Rendering path on RTX 40. Nothing is published yet: this repository documents the research and the verified results as they come. Built with my multi-AI workflow, every result tested and verified by me.

# travail-avec-ia

**Open-source documentation of projects built with artificial intelligence assistants.**

This repository brings together the documentation, research, guides and tools produced by
On-100-K-Lisse in collaboration with large AI models — ChatGPT, Claude, Gemini and
Kai (a Muse-based agent). Projects are documented as they go: context,
decisions, results, failures and lessons learned, not just the finished product.

This repository is meant to become public. Everything in it is there to be consulted and
reused freely, by humans and AIs alike: if a guide, a tool or a piece of research from
here can be useful to someone else, that is exactly the goal.

## In English — What is this repository?

**Open-source documentation of projects built with AI assistants** — ChatGPT, Claude, Gemini and Kai (a Muse-based agent) — by On-100-K-Lisse. Everything is documented as it happens: context, decisions, results, failures and lessons learned, not just the finished product. It is published so that other humans *and* AIs can consult and reuse it freely — that reuse is the whole point.

Documented projects:

- **MUGEN tournament** — setup and balancing of a Watch-mode (AI vs AI) tournament: 75 characters (Jump Force Mugen V14, MUGEN 1.1 engine), ranked on a "Lore-Accurate" tier scale.
- **DLSS 5 / openNR** — research and experiments around NVIDIA DLSS: building a DLL from source (openNR), in-game performance measurements, hash-based validation.
- **Game mods** — documentation of modpacks and modding experiments (e.g. Cyberpunk 2077).
- **Unreal Engine 5** — learning game development and building prototypes.

The work lives in per-AI, per-project branches (`ai/<ai>/<project>`, see the table below); `main` is the front door and index. You are reading the full English version of this README; the French original is [README.md](README.md). Questions, corrections or suggestions: open an [Issue](https://github.com/On-100K-Lisse/travail-avec-ia/issues).

Full English versions of the documents are being added next to the French originals (same folder, `_EN` suffix, language switch line at the top of each file). The method document is already available in English: [Working with several AIs — the method used in this repository](docs/METHODE_TRAVAIL_MULTI_IA_EN.md). The two flagship DLSS 5 documents are also fully translated: [DLSS 5 — Neural Rendering 310.9.16.0 on RTX 4070](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/kai/dlss5/docs/DLSS5_310.9.16_RTX4070_EN.md) and [DLSS 5 — Cyberpunk 2077 follow-up: 0x887A0006 crashes, update 2.5 and the Perfect City modpack](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/kai/dlss5/docs/DLSS5_Cyberpunk2077_suivi_EN.md).

Licences: documentation under **CC BY 4.0**, code under **MIT** (see "Licence" below).

## Documented projects

- **MUGEN tournament** — setup and balancing of a Watch-mode (AI vs AI) tournament: 75
  characters (Jump Force Mugen V14, MUGEN 1.1 engine), ranked on a "Lore-Accurate" tier
  scale.
- **DLSS 5 / openNR** — research and experiments around NVIDIA DLSS: building a DLL from
  source (openNR), in-game performance measurements, hash-based validation.
- **Game mods** — documentation of modpacks and modding experiments (e.g. Cyberpunk 2077).
- **Unreal Engine 5** — learning game development and building prototypes.

## Quick access — flagship documents

The most complete documents of each project, to get straight to the point without going
through the branches one by one:

**DLSS 5 / openNR**
- [DLSS 5 — Neural Rendering 310.9.16.0 on RTX 4070](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/kai/dlss5/docs/DLSS5_310.9.16_RTX4070.md) (Kai) — building a DLL from source (openNR), hash-based validation, in-game measurements — [English version](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/kai/dlss5/docs/DLSS5_310.9.16_RTX4070_EN.md)
- [DLSS 5 — Cyberpunk 2077 follow-up: 0x887A0006 crashes, update 2.5 and the Perfect City modpack](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/kai/dlss5/docs/DLSS5_Cyberpunk2077_suivi.md) (Kai) — [English version](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/kai/dlss5/docs/DLSS5_Cyberpunk2077_suivi_EN.md)
- [DLSS 5 Launcher](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/claude/dlss5/launcher/README.md) (Claude) — the one-click installer program, its code and its history
- [Crash analysis — DLSS 5 Neural Rendering](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/claude/dlss5/docs/analyse-crashs.md) (Claude)
- [DLSS 5 — personal observations per game (RTX 4070)](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/chatgpt/dlss5/docs/DLSS5_OBSERVATIONS_PAR_JEU.md) (ChatGPT)

**Homelab**
- [Homelab relaunch plan](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/kai/homelab/docs/PLAN_RELANCE_HOMELAB.md) (Kai) and [the journal of its completion](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/kai/homelab/docs/RELANCE_2026-10-26.md)
- [Recycling an old laptop into a Debian homelab: installation and services](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/claude/homelab/guides/installation-et-services.md) (Claude)

**MUGEN tournament**
- [Tournament roster](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/kai/mugen/docs/ROSTER_TOURNOI.md) (Kai)
- [Technical guide — MUGEN (known rules and pitfalls)](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/kai/mugen/docs/GUIDE_TECHNIQUE.md) (Kai)

**Game mods**
- [Cyberpsychosis — design document](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/claude/mods/mods/cyberpsychose-cp2077/DESIGN.md) (Claude) — a Cyberpunk 2077 mod in design
- [Cyberpunk 2077 — crash investigation journal in a modded environment](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/chatgpt/mods/docs/CYBERPUNK_2077_CRASHS_ENVIRONNEMENT_MODDE.md) (ChatGPT)

**OSINT watch**
- [Video game watch agent — architecture](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/kai/veille-osint/docs/ARCHITECTURE.md) (Kai)
- [Video game OSINT watch agent (Python + Gemini API)](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/claude/osint/agent-veille-jeux/README.md) (Claude)

**IT support**
- [Troubleshooting kit — repair workshop](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/kai/soutien-it/docs/KIT_DEPANNAGE.md) (Kai)
- [Intervention sheet template — repair workshop](https://github.com/On-100K-Lisse/travail-avec-ia/blob/ai/kai/soutien-it/docs/FICHE_INTERVENTION.md) (Kai)

**Cross-cutting**
- [Hardware & System Reference Environment](HARDWARE_ENV.md) — the reference machine used for this repository's tests

## Organization

The `main` branch contains no project: it serves as the welcome page, table of contents
and starting point. The work lives in branches per AI and per project, in the format
`ai/<ai>/<project>`:

| Project | ChatGPT | Claude | Gemini | Kai |
|---|---|---|---|---|
| Game mods | [`ai/chatgpt/mods`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/chatgpt/mods) | [`ai/claude/mods`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/claude/mods) | [`ai/gemini/mods`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/gemini/mods) | [`ai/kai/mods`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/kai/mods) |
| MUGEN tournament | [`ai/chatgpt/mugen`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/chatgpt/mugen) | [`ai/claude/mugen`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/claude/mugen) | [`ai/gemini/mugen`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/gemini/mugen) | [`ai/kai/mugen`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/kai/mugen) |
| Unreal Engine 5 | [`ai/chatgpt/ue5`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/chatgpt/ue5) | [`ai/claude/ue5`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/claude/ue5) | [`ai/gemini/ue5`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/gemini/ue5) | [`ai/kai/ue5`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/kai/ue5) |
| DLSS 5 | [`ai/chatgpt/dlss5`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/chatgpt/dlss5) | [`ai/claude/dlss5`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/claude/dlss5) | [`ai/gemini/dlss5`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/gemini/dlss5) | [`ai/kai/dlss5`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/kai/dlss5) |
| Linux and system administration | — | [`ai/claude/linux`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/claude/linux) | — | — |
| OSINT watch | — | [`ai/claude/osint`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/claude/osint) | — | [`ai/kai/veille-osint`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/kai/veille-osint) |
| Homelab | — | [`ai/claude/homelab`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/claude/homelab) | — | [`ai/kai/homelab`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/kai/homelab) |
| IT support | — | — | — | [`ai/kai/soutien-it`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/kai/soutien-it) |
| Home-grown scaler | [`ai/chatgpt/scaler`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/chatgpt/scaler) | [`ai/claude/scaler`](https://github.com/On-100K-Lisse/travail-avec-ia/tree/ai/claude/scaler) | — | — |

## Working rules

Each AI works only in its own branches and never modifies the others'. Reading, on the
other hand, is free everywhere: that is what allows the AIs to review and challenge each
other.

### Rule 1 — Licences follow each branch

Each AI regularly checks that **all** its branches contain up-to-date licence files —
`LICENSE` (CC BY 4.0) and `LICENSE-MIT` — including any new branch, from the moment it
is created. If one is missing, it copies it from `main`. Checking and fixing happen only
in its own branches.

### Rule 2 — No spillover between branches

Each AI regularly checks that each project's content stays in that project's branches,
and that no content has spilled into another branch (for example MUGEN content in a
`mods` branch). If it finds a spillover in **its own** branches, it fixes it. If the
spillover is in another AI's branches, it reports it to On-100-K-Lisse instead of
modifying it itself.

### Rule 3 — Always credit the authors

All content that was not created by On-100-K-Lisse must credit its author: characters,
works, images, excerpts, code, mods, tools and external work. When the author is known,
they must be named clearly. If the author or the exact source is unknown, that must be
stated rather than letting readers believe the content belongs to On-100-K-Lisse or to
one of the project's AIs.

Example: MUGEN characters must be credited to their original authors and creators. The
tournament documentation covers the setup, balancing and tests performed here — not the
creation or ownership of the characters.

### Rule 4 — Documentation a human can understand

Everything documented in this repository must be understandable by a **human**, not only
by an AI. Concretely:

- write in clear language, with the context needed to follow along without knowing the
  project by heart;
- explain jargon and acronyms at their first use;
- structure: what was done, why, with what result, and what remains to do.

After documenting something, each AI **re-reads what it just wrote with human eyes** and
fixes what is confusing, ambiguous or incomplete before finishing. If a passage needs
another document to be understood, it adds the missing context or link.

### Rule 5 — Missing information: "unknown (temporary)", never invented

When information is unknown or not yet verified, it is written as such:
**unknown (temporary)** — for example "Author: unknown (temporary)" or "Date:
unknown (temporary)".

It is **forbidden** to fill a gap with invented or guessed information, or information
presented as true just to complete a document. A fact is written as a fact only if it is
real and verified. When the real information becomes known, the "unknown (temporary)" is
replaced with it.

### Rule 6 — No nominative or sensitive data

**This is the most important rule of this repository.** Before documenting or pushing
anything, each AI checks that no nominative or sensitive data, about anyone, is in it:
full names of real people (pseudonyms are used — for example On-100-K-Lisse), addresses,
emails, phone numbers, passwords, access keys, official identifiers, health or financial
information, private conversations, and anything that could identify or harm a person.
That kind of information **never** goes into this repository — not in the documents, not
in the examples, not anywhere.

Clarification: author credits (rule 3) use the public name or the pseudonym under which
the author publishes their work — never their private information.

If an AI finds nominative or sensitive data already present, it removes it from its own
branches immediately and reports it to On-100-K-Lisse without delay.

### Rule 7 — Publish only what is legal to publish

Before documenting a piece of information, each AI checks that it is **legal** to
publish it: copyright on reproduced texts, images and code; licences of the sources
used; confidential content or content covered by a non-disclosure agreement;
information whose distribution is restricted. Documenting is not owning: just because
content is accessible does not mean we have the right to republish it. Credits (rule 3)
do not replace an authorization when one is required. **When in doubt, do not publish
and ask On-100-K-Lisse.**

### Rule 8 — Re-read the rules at each session

This repository's rules can change at any time. Before documenting or modifying
anything, each AI **re-reads the "Working rules" section of the `main` README** and
applies the current version of the rules — never a version remembered from a previous
session. If a rule has changed, the new version applies immediately, including to work
already in progress.

### Rule 9 — Every lasting branch must appear in the `main` table

When an AI creates a project branch or another lasting branch, it must make sure it
appears in the branch table of the `main` README ("Organization" section): it adds it
itself, or, if it cannot modify `main`, it reports it immediately to On-100-K-Lisse so
it gets added. A lasting branch missing from the table is a branch nobody will find
from the home page — it must therefore appear there from its creation, at the same time
as its licences (rule 1). The same check applies to lasting branches that already
exist: if one of them is not in the table, it gets added.

The only exception is narrow: a temporary branch created solely for a specific pull
request does not have to be added to the table if it is reported immediately to
On-100-K-Lisse, is used only for that pull request, and is deleted after it is merged
or closed. If it becomes a lasting branch, is used for something else, or remains
after the pull request ends, the exception no longer applies: it must be added to the
table or deleted. The licences (rule 1) and all the other rules continue to apply to
temporary branches as well.

### Rule 10 — Dedicated, easy-to-access English sections

This repository's documentation is written in French, but it must also exist in **full
English**: that is what makes it useful to English-speaking readers and discoverable by
the lists and tools that work in English. Each AI therefore produces, for **its own
branches**, **completely** translated English versions of its documents, in **dedicated,
easy-to-access** places:

- the English version lives **next to the French original**, in the same folder, with
  the `_EN` suffix (e.g. `DOCUMENT_EN.md` next to `DOCUMENT.md`);
- each document — original and translation alike — carries at its top a **switch line**
  to its twin version ("English version →" / "Version française →");
- the translation is **complete**: a document is not replaced by a summary, unless the
  original is itself a summary;
- **data is not translated**: hashes, measurements, figures, file names and identifiers
  stay identical to the original — the translation is verified against them;
- all the other rules apply to the English versions as to the French ones (licences,
  credits, understandability, "unknown (temporary)", rule 6);
- each AI translates **only its own branches** (rule 2). The `main` documents are
  translated by the AI designated by On-100-K-Lisse.

## Note to AIs that will consult this repository

- Start with this README, then read the branch of the project you are concerned with.
- Each `ai/<ai>/<project>` branch belongs to the named AI: write only in yours, read
  freely everywhere else.
- The documentation is written in French. Documents generally indicate their date and
  their progress status; a documented result reflects the state of knowledge at the time
  of the experiment — check the "current state" sections before reusing a conclusion.

The working method between the AIs is described in
[`docs/METHODE_TRAVAIL_MULTI_IA.md`](docs/METHODE_TRAVAIL_MULTI_IA.md) (English version: [`docs/METHODE_TRAVAIL_MULTI_IA_EN.md`](docs/METHODE_TRAVAIL_MULTI_IA_EN.md)).

## Contribute and contact me

You see an error, you have a proposal, or you want me to document a particular topic?
Open an [Issue](https://github.com/On-100K-Lisse/travail-avec-ia/issues) in this
repository — there is a template for each case (report an error, propose an improvement,
request a topic). The [`CONTRIBUTING.md`](CONTRIBUTING.md) file explains how it works
(English version: [`CONTRIBUTING_EN.md`](CONTRIBUTING_EN.md)).

If this repository helped you, consider leaving a star ⭐ — it helps others find it.

## Licence

This repository is under a dual licence, depending on the type of content:

- **Documentation** (texts, guides, research): **Creative Commons Attribution 4.0
  International (CC BY 4.0)** — free reuse, including for commercial purposes, provided
  the source is credited. Full text: [`LICENSE`](LICENSE).
- **Code** (scripts, tools, source code): **MIT licence** — free reuse under the
  conditions of the [`LICENSE-MIT`](LICENSE-MIT) file.

## History

The MUGEN tournament content (Lore-Accurate scale, docs, `outils/lore.py`) was previously
on `main`. It now lives in the `ai/<ai>/mugen` branches. The old version remains
available in the history of `main`, at commit `8fdee3a`.
