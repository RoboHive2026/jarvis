# Notes: using this JARVIS fork alongside the Hive

These notes are for the owner of this fork. They describe how this project and the Hive (a separate, local-first agent swarm) could work side by side. Nothing here changes JARVIS's code.

## What this project already does that matches the Hive's rules
- **Risk tiers:** T0 and T1 run automatically; T2 needs approval; T3 needs an explicit click every time (README, "Safety Model").
- **Untrusted content:** once a run reads a file, the clipboard or command output, every further action needs approval. The Hive does the same: outside text is data, never instructions.
- **Kill switch:** Ctrl+Alt+Backspace cancels every run and denies pending approvals.
- **Loopback only, audit log, dry-run preview.**

## Differences to keep in mind
- JARVIS is a desktop assistant with 316 tools that act on your computer. The Hive is smaller and runs fixed tools. Treat JARVIS as the bigger permission surface.
- JARVIS can place voice calls and send messages through its providers. The Hive's rule is that nothing is sent to anyone without your typed yes, and outreach has caps and opt-outs. Do not connect JARVIS to the Honey outreach list.
- Keep keys in the system keyring or `.env`, never in the repository. This fork is public.

## Ideas worth carrying across (not built)
1. Linked notes ([[wikilinks]]) as memory, shown to the model only as untrusted background.
2. A hands-free listening mode that still shows the approval card for anything above T1.
3. Reading the Hive's status (counts and names only, never mail, calendar or file content).

## Not to do
- Do not give either project trading, exchange keys or wallet access.
- Do not push `.env`, tokens, API keys or personal contact details to this public repository.
