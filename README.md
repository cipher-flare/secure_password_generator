# 🔐 Secure Password Generator

A modern, self-hosted web application that creates **cryptographically secure passwords** with a polished dark UI, real-time entropy analysis, crack-time estimation, and per-password auditing. Generation runs locally in the browser via the **Web Crypto API**; a Flask backend provides a parallel API and serves the assets.

> The previous version of this project was a single-file Tkinter desktop app. It is preserved under [`archive/`](archive/) for reference.

---

## ✨ Features

### Core (preserved from the Tkinter version)
- **Length control** — 4 to 128 characters, validated.
- **Character categories** — Uppercase, Lowercase, Numbers, Special Characters.
- **Multiple passwords at once** — generate 1 – 50 in a single click.
- **Category guarantee** — every selected character set is guaranteed to appear at least once.
- **Cryptographically secure** — Web Crypto API in the browser, Python `secrets` module on the server.
- **Strength indicator** — Weak / Medium / Strong / Very Strong with color coding.
- **Copy to clipboard** with a 30-second auto-clear (defense-in-depth).
- **Password history** stored in `localStorage` (never sent to a server).

### New — cybersecurity-tool polish
- **Live entropy preview** that updates as you drag the length slider.
- **Crack-time estimator** in human-readable buckets (Instant → Centuries), based on 10 B guesses/sec.
- **NIST SP 800-63B-style 0-8 strength bar** with explicit reasoning.
- **zxcvbn-lite auditor** — flags keyboard rows, repeats, sequences, and common leet passwords.
- **"Audit my password" mode** — type any password to get detailed feedback.
- **Breach-check stub** — computes a local SHA-1 prefix and shows what a real HaveIBeenPwned k-anonymity call would look like (no network call by default).
- **Per-password regenerate** — re-roll a single result without re-running the whole batch.
- **Avoid ambiguous characters** option (`0OoIl1|`).
- **Export / import history** as JSON.
- **Masked history with click-to-reveal**, `CONFIDENTIAL` watermark.
- **Keyboard shortcuts** — `G` to generate, `C` to copy first result, `?` for hints.
- **Auto-blur** when the tab is hidden for >30 s (kiosk-safe).
- **Dark modern UI** — custom palette, grid backdrop, gradient primary button, monospaced password output, focus rings, accessible skip link, `prefers-reduced-motion` support.
- **Hardened headers** — CSP `default-src 'self'`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `Permissions-Policy`.
- **Offline-capable** — no CDNs, no external fonts, no telemetry.

---

## 🧩 Modules Used

### Backend (Python)
| Module             | Purpose |
| ------------------ | ------- |
| `flask`            | HTTP server and templating |
| `password_core`    | Pure password generation, validation, strength, entropy logic (no Flask import) |
| `secrets`          | Cryptographically secure RNG (server-side generator) |
| `string`           | Character set constants |
| `re`               | Input validation and strength classification |
| `math`             | Entropy calculation (`log2`) |
| `os`               | Environment-driven config (host/port/version) |

### Frontend (vanilla, no build step)
| Module       | Purpose |
| ------------ | ------- |
| Web Crypto API (`crypto.getRandomValues`, `crypto.subtle.digest`) | Secure RNG and SHA-1 |
| ES Modules   | `crypto.js`, `strength.js`, `history.js`, `ui.js`, `app.js` |
| CSS custom properties | Theme + responsive layout |
| `navigator.clipboard` | Copy-to-clipboard (with `execCommand` fallback) |
| `localStorage` | Password history persistence |

---

## ▶️ How to Run

> **Requirements:** Python 3.8 or newer.

1. **Install dependencies:**

   ```bash
   cd SecurePasswordGenerator
   pip install -r requirements.txt
   ```

2. **Start the server:**

   ```bash
   python app.py
   ```

3. **Open in your browser:**

   ```
   http://127.0.0.1:5000
   ```

The status pill in the header turns green when the Flask API is reachable. The app fully works **even when the API is down** — generation falls back to the browser's Web Crypto API automatically.

### Environment variables (all optional)

| Variable       | Default       | Purpose |
| -------------- | ------------- | ------- |
| `HOST`         | `127.0.0.1`   | Bind address |
| `PORT`         | `5000`        | Port |
| `FLASK_DEBUG`  | `0`           | Set to `1` for Flask debug mode |
| `APP_VERSION`  | `1.0.0`       | Shown in the header badge |

### Optional: server-side generation

The app generates in the browser by default. To call the Python API directly:

```bash
curl -X POST http://127.0.0.1:5000/api/generate \
  -H "Content-Type: application/json" \
  -d '{"length": 20, "count": 3, "categories": ["uppercase", "lowercase", "numbers", "special"]}'
```

Response:

```json
{
  "passwords": ["aH7$kQ2pZrT9nL4xB3c", "..."],
  "stats": [
    { "length": 20, "entropy_bits": 131.7, "crack_time": "Centuries upon centuries", "strength": "Very Strong" }
  ]
}
```

Other endpoints:

