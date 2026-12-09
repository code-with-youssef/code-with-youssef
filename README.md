<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0f172a,55:1F3A5F,100:2B4ACB&text=Youssef%20Ashraf&fontColor=ffffff&fontSize=52&fontAlignY=36&desc=Software%20Engineer%20%C2%B7%20Project%20Manager%20%40%20True%20Tech&descAlignY=58&descSize=18" width="100%" alt="Youssef Ashraf, Software Engineer"/>

<a href="https://youssef-ashraph.vercel.app">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=3200&pause=900&color=6C8CFF&center=true&vCenter=true&width=720&lines=I+build+the+systems+businesses+run+on;POS+%E2%80%A2+ERP+integrations+%E2%80%A2+Operations+platforms;Laravel+%E2%80%A2+TypeScript+%2F+React+%E2%80%A2+Tauri+desktop+apps;Leading+a+team+of+8+%E2%80%94+still+shipping+code" alt="Typing intro"/>
</a>

<br/>

<a href="https://youssef-ashraph.vercel.app"><img src="https://img.shields.io/badge/Portfolio-youssef--ashraph.vercel.app-111111?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a> <a href="https://www.linkedin.com/in/youssefashraf2/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a> <a href="mailto:youssef.ashraph@gmail.com"><img src="https://img.shields.io/badge/Email-youssef.ashraph%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a> <a href="https://wa.me/201129423668"><img src="https://img.shields.io/badge/WhatsApp-Message-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"/></a> <a href="https://youssef-ashraph.vercel.app/Youssef_Ashraf_CV.pdf"><img src="https://img.shields.io/badge/Résumé-Download_PDF-2B4ACB?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Résumé"/></a>

</div>

---

## 💫 About me

I'm a **Software Engineer** who builds the systems businesses actually run on: point-of-sale tills, sales-force apps, ERP integrations and order-operations platforms. I work across the stack with **Laravel** and **TypeScript/React/Next.js**, and I build **offline-first desktop apps with Tauri**.

At **True Tech** in Cairo I went from engineer to **Project Manager**: I coordinate a team of **8** across **5–6 client projects**, define API contracts for our Flutter teams, and still ship code every week.

I like the unglamorous, critical parts of software: the sync job that runs all night, the invoice that must never be saved twice, the till that keeps selling when the internet drops.

```yaml
role:        Software Engineer · Project Manager @ True Tech
focus:       Backend architecture · System integration · Business software
building:    Multi-tenant POS & ERP (Tauri + Laravel + PostgreSQL)
languages:   PHP · TypeScript · JavaScript · SQL
based_in:    Cairo, Egypt (UTC+2)
open_to:     Backend / Full-Stack Software Engineer roles
```

---

## 🏗️ Featured systems

> Most of this is client work in private repositories. Each name links to a full case study (architecture, challenges and decisions) on my portfolio.

### 🧾 [Multi-tenant POS & ERP Platform](https://youssef-ashraph.vercel.app/projects/pos-erp-platform) · *my own product*
An offline-first **desktop till**, a **web back office** and one **API** for retail stores, restaurants and car service centres. v1 is running for a client.
- 🔒 **Tenant isolation with PostgreSQL row-level security**: every query runs as a role that cannot bypass the policies
- 🔄 **Offline sync** with a transactional outbox: sales upload with back-off, idempotent by device + event ID; master data comes down through a versioned change feed
- 🧩 Modular Laravel API: **20+ modules, 250+ routes, 500+ tests**; Tauri + SQLite desktop app with 90+ migrations and Windows printer control in Rust

