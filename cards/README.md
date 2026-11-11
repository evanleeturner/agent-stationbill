# The card system

One card per role. A card says what an agent in that role can see, what
it can do, what it must never do, who it takes work from and hands work
to, what it remembers, and where it can fail. An agent reads its own
card when it starts, and the auditor checks every agent against its
card.

## The team, as designed

> Each team will comprise multiple agents separated by what each can
> see and do. Every role is filled at least once, a team can have
> several agents in the same role, and a single role can be given to a
> group of agents. Forecasters read observations and forecast future
> environmental events. Work lane agents are the general workers, each
> taking the piece of work assigned to it, which varies with the task.
> The commander knows the mission constraints, holds the only authority
> to issue a decision, delegates questions to the other agents, and
> delegates planning work to the work lane agents. Additionally, the
> liaison is the collaborative agent that works directly with the human
> operator, reports to the commander, and hands work directly to the
> commander. Finally, the auditor, a single agent or an odd number of
> agents so that a vote among them cannot tie, acts as the check and
> balance on all agents, ensuring that each operates within its defined
> role and within the bounds of its responsibilities. Because
> information, tools, permissions, memory, and authority are divided, a
> failed handoff, stale memory, a revoked permission, or a loss of
> communication has a specific place to occur.

## How a card is laid out

| Section | Holds |
| --- | --- |
| Role | The design's own sentence for the role, word for word |
| Today's counterpart | The session in the working setup this role starts from, or none |
| Sees | The information the role can read |
| Does | The actions and tools the role may use |
| Never | The bounds the auditor holds it to |
| Takes work from, hands work to | The role's handoffs |
| Remembers | What it carries from one session to the next |
| Where it fails | The specific place each kind of failure lands |
| Differences to work through | Where the design departs from today's counterpart |

## The cards

| Card | State |
| --- | --- |
| [COMMANDER](COMMANDER.md) | Drafted from today's coordinating session |
| [LANE](LANE.md) | Drafted from today's worker sessions |
| [LIAISON](LIAISON.md) | Drafted from today's operator session |
| [FORECASTER](FORECASTER.md) | Role named; everything else to be written |
| [AUDITOR](AUDITOR.md) | Role named; everything else to be written |

A drafted card describes how today's counterpart works. Where the
design asks for something different, the card lists it under
"Differences to work through" and leaves the change to the operator.
