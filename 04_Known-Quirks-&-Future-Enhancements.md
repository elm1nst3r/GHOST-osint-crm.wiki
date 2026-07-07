# 📈 Known Quirks & Future Enhancements - The Roadmap Ahead

Even the most sophisticated GHOSTs have their little eccentricities. We believe in transparency, so here's what to watch out for and what we're tinkering with in the lab.

*(Updated for v2.8.0, July 2026.)*

## Graduated from This Page 🎓

A moment of silence for former quirks that are no longer quirks:

* ~~"Loads all data upfront like a data dump from the Matrix"~~ — the people list now **paginates** (100 records at a time) and long lists are **virtualized** with react-window.
* ~~"Map gets slow past 200 locations"~~ — markers are **clustered** and geocoding results are **cached in the database**.
* ~~"User roles & permissions someday"~~ — admin/user roles, session revocation, audit logs, and a proper password policy all shipped.
* ~~"Advanced search optimizations"~~ — results are capped and indexed; the browser no longer files for early retirement.

## Current Operational Parameters

GHOST is a single-operator tool, not a data warehouse. It's comfortable up to roughly:

* **People:** ~5,000 records
* **Wireless networks:** ~10,000
* **Map locations:** ~1,000
* **Relationship nodes:** ~500

Beyond that it won't explode, but the graph view may start doing its HAL 9000 impression.

## Known Quirks

* **Rate limiters are in-process.** Running multiple backend replicas? Configure a shared store (Redis/pg) in `backend/middleware/rateLimiters.js`, or the limiters will each keep their own score.
* **Geocoding uses public Nominatim.** It's rate-limited (with caching to compensate) and occasionally shrugs at creative addresses. Failures are non-fatal and tell you why.
* **`NODE_ENV=production` + plain HTTP = eternal logout.** The Secure cookie only travels over HTTPS. See the [Quick Start](01_Quick-Start-‐-Conjuring-the-GHOST) warning.
* **No formal migration system yet** — the schema self-creates and self-extends on startup (`CREATE TABLE IF NOT EXISTS` all the way down). A proper migration tool is tracked in [issue #48](https://github.com/elm1nst3r/GHOST-osint-crm/issues/48).

## 🔮 Future Enhancements - What's Brewing in the Lab

Our digital Q Branch is always buzzing. On the bench:

- [ ] **Transaction analytics, phase 2:** cross-venue influence leaderboards and trend analysis.
- [ ] **Historical asset positions:** reconstruct where a moving asset was at each transaction from its holder's travel history.
- [ ] **Bulk import** for transactions and assets.
- [ ] **Proper database migrations** (issue #48).
- [ ] **Data import/export encryption:** digital Kevlar for your case files.
- [ ] **Further performance improvements** across the board.

Stay tuned, agents. The GHOST is always evolving!
