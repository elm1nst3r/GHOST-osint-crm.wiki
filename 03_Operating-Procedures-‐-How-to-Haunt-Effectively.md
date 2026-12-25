# 📜 Operating Procedures - How to Haunt Effectively

You've got GHOST fired up, the coffee is brewing, and your tinfoil hat is perfectly aligned. Now what? Here's a primer on using GHOST to its full potential.

## 🗂️ Step Zero: Pick Your Project

Everything in GHOST happens inside a project.

1. **Choose or create one** on the screen that greets you after login.
2. **Invite the team:** an Admin opens the project's member list and appoints an **Owner**. The Owner recruits **Managers**, and Owners or Managers bring in **Investigators**. Anyone not on the list can't see the project at all. (Who can do what: see the Chain of Command on the Core Features page.)
3. **Wrap up:** close a project when the investigation ends. Admins can delete it — with everything inside — after typing its name to confirm.

## 📂 Starting & Managing Cases

Every good investigation starts with a case file.

1. **Navigate to "Cases"** (Folder icon) in the sidebar.
2. **Create a New Case:** Click "New Case", fill in the name (try to make it sound ominous) and an optional description, and hit "Create Case".
3. **Manage:** Expand a case to see associated people, edit its status (active, on hold, closed), add people to it, or generate case-specific reports.

## 🧑‍🤝‍🧑 Adding & Linking People

Your cast of characters is the heart of any investigation.

1. **Navigate to "People"** (Users icon).
2. **Add a Person:** Click "Add Person" and input the juicy details — names, aliases, date of birth, category, status, case (typing a new case name auto-creates it!), profile picture, notes, OSINT data, locations, connections, and custom fields.
3. **View Details:** Click the eye icon on any person card. The detail modal has tabs for Details, Records (results saved from integrated tools), Relationships, Locations, Travel, Transactions, Assets, Ledger, and Files.

![Person Detail](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/person-detail.png)

4. **Link People:** In the Add/Edit form under "Connections", pick another person, choose a connection type (Family, Associate, Enemy...), add a note, done. Open **Evidence, confidence and dates** to back it up with sources. *(v3.6)*

## 💸 Tracking Assets & Transactions

Following the money, step by step:

1. **Record what exists:** Add **Assets** (the watch, the car, the suspiciously encrypted laptop), **Properties** (the villa "purchased" via a foundation) and **Crypto Wallets** (the address nobody admits to owning) from their sidebar sections. Assets can take an initial holder — this seeds their custody chain.
2. **Record what moves:** Add **Transactions** — who gave what to whom, when, where, and for how much. Giver and receiver can each be a person, a business, or an external party ("Aurora Holdings Ltd (BVI)", naturally).
3. **Let GHOST derive the rest:** current asset holders, chains of custody, business/property ownership, per-entity ledgers, and venue statistics all fall out of the transaction log automatically.
4. **Check the story:** open any asset's detail modal for its Chain of Custody tab, or any person's Ledger tab for their value-in/value-out summary.

![Asset Detail](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/asset-detail.png)

## 🕸️ Mapping Relationships

1. **Navigate to "Entity Network"** (Network icon), or press **Show in graph** in any person, business, property, wallet or asset dialog to land right on them.
2. **Explore:** Drag, zoom, pan. Click an entity for its details on the side; double-click to open it; right-click for everything else. Press `?` for the keyboard shortcuts.
3. **Filter:** Use the **Show** and **Links** chips (press **only** to see just one kind), or open the filters for categories, statuses, cases and dates. GHOST remembers your choices.
4. **Connect the dots:** Drag from one entity to another to add a relationship, or right-click → **Path from here** to find how two of them are linked.
5. **Back it up** *(v3.6)*: Click a link → **Edit link** to add its evidence, confidence, status and dates.

## 🗺️ Using the Global Map

1. **Navigate to "Locations"** (Map icon).
2. **Explore:** All geocoded locations from your people records, clustered and color-coded by type (Primary Residence, Work, Yacht Location — fancy!).
3. **Layers:** Toggle wireless networks, properties, assets, transactions and photo locations on or off. Filter by location type or asset category. Click a photo pin to see the photo and its details.
4. **Search:** Find a person by name, optionally including everyone connected to them.

## 📡 Wireless Networks

1. **Manual entry:** "Add Network" — only the SSID is required, everything else is optional.
2. **KML import:** Export from WiGLE, click "Import KML" (5 MB default limit, tunable via `KML_MAX_BYTES`).
3. **Associate:** Link networks to people and businesses; view everything on the map or in the detail view's mini-map.

## 📎 Filing Evidence

