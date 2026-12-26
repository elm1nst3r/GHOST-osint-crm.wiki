# 🛠️ Core Features - Your Investigator's Toolkit

GHOST isn't just a pretty interface; it's packed with features designed to streamline your investigative workflow. Here's a rundown of your primary gadgets. *(All data in these screenshots is fictional — no consultants were harmed in the making of this wiki.)*

## 🗂️ Projects: "Good Walls Make Good Investigations" *(new in v2.15)*

* **Hard Isolation:** A project is a wall around one investigation — its people, organisations, cases, assets, transactions, wallets and relationships stay inside it. Cases became an optional grouping *within* a project.
* **Per-Project Roles:** Every teammate gets a rank *per project* — the same agent can run one operation, manage another and be a humble field investigator on a third. Non-admins see only the projects they belong to, and the server enforces it — not just the menu. See the chain of command below.

### 🎖️ The Chain of Command *(Owner role new in v2.19)*

| Rank | What they can do |
|---|---|
| **Administrator** | Runs the whole safehouse: every project, users, audit logs, export/import, system settings. Creates and deletes projects, and is the only one who can appoint or dismiss an **Owner**. |
| **Owner** | Runs one project: everything a Manager can, plus recruit, promote, demote and dismiss **Managers**. |
| **Manager** | Edits the project's settings (name, status, cross-project linking) and adds or removes **Investigators**. |
| **Investigator** | Works the records — full read/write on the project's data, no say over who's on the team. |

Two house rules keep the chain honest: **you can only act on people ranked below you**, and **nobody but an Administrator can change their own membership** — no self-promotions, and no quietly slipping out the back door of your own operation.
* **Cross-Project Linking:** Off by default, opt-in per project, for when two investigations turn out to be the same investigation wearing different hats.
* **Clean Exits:** Delete a project and everything in it in one confirmed step, or let closed projects expire automatically after a retention period you choose.

## 🔎 Search Everything: "Ctrl+K Marks the Spot" *(new in v3.4)*

One box, every record. Press **Ctrl/⌘+K** anywhere (or click **Search…** at the top of the sidebar, or the magnifying glass on a phone).

