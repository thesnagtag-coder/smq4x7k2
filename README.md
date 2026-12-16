# Snag Maps - Beneath the Surface (working name)

Visual home safety maps by The Snag Tag. Installable phone and computer app (PWA). Works offline after the first visit. All record data stays on the device.

Every map has 3 pages, each with its own look:
1. See it - Surface cutaway: the signs above the surface, what happens beneath, and the loop.
2. Walk it - Snag Trail: Locate, Measure, Photograph, Classify, Escalate.
3. File it - Evidence file: snag register, wash log and safe steps. Fill in on screen (saves on the device, with backup and restore) or print.

Build 1: cover, contents, Map 09 Coastal Corrosion (3 pages), Rules where you live (South Africa, UK, US, Australia, New Zealand, Canada, everywhere else), sources. Page-turn animation, print to A4, light pages.

Build 2 (2026-12-01): Map 09 rebuilt with 5 looks - See it (surface cutaway + tappable house, 18 spots with What/Where/When/Why, green/amber/red fixes, South Africa + International), Walk it (progress ring, stop ticks, distance to the sea), Fix it (swing tags, 26 jobs with ticks), File it (3 photos per snag, level, auto re-check, wash log next due, emergency numbers), Hand it on (one-page summary, print this sheet). New sources: AGA (ASTM A780), Resene, BRANZ fact sheet 6, SA Electrical and Gas regulations.

Build 3 (2026-12-01): Map 01 Damp & Mold added in the same five looks (inside cut-away house, 24 spots, 24 green, 5 amber and 22 red jobs, humidity readings log with 60% warning, South Africa + international rules). Each map keeps its own record; emergency numbers are shared; one backup holds every map.

Map 09 now has 19 spots (maintenance history added). Long job lists show 16 per page.

Build 4 (2026-12-01): Map 02 Electrical Warning Signs added in the same five looks (wiring cut-away house, 25 spots, 32 green, 4 amber and 25 red jobs, lead load check with amps = watts / volts and an over-the-label warning, 230 V or 120 V, South Africa + international rules). The app now fits phone screens without sideways scrolling, and only the open page casts a shadow.

Build 5 (2026-12-01): Map 03 Roof & Rainwater added in the same five looks (roof cut-away house seen from the ground, 23 spots, 23 green, 5 amber and 23 red jobs, downpipe distance line with 1.5 m (5 ft) mark, rain log that flags new or growing stains, South Africa + international rules).

Build 6 (2026-12-01): Map 04 Plumbing & Hidden Leaks added in the same five looks (plumbing cut-away house with the meter, pipes and drains, 23 spots, 24 green, 8 amber and 23 red jobs, 2-hour meter test on Walk it, leak test log that flags every leak, South Africa + international rules).

Build 7 (2026-12-02): Map 05 Cracks & Movement added in the same five looks (split house: outside face and cut-away, 22 spots, 23 green, 2 amber and 22 red jobs, crack width line with the BRE Digest 251 bands, crack monitor that shows inches and the band and flags 5 mm and wider, South Africa + international rules).

Build 8 (2026-12-02): Map 06 Fire Safety & Escape added in the same five looks (cut-away house with alarms on every ceiling and a green escape route to the meeting place, 22 spots, 27 green, 2 amber and 18 red jobs, heater clearance line with 0.9 m (3 ft), alarm register that flags silent alarms and alarms 10 years or older, South Africa + international rules).

Build 9 (2026-12-02): Map 07 Gas & Carbon Monoxide added in the same five looks (cut-away house with meter and valve, LPG, boiler and flue, hob flames, gas fire with soot, CO alarms, attached garage and generator, 21 spots, 21 green, 2 amber and 19 red jobs, generator distance line with 6 m (20 ft), CO alarm register that flags silent alarms and replace-by dates, South Africa + international rules).

Build 10 (2026-12-02): Map 08 Ventilation & Indoor Air added in the same five looks (cut-away house with kitchen hood, bathroom and WC fans, a fan duct loose in the roof space, trickle vents, condensation, mold spots, tumble dryer hose, air brick, ventilation unit and a radon test kit, 22 spots, 29 green, 3 amber and 17 red jobs, radon result line in Bq/m³ and pCi/L with WHO, US and UK levels, air check log that flags humidity over 60% and fans that do not pull, South Africa + international rules).

Build 11 (2026-12-02): Map 10 Post-Storm Check added in the same five looks (storm-damaged cut-away house with a fallen power line, gas meter and LPG, missing roof tiles, a branch on the roof, hanging gutter, sagging ceiling, broken window, water line, wet carpet drying, consumer unit, flooded stove, toilet backflow and generator, 24 spots, 25 green, 5 amber and 22 red jobs, drying clock with the 24 to 48 hour window, drying log that flags anything still wet after 2 days, South Africa + international rules).

Build 12 (2026-12-02): Map 11 Timber & Pests added in the same five looks (cut-away house on timber piers with a mud tube, firewood against the wall, a deck post in the soil, rotten window corner, beam with exit holes, dry rot under the stairs, termite wings on a sill, droppings in a sink cupboard and a pipe gap, 24 spots, 24 green, 2 amber and 22 red jobs, gap size line (6 mm (1/4 in), US CDC), timber and pest log that flags mud tubes, wings, fungus and possible activity, South Africa + international rules).

Build 13 (2026-12-02): Map 12 Move-In & Move-Out added in the same five looks (cut-away house with a person holding a clipboard, meter box, gas meter and valve, water shut-off, front door lock, consumer unit, smoke and CO alarms, faded and damaged curtains, key hook, condition report, deposit receipt and a sold sign, 24 spots, 28 green, 3 amber and 11 red jobs, move-in clock (NSW 7 days, England 30 days), meter and key register that flags fewer keys returned and missing photos, South Africa + international rules). All 12 maps are now in the app.

## Files
- index.html - the whole app (design, pages, record and logic; fonts built in)
- manifest.webmanifest - lets the phone or computer install it as an app
- sw.js - makes it work offline
- icon.svg, icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png - app icons

Fonts: Oswald, Atkinson Hyperlegible (easy-read text), Caveat (handwriting, big lines only), Courier Prime (SIL Open Font License 1.1), embedded in index.html.

Build 14 (2026-12-16): The maps page now says '12 topics, all ready. Tap a map to open it.' instead of 'The rest are on the way.' Cache name snag-maps-v16 so installed copies update.