1. **On a person:** open them, go to the **Files** tab, and drop files in (or click **Upload files**).
2. **For the whole project:** open **Files** in the sidebar and upload there.
3. **Look before you download:** click a file's name to preview it. Anything GHOST can't show gets a Download button instead.
4. **Photos:** open one to see where, when and with what it was taken. **Add to (person)'s locations** puts the spot on the person, **Show on the map** opens the map there. Tick **With a location** to list only photos that know where they were taken.
5. **Default size limit is 50 MB per file** (`FILES_MAX_BYTES`). Back up the `files_data` Docker volume along with the database; a database dump doesn't include files.

## 🧰 Managing Your OSINT Toolkit

1. **Navigate to "OSINT Tools"** (Wrench icon). Two tabs: *Integrated tools* and *Generic tools*.
2. **Add a link:** **Add Tool**, keep the type on *Link*, fill in name, URL, category and tags.
3. **Add an integrated tool (admins):** **Add Tool** → *Integrated* → pick an integration → choose who can use it and whether everyone shares one API key or brings their own → paste the key. **Test connection** tells you if it took.
4. **Run a search:** click **Search** on a connected tool, or open a person and use the 🔍 next to an email, domain, IP or username. Results aren't saved until you tick values and click **Add to person**.
5. **Connect a new service:** **Add Tool** → *Integrated* → **Build a new integration**. Answer the questions, paste an example request from the service's docs, run a test, click the values you want, install. Done.
6. **Move your setup around:** **Export** / **Import** on the Tools page, with or without configuration. Add a passphrase if you want the API keys to come along (encrypted).

## 📝 Using the Scratchpad

1. **Open or close it** with the corner button or `Alt+Shift+S`.
2. **Capture:** select text anywhere in GHOST, then **Add to scratchpad** or `Alt+Shift+A`. Or just type into it.
3. **Edit or tidy:** double-click a note to edit it; copy, delete one, or clear them all (each delete can be undone for a few seconds).
4. **Tune it:** the gear icon sets corner, colour, idle opacity, text size, and whether to-dos and the selection button appear.
5. **It's working memory, not a filing cabinet:** anything worth keeping belongs in a person's notes, a case, or a file.

## 🔎 Finding Anything

1. **Press Ctrl/⌘+K** (or click **Search…** at the top of the sidebar; on a phone, the magnifying glass in the top bar).
2. **Type.** A name, a scrap of a note, a phone number in whatever format you have it, a wallet address, a camera serial. Results arrive grouped by type as you type.
3. **Pick one** with ↑/↓ and Enter (or a click). People, businesses, wallets, assets and properties open their detail view; a case opens in Cases; a file opens its preview.
4. **More than search:** type `new`, `map`, `advanced`, `scratchpad` or a project's name to run that instead.
5. **Wider net:** tick **All projects** to search every project you're a member of.

![Search everything](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/command-palette.png)

## 🔍 Advanced Search

For when you need to dig deeper.

1. **Open Advanced Search** with the sliders button next to the search box at the top of the sidebar (or type `advanced` in Ctrl/⌘+K).
2. **Stack filters:** free text (names, aliases, notes, OSINT data), categories, statuses, cases, date ranges, locations, connection types/counts, OSINT data types, and custom fields.
3. **Export:** sort the results, export to CSV, or generate a report for selected individuals.
4. **Saved records:** switch to the **Saved records** tab to search everything your integrated tools have saved, in this project or all of yours. Matching fields are highlighted; click the name to open the person.

![Advanced Search](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/advanced-search.png)

## 📦 Moving an Investigation

Admins can pack a project into a JSON file under **Settings → Import / Export**: **Export <project>** for the active one, or **Export all projects**. Importing it into another project (or another GHOST) brings back the people, cases, businesses, wallets, assets, transactions, travel, wireless networks, saved records and every link between them, as new records. If a record in the file won't go in, GHOST skips just that one and tells you which and why; the rest arrives. Users, uploaded files and API keys don't travel this way (see [Known Quirks](04_Known-Quirks-&-Future-Enhancements)).

Got data in another tool or a script? The [import format](https://github.com/elm1nst3r/GHOST-osint-crm/blob/main/docs/import-format.md) is documented, with an example file to start from. *(v3.6)*

## 📊 Reports

Click "Generate Report" on the dashboard: Comprehensive, Executive Summary, Person Profile, or Entity Ledger — downloadable as markdown or Word (.docx). Perfect for briefing people who still think Excel was fine.

## 🤖 Letting the Robots Do It

Curious what the API can do? Open `/api/docs` on your instance while signed in and try requests straight from the browser.

Connect Claude (or any MCP client) to GHOST via the bundled MCP server and delegate the data entry: "add these five people and connect them to the Vermilion Imports case" is now a sentence, not an afternoon. Setup in [mcp/README.md](https://github.com/elm1nst3r/GHOST-osint-crm/blob/main/mcp/README.md).

---
With these procedures, you should be well on your way to becoming a GHOST power-user. Remember, with great power comes great responsibility (and somewhat less data entry than before).
