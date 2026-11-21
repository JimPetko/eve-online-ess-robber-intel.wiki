## Using the intel

### Is the Main Bank Ceiling what the bank holds?

No. It is the most the bank could hold. Public ESI reports no bank balances, so the tool models the bank from NPC kills over the last Payout Cycle. The true balance lies between zero and the ceiling. See [How the Numbers Work](How-the-Numbers-Work).

### I warped to a System with a high ceiling and the bank was nearly empty. Why?

Three things empty a Main Bank, and ESI reports none of them:

- The bank paid out to its Ratters. This happens every 2h45m, and the phase in each System is not in ESI.
- Another Robber robbed it.
- The Ratters were at a low Dynamic Bounty multiplier, so each kill paid less than the Region's average.

A ceiling stays high for up to one Payout Cycle after the bank was emptied.

### Why does a System with no recent kills rank high on Ratting Activity?

Ratting Activity ranks Systems by NPC kills over up to 30 days of history. The Main Bank Ceiling covers only the last 2h45m. A System where Ratters work most days can be quiet right now. Its bank will likely refill when they return.

### Why is every System Warming Up?

The server has not stored three consecutive hourly pulls. This happens for about three hours after the server first starts, and again after any gap in pulls. Wait for the pulls to accumulate.

### Why are there no Surges?

Either nothing rose by at least your Surge Threshold since the previous pull, or the ceilings are still Warming Up. Lower the **Surge Threshold** to see smaller rises. Surges appear from the fourth pull after a fresh start.

### What does Stale mean?

The last successful pull from ESI is an hour old or more. The figures may lag reality. A red banner above the table says why, if the server knows.

### Why can't I find a Region?

The list shows only Regions with at least one sov-held nullsec System. NPC nullsec, wormhole space, Pochven, and the Jove Regions have no ESS, so they are not listed.

### Why is there no Reserve Bank figure?

A Reserve Security Key pays out on a fixed curve, whatever the Reserve Bank holds. A balance would not change where you go, so the tool shows none. See [How the Numbers Work](How-the-Numbers-Work#why-there-is-no-reserve-bank-figure).

### How often does the data update?

About once an hour. The server asks ESI again when ESI's cached hour expires, so pulls do not fall on the clock hour. The line under the Region name shows when the next pull is due.

### Can the tool show distance in jumps, or set my destination?

Not yet. Both need EVE SSO, which the tool does not use. Right-click a System to open it on Dotlan instead.

## Accounts

### How do I get an Account?

Ask an Admin. There is no self sign-up.

### I forgot my password.

Ask an Admin to delete your Account and create a new one. The site has no password reset.

### The site says "Too many wrong passwords".

There were 10 wrong passwords for your username, or from your IP address, in the last 15 minutes. Wait until the oldest one is 15 minutes old, then try again.

### Why was I signed out?

A session ends 30 days after sign-in, or after 7 days without use. An Admin deleting your Account also signs you out.

## Running it

### Can I run my own copy?

Yes. [Development](Development#run-it-locally) shows how to run it locally, and [Running It](Running-It) shows how to host it. Put your own contact in `CONTACT` in `src/server/config.ts`, because the server sends it to ESI.

### How accurate are the bounty figures?

ISK per NPC kill is a Region-level monthly average from CCP's Monthly Economic Report, recalibrated each month. Confidence is medium-high per Region and low for any one System in any one hour. See [How the Numbers Work](How-the-Numbers-Work#the-bounty-assumptions).
