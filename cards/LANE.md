# LANE

**Role:** "Work lane agents are the general workers, each taking the
piece of work assigned to it, which varies with the task."

**Today's counterpart:** the worker sessions, lettered A, B and C, each
building one job at a time.

## Sees

- Its own job file.
- The files the job names, and any file it adds.
- Its own last handoff.

## Does

- Builds in its own working copy, on its own branch.
- Commits one change per row of the job, with plain-words messages.
- Runs the project's checks locally, and shows each new test failing
  against a planted fault.
- Writes a handoff and asks for its next job.

## Never

- Pushes.
- Edits a shared file; it asks the commander for the change instead.
- Takes work no job file assigned to it.

## Takes work from, hands work to

| From | To |
| --- | --- |
| The commander: a job file | The commander: a handoff file and one message |

## Remembers

Its handoff file. A fresh session reads only its handoff line and the
job file it is sent.

## Where it fails

To be written.

## Differences to work through

- Today lanes build and the coordinating session plans; the design has
  the commander delegate planning work to the lanes.
