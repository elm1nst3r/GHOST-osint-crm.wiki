# 🚀 Quick Start - Awakening the GHOST

Alright, agent, time to get GHOST operational. Docker does the heavy lifting these days — the "I build my own IKEA furniture, blindfolded" manual path still exists, but even we use the easy button.

## Mission Prerequisites

Before you dive in, make sure your loadout includes:

* **Docker & Docker Compose:** The recommended (and frankly, easiest) deployment path.
* **`openssl`:** For generating secrets. Preinstalled on macOS/Linux.
* **A Healthy Sense of Paranoia:** Essential for any investigator.
* **Coffee:** Copious amounts. This is non-negotiable.

*(Manual setup? Node.js 18+ and PostgreSQL 15+. See the [README](https://github.com/elm1nst3r/GHOST-osint-crm#-manual-setup) for the full ritual.)*

## The "Easy Button" - Docker Deployment 🐳

1. **Clone the Repository:**
    ```bash
    git clone https://github.com/elm1nst3r/GHOST-osint-crm.git
    cd GHOST-osint-crm
    ```

2. **Generate Your Secrets:**
    GHOST refuses to start without a `SESSION_SECRET` and a strong `DB_PASSWORD` — no defaults, no `changeme`, no mercy. One command sets up everything:
    ```bash
    printf "DB_PASSWORD=$(openssl rand -base64 24)\nSESSION_SECRET=$(openssl rand -base64 32)\nDB_USER=postgres\nDB_NAME=osint_crm_db\nDB_HOST=db\nDB_PORT=5432\nNODE_ENV=development\nPORT=3001\nFRONTEND_URL=http://localhost:8080\n" > .env
    ```

    The bundled PostgreSQL container comes along by default. Bringing your own PostgreSQL server instead? Point the `DB_*` values at it and add `COMPOSE_FILE=docker-compose.yml:docker-compose.external-db.yml` to `.env`, which keeps the bundled one in its coffin.

3. **Unleash Docker Compose:**
    ```bash
    docker compose pull
    docker compose up -d
    ```
    *(Seriously, that's it. Prebuilt images, no compiling. Grab a donut while `docker compose ps` works its way to `(healthy)`.)*

    **Rather build it yourself?** The prebuilt images run on both amd64 and ARM (Apple Silicon, Raspberry Pi), but you can always build from source — a slightly longer donut break:
    ```bash
    docker compose up --build -d
    ```

    * Your GHOST Frontend materializes at `http://localhost:8080`.
    * The Backend API lurks at `http://localhost:3001`.
    * PostgreSQL stays hidden inside the Docker network — not exposed to the host, because we're security-conscious like that.

4. **Create Your First Admin:**
    There are **no default credentials**. (There used to be. We got better.)
    ```bash
    docker exec osint-crm-backend node scripts/createAdminSimple.js admin MyStr0ngPassw0rd
    ```
    Password rules: 12+ characters, mixed case, at least one digit, and nothing from the "most hacked passwords of all time" list.

5. **Log In:**

    ![GHOST Login](https://raw.githubusercontent.com/wiki/elm1nst3r/GHOST-osint-crm/images/login.png)

    If you see the login screen, congratulations — you've successfully awakened the GHOST. The database schema builds and upgrades itself at startup (migrations run automatically; no database gods to appease).

6. **Pick a Project:**
    After signing in, GHOST asks you to choose or create a **project**. Every record belongs to exactly one — it's the wall around an investigation.

7. **Summon some company (optional):**
    An empty GHOST is a lonely GHOST. The repo ships a ready-made investigation to haunt: [`test-data/middle-earth.json`](https://github.com/elm1nst3r/GHOST-osint-crm/tree/main/test-data), a *Lord of the Rings* case file with 22 people, their relationships, locations (at the New Zealand filming spots, so the map shows real places), businesses, assets with a chain of custody, transactions, wireless networks and saved records. Create an empty project, select it, and import the file as an admin under **Settings → Import / Export**. All the screenshots in this wiki use it. Done exploring? Delete the project and Middle-earth goes back into the mist.

## 🔄 Updating

```bash
git pull
docker compose pull && docker compose up -d    # or: docker compose up --build -d
```
GHOST shows a banner when a new release is out. It never updates itself — that stays your call. The check can be switched off in Settings → General.

## ⚠️ One Important Haunting Note (HTTPS)

If you set `NODE_ENV=production`, the session cookie is marked `Secure` and **only travels over HTTPS**. Run production mode over plain HTTP and the browser silently drops the cookie — login "succeeds" but you stay logged out, forever, like an actual ghost. For local tinkering keep `NODE_ENV=development`; for real deployments put a TLS-terminating reverse proxy in front. Details in [SECURITY.md](https://github.com/elm1nst3r/GHOST-osint-crm/blob/main/SECURITY.md).

---

Something not working? Consult the troubleshooting spirits: `docker compose logs backend`, then the [README troubleshooting section](https://github.com/elm1nst3r/GHOST-osint-crm#-support--troubleshooting), then [open an issue](https://github.com/elm1nst3r/GHOST-osint-crm/issues).
