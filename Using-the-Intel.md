This page explains what you see after you sign in: one table per Region, ranking its sov-held nullsec Systems by how much ISK their Main Bank could hold.

## Pick a Region

Choose a Region from the **Region** list at the top. The number after each name is how many sov-held nullsec Systems it has. The list offers only Regions with at least one sov-held System, because only those have an ESS. The site remembers your last Region in this browser.

![The flat view of Vale of the Silent, ranked by Main Bank Ceiling](images/intel-flat.png)

## Read the columns

| Column | Meaning |
|---|---|
| **System** | The System name. A **Warming Up** badge here means its ceiling is incomplete. See [Warming Up](#warming-up). |
| **Sec** | True security status. |
| **Main Bank Ceiling** | The most ISK the System's Main Bank could hold now: the modelled bank share of every bounty paid there over the last full Payout Cycle. The true balance lies between zero and this. A green `▲ +78.2M` before the figure marks a [Surge](#surges-and-the-surge-threshold). |
| **Robber Take** | What you would walk away with if the bank held its full ceiling: 80% of the Main Bank Ceiling. |
| **Ratting Activity** | The System's rank in its Region by NPC kills over all the history the tool holds (up to 30 days), shown as `#3 of 118`. Hover the cell to see the kill count and the hours of history behind it. A `—` means no NPC kills in that history. Equal kills share a rank. |

Figures use `K`, `M`, and `B` for thousands, millions, and billions of ISK.

### Main Bank Ceiling and Ratting Activity answer different questions

The Main Bank Ceiling looks at the last 2h45m only. It tells you which banks could be full right now.

Ratting Activity looks at up to 30 days. It tells you where Ratters habitually work, so where a Main Bank keeps refilling, even when that System is quiet at the moment. A System can rank `#15 of 118` on Ratting Activity and have a Main Bank Ceiling of 0, because nobody has ratted there in the last Payout Cycle.

## Sort the table

Click a column heading to sort by it. Click the same heading again to reverse the order. The arrow next to a heading shows the active sort. Numeric columns sort largest first on the first click. **System** sorts A to Z. Ties are broken by System name.

![The same Region sorted by Ratting Activity](images/sort-ratting-activity.png)

## Switch between flat and grouped

**Flat** is the default. It ranks every System in the Region in one list.

**Grouped** puts the Systems under their Constellation. Each Constellation row shows how many Systems it has and the sum of their Main Bank Ceilings and Robber Takes. Constellations sort by the sum of the column you chose, and Systems sort by that column within each Constellation. Click a Constellation name to fold or unfold it.

![The grouped view, with Constellation totals](images/intel-grouped.png)

If any of its Systems are Warming Up, the Constellation row shows a badge such as `2 Warming Up`, because its total understates.

## Surges and the Surge Threshold

A Surge is a rise in a System's Main Bank Ceiling since the previous pull that is at least your **Surge Threshold**. A Surge row has a green bar on its left edge, and the ceiling shows the rise, for example `▲ +56.2M`.

- Set the **Surge Threshold** in millions of ISK. The default is 20. The site remembers your value in this browser.
- Tick **Surges only** to hide every System that is not surging.
- A drop is never a Surge.
- A rise is not a Surge while either the current or the previous ceiling is Warming Up.

![Surges only, with the Surge Threshold set to 10M ISK](images/surges-only.png)

A Surge means more NPC kills entered the Payout Cycle window in the latest pull than left it. Use Surges to spot Ratters who have just started work in a System.

## Freshness: Recent and Stale

The line under the Region name tells you how old the figures are:

- **Data as of** is the time ESI says its kill counts were last updated, in EVE time (UTC).
- **Last successful pull** is how long ago the server last fetched kills from ESI.
- The badge is **Recent** when that pull is under an hour old, and **Stale** when it is an hour old or more. Every System in a Region shares one pull, so Stale applies to the whole Region view.
- **Next pull in** is when the server will ask ESI again. ESI updates kills about once an hour, and the server waits for ESI's own cache time, so pulls do not fall on the clock hour.

A red banner above the table appears when the last pull failed, or when no pull has succeeded for over an hour. The table then shows the last figures it has.

## Warming Up

A System is **Warming Up** when the stored history does not yet cover a full Payout Cycle. Its badge shows how many of the needed hours it has, for example `Warming Up 2/3h`. Its ceiling counts only the hours it has, so it understates.

Systems are Warming Up for about three hours after the server first starts, and again after any gap in pulls, until three consecutive hourly pulls are stored.

## Open a System on Dotlan

Right-click a System name, a Constellation row, or the Region heading. A menu offers to open it on [Dotlan](https://evemaps.dotlan.net) in a new tab.

![The right-click menu on a System](images/dotlan-menu.png)

## On a phone

The site works at phone width. The table scrolls sideways inside its frame, so swipe left on the table to reach **Robber Take** and **Ratting Activity**.

<img src="images/phone.png" alt="The intel table at 390 pixels wide" width="390">

## What the tool cannot know

The table is a ceiling, not a balance. These limits come from what public ESI reports:

- **Robberies are invisible.** ESI does not report a Robbery. A bank that another Robber emptied keeps showing its full ceiling until those kills age out of the window, which takes up to one Payout Cycle.
- **Payouts are invisible.** A Main Bank pays out to its Ratters every 2h45m, but the phase of that Payout Cycle in any System is not in ESI. A bank that paid out a minute ago looks the same as one about to pay out.
- **The bounty value of a kill is an average.** ESI gives kill counts, not ISK. The tool prices a kill at its Region's monthly average. One System farmed hard, or at a high Dynamic Bounty multiplier, can differ. See [How the Numbers Work](How-the-Numbers-Work).
- **There is no Reserve Bank figure.** A Reserve Security Key pays on a fixed curve whatever the Reserve Bank holds, so a balance would not change where you go. See [How the Numbers Work](How-the-Numbers-Work#why-there-is-no-reserve-bank-figure).
- **Only sov-held nullsec is shown.** NPC nullsec, unclaimed nullsec, wormhole space, Pochven, and the Jove Regions have no ESS. Scope follows the daily sovereignty refresh, so a System that loses sovereignty can show for up to a day after it has no ESS.

In practice, a high ceiling tells you the bank could be worth the trip. Only your probe scanner and the ESS itself tell you what is there.
