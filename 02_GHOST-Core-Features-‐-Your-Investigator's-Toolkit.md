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
* **In the Ledger and the Graph:** Wallets can send and receive transactions (tx hash included) and appear in the relationship graph next to people and businesses.
* **Honest Scope:** GHOST records the wallet and cites your sources. The actual chain analysis stays with the specialist tools.

## 🔗 Relationship Mapping: "Connecting the Dots, Red String Optional"

Channel your inner detective with our interactive relationship diagrams.

* **Visual Network Analysis:** See how your subjects are interconnected through an intuitive node-based graph — people *and* businesses.
* **Connection Types:** Family, Friend, Enemy, Associate, Employer, and more. (Yes, "Enemy" is an option, for when things get *really* interesting.)
* **Obsidian & Classic Views:** A slick dark graph view or the classic diagram, with filters, zoom, and a venue/transaction layer showing which businesses host the most activity.
* **Layers You Can Toggle:** Relationship layers switch on and off (or solo), so the family tree doesn't drown out the money trail.
* **Who Really Owns It:** Businesses can be owned by other businesses, and people can sit on boards — holding structures and governance ties get their own edges.
* **Real-time Updates:** Watch the web of connections grow as you input more data.

![Entity Network](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/entity-network.png)

## 🗺️ Global Intelligence Map: "Pinning the Globe, One Lead at a Time"

Every good operative needs a world map. Ours is interactive and intelligent.

* **Geocoded Locations:** Pin addresses for residences, businesses, or clandestine meeting spots — geocoding is automatic, cached, and rate-limit friendly.
* **Clustered Markers:** Keeps your map from looking like a pin-cushion explosion.
* **Layer Toggles:** Wireless networks, properties, assets, and transactions each get their own toggleable map layer.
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

## 🧰 OSINT Tools & Resources Arsenal: "Your Digital Lockpicks & Crowbars"

* **Tool Inventory:** Keep a categorized list of your favorite investigation tools with URLs, tags, and usage notes.
* **Status Tracking:** Mark tools as Active, Testing, Deprecated, or Offline.

![OSINT Tools](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/tools.png)

## ✅ Task Management: "Even Super Spies Have To-Do Lists"

* **Track Actionable Items:** Create, update, and manage tasks right on the dashboard.
* **Status Flow:** Open, In Progress, On Hold, Attention/Issue, Done, Cancelled.

## 🌍 Languages & Looks: "Haunt in Your Mother Tongue"

* **Six Languages:** English, French, German, Spanish, Chinese (Simplified) and Russian, picked in Settings → General. Translations are community-run on [Crowdin](https://crowdin.com/project/ghost-osint-crm) — volunteers welcome.
* **Appearance:** Light, dark or follow-the-system, plus accent colour, density and surface style.
* **Instance Branding:** Admins set the app name, logo and the default language and theme for everyone.

## 🤖 API, OpenAPI & MCP: "Teach the Robots to Haunt"

* **OpenAPI 3.1 Spec:** `GET /api/openapi.json` describes every endpoint — 127 operations at last count — generated from the same schemas that validate requests. Tests fail if a route sneaks in undocumented.
* **Interactive Reference:** Open `/api/docs` on your instance while signed in to browse the API and fire real requests with your own permissions. A read-only copy for the latest release lives at [elm1nst3r.github.io/GHOST-osint-crm](https://elm1nst3r.github.io/GHOST-osint-crm/).
* **Bundled MCP Server:** `mcp/ghost-mcp.js` exposes the GHOST API as ~100 tools for Claude Desktop, Claude Code, or any MCP-compatible client. It even refuses to create duplicate people unless you insist. See [mcp/README.md](https://github.com/elm1nst3r/GHOST-osint-crm/blob/main/mcp/README.md).

---
This toolkit should give you a clear edge. Next up, the [Operating Procedures](03_Operating-Procedures-‐-How-to-Haunt-Effectively).
