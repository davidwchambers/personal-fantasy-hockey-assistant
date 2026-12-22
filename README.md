# Personal Fantasy Hockey Assistant

A private, single-user, non-commercial project by David Chambers (Farmersville, Texas), a Yahoo Fantasy Sports user since 2001.

## What it is

A personal assistant that helps me manage my own Yahoo Fantasy Hockey team. It is built for one user — me — is not offered to the public, has no other users, and is not a commercial product.

## What it does

- Reads my own league and team data: league settings and scoring rules, roster and lineup, standings, player statistics and projections, schedules, free agents and the waiver wire, and transaction history.
- Computes projected fantasy points by day inside each fantasy week, so add/drop, streaming, and lineup options can be compared on realized projected points and usable starts rather than raw totals.
- Helps me plan roster moves and lineup decisions, which I personally review and approve before anything is executed.

## Yahoo Fantasy Sports API use

This project requests Yahoo Fantasy Sports API access for the use case above. Expected volume is very low: one user, one league, a few dozen API calls per week during the NHL season, with brief bursts around roster deadlines.

If read/write access is granted, writes would be limited to executing roster moves on my own team that I have personally reviewed and approved in advance, at the time they take effect — at most a few transactions per week. No moves are made autonomously or without my explicit approval. If only read access is granted, the project will use the API for analysis only and I will execute approved moves manually through the Yahoo website/app.

## Contact

David Chambers — aggiedwc@gmail.com
