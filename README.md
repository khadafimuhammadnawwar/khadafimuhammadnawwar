### Muhammad Nawwar Khadafi

Informatics Engineering student at Politeknik Negeri Lhokseumawe (PNL). I build Python/Django backend systems, PostgreSQL workflows, and financial data pipelines.

[LinkedIn](https://www.linkedin.com/in/muhammadnawwarkhadafi/) · [Portfolio](https://khadafimuhammadnawwar.github.io)

---

#### Selected Engineering Work

| Project | Visibility | Summary | Stack |
| :--- | :---: | :--- | :--- |
| **LKPD Fixed Asset Pipeline** | `Private` | Automated extraction and reconciliation of 7 fixed-asset accounts across 250+ BPK RI financial audit PDFs (2018-2023, 23 regencies/cities in Aceh). Enforces balance checksum validation (`Δ <= Rp 1.00`), regex fallback, and `pytest` golden baselines. | `Python 3.12` `Pandas` `OpenPyXL` `Pytest` |
| **SIM Magang JTIK PNL** | `Private` | Academic internship workflow for JTIK PNL with a 4-step sequential approval state machine (`django-fsm-2`), PostgreSQL row-level locking (`select_for_update`), SHA-256 document checksums, append-only audit logs, and a local PDF.js canvas review studio. | `Django 6` `PostgreSQL` `HTMX` `Alpine.js` `Tailwind` |
| **Hybrid E-Learning Platform** | `Private` | Online course platform supporting IDR (Midtrans Snap) and USD (Lemon Squeezy) webhooks with HMAC verification, Discord API v10 role sync, and Cloudinary HLS video delivery. | `Django 5` `PostgreSQL` `Midtrans` `Lemon Squeezy` `Discord API` |

<details>
<summary>LKPD Pipeline Architecture (Mermaid)</summary>

```mermaid
flowchart LR
    A["250+ LKPD PDFs<br/>23 Kab/Kota Aceh"] --> B["Multi-Tier Extraction<br/>Spatial Table + Regex"]
    B --> C{"Checksum Gate<br/>Delta <= Rp 1.00"}
    C -- Pass --> D["Golden Baseline<br/>Pytest Verified"]
    C -- Fail --> E["Manual Audit Queue"]
```

</details>

<sub>*Private repositories contain institutional/client data; architecture walkthroughs and demos are available on request.*</sub>

---

#### Stack & Practices

- **Backend & Data:** Python 3.12+, Django, PostgreSQL, Pandas, OpenPyXL, C/C++
- **Frontend (Server-Rendered):** HTMX, Alpine.js, Tailwind CSS
- **Tooling & QA:** Pytest, Git (Conventional Commits), Linux / Bash
- **Principles:** Thin views with decoupled service layers, explicit input validation, atomic DB transactions, and zero unverified data assumptions.
