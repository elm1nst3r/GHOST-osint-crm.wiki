# 🛠️ Core Features - Your Investigator's Toolkit

GHOST isn't just a pretty interface; it's packed with features designed to streamline your investigative workflow. Here's a rundown of your primary gadgets. *(All data in these screenshots is fictional — no consultants were harmed in the making of this wiki.)*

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

## 🔗 Relationship Mapping: "Connecting the Dots, Red String Optional"

Channel your inner detective with our interactive relationship diagrams.

* **Visual Network Analysis:** See how your subjects are interconnected through an intuitive node-based graph — people *and* businesses.
* **Connection Types:** Family, Friend, Enemy, Associate, Employer, and more. (Yes, "Enemy" is an option, for when things get *really* interesting.)
* **Obsidian & Classic Views:** A slick dark graph view or the classic diagram, with filters, zoom, and a venue/transaction layer showing which businesses host the most activity.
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

## 🤖 API, OpenAPI & MCP: "Teach the Robots to Haunt" *(new in v2.7)*

* **OpenAPI 3.1 Spec:** `GET /api/openapi.json` describes all 54 API paths, generated from the same schemas that validate requests — the docs literally cannot drift from reality.
* **Bundled MCP Server:** `mcp/ghost-mcp.js` exposes the entire GHOST API as ~86 tools for Claude Desktop, Claude Code, or any MCP-compatible client. It even refuses to create duplicate people unless you insist. See [mcp/README.md](https://github.com/elm1nst3r/GHOST-osint-crm/blob/main/mcp/README.md).

---
This toolkit should give you a clear edge. Next up, the [Operating Procedures](03_Operating-Procedures-‐-How-to-Haunt-Effectively).
