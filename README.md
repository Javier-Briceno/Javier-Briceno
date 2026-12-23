# Javier Briceño Ticona

Computer science student at the University of Siegen.
I build Python tools that read documents and work with email. I also work on
recommender systems.

## Projects

- **[mail-mcp](https://github.com/Javier-Briceno/mail-mcp)**: lets an AI
  assistant search and read my Gmail and IMAP mailboxes and write drafts,
  including replies in an existing conversation. It cannot send emails. Tested
  in CI on Windows and Linux.
- **[watch-video](https://github.com/Javier-Briceno/watch-video)**: lets
  Claude Code and Codex watch a local video through timestamped frames and an
  optional transcript. Tested in CI on Windows, macOS and Linux.
- **[SEACE Monitor](https://github.com/Javier-Briceno/seace-monitor)**: finds
  public works tenders in Peru and reads their documents to list what a
  company needs to apply, such as staff and experience. It is written in
  Python and uses PostgreSQL. In a check of 146 tenders, about 1 in 100
  extracted values was wrong. The code is private. The page shows a real
  tender and what was read from it.
- **[SQL Learning Platform](https://github.com/Javier-Briceno/SQL-Learning-Platform)**:
  a university team project for practising SQL, with Angular, NestJS and
  PostgreSQL. I built part of the login and the parts where a language model
  writes exercises and evaluates answers. After the course I added access
  checks to the backend and tests for them.
- **[quote-checked-extraction](https://github.com/Javier-Briceno/quote-checked-extraction)**:
  collects facts from an organisation's website with a language model. The
  model has to quote the words behind each value, and the program rejects the
  value if those words are not on the page.

## Research and open source

- **[Can AI Run Its Own Experiments?](https://github.com/dylanfandio/AutoRecLab/releases/tag/study-v1.0.0)**
  Preprint, 2026, with two fellow students. We tested whether an AI agent can
  run a recommender-system experiment on its own. It completed none of its 10
  final runs. The version I built for comparison did finish. I also ran the
  experiments and wrote the audit scripts.
- **[RecBole, pull request #2233](https://github.com/RUCAIBox/RecBole/pull/2233)**
  (open): reduces the GPU memory needed for one loss computation from 724 to
  56 MiB, measured with 40,000 items.

I use Claude Code and Codex to write code in these projects.
