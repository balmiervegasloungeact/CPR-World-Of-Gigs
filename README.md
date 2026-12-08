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
The Gigs tab shows the steps; the next one is in bold.
1. **Fixers** tab: drag Fixer actors in (rank read from the Fixer role) or add them by name and Operator rank.
2. **Simulate a month** (or **Advance** week by week). Per active fixer each week: d10 ≤ rank → a gig on day 1d7,
   with type, two mission tags, the type's tables and heat (1d10). Every week a gig stays open: d10 ≤ heat →
   a rival crew takes it. Rival outcomes (2d6 + crew quality) can roll automatically; failures get a **follow-up** flag.
3. **Put N on calendar** (needs Simple Calendar): the earliest new week starts on today's in-world date. Each gig
   gets dates and a GM-only Simple Calendar note linking to its journal. Already-dated gigs keep their dates.
4. **Pitch**: every gig gets a two-sentence draft pitch — hover the fixer name, open the journal, or re-roll it
   with the speech-bubble icon. The **Pitch & Notes** page starts with the draft and is never overwritten.
5. When the crew bites, click the group icon (taken by the players). **Clean up** deletes the journals and calendar
   notes of gigs taken by rivals or closed (optionally stale open ones); the players' gigs are never touched.

## How the city works
The month you simulate is **your prep**; the players don't see it as a list. Each gig surfaces **on its own day**
and stays *On the street now* until a rival crew takes it (the simulation may already know that date — until it
arrives, the crew can still beat the rivals). The crew has to go looking: call fixers, work their spots, answer
contacts. When they find a gig, give them the pitch; when they accept, flesh it out before the next session.
The Gig Board's **Today** column and **On the street now** filter show exactly this; *How the city works* on the
board repeats it.

## Night City Map (optional)
With [Night City Map](https://github.com/samroaleksej-bit/night-city-map) active (setting *Publish gigs to Night
City Map*, on by default):
- A gig that is on the street appears as a **“?” rumor** next to a meeting place on the map and in the **Agent →
  Gigs** tab, with the pitch as its description. Players get NCM's *NEW GIG* pop-up.
- Players press **Take** (map panel or Agent). The board marks the gig *Taken by the players*; on the map it is
  *Active*.
- When the rival claim date passes, the rumor disappears. Gigs not yet on the street are not on the map.
- On the map you may edit the title, description, reward or meeting place — they are kept. Mark it *Completed* or
  *Failed* there to close it on the board. Deleting a World of Gigs rumor on the map keeps it off the map.
- Optional setting *Fixers text the crew*: the fixer also sends the pitch to everyone in the Agent phone.
- Your own NCM gigs are never touched.

## Console
`game.modules.get('world-of-gigs').api.report()` — version, import status, board summary, compendium check.

## Credits
Original module and data entry: TheFlatline. *Cities Without Number* © Sine Nomine Publishing.
PDF reading uses Mozilla pdf.js (Apache-2.0, `vendor/pdfjs`).