* **It Looks Everywhere:** People (names, aliases, notes, OSINT entries, addresses, custom fields), businesses and their employees, crypto wallets, properties, assets, cases, to-dos, files (including what a photo's metadata says) and wireless networks.
* **Forgiving:** Every word you type has to appear, but it can be the start of a word or hide inside one, in any script. Phone numbers match however they were written: `+44 20 7946 0958`, `020 7946 0958` and `(020) 7946-0958` all find each other.
* **Tidy Results:** Grouped by type, best first, with the bit that matched highlighted.
* **Also a Command Line:** Jump to a section, start a new person, business, wallet, property, asset or transaction, open Advanced Search or the scratchpad, or switch project. Records you opened recently wait at the top.
* **Keyboard First:** ↑/↓ to move, Enter to open, Esc to leave. Tick **All projects** to search every project you belong to (and only those: the walls still hold).
* **Never Out of Date:** The database keeps the search index current by itself, so records from imports, the API or MCP are findable the moment they land.

![Search everything](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/command-palette.png)

## 🧑‍💼 People Management: "Gotta Catch 'Em All"

Forget Pokedexes; you're cataloging Persons of Interest!

* **Categorize with Precision:** Tag individuals as Suspects, Witnesses, Clients, Victims, Persons of Interest, or plain old 'Other'.
* **Digital Dossiers:** Track names, aliases, dates of birth, case associations, and status (Open, Being Investigated, Closed, On Hold).
* **Comprehensive Profiling:** Store profile pictures, notes, OSINT data (emails, socials, phone numbers), attachments, connections, locations, and custom fields.
* **Travel History Tracking:** Because knowing *where* they've been is often as important as knowing *who* they are.
* **Cards or Table:** Browse as pretty cards or a dense sortable table — lists paginate and virtualize, so thousands of records won't melt your browser.

![People Management](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/people.png)

## 💸 Assets, Properties & Transactions: "Follow the Money" *(new in v2.7)*

Every investigator knows the golden rule. GHOST now has a full financial-flow layer:

* **Assets:** Watches, vehicles, laptops, tracking devices — with identifiers, values, and statuses (active, lost, seized...).
* **Properties:** Villas, warehouses, and other real estate, geocoded onto the map with ownership and purchase values.
* **Transactions:** One unified event log for every gift, donation, sale, purchase, transfer, loan, or suspiciously generous "benefit" between people, businesses, and external parties.
* **Chain of Custody:** An asset's current holder is *derived* from the transaction log — never stored, never stale. Who has the watch now? The ledger knows.
* **Entity Ledger:** Per-person, per-business, and per-property ledgers with value-in/value-out summaries, exportable as reports.

![Assets](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/assets.png)

![Transactions](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/transactions.png)

The per-person ledger, answering the timeless question "where did all this money come from?":

![Person Ledger](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/person-ledger.png)

## 🪙 Crypto Wallets: "Follow the Money, Now With More Hexadecimal" *(new in v2.15)*

* **Wallets as Entities:** Address, network, label, tags, and a link out to your block explorer or chain-analysis tool of choice.
* **Knows a Coin When It Sees One** *(v3.6)*: Paste an address and GHOST picks the network: Bitcoin, Ethereum, Monero, Litecoin, Nano and more. It speaks up when the network you chose doesn't fit.
* **In the Ledger and the Graph:** Wallets can send and receive transactions (tx hash included) and appear in the relationship graph next to people and businesses.
* **Honest Scope:** GHOST records the wallet and cites your sources. The actual chain analysis stays with the specialist tools.

## 🔗 Relationship Mapping: "Connecting the Dots, Red String Optional"

Channel your inner detective with one interactive graph of everything in the project. Since v3.2.0 it's the same graph everywhere: the **Entity Network** page, a small one on the dashboard, and one in every person, business, property, wallet and asset dialog.

* **Everything Is a Dot:** People, businesses, properties, assets, wallets, wireless networks — and the emails, phone numbers, usernames, domains and IP addresses they leave lying around. By default an identifier only shows up when two or more entities share it, which is exactly when it gets interesting.
* **Connection Types:** Family, Parent, Child, Spouse, Sibling *(v3.7)*, Friend, Enemy, Associate, Employer, and more. (Yes, "Enemy" is an option, for when things get *really* interesting.)
* **Show & Links Chips:** Switch entity types and link kinds on and off, or press **only** to see just one (so the family tree doesn't drown out the money trail). GHOST remembers what you switched off.
* **Says Who?** *(v3.6)*: A link can carry its receipts: how sure you are, whether it's confirmed, disputed or refuted, from when to when it held (a year is enough), and every source for *and* against it.
* **Who Really Owns It:** Businesses can be owned by other businesses, and people can sit on boards — holding structures and governance ties get their own links.
* **Work in the Graph:** Click an entity to open its details on the side; right-click (or long-press) for a menu: open, edit, centre on it, show its neighbours, pin, hide, run a search. Drag from one dot to another to add a relationship. Ctrl+Z undoes.
* **Shortest Path:** "Path from here", click the other end, and GHOST lights up how two entities are connected, however many links apart.
* **Analysis Built In:** Size dots by connections, PageRank or betweenness (who bridges groups), colour clusters, fold away leaves, scrub the timeline with *as of*, and read the statistics panel.
* **Your Layout, Saved:** Arrange things the way your brain works and save the layout, per project. Export as PNG, GraphML or JSON.
* **Show in Graph:** Every detail dialog has a button that takes you straight to that entity, centred in the Entity Network.
* **Keyboard Friendly:** `/` finds, `0` fits, `?` lists the rest.
* **Big Projects Welcome:** Thousands of entities draw in about a second.

![Entity Network](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/entity-network.png)

Click someone and the details slide in on the side, with their links listed:

![Entity Network — details](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/entity-network-details.png)

And how *does* a hobbit end up connected to a wizard in a tower?

![Entity Network — shortest path](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/entity-network-path.png)

## 🗺️ Global Intelligence Map: "Pinning the Globe, One Lead at a Time"

Every good operative needs a world map. Ours is interactive and intelligent.

* **Geocoded Locations:** Pin addresses for residences, businesses, or clandestine meeting spots — geocoding is automatic, cached, and rate-limit friendly.
* **Clustered Markers:** Keeps your map from looking like a pin-cushion explosion.
* **Layer Toggles:** Wireless networks, properties, assets, transactions and photo locations *(v3.4)* each get their own toggleable map layer.
* **Person-Location Correlation:** Search a person, see their world — optionally including everyone they're connected to.

![Global Map](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/map.png)

## 📡 Wireless Network Intelligence: "War-driving, Meet Filing Cabinet"

* **Manual Entry or WiGLE KML Import:** Add networks one at a time or dump in a wardriving session.
* **Full Signal Dossier:** SSID, BSSID, encryption, signal strength, frequency bands up to WiFi 7 (2.4/5/6 GHz).
* **Entity Associations:** Link networks to the people and businesses that use them.
* **Map Integration:** Networks appear on the global map with WiFi icons.

![Wireless Networks](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/wireless.png)

## 📂 Case Management: "Juggling Investigations Like a Pro"

* **Multi-Case Support:** Handle multiple ongoing investigations simultaneously without crossing the streams (unless you want to).
* **Case-Specific Views:** Associate people, tasks, properties, and transactions to specific cases.
* **Status Tracking:** Active, On Hold, or Closed.

![Cases](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/cases.png)

## 🏢 Business Intelligence: "Know Thy Shell Company"

* **Business Profiles:** Type, industry, registration details, employees, and geocoded addresses.
* **Ownership & Venue Analytics:** Link owners, track which venues host the most meetings, and view per-business transaction ledgers.

![Businesses](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/businesses.png)

## 📎 Files & Evidence: "The Evidence Locker" *(new in v2.20)*

* **Attach Anything:** Bank statements, call records, PDFs, spreadsheets, screenshots. Attach them to a person's **Files** tab, or to the project as a whole.
* **One Locker Per Project:** The **Files** page lists every file in the project, including the ones attached to people, with whose they are.
* **Peek Without Downloading:** PDFs, images, text, CSV (as a table) and Word `.docx` preview right in GHOST. Old Russian-style exports in Windows-1251 are decoded automatically.
* **Chain of Custody Lite:** Every file gets a SHA-256 hash, and uploads, downloads, previews and deletions all land in the audit log.
* **Locked Tight:** Files follow project membership and are never on a public URL. Only the uploader, project owners and managers, or an admin can delete one.
* **Photos Tell Tales** *(v3.4)*: Upload a photo (JPEG, HEIC, PNG, TIFF, WebP) and GHOST reads what the camera wrote down: where (GPS, altitude, which way it faced), when (in the camera's own time zone), on what (camera, lens, software, serial numbers) and by whom (artist, copyright, title, keywords). It all shows next to the preview, even for HEIC photos your browser can't display.
* **From Photo to Map:** **Add to (person)'s locations** pins the spot on the person; **Show on the map** flies there. The Files page filters for photos **With a location**, and the map has a **Photo locations** layer.
* **Serial Numbers Snitch:** A camera's serial number is flagged as identifying one device, and it's searchable, so every photo from the same camera turns up together. (Metadata can be edited or stripped: treat it as a lead, not as proof.)

![Photo metadata](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/photo-metadata.png)

## 🧰 OSINT Tools & Integrations: "Your Digital Lockpicks & Crowbars" *(integrations new in v2.21)*

* **Generic Tools:** Your trusty bookmarks: name, link, category, tags, notes and status.
* **Integrated Tools:** Tools GHOST searches with **for you**. Nine come built in: crt.sh, Wayback Machine, Gravatar, IPinfo and urlscan.io need no key; Have I Been Pwned, Hunter.io, Shodan and VirusTotal want one.
* **Search From a Person:** Every OSINT data entry gets a 🔍 button, and **Search with tools** runs several identifiers through several tools in one go. Tick the findings you like and they're added to the person, marked *unverified*, with the tool, query and date.
* **Search the Records** *(v3.3)*: Advanced Search → **Saved records** searches every record your tools have saved, across your projects, shows the fields that matched and whose record it is. Phone numbers match however they were written.
* **Badges, Badges:** Each tool shows whether it's a *Link*, *Connected*, *Needs key* or *Disabled*, and who it's shared with.
* **Central Command:** Admins share tools with everyone or with chosen projects, decide whether users may add their own (private unless shared with their projects), and pick per tool between one shared API key or everyone bringing their own.
* **Keys Stay Secret:** API keys are stored encrypted and never shown again, not even to admins. Export your tool list with or without configuration; keys only travel encrypted with a passphrase.
* **Build Your Own** *(v2.22)*: The **integration builder** connects a new service without writing JSON. Paste an example request from its docs, test it live, and click the values you want. Community integrations live in the repo's [`integrations/`](https://github.com/elm1nst3r/GHOST-osint-crm/tree/main/integrations) folder; lawful sources only, no leaked-database services.

![OSINT Tools](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/tools.png)

## ✅ Task Management: "Even Super Spies Have To-Do Lists"

* **Track Actionable Items:** Create, update, and manage tasks right on the dashboard.
* **Status Flow:** Open, In Progress, On Hold, Attention/Issue, Done, Cancelled.

## 📝 Scratchpad: "Notes on the Back of Your Hand" *(new in v2.23)*

* **Always There:** A small floating notepad in a corner of every page. It follows you across pages and projects and keeps its text when closed.
* **Grab Anything:** Select text anywhere in GHOST and click **Add to scratchpad** (or press `Alt+Shift+A`). The note remembers where it came from, e.g. *Op Nightjar · People · Jane Doe*.
* **Markdown Inside:** Headings, lists, tables, code and links render nicely, and `- [ ]` tick boxes can actually be ticked.
* **Today's To-Dos:** The active project's open dashboard tasks sit at the top, ready to be ticked off.
* **Your Desk, Your Rules:** Drag it, resize it, pick a corner, colour, text size and how see-through it is when idle. On a phone it becomes a bottom sheet.
* **For Your Eyes Only:** Notes belong to your account alone: not shared with teammates or projects, not in the audit log or exports. Pasted images never load from the internet, so a sneaky tracking pixel can't phone home.
* **Not Your Thing?** Switch it off in **Settings → General**.

## 🌍 Languages & Looks: "Haunt in Your Mother Tongue"

* **Languages:** English, Russian, Persian, French, German, Spanish and Chinese (Simplified), picked in Settings → General. Persian runs right to left, and the whole interface mirrors with it. Translations are community-run on [Crowdin](https://crowdin.com/project/ghost-osint-crm) — volunteers welcome.
* **Appearance:** Light, dark or follow-the-system, colour themes (Matrix included, of course), accent colour, density and surface style. The sidebar folds down to icons when you need the room, and you can pick the page GHOST opens on.
* **Instance Branding:** Admins set the app name, logo and the default language and theme for everyone.

## 🤖 API, OpenAPI & MCP: "Teach the Robots to Haunt"

* **OpenAPI 3.1 Spec:** `GET /api/openapi.json` describes every endpoint — 127 operations at last count — generated from the same schemas that validate requests. Tests fail if a route sneaks in undocumented.
* **Interactive Reference:** Open `/api/docs` on your instance while signed in to browse the API and fire real requests with your own permissions. A read-only copy for the latest release lives at [elm1nst3r.github.io/GHOST-osint-crm](https://elm1nst3r.github.io/GHOST-osint-crm/).
* **Bundled MCP Server:** `mcp/ghost-mcp.js` exposes the GHOST API as ~100 tools for Claude Desktop, Claude Code, or any MCP-compatible client. It even refuses to create duplicate people unless you insist. See [mcp/README.md](https://github.com/elm1nst3r/GHOST-osint-crm/blob/main/mcp/README.md).

---
This toolkit should give you a clear edge. Next up, the [Operating Procedures](03_Operating-Procedures-‐-How-to-Haunt-Effectively).
