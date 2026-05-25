# ⚔ GuildReview

Community-driven, transparent guild ratings for World of Warcraft.

**Stack:** Node.js · Express · PostgreSQL · Railway

---

## Project structure

```
guildreview/
├── server/
│   ├── index.js              # Express app entry point
│   ├── db/
│   │   ├── index.js          # PostgreSQL connection pool
│   │   └── migrate.js        # Schema migration (run once)
│   ├── routes/
│   │   ├── auth.js           # Battle.net OAuth routes
│   │   ├── guilds.js         # Guild search & lookup
│   │   └── reviews.js        # Review CRUD + cooldown
│   ├── services/
│   │   ├── battlenet.js      # OAuth token exchange
│   │   └── wow.js            # Raider.io + WoW Profile API
│   └── middleware/
│       └── auth.js           # Session auth middleware
├── public/
│   └── index.html            # Full frontend (single file)
├── .env.example              # Copy to .env and fill in
├── package.json
└── README.md
```

---

## Local development setup

### 1. Prerequisites

- Node.js 18+ — https://nodejs.org
- PostgreSQL 14+ — https://postgresql.org/download
- A Battle.net developer account — https://develop.battle.net

### 2. Clone and install

```bash
git clone https://github.com/yourname/guildreview.git
cd guildreview
npm install
```

### 3. Set up the database

Create a local Postgres database:

```bash
psql -U postgres
CREATE DATABASE guildreview;
\q
```

### 4. Configure environment variables

```bash
cp .env.example .env
```

Open `.env` and fill in:

| Variable | Where to get it |
|---|---|
| `DATABASE_URL` | `postgresql://postgres:password@localhost:5432/guildreview` |
| `SESSION_SECRET` | Run: `node -e "console.log(require('crypto').randomBytes(64).toString('hex'))'" |
| `BNET_CLIENT_ID` | https://develop.battle.net/access/clients → Create Client |
| `BNET_CLIENT_SECRET` | Same page as above |
| `BNET_REDIRECT_URI` | `http://localhost:3000/auth/battlenet/callback` (for local dev) |

### 5. Set up Battle.net OAuth (important)

1. Go to https://develop.battle.net/access/clients
2. Click **Create Client**
3. Fill in:
   - **Client Name:** GuildReview
   - **Redirect URIs:** `http://localhost:3000/auth/battlenet/callback`
   - **Service URL:** `http://localhost:3000`
4. Copy the **Client ID** and **Client Secret** into your `.env`
5. For production, add your live URL as an additional redirect URI

### 6. Run the migration

This creates all database tables:

```bash
npm run db:migrate
```

### 7. Start the dev server

```bash
npm run dev
```

Visit http://localhost:3000 — you should see the GuildReview site.

---

## Deploying to Railway (recommended)

Railway gives you a live URL, managed Postgres, and auto-deploys from GitHub in about 5 minutes.

### Step 1 — Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/yourname/guildreview.git
git push -u origin main
```

### Step 2 — Create a Railway project

1. Go to https://railway.app and sign in with GitHub
2. Click **New Project → Deploy from GitHub repo**
3. Select your `guildreview` repository
4. Railway detects Node.js automatically

### Step 3 — Add a PostgreSQL database

1. In your Railway project, click **New → Database → PostgreSQL**
2. Railway automatically sets `DATABASE_URL` in your environment — you don't need to copy it manually

### Step 4 — Set environment variables

In Railway → your service → **Variables**, add:

```
SESSION_SECRET       = (generate with the crypto command above)
BNET_CLIENT_ID       = (from develop.battle.net)
BNET_CLIENT_SECRET   = (from develop.battle.net)
BNET_REDIRECT_URI    = https://your-app.railway.app/auth/battlenet/callback
APP_URL              = https://your-app.railway.app
NODE_ENV             = production
```

> Your Railway domain is shown in the service settings. It looks like `your-app.railway.app`.

### Step 5 — Run the migration on Railway

In Railway → your service → **Settings → Deploy**, add a one-time start command:

```
npm run db:migrate && npm start
```

After the migration runs successfully, change it back to just:

```
npm start
```

### Step 6 — Update Battle.net redirect URI

1. Go back to https://develop.battle.net/access/clients
2. Edit your client
3. Add `https://your-app.railway.app/auth/battlenet/callback` as an additional redirect URI

### Step 7 — Deploy

Push any change to `main` — Railway auto-deploys. Or click **Deploy** manually in the dashboard.

