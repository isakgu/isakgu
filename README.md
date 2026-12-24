<div align="center">

<img src="./assets/banner.gif?v=5" alt="Isaac Gatonye — Node.js Developer" width="100%">

<br>

[![GitHub](https://img.shields.io/badge/GitHub-isakgu-0f766e?style=for-the-badge&logo=github&logoColor=white)](https://github.com/isakgu)
[![Node.js](https://img.shields.io/badge/Node.js-Backend-111827?style=for-the-badge&logo=node.js&logoColor=5eead4)](https://github.com/isakgu)
[![MySQL](https://img.shields.io/badge/MySQL%208.0-TiDB-111827?style=for-the-badge&logo=mysql&logoColor=38bdf8)](https://github.com/isakgu)

</div>

---

## Stack

| Layer | Technologies | Responsibilities |
| :--- | :--- | :--- |
| **Backend & API** | `Node.js` · `Express` · `TypeScript` | REST API (`chakul-api`), authentication, validation, and business logic |
| **Database & Cloud** | `MySQL 8.0` · `TiDB Cloud` | Pooled `mysql2/promise` connections (SSL/TLS), schema parity, and verified migrations |
| **Frontend** | `React` · `TypeScript` | Responsive operations UI, ledger filtering, and balance views |
| **Documents & AI** | `jsPDF` · `Google Gemini` | Printable A5 PDF receipt exports and assisted parsing workflows |
| **Delivery** | `Render` · `Vercel` | Split API and web deployments, environment isolation, and health checks |

---

## Featured Project

### [Lishera (Chakul V2)](https://github.com/isakgu)

> School lunch billing and M-Pesa reconciliation platform engineered for auditable termly fee tracking.

- **SMS-to-Ledger Ingestion** — Parses M-Pesa payment SMS messages into structured transactions and matches them to student accounts.
- **Sibling Splits & Audit Trails** — Allocates multi-child payments cleanly while preserving edit history across invoices, periods, and rates.
- **A5 PDF Receipts** — Generates client-side `jsPDF` receipts with reference codes, amounts paid, and remaining balances.
- **Production Operations** — Supports CLI-verified `MySQL 8.0` to `TiDB Cloud` cutovers, health checks, and separate `Render` / `Vercel` hosting.
