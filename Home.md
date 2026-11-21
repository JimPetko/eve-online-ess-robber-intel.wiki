ESS Robber Intel ranks the sov-held nullsec Systems in an EVE Online Region by how much ISK their Encounter Surveillance System (ESS) could hold. It is for Robbers: players who break into an ESS to steal its banked ISK.

The live site is at **https://ess-robber-intel.tail719253.ts.net**. You need an Account to use it. An Admin creates Accounts. There is no self sign-up.

![The intel table for Vale of the Silent](images/intel-flat.png)

## What the tool can and cannot tell you

Public ESI reports no ESS bank balances. It reports only an hourly NPC kill count per System. The tool turns those kills into a Main Bank Ceiling: the most ISK a System's Main Bank could hold right now. The true balance lies between zero and that ceiling.

Robberies and payouts are invisible to ESI. A bank that was robbed or paid out a minute ago still shows its full ceiling for up to one Payout Cycle (2h45m). Treat the table as a list of places worth checking, not a list of full banks.

## Pages for Robbers

- [Using the Intel](Using-the-Intel) explains every column, badge, and control in the table.
- [Accounts and Sign-in](Accounts-and-Sign-in) covers your first sign-in, password rules, and what an Admin can do.
- [How the Numbers Work](How-the-Numbers-Work) explains the model behind the Main Bank Ceiling.
- [FAQ](FAQ) answers the common questions.
- [Glossary](Glossary) defines every term the site and this wiki use.

## Pages for whoever runs or develops it

- [Running It](Running-It) covers the home server in Docker, the public URL through Tailscale Funnel, the first Admin, the Windows service, and the monthly calibration job.
- [Development](Development) covers the stack, the scripts, the tests rule, CI, and how PRs merge.
- [Security](Security) summarises the security model and tells you how to report a vulnerability.

## Source

The code, the design, and the decision records are in the [repository](https://github.com/JimPetko/eve-online-ess-robber-intel). Start with the [README](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/README.md) and [docs/DESIGN.md](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/docs/DESIGN.md).
