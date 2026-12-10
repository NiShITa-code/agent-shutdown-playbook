# Agent shutdown playbook

A playbook for shutting down AI agents and checking that the shutdown worked.

Nishita Jain · Mentors: Sam Boger, Ze Shen Chin  
Singapore AI Safety Fellowship · Research Manager: Jonathan Ng

**Status: working draft (version 16, 10 December 2026).** Some methods are still incomplete.

## Read it

[Agent-shutdown-playbook.pdf](Agent-shutdown-playbook.pdf) (79 pages)

## What it covers

The playbook brings together existing ways to stop an AI agent. For each one it says what the method does, who can use it, how to do it, what to watch for and how to verify that it worked.

It looks at nine places where a shutdown method can act:

1. Ask the model to stop
2. Model serving system
3. Agent software
4. Operating system
5. Compute platform
6. Hardware
7. Identity and access
8. Network
9. Services the agent acts on

It also covers what to prepare before an incident, what to do when one occurs, and what remains to be done after shutdown.

## Files

| File | What it is |
|---|---|
| `Agent-shutdown-playbook.pdf` | The playbook |
| `main.tex`, `sections/`, `figures/` | The LaTeX source, one file per section |

To build the PDF, run pdfLaTeX on `main.tex` three times, or upload the folder to Overleaf.

## Feedback

Corrections and comments are welcome: please open an issue.