Your site is live. ✓

---

## Seeding guilds

Before launch, populate the database with every guild from Blizzard's API.

### Step 1 — Run the migration first (if you haven't already)

```bash
npm run db:migrate
```

### Step 2 — Seed guilds

**Seed one region first to test everything works:**
```bash
npm run db:seed:us
```

You'll see output like:
```
⚔  GuildReview — Guild Seeder
════════════════════════════════════════

▸ Region: US
  Found 241 realm(s)
  → Area 52                        12,847 guilds
  → Illidan                         9,203 guilds
  → Stormrage                       8,441 guilds
  ...

✓ Done. 1,847,293 guilds across 241 realms.
```

**Seed all regions (takes 20–40 minutes):**
```bash
npm run db:seed
```

**Seed a specific realm only (fastest, good for testing):**
```bash
node server/db/seed.js --region US --realm area-52
```

### Step 3 — Set up weekly sync

Guilds get created and disbanded constantly. The sync script re-fetches any realm not updated in 7+ days:

**On Railway** — add a Cron service:
1. In your Railway project, click **New → Cron**
2. Set the schedule to `0 3 * * 0` (every Sunday at 3am)
3. Set the command to `node server/db/sync.js`

**On a local machine** — add to crontab:
```bash
crontab -e
# Add this line:
0 3 * * 0 cd /path/to/guildreview && node server/db/sync.js
```

### How many guilds to expect

| Region | Realms | Approx. guilds |
|--------|--------|----------------|
| US     | ~241   | 1.5–2 million  |
| EU     | ~271   | 1.5–2 million  |
| KR     | ~26    | 100–200k       |
| TW     | ~26    | 100–200k       |

> The seeder is safe to re-run. It uses `ON CONFLICT DO UPDATE` so existing guilds are updated, not duplicated.

---

## API reference

### Auth
| Method | Route | Description |
|---|---|---|
| GET | `/auth/battlenet` | Redirect to Battle.net OAuth |
| GET | `/auth/battlenet/callback` | OAuth callback (Blizzard redirects here) |
| GET | `/auth/me` | Get current session user |
| POST | `/auth/logout` | Clear session |

### Guilds
| Method | Route | Description |
|---|---|---|
| GET | `/api/guilds?region=US&server=Area+52&q=liquid` | Search guilds |
| GET | `/api/guilds/:id` | Single guild with ratings |
| POST | `/api/guilds/lookup` | Fetch guild from Raider.io + upsert |
| GET | `/api/guilds/top/rated` | Top 10 by overall rating (sidebar) |
| GET | `/api/guilds/top/category` | Category leaders (sidebar) |

### Reviews
| Method | Route | Description |
|---|---|---|
| GET | `/api/reviews?guildId=X&type=verified&sortBy=humor&order=desc` | Paginated reviews |
| POST | `/api/reviews` | Submit a review |
| GET | `/api/reviews/cooldown?guildId=X` | Check cooldown status |
| GET | `/api/reviews/stats` | Global site stats |

---

## Security notes

- **Battle.net credentials** are never transmitted to GuildReview servers. The OAuth handshake happens on Blizzard's infrastructure. We receive only a short-lived access token, immediately hash it (SHA-256 + server secret), and discard the raw token.
- **Sessions** are stored server-side in PostgreSQL via `connect-pg-simple`. The browser only holds a signed, HttpOnly, SameSite=Lax cookie.
- **Review cooldowns** are enforced server-side — they cannot be bypassed by clearing cookies.
- **SQL injection** is prevented throughout via parameterized queries. Sort column names are whitelisted explicitly.
- **Rate limiting** is applied at the API level (100 req/15min globally, 10 review submissions/hour per IP).
- **Helmet.js** sets secure HTTP headers including a strict Content Security Policy.

---

## Customisation

### Adding WoW realms
Edit `REGIONS` in `public/index.html`. The full realm list can be fetched from the Blizzard API:
```
GET https://us.api.blizzard.com/data/wow/realm/index?namespace=dynamic-us&locale=en_US
```

### Changing the review cooldown
In `server/routes/reviews.js`, change `COOLDOWN_DAYS = 7` to any value.

### Enabling guild history depth
`server/services/wow.js` currently checks current guild membership. To check historical membership (characters who left a guild), you'd need to integrate with WoWProgress's guild history endpoint or store historical data yourself as players visit.

---

## License

MIT — do whatever you want, just don't use it to review bomb guilds.