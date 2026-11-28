<p align="center">
  <a href="https://garama.ly">
    <img src="https://raw.githubusercontent.com/garamahq/.github/main/profile/assets/garama-banner.png" alt="Garama HQ — Built Beneath the Surface" width="100%" />
  </a>
</p>

<h1 align="center">Garama HQ · جرمة</h1>

<p align="center">
  <strong>We build what is unseen, so what rises endures.</strong><br />
  <em>Quiet infrastructure, resilient operational backbones &amp; custom software systems.</em>
</p>

<p align="center">
  <a href="https://garama.ly"><img src="https://img.shields.io/badge/Website-garama.ly-0A3539?style=for-the-badge&logo=googlechrome&logoColor=CDB083" alt="Website" /></a>
  <a href="https://www.linkedin.com/company/garamahq"><img src="https://img.shields.io/badge/LinkedIn-garamahq-0A3539?style=for-the-badge&logo=linkedin&logoColor=CDB083" alt="LinkedIn" /></a>
  <a href="https://www.instagram.com/garamahq"><img src="https://img.shields.io/badge/Instagram-garamahq-0A3539?style=for-the-badge&logo=instagram&logoColor=CDB083" alt="Instagram" /></a>
  <a href="https://www.facebook.com/garamahq"><img src="https://img.shields.io/badge/Facebook-garamahq-0A3539?style=for-the-badge&logo=facebook&logoColor=CDB083" alt="Facebook" /></a>
  <a href="mailto:hello@garama.ly"><img src="https://img.shields.io/badge/Email-hello@garama.ly-0A3539?style=for-the-badge&logo=mail.ru&logoColor=CDB083" alt="Email" /></a>
  <img src="https://img.shields.io/badge/HQ-Misrata%2C%20Libya-0A3539?style=for-the-badge&logo=googlemaps&logoColor=CDB083" alt="Misrata, Libya" />
</p>

---

## 🏛️ About Garama

> **"Strategy beneath. Growth above."**  
> *استراتيجية في العمق، ونمو في الأفق.*

Named after the ancient kingdom of **Garama** (*Germa*) in southern Libya, our engineering philosophy draws inspiration from their historic *foggara* aquifer channels—intricate underground gravity aqueducts built deep beneath arid desert sands to channel life across vast territories and sustain thriving civilization above.

**Garama** operates as a digital product and software engineering studio based in **Misrata, Libya**. We build the quiet, mission-critical backbones that modern enterprises, multi-branch operations, and regional founders depend upon: from multi-tenant SaaS platforms and offline-first mobile applications to transactional data pipelines and hardened cloud infrastructure.

---

## Selected products

Explore the projects Garama is building for businesses in Libya.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center">🍽️ Sufra · منصة سفرة</h3>
      <p align="center">
        <a href="https://sufra.ly"><strong>sufra.ly</strong></a> · <em>Multi-Tenant Restaurant Operating Platform</em>
      </p>
      <p align="center">
        <a href="https://sufra.ly">
          <img src="https://raw.githubusercontent.com/garamahq/.github/main/profile/assets/sufra-card.webp" alt="Sufra Restaurant Operating System" width="100%" />
        </a>
      </p>
      <ul>
        <li>Guests browse digital menus and choose items on their phones.</li>
        <li>Restaurant teams receive and prepare orders in one workflow.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3 align="center">🏢 Asas ERP · نظام أساس</h3>
      <p align="center">
        <a href="https://garama.ly/work/asas"><strong>View the project</strong></a> · <em>Proposed business system</em>
      </p>
      <p align="center">
        <a href="https://garama.ly/work/asas">
          <img src="https://raw.githubusercontent.com/garamahq/.github/main/profile/assets/asas-card.webp" alt="Asas Enterprise Resource Planning" width="100%" />
        </a>
      </p>
      <ul>
        <li>Manage employee records, attendance, and payroll tasks.</li>
        <li>Track stock and coordinate inventory operations.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 📦 Open Source & Developer Infrastructure

### Infrastructure

