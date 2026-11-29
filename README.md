# BioIntel: Precision Medicine Intelligence Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Next.js 16](https://img.shields.io/badge/Next.js-16.4-black)](https://nextjs.org/)
[![React 19](https://img.shields.io/badge/React-19-blue)](https://react.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-emerald)](https://supabase.com/)
[![Tailwind CSS 4](https://img.shields.io/badge/Tailwind-CSS%204-cyan)](https://tailwindcss.com/)

BioIntel is an advanced clinical intelligence and precision biomarker translation platform. It bridges bench discovery with commercial bedside translation by synthesizing real-world clinical trial protocols, peer-reviewed publications, global regulatory authorizations, and commercial diagnostics across **17 breakthrough precision biomarkers** and **8 therapeutic areas**.

The platform features an objective, multi-pillar **Emergence Scoring Framework (0–100)**, an interactive **Clinical Biomarker Dashboard**, the **Neo AI Clinical Assistant**, and a high-performance **Next.js 16 SSR authentication and protected portal**.

---

## 📑 Table of Contents

- [Platform Overview](#-platform-overview)
- [Repository Structure](#-repository-structure)
- [Emergence Scoring Methodology](#-emergence-scoring-methodology)
- [Covered Precision Biomarkers (17)](#-covered-precision-biomarkers-17)
- [Prerequisites](#-prerequisites)
- [Quick Start & Setup Instructions](#-quick-start--setup-instructions)
  - [Part 1: Running the BioIntel Interactive Portal & Dashboard](#part-1-running-the-biointel-interactive-portal--dashboard-instant)
  - [Part 2: Running the Next.js SSR Application (`biointel-app`)](#part-2-running-the-nextjs-ssr-application-biointel-app)
- [Configuration & Environment Variables](#-configuration--environment-variables)
- [Database Schema & Data Model](#-database-schema--data-model)
- [Sample & Test Data Files](#-sample--test-data-files)
- [Verification & Troubleshooting](#-verification--troubleshooting)
- [License](#-license)

---

## 🔬 Platform Overview

1. **Precision Biomarker Dashboard (`BioIntel_Website/dashboard.html`)**:
   - Real-time deep-dive into each biomarker with live Supabase database sync.
   - Clinical trial phase breakdown and study type distribution charts (Chart.js).
   - Global multi-country regulatory clearances (FDA 510(k), PMA, EU CE-IVDR, CDSCO, PMDA, NMPA).
   - Scientific publication velocity and annual publication trends.
   - Corporate pipelines, commercial testing platforms, and clinical consortia.
   - Emergence Score breakdown visualization with dynamic progress ring and weighted component charts.

2. **BioIntel Interactive Homepage & Neo AI (`BioIntel_Website/index.html`)**:
   - Curated directory of 17 precision biomarkers with quick links and summary metrics.
   - **Neo Clinical AI Guide**: Built-in interactive assistant answering natural language questions on clinical trials, regulatory pathways, and scoring methodology.

3. **Next.js SSR Application (`biointel-app/`)**:
   - Production Next.js 16 (App Router) + React 19 architecture.
   - Supabase SSR authentication with secure cookies, Edge Middleware validation, and PostgreSQL Row-Level Security (RLS).
   - Protected user dashboard and profile management.

---

## 📂 Repository Structure

```text
├── BioIntel_Website/                      # Static & client-side interactive web portal
│   ├── index.html                         # BioIntel homepage & Neo Clinical AI Assistant
│   ├── dashboard.html                     # Live Precision Biomarker Dashboard (Supabase + Chart.js)
│   ├── BioIntel_Biomarker_Dashboard.txt   # Synchronized source backup of dashboard.html
│   ├── Biointel_homepage.html             # Alternative entry point for homepage
│   ├── BioIntel_Homepage.txt              # Synchronized source backup of index.html
│   ├── BioIntel_logo.png                  # Platform branding asset
│   └── Herosection_video.mp4              # Hero background animation video
│
├── biointel-app/                          # Next.js App Router SSR application
│   ├── app/                               # Next.js App Router (pages, layouts, API routes)
│   │   ├── auth/                          # OAuth & email confirm / signout routes
│   │   ├── login/                         # Sign-in & register form actions
│   │   ├── protected/                     # Protected dashboard (SSR claims + RLS verification)
│   │   ├── globals.css                    # Tailwind CSS definitions
│   │   ├── layout.tsx                     # Root layout
│   │   └── page.tsx                       # Public landing page with auth status
│   ├── lib/supabase/                      # Supabase client, server, and middleware helpers
│   ├── public/                            # Static SVG icons and assets
│   ├── .env.local                         # Local environment configuration (Supabase keys)
│   ├── package.json                       # Dependencies and scripts (Next 16, React 19)
│   └── tsconfig.json                      # TypeScript configuration
│
├── Biomarker Excel Data/                  # 17 Master clinical evidence workbooks (.xlsx)
│   ├── 1. Plasma p tau217.xlsx
│   ├── 2. α-Synuclein seed amplification.xlsx
│   ├── 3. Serum neurofilament light (NfL).xlsx
│   ├── 4. ctDNA minimal residual disease.xlsx
│   ├── 5. Multi-cancer early detection (cfDNA methylation).xlsx
│   ├── 6. Lipoprotein(a).xlsx
│   ├── 7. Inflammation markers (hsCRP, IL-6).xlsx
│   ├── 8. Non-invasive fibrosis panels.xlsx
│   ├── 9. Islet autoantibody staging.xlsx
│   ├── 10. Cystatin C eGFR + albuminuria.xlsx
│   ├── 11. Plasma Proteomic Risk Signatures.xlsx
│   ├── 12. Digital Biomarkers.xlsx
│   ├── 13. Circular RNA (circRNA) signatures.xlsx
│   ├── 14. Matrix-remodelling associated protein 5 (MXRA5).xlsx
│   ├── 15. Blood-based DNA methylation risk score.xlsx
│   ├── 16. Urinary metabolomic signatures.xlsx
│   └── 17. Urinary clusterin (uCLU).xlsx
│
└── README.md                              # Complete setup & technical documentation
```

---

## 📊 Emergence Scoring Methodology

The **Emergence Score** is a standardized **$0\text{ to }100$ quantitative composite index** that measures a precision biomarker's progression from laboratory discovery to global standard of care.

$$\text{Emergence Score} = 0.30(\text{Growth}) + 0.25(\text{Progression}) + 0.25(\text{Regulatory}) + 0.20(\text{Breadth})$$

| Pillar | Weight | Key Measured Metrics |
|---|:---:|---|
| **A. Growth** | **30%** | Newly initiated clinical trials (latest 3-year vs. prior 3-year), annual trial initiation rate, and PubMed publication acceleration rate. |
| **B. Progression** | **25%** | Phase distribution across interventional trials (Phase 1–3/4), completed pivotal registration trials, randomized controlled trial (RCT) readouts, and biomarker-guided interventional endpoints. |
| **C. Regulatory Signal** | **25%** | Formal agency approvals (FDA 510(k), PMA, De Novo, Breakthrough Device), European CE-IVDR certifications, national guideline inclusion (NCCN, ADA, KDIGO, NIA-AA, ESC), and commercial diagnostic availability. |
| **D. Breadth** | **20%** | Geographic reach across trial countries, diversity of pharmaceutical co-sponsors, multi-vendor diagnostic ecosystem, and academic research consortia. |

*Note: All scores are strictly capped and normalized between $0.0$ and $100.0$, preventing double-counting of composite and summary rows.*

---

## 🧬 Covered Precision Biomarkers (17)

| # | Biomarker | Therapeutic Domain | Normalized Score | Regulatory / Clinical Milestone |
|:---:|---|---|:---:|---|
| **1** | **Plasma p-tau217** | Neurology / Alzheimer's | **91.8 / 100** | 3 FDA 510(k) clearances (Roche, Beckman, Fujirebio); 2024 NIA-AA guideline inclusion |
| **2** | **α-Synuclein SAA** | Neurology / Parkinson's | **74.0 / 100** | FDA Breakthrough Device designation; EU CE-IVDR PD DETECT; NSD-ISS staging criteria |
| **3** | **Serum NfL** | Neurodegeneration / MS / ALS | **83.0 / 100** | FDA De Novo DEN250069; Qalsody surrogate biomarker precedent; core-lab Roche/Siemens adoption |
| **4** | **ctDNA MRD** | Oncology / Minimal Residual Disease | **60.8 / 100** | FDA PMA P260004 (MIBC); PMDA clearances; NCCN Bladder & Colon Category 1 guidelines |
| **5** | **Multi-Cancer Early Detection (MCED)** | Oncology / Screening | **73.2 / 100** | Galleri PMA filing; Sep 2026 FDA AdComm safety/effectiveness endorsement; Medicare MCED Act |
| **6** | **Lipoprotein(a)** | Cardiovascular / Lipidology | **56.0 / 100** | FDA 510(k) K241220; 2026 ACC/AHA & ESC/EAS guideline universal once-in-a-lifetime screening |
| **7** | **Inflammation (hsCRP / IL-6)** | Cardiovascular / Inflammation | **83.0 / 100** | FDA 510(k) K233242; EU IVDR Class C; ACC screening guidelines; 2026 UK Biobank validation |
| **8** | **Non-invasive Fibrosis Panels** | Hepatology / MASH & Fibrosis | **57.5 / 100** | FDA De Novo DEN190056 (ELF); Elecsys PRO-C3 CE launch; AASLD 2023 & EASL 2024 guidelines |
| **9** | **Islet Autoantibody Staging** | Endocrinology / Type 1 Diabetes | **73.3 / 100** | FDA 510(k) K072135; Tzield (teplizumab) stage 2 delay indication; ICD-10 codes E10.A0-E10.A2 |
| **10** | **Cystatin C eGFR + Albuminuria** | Nephrology / Chronic Kidney Disease | **89.2 / 100** | FDA Class II 510(k)s; KDIGO 2024 Grade 1B confirmatory guideline standard; global biobanks |
| **11** | **Plasma Proteomic Signatures** | Multimorbidity / Proteomics | **68.7 / 100** | FDA De Novo DEN200052 (KidneyIntelX); Hartmann CADhs BDD; large-scale UK Biobank validations |
| **12** | **Digital Biomarkers & Wearables** | Digital Health / Monitoring | **82.2 / 100** | FDA OTC iCGM clearances (Dexcom Stelo, Abbott Lingo); Apple ECG De Novo; ADA 2026 standards |
| **13** | **Circular RNA (circRNA)** | RNA Therapeutics & Diagnostics | **27.2 / 100** | Nat Med 2026 cohort surge; commercial CircPATH™ platform; pre-regulatory translational stage |
| **14** | **MXRA5 Stromal Protein** | Oncology & Fibrosis Stroma | **12.2 / 100** | Peer-reviewed discovery cohorts; human single-center validation; research-use-only (RUO) phase |
| **15** | **DNA Methylation Clocks** | Epigenetics & Biological Age | **23.8 / 100** | Deep biobank validation (GrimAge, DunedinPACE); research consortium & clinical trial surrogate use |
| **16** | **Urinary Metabolomic Signatures** | Metabolomics & Renal Health | **14.8 / 100** | CPDPC/NIH multicenter clinical consortia; PROCEED trial validation; discovery-stage biomarkers |
| **17** | **Urinary Clusterin (uCLU)** | Nephrology / Acute Kidney Injury | **63.1 / 100** | FDA, EMA & PMDA drug-induced kidney injury (DIKI) qualification; Phase IV SGLT2i PD trials |

---

## 💻 Prerequisites

Ensure you have the following installed on your machine:

1. **Modern Web Browser**: Google Chrome, Mozilla Firefox, Microsoft Edge, or Apple Safari.
2. **Node.js**: `v18.18.0` or later (`v20.x` or `v22.x` LTS strongly recommended).
3. **Package Manager**: `npm` (bundled with Node.js), `pnpm`, or `yarn`.
4. **Git**: Required if cloning or pushing to remote version control.

---

## 🚀 Quick Start & Setup Instructions

### Part 1: Running the BioIntel Interactive Portal & Dashboard (Instant)

The `BioIntel_Website/` directory is standalone and directly interfaces with the live Supabase database via the browser client.

#### Method A: Using a Local HTTP Server (Recommended)
Running through an HTTP server avoids potential browser CORS restrictions with local file loading:

1. Open PowerShell or Terminal in the repository root:
   ```bash
   cd "C:\Users\Harsh\Desktop\Harsh Data\Antigravity"
   ```
2. Start any lightweight static web server:
   - **Using Node/npx**:
     ```bash
     npx serve BioIntel_Website -p 8080
     ```
   - **Using Python 3**:
     ```bash
     python -m http.server 8080 --directory BioIntel_Website
     ```
3. Open your browser to:
   - **Homepage & Neo AI Assistant**: [http://localhost:8080/index.html](http://localhost:8080/index.html)
   - **Biomarker Dashboard**: [http://localhost:8080/dashboard.html](http://localhost:8080/dashboard.html)

#### Method B: Direct File Opening
You can directly double-click `BioIntel_Website/index.html` or `BioIntel_Website/dashboard.html` in your file explorer to open it immediately in your default browser.

To jump directly to a specific biomarker in the dashboard, use the URL parameter:
- [http://localhost:8080/dashboard.html?biomarker=plasma-p-tau217](http://localhost:8080/dashboard.html?biomarker=plasma-p-tau217)
- [http://localhost:8080/dashboard.html?biomarker=ctdna-minimal-residual-disease](http://localhost:8080/dashboard.html?biomarker=ctdna-minimal-residual-disease)
- [http://localhost:8080/dashboard.html?biomarker=serum-neurofilament-light-nfl](http://localhost:8080/dashboard.html?biomarker=serum-neurofilament-light-nfl)

---

### Part 2: Running the Next.js SSR Application (`biointel-app`)

The `biointel-app` directory contains the modern Next.js 16 SSR authentication and protected dashboard application.

1. **Navigate to the app folder**:
   ```bash
   cd "C:\Users\User\Desktop\User Data\Antigravity\biointel-app"
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Verify `.env.local` Configuration**:
   Ensure `.env.local` exists in `biointel-app/` with the active Supabase project credentials:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=https://project key.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=(key))...
   ```

4. **Launch the development server**:
   ```bash
   npm run dev
   ```

5. **Open the application**:
   Navigate to [http://localhost:3000](http://localhost:3000).
   - Click **Sign in / Register** to test Supabase authentication.
   - Once authenticated, navigate to `/protected` to inspect the Edge Middleware and Server Component JWT verification in action.

6. **Building for Production**:
   ```bash
   npm run build
   npm run start
   ```

---

## ⚙️ Configuration & Environment Variables

The project connects to a live managed Supabase PostgreSQL backend. The default credentials are pre-configured in `biointel-app/.env.local` and `BioIntel_Website/dashboard.html`:

| Variable | Description | Default / Reference Value |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase API Gateway URL | `https://project key.supabase.co` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Public Anonymous JWT Key | Safe client-side read key for tables with RLS |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabase Publishable Key | Alternate SDK publishable key format |

---

## 🗄️ Database Schema & Data Model

The Supabase database (`teptxiygkrvuztvbaqfd`) houses the relational clinical intelligence tables:

1. **`biomarkers`**: Core catalog of all 17 precision biomarkers (`id`, `name`, `slug`, `category`, `description`).
2. **`biomarker_trials`**: Registry of verified clinical trials (NCT identifier, title, phase, study type, sponsor, status, country).
3. **`biomarker_publications`**: Scientific citations with journal title, PubMed ID (PMID), publication year, and clinical study type.
4. **`biomarker_regulatory`**: Formal regulatory clearances, De Novo authorizations, Breakthrough Device designations, CE-IVDR marks, and clinical practice guidelines.
5. **`biomarker_companies`**: Commercial diagnostic developers, CLIA laboratory test platforms, and biopharmaceutical drug development pipelines.
6. **`biomarker_sheets`**: Analytical sheets ingested from source Excel workbooks, including the calibrated `emergence_score` datasets and strategic clinical notes.
7. **`profiles`**: User authentication profile table protected by Postgres Row-Level Security (`auth.uid() = id`).

---

## 📑 Sample & Test Data Files

All source clinical data is fully archived in the `Biomarker Excel Data/` directory. Each `.xlsx` file contains structured multi-tab records corresponding directly to the platform's database tables:

- `Trials_Group1_Diagnostic`: Prospective diagnostic accuracy and screening studies.
- `Trials_Group2_Interventional`: Therapeutic interventional trials (Phase 1–3/4) incorporating the biomarker.
- `Scientific_Publications`: Primary literature evidence, meta-analyses, and pivotal cohort papers.
- `Regulatory_Guidelines`: Jurisdictional clearance records (FDA, EMA, CDSCO, PMDA, NMPA) and medical society guidelines.
- `Company_Pipeline`: Diagnostic assay platforms, commercial lab-developed tests (LDTs), and pharma partnerships.
- `Emergence_Score`: Quantitative 4-pillar scoring matrix with explicit normalization rules, sub-scores, and weighted contributions.

---

## 🔍 Verification & Troubleshooting

### Q: Why did some Emergence Scores previously exceed 100?
**A:** The precomputed analytical sheets contain summary total rows (e.g. `PROVISIONAL PARTIAL EMERGENCE SCORE`). Earlier frontend code summed the individual component rows **and** the summary row, effectively doubling the score. This has been resolved in `dashboard.html` with intelligent summary-row exclusion, dynamic schema column mapping, and a strict $[0, 100]$ mathematical clamp.

### Q: What if a biomarker shows "Live database snapshot" loading state?
**A:** Check your internet connection. `dashboard.html` connects to Supabase over HTTPS via `@supabase/supabase-js`. If working behind a corporate firewall, ensure `*.supabase.co` is reachable.

### Q: The video in the hero section doesn't play automatically?
**A:** Modern browsers restrict autoplay on media with audio. `Herosection_video.mp4` is configured with `muted`, `autoplay`, and `playsinline` attributes. If blocked by browser settings, click anywhere on the page or tap play.

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.


*BioIntel Platform · Vintage November 2026 · Built for Precision Diagnostics & Clinical Translation Intelligence.*