| Method | Path             | Purpose |
| ------ | ---------------- | ------- |
| `GET`  | `/`              | Renders the SPA |
| `GET`  | `/api/health`    | `{"status": "ok"}` liveness probe |
| `POST` | `/api/generate`  | Generate passwords (see above) |
| `POST` | `/api/strength`  | Audit a password — body: `{"password": "...", "categories": [...]}` |

---

## 🖼️ Screenshots

> _Add screenshots here after running the app._

```
+--------------------------------------------------------------------+
|  🔐  Secure Password Generator                          ● API online |
|      Cryptographically secure password generation, locally ...     |
|                                                                    |
|  +---------------------- Generator -----------------------------+  |
|  | Password length     [========================]====]   16    |  |
|  | Live entropy: 75.2 bits                                       |  |
|  | Number of passwords [ 3 ]    1 – 50                           |  |
|  | Character categories                                         |  |
|  | [x] Uppercase  [x] Lowercase  [x] Numbers  [ ] Special        |  |
|  | [ ] Avoid ambiguous (0/O, 1/l/I)                             |  |
|  | [⚙ Generate]  [📋 Copy all]  [⬇ Download .txt]  [✖ Clear]     |  |
|  +---------------------------------------------------------------+  |
|                                                                    |
|  +------- Strength analysis ------+   +----- History ------+       |
|  | Strength      Very Strong      |   | CONFIDENTIAL       |       |
|  | Entropy       131.7 bits       |   | (click to reveal)  |       |
|  | Crack time    Centuries        |   |                    |       |
|  | NIST score    ████████░░ 7/8   |   +--------------------+       |
|  +-------------------------------+                                  |
+--------------------------------------------------------------------+
```

Drop PNG/JPG files into a `screenshots/` folder and reference them like:

```markdown
![Main UI](screenshots/main.png)
```

---

## 🛡️ Password Safety Tips

- ✔ Never reuse passwords across sites.
- ✔ Use a unique password for every account.
- ✔ Minimum **12 characters** recommended.
- ✔ Never share passwords over email, chat, or SMS.
- ✔ Use a reputable password manager (Bitwarden, 1Password, …).
- ✔ Enable two-factor authentication wherever possible.
- ✔ Watch for breaches via HaveIBeenPwned and rotate exposed credentials.

---

## 🔐 Threat Model / Security Notes

- **No telemetry, no analytics.** This app makes no third-party requests.
- **No server-side storage of passwords.** Generated passwords are never written to disk; only the client chooses what to keep in `localStorage`.
- **Hardened HTTP headers** — CSP locks resources to `'self'`, `X-Frame-Options: DENY` prevents clickjacking, `Referrer-Policy: no-referrer` keeps URL secrets out of referral chains, `Permissions-Policy` disables unused browser features.
- **Clipboard auto-clear** — 30 s after a copy, the clipboard is overwritten with an empty string (best-effort; the browser may not allow it without HTTPS).
- **Auto-blur** — leaving the tab for >30 s clears any visible passwords from the DOM.
- **Breach check is local-only** — the SHA-1 prefix is computed in your browser. A real deployment would POST the prefix to `https://api.pwnedpasswords.com/range/<prefix>` and compare suffixes (k-anonymity). This is **not** enabled by default.
- **CSRF** — there are no state-changing endpoints that depend on cookies, so the surface is limited to the same-origin SPA.
- **XSS** — CSP forbids inline scripts; all DOM construction uses `textContent` rather than `innerHTML` for user-controlled strings.

---

## 📁 Project Structure

```
SecurePasswordGenerator/
├── app.py                       # Flask entry point + routes
├── password_core.py             # Pure logic (generate, validate, strength, entropy)
├── requirements.txt
├── README.md
├── .gitignore
├── archive/                     # Old Tkinter project, preserved for reference
│   ├── main.py
│   └── generated_passwords.txt
├── templates/
│   └── index.html
└── static/
    ├── css/
    │   ├── main.css             # Layout + theme variables
    │   └── components.css       # Cards, buttons, strength bar, toasts, modal
    ├── js/
    │   ├── app.js               # Entry point
    │   ├── ui.js                # DOM wiring, validation, toasts, modal, clipboard
    │   ├── crypto.js            # Browser-side secure RNG + generator
    │   ├── strength.js          # Entropy, crack-time, NIST, zxcvbn-lite, SHA-1
    │   └── history.js           # localStorage CRUD + JSON import/export
    └── img/
        └── favicon.svg
```

---

## 🚀 Future Improvements

- Optional WebAuthn-based "unlock history" — require a fingerprint/USB key to reveal saved passwords.
- Optional end-to-end encrypted history export (AES-GCM with a user passphrase).
- HaveIBeenPwned live check behind a user opt-in toggle.
- Internationalisation (i18n) — pull all strings into a JSON dictionary.
- Dark / Light theme toggle.
- Optional Vite build for hashed asset filenames and tree-shaking.

---

## 📄 License

This project is intended for educational use. Adapt freely for your own coursework or security demos.
"# secure_password_generator" 
"# secure_password_generator" 
