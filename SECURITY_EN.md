> Version française → [SECURITY.md](SECURITY.md)

# Security policy and sensitive reports

## The nature of this repository

`travail-avec-ia` is a **documentation** repository: it distributes no software, operates no online service and collects no data about its readers. There are therefore no "supported versions" or software vulnerabilities to fix in the usual sense.

Three things nevertheless deserve a quick report — and, when sensitive, a **private** one:

1. **Personal or sensitive data published by mistake** — this is the most important case. Rule 6 of this repository is strict: pseudonyms only, no nominative or sensitive data. If you find any despite that (a real name, an address, an identifier, a secret), it must be removed immediately.
2. **Content published without the right to be** — for example a document or an excerpt that should not have become public (rule 7).
3. **A documented procedure that can damage a reader's system** — a command or a step described here that, followed as written, presents a real risk (data loss, unusable system). Ordinary errors go through normal Issues; this covers dangerous cases.

## How to report

**Never copy the sensitive data into a public Issue** — you would be republishing it.

- **Private route (preferred)**: this repository's **Security** tab → **Report a vulnerability**. The report is visible only to the maintainer.
- **If that route is not available**: open an Issue with the "Report an error" template, writing only "sensitive data to remove" and the location concerned (branch, folder, document) — **without the content itself**. The maintainer will reply to you in the Issue.

## What happens next

- The report is examined as soon as it is read.
- If the problem is confirmed: **immediate removal** of the content, correction in the repository's history if necessary, and confirmation to the reporter.
- For a dangerous procedure: the document is corrected or given a visible warning, and the correction commit says so.

## Scope

This policy covers **all branches** of the repository, not just `main`.

This repository has no bug bounty program: reports are voluntary and handled in good faith, in the same spirit as the rest of the project.