| Repository | Description |
| :--- | :--- |
| [Bedrock Forge](https://github.com/garamahq/bedrock-forge) | Self-hosted infrastructure management for Bedrock and standard WordPress sites. |
| [CloudMesh](https://github.com/garamahq/cloudmesh) | Audits Cloudflare DNS and Hetzner Cloud resources for drift and costs. |
| [Server Foundation](https://github.com/garamahq/server-foundation) | Builds versioned Ubuntu server images with Packer and QEMU. |

### WordPress and developer tools

| Repository | Description |
| :--- | :--- |
| [WP Secure Guard](https://github.com/garamahq/wp-secure-guard) | WordPress plugin for REST API authentication, login protection, and file integrity monitoring. |
| [WP Template](https://github.com/garamahq/wp-template) | WordPress Bedrock starter with DDEV, Composer, and deployment tooling. |
| [Monorepo Fetcher](https://github.com/garamahq/monorepo-fetcher) | Composer plugin for installing selected directories from Git repositories and monorepos. |
| [WP i18n Translate](https://github.com/garamahq/wp-i18n-translate) | WordPress plugin for managing languages and translations. |
| [Gemini Key Rotator](https://github.com/garamahq/gemeni-key-rotator) | Deno reverse proxy for the Google Gemini API with API key rotation. |

---

## 🛠️ Core Capabilities & Technology Stack

```
   ┌─────────────────────────────────────────────────────────────┐
   │                       CLIENT LAYER                          │
   │       Next.js App Router  ·  React  ·  Tailwind CSS         │
   │       Bilingual LTR/RTL  ·  Offline-First PWAs & Apps       │
   └──────────────────────────────┬──────────────────────────────┘
                                  │
   ┌──────────────────────────────▼──────────────────────────────┐
   │                     TRANSACTIONAL CORE                      │
   │       Node.js  ·  NestJS  ·  PostgreSQL (ACID)              │
   │       Redis Caching & Queues  ·  Event Streams & Webhooks   │
   └──────────────────────────────┬──────────────────────────────┘
                                  │
   ┌──────────────────────────────▼──────────────────────────────┐
   │                  INFRASTRUCTURE & EDGE                      │
   │       Docker Microservices  ·  Caddy Edge Mesh (TLS)        │
   │       Prometheus & Alertmanager  ·  Hardened Linux VPS      │
   └─────────────────────────────────────────────────────────────┘
```

* **Languages:** TypeScript, JavaScript, PHP, Python, Shell / Bash, SQL
* **Web & Mobile Frameworks:** Next.js (App Router), React, React Native, Tailwind CSS, WordPress
* **Backend Architecture:** Node.js, NestJS, Express, Distributed State, Event-driven Webhooks
* **Data & Persistence:** PostgreSQL, Redis, SQLite, ACID Transactions, Automated Encrypted Backups
* **DevOps & Infrastructure:** Docker & Compose, Caddy Reverse Proxy, Cloudflare, Prometheus & Grafana, Linux Security Hardening

---

## 🤝 Contributing

We welcome contributions from developers and engineers worldwide! Whether fixing bugs, submitting feature requests, or improving documentation:

1. **Review Guidelines:** Check our [Contributing Guide](https://github.com/garamahq/.github/blob/main/CONTRIBUTING.md).
2. **Code of Conduct:** Review our [Code of Conduct](https://github.com/garamahq/.github/blob/main/CODE_OF_CONDUCT.md).
3. **Conventional Commits:** Keep commits atomic, well-described, and structured per Conventional Commits:
   ```bash
   feat(edge): configure zero-downtime TLS renewal in Caddy
   fix(auth): prevent race condition during session revalidation
   ```

---

## 🔒 Security

Security and data integrity are fundamental to our architecture. If you identify any vulnerability in our software or services:

* Please consult our [Security Policy](https://github.com/garamahq/.github/blob/main/SECURITY.md).
* Submit reports privately via GitHub Security Advisories or by emailing [security@garama.ly](mailto:security@garama.ly) / [hello@garama.ly](mailto:hello@garama.ly).
* **Never disclose security issues publicly.**

---

## 📬 Connect With Us

We collaborate with businesses and institutions to build enduring software and cloud infrastructure.

* 🌐 **Website:** [garama.ly](https://garama.ly)
* 💼 **LinkedIn:** [linkedin.com/company/garamahq](https://www.linkedin.com/company/garamahq)
* 📸 **Instagram:** [@garamahq](https://www.instagram.com/garamahq)
* 📘 **Facebook:** [@garamahq](https://www.facebook.com/garamahq)
* ✉️ **Inquiries:** [hello@garama.ly](mailto:hello@garama.ly)
* 📍 **Location:** Misrata, Libya

<p align="center">
  <sub>© 2026 Garama HQ. Built beneath the surface.</sub>
</p>