![Tauri](https://img.shields.io/badge/Tauri-24C8D8?style=flat-square&logo=tauri&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)

### 🔁 [ERP Sync Engine](https://youssef-ashraph.vercel.app/projects/erp-sync-engine) · *True Tech*
A standalone Laravel service that keeps a client's ERP and the Mandobi platform in sync **24/7**.
- ⚙️ Self-rescheduling queued jobs sync **25+ data modules**, including tables of **13,000+ records**, in configurable batches
- 🛡️ Failure-safe: atomic module groups (invoice headers + lines + payments) roll back together, plus balance checks and per-record error logs
- 📊 Next.js monitoring dashboard with live progress and ETAs

![Laravel](https://img.shields.io/badge/Laravel_12-FF2D20?style=flat-square&logo=laravel&logoColor=white) ![Queues](https://img.shields.io/badge/Queued_Jobs-555555?style=flat-square) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

### 📦 [Order Operations](https://youssef-ashraph.vercel.app/projects/order-operations) · *True Tech*
Order review and delivery **on top of a client's existing POS**, reading its database live without copying it.
- 🗄️ One codebase for **MySQL or SQL Server** clients behind a single schema-mapping layer
- 📱 Flutter handler app + bilingual React admin; device limits via heartbeats; **280+ Pest tests**

![Laravel](https://img.shields.io/badge/Laravel_12-FF2D20?style=flat-square&logo=laravel&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Pest](https://img.shields.io/badge/Pest-F472B6?style=flat-square)

---

## 🖼️ More work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://youssef-ashraph.vercel.app/projects/white-label-storefront"><img src="https://youssef-ashraph.vercel.app/images/work/storefront/brand-store.webp" alt="White-label storefront"/></a>
      <h4>🛒 <a href="https://youssef-ashraph.vercel.app/projects/white-label-storefront">White-label Storefront</a></h4>
      Six e-commerce brands merged into <b>one Next.js codebase</b> with per-brand overrides, typed feature switches and scripts that build and deploy every brand.
    </td>
    <td width="50%" valign="top">
      <a href="https://youssef-ashraph.vercel.app/projects/linkat"><img src="https://youssef-ashraph.vercel.app/images/work/linkat/hero.webp" alt="Linkat"/></a>
      <h4>🔗 <a href="https://liinkaat.com">Linkat</a> · live</h4>
      Link-in-bio product for content creators: themed public pages, a creator dashboard and analytics. React + Laravel, Arabic-first.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://youssef-ashraph.vercel.app/projects/mandobi"><img src="https://youssef-ashraph.vercel.app/images/work/mandobi/invoice-products.webp" alt="Mandobi"/></a>
      <h4>🚚 <a href="https://youssef-ashraph.vercel.app/projects/mandobi">Mandobi</a></h4>
      Sales-force and van-sales POS <b>in production with multiple companies</b>: trips, visits, invoices, installments, and idempotent APIs for reps on weak connections.
    </td>
    <td width="50%" valign="top">
      <a href="https://youssef-ashraph.vercel.app/projects/haraj-syria"><img src="https://youssef-ashraph.vercel.app/images/work/haraj/home.webp" alt="Haraj Syria"/></a>
      <h4>🏷️ <a href="https://youssef-ashraph.vercel.app/projects/haraj-syria">Haraj Syria</a></h4>
      Classified-ads marketplace: modular Laravel API over a 119-table schema, both Next.js frontends, WhatsApp OTP and per-category custom fields.
    </td>
  </tr>
</table>

<p align="center"><a href="https://youssef-ashraph.vercel.app/projects"><b>→ See all case studies on my portfolio</b></a></p>

---

## 🧰 Tech stack

<p align="center">
  <b>Backend</b><br/><br/>
  <img src="https://skillicons.dev/icons?i=php,laravel,nodejs,mysql,postgres,sqlite&perline=6" alt="Backend"/>
</p>
<p align="center">
  <b>Frontend</b><br/><br/>
  <img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,tailwind,vite&perline=6" alt="Frontend"/>
</p>
<p align="center">
  <b>Desktop & tooling</b><br/><br/>
  <img src="https://skillicons.dev/icons?i=tauri,rust,docker,git,github,vercel&perline=6" alt="Desktop and tooling"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge" alt="SQL Server"/>
  <img src="https://img.shields.io/badge/Filament-FDAE4B?style=for-the-badge" alt="Filament"/>
  <img src="https://img.shields.io/badge/TanStack_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white" alt="TanStack Query"/>
  <img src="https://img.shields.io/badge/Laravel_Reverb-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel Reverb"/>
  <img src="https://img.shields.io/badge/Pest-F472B6?style=for-the-badge" alt="Pest"/>
  <img src="https://img.shields.io/badge/OpenAPI-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white" alt="OpenAPI"/>
</p>

---

## 📈 GitHub activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=code-with-youssef&theme=tokyonight&hide_border=true&date_format=M%20j%5B%2C%20Y%5D" alt="GitHub streak"/>

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/code-with-youssef/code-with-youssef/output/github-contribution-grid-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/code-with-youssef/code-with-youssef/output/github-contribution-grid-snake.svg"/>
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/code-with-youssef/code-with-youssef/output/github-contribution-grid-snake.svg"/>
</picture>

<sub>Most of my work lives in private client repositories, so public activity shows only part of it.</sub>

</div>

---

<div align="center">

### ✍️ Random dev quote

<img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" alt="Random dev quote"/>

<br/>

**Open to Backend / Full-Stack roles: let's talk 👇**

<a href="mailto:youssef.ashraph@gmail.com"><img src="https://img.shields.io/badge/Say_hello-youssef.ashraph%40gmail.com-2B4ACB?style=for-the-badge&logo=gmail&logoColor=white" alt="Email me"/></a>

<img src="https://capsule-render.vercel.app/api?type=waving&height=110&section=footer&color=0:2B4ACB,45:1F3A5F,100:0f172a" width="100%" alt=""/>

</div>
