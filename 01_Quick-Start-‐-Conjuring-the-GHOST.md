# 🚀 Quick Start - Awakening the GHOST

Alright, agent, time to get GHOST operational. Whether you prefer the "push button, receive bacon" ease of Docker or the "I build my own IKEA furniture, blindfolded" approach of manual setup, we've got you covered.

## Mission Prerequisites

Before you dive in, make sure your loadout includes:

* **Node.js:** Version 16+ is your friend. We're modern like that.
* **PostgreSQL:** Version 13+ recommended. This is where all the juicy intel is stored.
* **Docker & Docker Compose (Recommended):** For the smoothest deployment experience.
* **A Healthy Sense of Paranoia:** Essential for any investigator.
* **Coffee:** Copious amounts. This is non-negotiable.
* **Your Terminal / Command Line:** Your primary interface to the digital ether.

## The "Easy Button" - Docker Deployment 🐳

For those who want to get up and running faster than a greased-up data packet:

1.  **Clone the Repository:**
    ```bash
    git clone <your-repo-url-here>
    cd osint-crm
    ```
2.  **Unleash Docker Compose:**
    This command builds the images and starts the frontend, backend, and database services.
    ```bash
    docker-compose up --build
    ```
    *(Seriously, that's it. Docker handles the heavy lifting. Grab a donut.)*

    * Your GHOST Frontend should materialize at `http://localhost:8080` (or the port you've configured).
    * The Backend API will be lurking at `http://localhost:3001`.
    * The PostgreSQL database will be accessible on port `5432`.

    Check the `docker-compose.yml` file for details on service names (`osint-crm-frontend`, `osint-crm-backend`, `osint-crm-db`) and environment variable configurations.

## The "Hands-On" Approach - Manual Setup

Feeling adventurous? Or maybe you just like to watch the `npm install` progress bars. Here's the manual path:

### 1. Database Setup 🐘

* Create a PostgreSQL database. Give it an inconspicuous name; "TotallyNotAnInvestigationDB" is a classic.
* Note down your database user, password, and database name. You'll need these for the backend.

### 2. Backend Configuration ⚙️

Navigate to your `backend` directory:

* **Install Dependencies:**
    ```bash
    cd backend
    npm install
    ```
* **Environment Variables:**
    Copy the example environment file and customize it with your database credentials (and any other secrets).
    ```bash
    cp .env.example .env
    # Now, open .env and edit it with your details.
    ```
    Ensure `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, and `DB_PORT` match your PostgreSQL setup. The `DB_HOST` for a local setup is typically `localhost`.
* **Initialize Database Schema:**
    This command runs the necessary scripts to create tables and set up your database structure.
    ```bash
    npm run db:init
    ```
    *(If the database gods are pleased, this will complete without a hitch.)*
* **Start the Backend Server:**
    ```bash
    npm start
    ```
    By default, it runs on `http://localhost:3001` (or the `PORT` specified in your `.env`).

### 3. Frontend Configuration 🖥️

In a new terminal, navigate to your `frontend` directory:

* **Install Dependencies:**
    ```bash
    cd frontend
    npm install
    ```
* **Start the Frontend Development Server:**
    ```bash
    npm start
    ```
    The GHOST interface should now be accessible, typically at `http://localhost:3000`.

---

Once everything is up and running, you should be able to access the GHOST application via your browser. If you see a login screen or the main dashboard, congratulations, you've successfully awakened the GHOST! If not, consult the troubleshooting spirits (or the error logs).