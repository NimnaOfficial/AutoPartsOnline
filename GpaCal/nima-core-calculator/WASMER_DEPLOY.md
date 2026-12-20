# 🚀 ANY GPA Core — Wasmer Edge Deployment Guide

This guide walks you through deploying **ANY GPA Core** to [Wasmer Edge](https://wasmer.io/edge).

> ⚠️ Prerequisite: Install the Wasmer CLI (`wasmer login`) before starting.

---

## 1. File Structure (Wasmer-Ready)

```
nima-core-calculator/
├── wasmer.toml              # Wasmer deployment manifest (created)
├── .env.example             # Environment variable template (created)
├── .gitignore               # Excludes config.php & secrets
├── src/
│   ├── index.php            # Wasmer entry point / front controller (created)
│   ├── index.html           # SPA frontend
│   ├── engine.js            # Client-side engine
│   ├── style.css            # Stylesheet
│   ├── api.php              # REST API router
│   ├── db.php               # PDO connection (env-var ready)
│   ├── config.php           # AI keys & config (env-var ready)
│   ├── php.ini              # PHP config for Wasmer (created)
│   ├── database.sql         # MySQL schema (import this to your DB)
│   ├── favicon.ico
│   └── LICENSE
└── trash/
    └── admin.php            # Legacy admin panel (not used in production)
```

---

## 2. Database Setup (External MySQL Required)

Wasmer Edge is **stateless** and cannot run a local MySQL instance. You must provision an external MySQL database:

- [Supabase](https://supabase.com) (PostgreSQL-compatible MySQL option)
- [FreeDB](https://freedb.tech)
- [PlanetScale](https://planetscale.com)
- [Aiven](https://aiven.io)
- Or any remote MySQL host

### 2.1 Import the Schema

Run `src/database.sql` against your remote MySQL instance:

```bash
mysql -h YOUR_DB_HOST -u YOUR_DB_USER -p any_gpa_core < src/database.sql
```

This creates:
- `grading_systems` — university grading frameworks
- `grade_rules` — grade → point mappings (cascades on delete)
- `direct_messages` — contact form ledger

And seeds default systems: Standard 4.0, NIBM HND, UK Honours.

---

## 3. Configure Environment Variables

Wasmer injects secrets at deploy time. Set them with the Wasmer CLI:

```bash
# Authenticate
wasmer login

# Database
wasmer secrets set DB_HOST "your-mysql-host.example.com"
wasmer secrets set DB_PORT "3306"
wasmer secrets set DB_NAME "any_gpa_core"
wasmer secrets set DB_USER "your_db_user"
wasmer secrets set DB_PASS "your_db_password"

# App environment
wasmer secrets set APP_ENV "production"

# Gemini AI keys (set as many as you have, for failover rotation)
wasmer secrets set GEMINI_API_KEY_1 "your_key_1"
wasmer secrets set GEMINI_API_KEY_2 "your_key_2"
wasmer secrets set GEMINI_API_KEY_3 "your_key_3"
wasmer secrets set GEMINI_API_KEY_4 "your_key_4"
wasmer secrets set GEMINI_API_KEY_5 "your_key_5"

# Admin password hash
# Generate with: php -r "echo password_hash('your_secure_password', PASSWORD_DEFAULT);"
wasmer secrets set ADMIN_PASSWORD_HASH "$2y$10$..."

# Web3Forms contact key
wasmer secrets set WEB3FORMS_ACCESS_KEY "your_key"

# CORS origin (your Wasmer deployment URL)
wasmer secrets set CORS_ORIGIN "https://your-app.wasmer.app"
```

> 💡 All secrets are read by `db.php` and `config.php` via `getenv()`, so no code changes are needed between local and Wasmer.

---

## 4. Update `wasmer.toml`

Edit `wasmer.toml` before deploying:

| Field | Action |
|-------|--------|
| `deploy.url` | Set to your Wasmer app URL (you'll get this after first deploy) |
| `network.outbound` | Add your external MySQL host (TCP or HTTPS) |
| `env.*` | These are placeholders — real values go in Wasmer secrets (above) |
| `[package].author` | Update with your name/email |

---

## 5. Deploy

```bash
# From the project root
wasmer deploy
```

Wasmer will:
1. Package the PHP source as WebAssembly (WASI)
2. Provision an Edge container listening on `0.0.0.0:8080`
3. Inject your secrets as environment variables
4. Assign a production URL (e.g. `https://any-gpa-core.wasmer.app`)

---

## 6. Verify Deployment

After deploy, test these endpoints:

| Endpoint | Method | Expected |
|----------|--------|----------|
| `https://your-app.wasmer.app/` | GET | SPA loads (AnyGPA calculator UI) |
| `https://your-app.wasmer.app/api.php?action=get_systems` | GET | JSON list of grading systems |
| `https://your-app.wasmer.app/api.php?action=get_rules&id=1` | GET | JSON grade rules for system 1 |
| `https://your-app.wasmer.app/src/style.css` | GET | CSS file served |

---

## 7. Admin ("God Mode") Access

1. Open the app and type `admin` (keyboard sequence) anywhere outside input fields.
2. Type `I UNDERSTAND` in the security phrase field.
3. Login with username `admin` and the password whose hash you set in `ADMIN_PASSWORD_HASH`.

> 🔒 Default dev password was `0000`. **Change it before production.**

---

## 8. AI Marksheet Scanner

The AI scan feature requires at least one valid Gemini API key:

1. Get a key at [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Set it via `wasmer secrets set GEMINI_API_KEY_1 "..."`.
3. Upload a transcript image/PDF in the app → AI extracts course names and grades.

If all 5 keys are unconfigured or fail, the AI scan returns a graceful error instead of crashing.

---

## 9. Local Development (XAMPP)

To test locally before deploying to Wasmer:

1. Copy `.env.example` → `.env` and fill in your local DB + Gemini key.
2. Start Apache + MySQL in XAMPP.
3. Import `src/database.sql` into database `any_gpa_core`.
4. Visit `http://localhost/nima-core-calculator/src/index.html`.

> Note: Local XAMPP uses port `3306` by default. Wasmer uses `DB_PORT` from env (also `3306`).

---

## 10. Security Checklist (Before Production)

- [ ] `ADMIN_PASSWORD_HASH` set to a strong bcrypt hash (not the default `0000`)
- [ ] `GEMINI_API_KEY_*` values are real and not placeholders
- [ ] `CORS_ORIGIN` set to your actual Wasmer domain (not `*`)
- [ ] `APP_ENV=production`
- [ ] `config.php` is **not** tracked in git (excluded by `.gitignore`)
- [ ] External MySQL uses TLS/SSL if supported
- [ ] Database user has least-privilege access (only `any_gpa_core` database)

---

## 11. Troubleshooting

| Issue | Fix |
|-------|-----|
| `Database Connection Failed` | Verify `DB_HOST`/`DB_PORT`/`DB_USER`/`DB_PASS` secrets; ensure remote MySQL allows Wasmer's outbound IP. |
| `AI service unavailable` | Set at least one `GEMINI_API_KEY_*` secret; check key validity at Google AI Studio. |
| `404 on /api.php` | Ensure `src/index.php` entry point is deployed and `wasmer.toml` `entry` points to it. |
| `CORS error` | Set `CORS_ORIGIN` to your Wasmer URL; `APP_ENV=production`. |
| `Admin login fails` | Verify `ADMIN_PASSWORD_HASH` matches your password (use `password_verify`). |

---

## 12. Undeploy / Remove

```bash
wasmer remove any-gpa-core
```

---

**Author:** Nimna Official — https://github.com/NimnaOfficial
