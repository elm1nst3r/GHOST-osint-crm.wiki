# 📈 Known Quirks & Future Enhancements - The Roadmap Ahead

Even the most sophisticated GHOSTs have their little eccentricities. We believe in transparency, so here's what to watch out for and what we're tinkering with in the lab.

*(Updated for v3.6.0, December 2026.)*

## Graduated from This Page 🎓

A moment of silence for former quirks that are no longer quirks:

* ~~"Loads all data upfront like a data dump from the Matrix"~~ — the people list now **paginates** (100 records at a time) and long lists are **virtualized** with react-window.
* ~~"Map gets slow past 200 locations"~~ — markers are **clustered** and geocoding results are **cached in the database**.
* ~~"User roles & permissions someday"~~ — admin/user roles, session revocation, audit logs, and a proper password policy all shipped.
* ~~"No formal migration system"~~ — schema changes are proper **Knex migrations** since v2.9, applied automatically at startup.
* ~~"Everyone sees everything"~~ — **projects** isolate investigations, with per-project Owner, Manager and Investigator roles.
* ~~"Geocoding uses public Nominatim, take it or leave it"~~ — still the default, but admins can switch to **Yandex or LocationIQ** in Settings.
* ~~"Advanced search optimizations"~~ — results are capped and indexed; the browser no longer files for early retirement.
* ~~"Search only knows names"~~ — **full-text search** over every record type, from Ctrl/⌘+K, phone numbers in any spelling included.
* ~~"The export forgets the wallets and half the links"~~ — export 1.5 *(v3.4.1)* keeps relationships, crypto wallets and wallet transactions, and exports one project or all.
* ~~"Hit the rate limit, get thrown out"~~ — since v3.4.1 GHOST waits it out with a countdown instead of showing the sign-in screen.
* ~~"Prebuilt images are amd64-only"~~ — images are **multi-arch** (amd64 + arm64) since v3.0; Apple Silicon and Raspberry Pis can `docker compose pull` like everyone else.

## Current Operational Parameters

GHOST is a small-team tool, not a data warehouse. It's comfortable up to roughly:

* **People:** ~5,000 records
* **Wireless networks:** ~10,000
* **Map locations:** ~1,000
* **Graph:** ~5,000 entities (drawn in about a second; above 500 it switches to a quicker, rougher layout)

Beyond that it won't explode, but things may start doing their HAL 9000 impression.

## Known Quirks

* **Rate limiters are in-process.** Running multiple backend replicas? Configure a shared store (Redis/pg) in `backend/middleware/rateLimiters.js`, or the limiters will each keep their own score.
* **Public geocoders shrug sometimes.** Requests are rate-limited (with caching to compensate) and creative addresses may come back empty. Failures are non-fatal and tell you why.
* **The JSON export moves investigations; it is not a full backup.** Since v3.4.1 it carries every record and every link (wallets and relationships included), but users, project members, uploaded files' contents, scratchpad notes and API keys stay out on purpose, and integrated tools come back as plain links. For a real backup, `pg_dump` the database **and** back up the `files_data` volume.
* **Importing the same file twice creates everything twice.** Every record gets a new id and GHOST doesn't look for duplicates. Try new files in an empty project.
* **Reports don't show link evidence yet.** It's on the person and in the graph, but not in the generated documents.
* **Changing `SESSION_SECRET` makes stored API keys unreadable.** Integrated tools then show *Needs key* until someone re-enters it. Set `SECRETS_KEY` before adding keys if you rotate secrets.
* **crt.sh has moods.** It can take 40+ seconds or answer with an error; try again later.
* **`NODE_ENV=production` + plain HTTP = eternal logout.** The Secure cookie only travels over HTTPS. See the [Quick Start](01_Quick-Start-‐-Conjuring-the-GHOST) warning.

## 🔮 Future Enhancements - What's Brewing in the Lab

Our digital Q Branch is always buzzing. On the bench:

- [ ] **Transaction analytics, phase 2:** cross-venue influence leaderboards and trend analysis.
- [ ] **Historical asset positions:** reconstruct where a moving asset was at each transaction from its holder's travel history.
- [ ] **Bulk import** for transactions and assets.
- [ ] **Data import/export encryption:** digital Kevlar for your case files.
- [ ] **Further performance improvements** across the board.

Stay tuned, agents. The GHOST is always evolving!
