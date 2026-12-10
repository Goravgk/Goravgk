# Hi, I'm Gorav Kodan

**Backend & Full-Stack Software Engineer** | Final-Year B.Tech CSE Student (2027)

Gurugram / Delhi NCR / Remote | **Available immediately for 6-month internships**

I build secure, production-ready web applications with a focus on database-enforced security, concurrency control, and automated testing.

---

## Featured Projects

### 1. Galleonry: Multi-Tenant Publishing Platform

**Tech Stack:** Python, Django 5.2, Django REST Framework, React, PostgreSQL, Supabase, Tailwind CSS, Tiptap, JWT, Cloudinary

- **Database-enforced isolation:** Implemented PostgreSQL Row-Level Security (`FORCE ROW LEVEL SECURITY`) with a transaction-local tenant context and tenant-aware ORM querysets.
- **Security and RBAC:** Engineered custom role-based access control (Owner, Editor, Author) and mitigated stored XSS with `nh3` HTML sanitization.
- **Reliability:** Backed by a suite of 120+ automated unit and integration tests (Pytest) validating tenant isolation and API permission boundaries.

[Live Demo](https://galleonry.vercel.app/) | [Repository](https://github.com/Goravgk/galleonry-multi-tenant-publishing-platform)

### 2. Burnenv: Zero-Knowledge Secret Sharing

**Tech Stack:** React, Django REST Framework, PostgreSQL, Docker, Docker Compose

- **Zero-knowledge architecture:** Built client-side AES-GCM 256-bit encryption (Web Crypto API) that keeps decryption keys in the URL `#fragment`, so plaintext never reaches the server.
- **Concurrency and defense-in-depth:** Prevented double reads under race conditions with PostgreSQL row-level locking (`SELECT FOR UPDATE`), alongside Fernet encryption at rest and Argon2id passphrase hashing.
- **Tested and containerized:** Validated server-side encryption and burn-on-read flows with 14 automated Pytest tests, and containerized the app with Docker Compose.

[Live Demo](https://burnenv.vercel.app/) | [Repository](https://github.com/Goravgk/burnenv)

---

## Technical Stack

| Area | Technologies |
|---|---|
| **Languages** | Python, SQL, JavaScript (ES6+) |
| **Backend & Databases** | Django, Django REST Framework, PostgreSQL, REST APIs, Pytest |
| **Frontend** | React, Tailwind CSS, HTML5, CSS3 |
| **Security & Auth** | Web Crypto API (AES-GCM), Argon2id, Fernet, JWT, RBAC |
| **DevOps & Cloud** | Docker, Docker Compose, Git, GitHub, Supabase, Render, Vercel |

---

## Get in Touch

- **LinkedIn:** [linkedin.com/in/goravkodan](https://www.linkedin.com/in/goravkodan/)
- **Email:** [goravkodan1@gmail.com](mailto:goravkodan1@gmail.com)
- **Phone:** +91 9588549032
