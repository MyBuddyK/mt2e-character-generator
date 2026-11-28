# Rulebook checks

A record of each time the owner compares the private career pack with the rulebook. These checks are
the only test of the generator against the book: the repo holds only invented data, so CI never sees the
real tables. Claude typed the private pack from the book, so a check by the owner is an independent
comparison, not a review of the owner's own typing.

Book: Mongoose Traveller 2nd Edition Core Rulebook, 2022 update (the edition the private pack
`core-rulebook` is typed from). Page numbers below are the pack's `source` fields.

Keep this file free of rulebook text. Write what was compared and what was wrong ("event 7 effect missing",
"rank 2 bonus wrong"), not the book's wording or table values.

## How to record a check

1. Open the pack in the app (or read `careers-private/core-careers.json`) next to the book.
2. Go through the item's checklist below. Roll or set dice in the app where it helps.
3. Fill in the item's row in the status table: the pack revision you checked, the date, your name and
   the result.
4. For each mismatch, add a line under "Findings" with the item, what is wrong, and how it was fixed
   (pack revision or PR). A mismatch the app cannot express goes there too, marked "by hand".
5. When a later pack revision changes an item, its "Checked at revision" is out of date. Check it again.

Results: **Matches** (no mismatch), **Fixed** (mismatches found and fixed in a later revision, which has
been checked), **Mismatch** (mismatches found and not yet fixed), **Not checked**.

## Career checklist

- [ ] Qualification: characteristic, target, DM for previous careers, and any age DM
- [ ] Assignments: names, survival and advancement checks
- [ ] Skill tables: personal development, service skills, advanced education (and its EDU minimum), each
      assignment table, and the officer table where there is one
- [ ] Ranks and bonuses for each rank track, including officer ranks and which bonuses are skills
- [ ] Mustering-out: cash and benefits rows 1 to 7
- [ ] Events 2 to 12: summary, and the effects the app applies (skills, DMs, choices, checks, life events)
- [ ] Mishaps 1 to 6: summary, effects, and whether the career ends
- [ ] Career-specific rules: commission, Draft row, parole (Prisoner), talents and PSI (Psion)

## Status

Current private pack: `core-rulebook` revision 12 (2026-11-05).

| Item | Kind | Book pages | Checked at revision | Date | By | Result |
| --- | --- | --- | --- | --- | --- | --- |
| Agent | Career | pp.20-21 | 3 | 2026-11-03 | Buddy | Fixed (see findings). Not checked since revision 3, and how much of the checklist was covered is not recorded |
| Army | Career | pp.22-23 | | | | Not checked |
| Citizen | Career | pp.24-25 | | | | Not checked |
| Drifter | Career | pp.26-27 | | | | Not checked |
| Entertainer | Career | pp.28-29 | | | | Not checked |
| Marine | Career | pp.30-31 | | | | Not checked |
| Merchant | Career | pp.32-33 | | | | Not checked |
| Navy | Career | pp.34-35 | | | | Not checked |
| Noble | Career | pp.36-37 | | | | Not checked |
| Rogue | Career | pp.38-39 | | | | Not checked |
| Scholar | Career | pp.40-41 | | | | Not checked |
| Scout | Career | pp.42-43 | | | | Not checked |
| Prisoner | Career | pp.52, 56-57 | | | | Not checked |
| Psion | Career | pp.228-229, 236-237 | | | | Not checked |
| Aslan | Species | p.53 | | | | Not checked |
| Vargr | Species | p.54 | | | | Not checked |
| University | Education | pp.16-17 | | | | Not checked |
| Military Academy (Army, Marines, Navy) | Education | pp.16-17 | | | | Not checked |
| Career rules: starting age, term length, skill rolls, basic training, survival, advancement, commission, Draft, skill limits | Rules | pp.16-19 | | | | Not checked |
| Ageing and anagathics | Rules | pp.47-48 | | | | Not checked |
| Life Events table | Rules | p.46 | | | | Not checked |

## Findings

Newest first.

| Date | Item | Revision checked | What was wrong | Fixed in |
| --- | --- | --- | --- | --- |
| 2026-11-03 | Agent | 3 | Asked for characteristic entries in the skill tables to use the book's wording (such as "DEX +1"), which the engine did not read then | PR #7 lets the engine read that form; revision 12 uses it. The revision that first did is not recorded |
