# CPR: World of Gigs

A *Cities Without Number* gig generator for **Cyberpunk RED** in Foundry VTT 12, plus a **Gig Board** that runs the
"hum of business" between sessions: each fixer the crew knows posts gigs week by week, rival crews snap them up
based on heat, and the outcomes leave follow-up hooks.

Fork of [TheFlatline's World of Gigs](https://github.com/Flatline42/CPR-World-Of-Gigs). Same module id
(`world-of-gigs`), so it updates an existing install in place.

## Install
Setup → Add-on Modules → Install Module → Manifest URL:
`https://github.com/balmiervegasloungeact/CPR-World-Of-Gigs/releases/latest/download/module.json`

Requires Foundry 12 and the `cyberpunk-red-core` system.

## First run: import the mission tags (once per Foundry server)
The mission-tag journals and six mission-type tables come from **your own copy** of *Cities Without Number*
(the free edition works). The module does not ship that text.

1. Run the **Gig Board** macro (compendium *World of Gigs Scripts*).
2. **Book import** tab → **Import from PDF…** and pick your CWN PDF. It is read locally in your browser.
3. The *World of Gigs Journals* compendium now has full entries, and the Defense, Espionage, Retrieval,
   Scouting and Smuggling generators use their own tables.

The extracted text is saved to `Data/world-of-gigs-data/cwn-library.json`. Every world shares it and module
updates refill the compendiums from it — you import once. Imported entries are never overwritten by placeholders.

No PDF handy? **Import pasted text…** accepts the Mission Tags pages (book pp. 145–157) and the
mission-type pages (pp. 159–167) copied from a PDF reader.

## Running the month
1. **Fixers** tab: drag Fixer actors in (rank is read from the Fixer role when possible) or add them by name.
   Set each Operator rank.
2. **Gigs** tab: **Advance a week** or **Simulate a month**. For each active fixer:
   - roll d10 (configurable); at or under their rank, a gig comes up on day 1d7;
   - the gig rolls type, two mission tags, the type's tables and a heat (1d10);
   - every week the gig is open, roll d10: at or under its heat, a rival crew takes it (day rolled for that week);
   - optional: roll the rival crew's outcome (2d6 + crew-quality modifier). Failures are flagged **follow-up**.
3. Each gig gets a GM-only journal in *World of Gigs — Gig Board* with a **Gig** page (regenerated) and a
   **Pitch & Notes** page that's yours (never overwritten). Write the two-sentence pitch there.
4. When the players take a job, click the group icon on its row. It stops rolling heat.

One whispered chat summary is posted per run.

## Console
`game.modules.get('world-of-gigs').api.report()` — version, import status, board summary, compendium check.

## Credits
Original module and data entry: TheFlatline. *Cities Without Number* © Sine Nomine Publishing.
PDF reading uses Mozilla pdf.js (Apache-2.0, `vendor/pdfjs`).
