This page explains how the tool turns public ESI data into a Main Bank Ceiling, where each figure comes from, and why some figures are missing. The decision record is [ADR 0001](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/docs/adr/0001-main-bank-ceiling-from-npc-kills.md), and the full research is in [docs/research/bounty-calibration.md](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/docs/research/bounty-calibration.md).

## Why a ceiling and not a balance

Public ESI has no endpoint for ESS bank balances, and it reports no bounty ISK. It reports only `npc_kills` per System for the last hour, from `/universe/system_kills`. The phase of each System's Payout Cycle is not in ESI either.

So the tool reports the most a Main Bank could hold: every bounty paid in the System over the last full Payout Cycle, times the Main Bank share. If the bank paid out or was robbed during that window, it holds less. The true balance lies between zero and the ceiling.

The tool ranks by the ceiling because a Robber looks for potential. Two alternatives were rejected:

- **An expected value of about half the ceiling.** It assumes a random payout phase, it is still wrong for any single System, and it hides how big a bank could be.
- **Both figures side by side.** The expected value is a fixed fraction of the ceiling, so it changes no ranking.

## The model

```
Main Bank Ceiling = (kills in the latest 2 hourly pulls + 0.75 × kills in the 3rd)
                    × ISK per NPC kill for the System's Region
                    × Main Bank share (0.40)

Robber Take       = Main Bank Ceiling × 0.80
```

The Payout Cycle is 2h45m. ESI reports kills per hour, so the window is two full hours plus three quarters of the third. That is where the 0.75 comes from.

A worked example for a System in Vale of the Silent, where one NPC kill is worth 329,761 ISK (October 2026 calibration), with 100 kills in each of the last three pulls:

```
(100 + 100 + 0.75 × 100) × 329,761 × 0.40 = 36.3M ISK Main Bank Ceiling
36.3M × 0.80                              = 29.0M ISK Robber Take
```

## The Bounty Assumptions

Every figure that turns kills into ISK is a Bounty Assumption, held in one file: [`src/domain/bounty-assumptions.ts`](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/src/domain/bounty-assumptions.ts). Each figure carries its source and confidence in a comment.

| Bounty Assumption | Value | Source | Confidence |
|---|---|---|---|
| Payout Cycle | 2h45m | Patch 19.03 (2021-04-13) set the Main Bank autopay to 2h45m. | High |
| Main Bank share | 0.40 of bounties | CCP's Monthly Economic Report (MER): ESS Main Bank autopay is about 0.40 of sov-null `npc_bounties`. | Medium-high |
| Robber Take share | 0.80 of the Main Bank | EVE University wiki ("about four-fifths"). It was 0.70 at launch in 2020. | Medium |
| ISK per NPC kill | Per Region, monthly | Calibrated from the MER. See below. | Medium-high per Region, low for one System-hour |

The tool applies no Dynamic Bounty System (DBS) factor. CCP takes the ESS share after the DBS multiplier, and ISK per NPC kill comes from bounties CCP actually paid. The multiplier is already inside it, so multiplying again would count it twice.

## Monthly calibration from the MER

ISK per NPC kill for a Region is:

```
that Region's MER npc_bounties for the month
÷ that Region's ESI npc_kills for the month, as archived by EVE Ref
```

- CCP publishes the MER early each month. It includes `npc_bounties` per Region.
- [EVE Ref](https://data.everef.net/system-kills/history/) archives every hourly ESI `/universe/system_kills` response. Missing hours are filled with the month's average.
- A Region gets its own figure only when it logged at least 100,000 NPC kills that month, at least 90% of them in sov nullsec. Every other Region uses a pooled fallback: 346,088 ISK per kill for October 2026.
- Dividing by every ESI kill also absorbs NPCs that pay no bounty.

The script [`scripts/calibrate-bounties.mjs`](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/scripts/calibrate-bounties.mjs) does this and rewrites [`src/domain/isk-per-npc-kill.generated.ts`](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/src/domain/isk-per-npc-kill.generated.ts). A container runs it every month and merges the result without a human. See [Running It](Running-It#monthly-calibration).

### Why per Region and not by security

A fit of the same data by true-security band was not monotonic: deeper Systems did not pay more per kill in a steady way. The Region, which carries its site mix, structures, and how hard its DBS is farmed, explains more than depth does. So the tool prices kills per Region.

### What the averages miss

ISK per NPC kill and the Main Bank share are Region-level monthly averages. A single System farmed down to a low DBS multiplier, or sitting at the 200% maximum, can differ from its Region's average. The October 2026 bounty faucet was about 30% above 2025, which is why the figures are recalibrated every month.

## Why there is no Reserve Bank figure

The tool once showed a provisional Reserve Bank estimate. It was cut on 2026-11-19 because it changed no decision:

- A Reserve Security Key pays out on a fixed per-minute curve. The payout does not scale with the balance.
- Reported Reserve Banks hold tens of billions of ISK. A key drains a few billion at most, so the balance is never the limit.
- Robbers choose a reserve heist by key quadrant, travel, and risk, not by balance.
- CCP never published the Reserve share of a bounty, and the MER cannot measure it.

The full reasoning and sources are in [docs/research/reserve-bank.md](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/docs/research/reserve-bank.md#decision-2026-11-19-cut-the-reserve-bank-estimate).

## Which Systems are in scope

Only sov-held nullsec has an ESS. A System is in scope when its true security is 0.0 or lower and the latest daily sovereignty refresh shows an alliance holding it. NPC nullsec, unclaimed nullsec, wormhole space, Pochven, and the Jove Regions are out. A System that loses sovereignty drops out at the next daily refresh. It keeps its stored history, so if it is retaken within 30 days it comes back with that history.

## Where the data comes from

A single scheduled poller on the server is the only code that calls ESI. Browsers call only this site's API.

| Data | ESI endpoint | Refresh |
|---|---|---|
| NPC kills per System, last hour | `/universe/system_kills` | Hourly, when ESI's cache expires |
| Regions, Constellations, and Systems | `/universe/regions`, `/universe/constellations/{id}`, `/universe/systems/{id}` | Daily |
| Security status | `/universe/systems/{id}` | Daily |
| Sovereignty | `/sovereignty/map` | Daily |

A System missing from a successful `system_kills` response had 0 NPC kills, and the tool stores the 0. History is kept for 30 days.
