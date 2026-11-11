# agent-stationbill

A team of AI agents in which every agent has a station: what it can
see, what it can do, and what it answers for. The name comes from a
ship's station bill, the posted list that tells every sailor where to
stand and what to do.

**Status:** early. The repository is private while the design is
worked out, and the role cards are drafts.

## Why divide the team

Each agent gets only the information, tools, permissions, memory and
authority its role needs. When something goes wrong, such as a failed
handoff, stale memory, a revoked permission or a lost connection, there
is one specific place where it happened, and one agent to look at.

## The roles

| Role | In one line | Card |
| --- | --- | --- |
| Commander | Knows the mission constraints and alone issues decisions | [COMMANDER](cards/COMMANDER.md) |
| Liaison | Works with the human operator and hands work to the commander | [LIAISON](cards/LIAISON.md) |
| Work lane | A general worker that takes the piece of work assigned to it | [LANE](cards/LANE.md) |
| Forecaster | Reads observations and forecasts future environmental events | [FORECASTER](cards/FORECASTER.md) |
| Auditor | Checks that every agent stays inside its role; one agent, or an odd number so a vote cannot tie | [AUDITOR](cards/AUDITOR.md) |

Every role is filled at least once. A team can have several agents in
one role, and one role can be given to a group of agents. The
[card system](cards/README.md) explains how a card is laid out.

## Where it comes from

The design grows out of a working setup: one coordinating session,
several worker sessions running in parallel, and one session the human
talks to. Each is a separate Claude Code session, opened, typed into
and cleared by a small driver script. The commander, lane and liaison
cards start from those three; the forecaster and the auditor are new.
