# CPR: World of Gigs

A *Cities Without Number* gig generator for **Cyberpunk RED** in Foundry VTT 12, plus a **Gig Board** that runs the
"hum of business" between sessions: each fixer the crew knows posts gigs week by week, rival crews snap them up
based on heat.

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
   a rival crew takes it.
3. **Put N on calendar** (needs Simple Calendar): the earliest new week starts on today's in-world date. Each gig
   gets dates and a GM-only Simple Calendar note linking to its journal. Already-dated gigs keep their dates.
4. **Pitch**: every gig gets a two-sentence draft pitch — hover the fixer name, open the journal, or re-roll it
   with the speech-bubble icon. The **Pitch & Notes** page starts with the draft and is never overwritten.
5. When the crew bites, click the group icon (taken by the players). **Clean up** deletes the journals and calendar
   notes of gigs taken by rivals or closed (optionally stale open ones); the players' gigs are never touched.

## How the city works
1. **Prep:** *Simulate a month* rolls four weeks ahead. Each week every active fixer rolls d10; at or under their
   Operator rank they get a gig that week, on a random day (1d7). The players see none of this.
2. **Dates:** *Put on calendar* makes today's in-world date day 1 of the earliest new week.
3. **The window:** from its date a gig is *On the street now*. Rival crews are rolled weekly: in the week it appears
   and every week after, d10 at or under its heat means a rival crew takes it on a rolled day of that week.
4. **The crew bites:** they can take it any day from its street date until the rival claim date. When they actually
   do the job is up to them.
5. **Build it:** open the gig journal. *How to run this gig* walks you through fleshing it out.
The board's *How the city works* panel repeats this.

## What each gig contains
- **Suggested pitch:** only what a fixer knows before the crew commits: the mission type in plain words, the
  client (anonymous for Espionage, Murder, Sabotage, Smuggling and Theft), the mission-type details as sentences,
  any faction rolled for the client or the details (named only when the client isn't anonymous), then pay per
  head and risk. Never the second ("turns into") type, the Twist, or anything from the mission tags. After a
  blank line, the heat in words. Re-roll or edit it; the *Pitch & Notes* page is yours.
- **Job type and pay (Cyberpunk RED only):** Easy 500eb, Typical 1,000eb, Dangerous 2,000eb, always per person,
  whoever turns up. The module suggests a job type with a d6 (1-2 Easy, 3-5 Typical, 6 Dangerous); you set the real
  one on the board once you know how much armed resistance the gig has. Cities Without Number never changes the pay.
- **Outline:** patron, the job, why they hire out, complication, twist, where.
- **Building blocks:** one Enemy, Friend, Complication, Thing and Place from each mission tag, ready to blend.
- **Factions:** when the client is a gang, crime boss, corp or fixer (or a mission tag implies a gang, cult, nomads,
  corp or syndicate), the gig rolls which one on your **WoG Clients** tables (made by the WoG client-table macros,
  found automatically). Shown in the Outline and a Factions section; named in the pitch unless the job is anonymous.
- **Encounters:** street encounters from your own Cyberpunk RED encounter compendium (pick it on the Gig Board,
  **Book & tables** tab, or let it find one). Easy Job: one optional easy encounter. Typical Job: one typical.
  Dangerous Job: two, one typical and one deadly. Zone and time of day follow the job; entries that fit the gig
  are favoured. Re-roll per gig on the board.
- **Book text in the journal:** each mission type's introduction (under its heading) and each mission tag's
  description (under the tag), from your imported PDF. Import again after updating to 1.6.0 to add the type
  introductions.
- **How to run this gig:** the Cities Without Number mission procedure in short: hook now, build after the crew
  takes it, clean up after the run.

## Night City Map (optional)
With [Night City Map](https://github.com/samroaleksej-bit/night-city-map) active (setting *Publish gigs to the Night
City Map Agent*, on by default). Nothing is placed on the map.
- **Contacts:** every fixer on the Gig Board becomes an Agent contact. With *Fixer PCs only* (default) only players
  whose character has the Fixer role see it, updated automatically; otherwise everyone does and you set visibility.
- **Gigs tab:** a gig that is on the street appears in **Agent → Gigs** with the pitch and the pay per person.
- **Texts:** setting *Fixers text the pitch* (on by default) has the fixer send the pitch as an Agent message to the
  players who can see that fixer's contact. Nothing is sent until the gig is on Simple Calendar and its day arrives.
- **Gigs tab:** NCM shows its Gigs tab to every player; World of Gigs cannot limit that tab to Fixer PCs.
- **Taking a gig:** players press **Take** in the Agent; the GM gets a **Take** button there too and picks the
  character. The board marks it *Taken by the players*.
- **Heat:** the pitch that goes out ends with a blank line and the gig's heat in words ("Everyone is considering
  this job. It won't last.").
- When the rival claim date passes it leaves the Gigs tab. Mark it *Completed* or *Failed* in NCM to close it here.
  Your own NCM gigs and contacts are never touched.

## Cleanup
- Gigs a rival crew took are deleted automatically (journal and calendar note) once the in-world date passes the
  claim date (setting *Clear gigs rival crews have taken*). The players' gigs are never touched.
- **Clean up** on the board deletes rival-taken, closed and optionally stale gigs, and any Simple Calendar notes left
  behind by older versions. **Reset board** removes the calendar notes too.

## Console
`game.modules.get('world-of-gigs').api.report()` — version, import status, board summary, compendium check.

## Credits
Original module and data entry: TheFlatline. *Cities Without Number* © Sine Nomine Publishing.
PDF reading uses Mozilla pdf.js (Apache-2.0, `vendor/pdfjs`).
