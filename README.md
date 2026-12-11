# Producer-Critic Pattern

A workflow pattern for AI agents: separate **production** (one job advances the work) from **review** (an independent job catches errors), so you never "review your own work."

Named after the Actor-Critic architecture in reinforcement learning — the actor generates, the critic evaluates independently.

## The Idea

One producer, one independent reviewer. The reviewer **only finds faults, never advances the work**. This catches errors the producer misses, because production attention ("get it done") and review attention ("find faults") cannot coexist in one role.

Three real cases where self-review missed errors that independent review caught on the first pass:

1. **Patent disclosure** — heading stuck in Word's default blue, arrows drawn as diagonals, figure captions truncated. All missed because there was no independent review.
2. **Paper simulation** — a `coop` branch was copy-pasted from the `ideal` branch, so "co-compensation matches ideal" was trivially true, not a real verification. The reviewer caught it on the first run.
3. **Numbers/citations** — the producer wrote parameters from memory; the reviewer independently re-computed them and verified DOIs against Crossref, catching several wrong values.

## How it works (two independent jobs)

| Role | Job | Cadence | Model |
|---|---|---|---|
| Producer | advance phases, produce output | slow (weekly) | follows main model |
| Reviewer | inspect latest output, find faults, triage | fast (daily) | reasoning-heavy, strong model |

The reviewer job:

- only reads outputs with recent changes; stays silent when nothing is new;
- checks five things: data/formula provenance, derivation rigor, simulation consistency, logical chain, citation authenticity;
- triages P0 (hard errors) / P1 (logic gaps) / P2 (wording), fixes P2 and clear P1 in place, files P0 and uncertain P1 to a decision list;
- never advances the work — that's the producer's job.

## Files

- `SKILL.md` — the full pattern, written for [Hermes Agent](https://hermes-agent.nousresearch.com/docs) but the pattern itself is tool-agnostic.

## License

MIT
