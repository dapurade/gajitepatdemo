# GajiTepat — Payroll & Mobile Attendance SaaS

**GajiTepat** is a multi-tenant web and Progressive Web App (PWA) platform built for Indonesian SMEs to automate monthly payroll, PPh 21 (TER) & BPJS calculations, fingerprint/mobile attendance tracking, and digital payslip delivery.

> **Note on Source Code:** GajiTepat is an active commercial SaaS product; the application source code is kept in a private repository. This showcase repository documents the product architecture, engineering decisions, and provides direct access to the interactive live demo.

---

## Live Links

| Resource | URL |
| :--- | :--- |
| **Interactive Live Demo** | [demo.gajitepat.biz.id](https://www.google.com/search?q=https%3A%2F%2Fdemo.gajitepat.biz.id) |
| **Product Website** | [gajitepat.biz.id](https://www.google.com/search?q=https%3A%2F%2Fgajitepat.biz.id) |

### Quick Demo Access
On the login page, click **Isi akun demo** (*Fill demo account*) to auto-fill credentials in one click, or enter them manually:

| Role | Email / Username | Password | Scope |
| :--- | :--- | :--- | :--- |
| **Demo Admin** | `demo@contoh.id` | `demo12345` | Full HR/Owner dashboard (payroll, employees, attendance, settings) |
| **Demo Employee** | `budi` | `demo12345` | Mobile employee portal (selfie + GPS clock-in, payslips, leave & reimbursement) |

*The demo environment runs in an isolated sandbox and resets automatically every 3 hours. Password changes and 2FA modifications are locked in demo mode.*

---

## Key Features

- **Automated Indonesian Payroll:** Monthly payroll runs with PPh 21 (TER) tax brackets, BPJS Kesehatan & Ketenagakerjaan deductions, allowances, overtime, loans, and instant digital payslips.
- **Flexible Attendance Tracking:** Supports fingerprint machine log imports, mobile PWA clock-in with live camera selfie + GPS radius verification, or both combined.
- **Employee Self-Service PWA:** Installable on Android and iOS home screens for mobile clock-in, viewing monthly payslips, submitting leave/reimbursement requests, and receiving Web Push notifications.
- **Multi-Tenant SaaS & Tiering:** Company isolation with **Standar** and **Premium** tiers, employee seat quotas, and automated subscription billing via Midtrans.
- **Bilingual Interface (ID / EN):** Full Indonesian and English translation layer across templates, alerts, and exports without duplicating HTML templates.

---

## Architecture & Engineering Highlights

| Layer | Implementation |
| :--- | :--- |
| **Backend** | Python 3, Flask, Gunicorn (`--preload`), SQLite (WAL mode) |
| **Frontend & PWA** | Vanilla HTML/CSS/JS, Service Worker (`sw.js`), Web Push (VAPID), self-hosted `Proza Libre` (`.woff2`) |
| **Reverse Proxy & TLS** | Nginx (HTTP/2, rate limiting) + Let's Encrypt (Certbot auto-renew) |
| **Security & Hardening** | Strict CSP (`default-src 'self'`, zero external CDNs), CSRF protection, TOTP 2FA + backup codes, Fail2ban, `systemd` sandboxing (`ProtectSystem=strict`, `NoNewPrivileges=true`, restricted `ReadWritePaths`) |
| **Demo Isolation** | Separate `systemd` service & port (`127.0.0.1:8001`), separate database directory, `GAJITEPAT_DEMO=1` guardrails, and automated 3-hour cron snapshot reset |

---

## Screenshots

| Desktop Login | Mobile Login (PWA) |
| :---: | :---: |
| <img src="docs/screenshots/login-desktop.png" alt="Desktop Login" width="460"> | <img src="docs/screenshots/login-mobile.png" alt="Mobile Login" width="220"> |

| Admin Dashboard & Payroll | Mobile Selfie + GPS Clock-In |
| :---: | :---: |
| <img src="docs/screenshots/admin-dashboard.png" alt="Admin Dashboard" width="460"> | <img src="docs/screenshots/employee-clockin.png" alt="Mobile Clock-In" width="220"> |

---

## Author

Built and deployed end-to-end by **Kurniawan** — IT Support & Fullstack Developer.
