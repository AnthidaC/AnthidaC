<div align="center">

# Hi, I'm Anthida Chaksan (Aun)

**Computer Engineering @ Kasetsart University · Full-Stack Developer · Custom Web & AI Tools Builder**

🏆 **NSC 2025 Finalist** · 🌐 **TOEIC 755** · 🛠️ **Building Zero-Monthly-Fee Tools for Real Operations**

[![Portfolio](https://img.shields.io/badge/Portfolio-anthida.vercel.app-111827?style=for-the-badge&logo=vercel&logoColor=white)](https://anthida.vercel.app)
[![Services](https://img.shields.io/badge/Hire_Me-Services_%26_Pricing-0ea5e9?style=for-the-badge&logo=rocket&logoColor=white)](https://anthida.vercel.app/services)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Anthida_Chaksan-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anthida-chaksan)
[![Email](https://img.shields.io/badge/Email-anthida.chak%40gmail.com-ea4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:anthida.chak@gmail.com)
[![Portfolio Repo](https://img.shields.io/badge/Portfolio_Code-Next.js_16-334155?style=for-the-badge&logo=github&logoColor=white)](https://github.com/AnthidaC/porfolio)
<!-- Uncomment after setting up LINE OA:
[![LINE OA](https://img.shields.io/badge/LINE_OA-Contact-06c755?style=for-the-badge&logo=line&logoColor=white)](https://lin.ee/YOUR_LINE_OA_CODE)
-->

</div>

---

## 🔒 Featured Commercial & Private Products

> Systems built for real-world operations and small businesses — source repositories are kept private for commercial licensing and IP protection. Live packages, pricing, and setup inquiries are available at **[anthida.vercel.app/services](https://anthida.vercel.app/services)**, via **[Email](mailto:anthida.chak@gmail.com?subject=Product%20Demo%20%2F%20Setup%20Inquiry)**, or on **[LinkedIn](https://www.linkedin.com/in/anthida-chaksan)**.

### 1. WoodLaser Studio `🔒 Private Repo`
**Custom Laser Engraving & NFC Craft Web App (Admin Studio + Customer Booth Kiosk + LightBurn Pipeline)**
- **Business Problem Solved:** Eliminates 10–15 minutes of manual photo tracing, layer separation, and order tracking per customer at laser engraving shops and pop-up craft booths.
- **Core Capabilities:**
  - **Customer Kiosk (`/shop`) & Mobile QR Upload (`/upload/:sessionId`):** Customers pick from 7 wood shapes (`rounded-rect`, `oval`, `rounded-square`, `circle`, `heart`, round/square coasters) + optional NFC tags with real-time stock tracking, scan a QR code to send photos/signatures straight from their phone, and receive a queue ticket (`Q001`).
  - **AI & Offline Vectorization:** Converts customer photos into clean engraving line-art using Gemini / OpenAI or offline filters (`sketch`, `threshold`, `stamp`) + live signature pad and Thai/English typography.
  - **1-Click LightBurn Export:** Outputs layer-separated **LightBurn SVG** (`C00-Engrave` black / `C02-CutOutline` red via Potrace), **600 DPI B&W PNG**, and realistic wood previews.
  - **Zero-Server Sync & Deployment:** Real-time order queue, organized `01_raw/` + `02_custom/` folders, 21-column Google Sheets + Google Drive sync (built-in Apps Script template), BannerStudio (A4 posters & Add LINE QR), Docker with runtime `URL_BASE`, and Cloudflare Quick Tunnel support.
- **Stack:** `TypeScript` · `React` · `Node.js / Express` · `Potrace` · `Gemini / OpenAI API` · `Google Sheets & Drive API` · `Docker`
- **Inquiries:** 🚀 [Packages & Pricing](https://anthida.vercel.app/services) · 📧 [Request Demo or Shop Setup](mailto:anthida.chak@gmail.com?subject=WoodLaser%20Studio%20Inquiry) · 💼 [Message on LinkedIn](https://www.linkedin.com/in/anthida-chaksan)
<!-- Uncomment when DEMO_MODE & video demo are published:
- **Live Preview:** 🎥 [Watch 30s Demo Video](VIDEO_DEMO_URL) · 🌐 [Try Sandbox Demo](WOODLASER_DEMO_URL)
-->

---

### 2. TabiLedger (v3.2.0) `🔒 Private Repo`
**Offline-First Personal Finance, Multi-Trip & Japan Internship Expense Manager, Receipt Vault & What-If Planner**
- **Business Problem Solved:** Built for travelers, scholarship students, and overseas interns who need clean multi-context budgeting (`pre_trip` / `in_trip` / `post_trip`), JPY/THB FX tracking, verifiable receipt storage, and Best/Base/Worst case runway projections — working 100% offline with zero mandatory cloud fees.
- **Core Capabilities:**
  - **Cross-Platform Packaging:** Ships from a single TypeScript codebase to **Web / PWA**, **Windows Portable `.exe`** (sandboxed Electron), and **Signed Android `.apk`** (Capacitor 8).
  - **Security & Portability:** Salted SHA-256 PIN lock with auto-lock, compressed receipt vault, AES-256 encrypted `.tlbackup` export/restore, `.xlsx` / `.zip` export, and optional user-owned Supabase sync.
  - **Quality Assurance:** Tested with Vitest unit suites (16 tests) covering FX conversion, phase budgets, CSV parsing, PIN hashing, AES-256 backup encryption, and What-If simulations.
- **Stack:** `TypeScript` · `React` · `Dexie (IndexedDB)` · `Electron` · `Capacitor 8` · `Vitest` · `Supabase (Optional)`
- **Inquiries:** 🚀 [Packages & Pricing](https://anthida.vercel.app/services) · 📧 [Request Custom Offline / Desktop Build](mailto:anthida.chak@gmail.com?subject=Custom%20Offline%20App%20Inquiry)

---

## 🌐 Production Systems & Open-Source Proof

| Project | What It Demonstrates | Tech Stack | Link |
| :--- | :--- | :--- | :--- |
| **Patient Reservation & Queue System** | Full production healthcare queue & reservation workflow deployed at KU | `NestJS` · `React` · `MySQL` · `Docker` · `Socket.io` | [Live Production](https://eng.kps.ku.ac.th/hospital-management/) |
| **KAZETIX (`WH-co`)** | High-concurrency ticketing engine with atomic CAS protection, 5-min TTL seat locks & real-time rush simulator | `Next.js 15` · `TypeScript` · `Couchbase Architecture` · `Vitest` | [Live Demo](https://wh-co.vercel.app) · [Repo](https://github.com/AnthidaC/WH-co) |
| **KU Info Exam Hub** | 105-question timed mock exam & interactive APA 7th Bibliography Master Lab deployed as zero-cost static site | `Next.js / React` · `JavaScript` · `GitHub Pages` | [Live App](https://anthidac.github.io/ku-info-exam-hub/) · [Repo](https://github.com/AnthidaC/ku-info-exam-hub) |
| **Student Activity Analytics** | Executive activity & budget analytics dashboard with PDPA-safe mock dataset & static export | `Next.js 14` · `TypeScript` · `Chart.js` | [Live Demo](https://anthidac.github.io/cpe-dashboard-demo/) · [Repo](https://github.com/AnthidaC/cpe-dashboard-demo) |
| **Dental Clinic System** | Team backend engineering for clinic management (patient records, scheduling, roles) | `Next.js` · `PostgreSQL` | [Team Repo](https://github.com/Carmel-1311/SE_KPS_68_3) |
| **JOETTA (Game Project)** | 🏆 **NSC 2025 Finalist** — Storytelling platformer built by a 7-person team (Game Programmer & Team Manager) | `Unity` · `C#` | [Play on itch.io](https://aun-officel.itch.io/joetta) |

---

## 🛠️ Tech Stack & Capabilities

- **Frontend & Cross-Platform:** TypeScript, JavaScript, Next.js (App Router & Static Export), React, HTML5/CSS3, Tailwind CSS, Electron (`.exe`), Capacitor (`.apk`), PWA
- **Backend & Real-Time:** Node.js, Express, NestJS, Socket.io, REST APIs, Google Apps Script, Docker
- **Data & Zero-Cost Integrations:** PostgreSQL, MySQL, Supabase, Dexie (IndexedDB), Google Sheets & Google Drive Automation
- **AI, Vector & Game/ML:** Gemini API, OpenAI API, Potrace SVG Vectorization, Python, Unity (`C#`)

---

## 🤝 Work With Me (Custom Apps & Automation)

Need a custom web tool, interactive catalog/configurator, automated PDF/Google Sheets workflow, or offline desktop/mobile utility without monthly SaaS lock-in?

- 🚀 **Services & Pricing:** [anthida.vercel.app/services](https://anthida.vercel.app/services)
- 🌐 **Portfolio:** [anthida.vercel.app](https://anthida.vercel.app)
- 📧 **Email:** [anthida.chak@gmail.com](mailto:anthida.chak@gmail.com)
- 💼 **LinkedIn:** [linkedin.com/in/anthida-chaksan](https://www.linkedin.com/in/anthida-chaksan)
- 💻 **Portfolio Repo:** [github.com/AnthidaC/porfolio](https://github.com/AnthidaC/porfolio)
<!-- Uncomment after setting up LINE OA:
- 💬 **LINE OA:** https://lin.ee/YOUR_LINE_OA_CODE
-->
