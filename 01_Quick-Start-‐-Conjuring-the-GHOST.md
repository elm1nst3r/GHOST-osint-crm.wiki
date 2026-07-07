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

3. **Unleash Docker Compose:**
    ```bash
    docker compose up --build -d
    ```
    *(Seriously, that's it. Docker handles the heavy lifting. Grab a donut while `docker compose ps` works its way to `(healthy)`.)*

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

    If you see the login screen, congratulations — you've successfully awakened the GHOST. The database schema creates itself on first startup (no `db:init`, no manual migrations, no database gods to appease).

## ⚠️ One Important Haunting Note (HTTPS)

If you set `NODE_ENV=production`, the session cookie is marked `Secure` and **only travels over HTTPS**. Run production mode over plain HTTP and the browser silently drops the cookie — login "succeeds" but you stay logged out, forever, like an actual ghost. For local tinkering keep `NODE_ENV=development`; for real deployments put a TLS-terminating reverse proxy in front. Details in [SECURITY.md](https://github.com/elm1nst3r/GHOST-osint-crm/blob/main/SECURITY.md).

---

Something not working? Consult the troubleshooting spirits: `docker compose logs backend`, then the [README troubleshooting section](https://github.com/elm1nst3r/GHOST-osint-crm#-support--troubleshooting), then [open an issue](https://github.com/elm1nst3r/GHOST-osint-crm/issues).
