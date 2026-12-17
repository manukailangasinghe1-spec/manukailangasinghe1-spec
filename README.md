<!-- ═══════════════════════════════ HEADER ═══════════════════════════════ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,45:1e3a8a,100:06b6d4&height=230&section=header&text=Manuka%20Ilangasinghe&fontSize=52&fontColor=ffffff&fontAlignY=35&desc=Software%20Engineering%20Undergraduate%20%E2%80%A2%20Full-Stack%20Developer&descSize=17&descAlignY=56&animation=fadeIn" alt="Manuka Ilangasinghe" width="100%" />

<a href="#-about-me">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=06B6D4&center=true&vCenter=true&width=640&lines=Hey+there!+I'm+Manuka+%F0%9F%91%8B;I+build+full-stack+web+apps;React+%E2%80%A2+Next.js+%E2%80%A2+TypeScript+%E2%80%A2+FastAPI;Currently+exploring+AI+%26+Machine+Learning" alt="Typing intro" />
</a>

<p>
  <img src="https://img.shields.io/badge/🎓_OUSL-Software_Engineering-1e3a8a?style=for-the-badge" alt="OUSL Software Engineering" />
  <img src="https://img.shields.io/badge/📍_Based_in-Sri_Lanka-0f172a?style=for-the-badge" alt="Based in Sri Lanka" />
  <img src="https://img.shields.io/badge/🤝_Open_to-Internships-06b6d4?style=for-the-badge" alt="Open to internships" />
</p>

<p>
  <a href="#-about-me">About</a> •
  <a href="#%EF%B8%8F-tech-stack">Tech Stack</a> •
  <a href="#-featured-projects">Projects</a> •
  <a href="#-github-stats">Stats</a> •
  <a href="#-lets-connect">Connect</a>
</p>

</div>

<!-- ═══════════════════════════════ ABOUT ═══════════════════════════════ -->

## 🧑‍💻 About Me

I'm a **Software Engineering undergraduate at the Open University of Sri Lanka** who loves turning ideas into real, working software. I build **full-stack web applications** — from clean React / Next.js interfaces to Python and PostgreSQL backends — and I'm now diving into **AI & Machine Learning**.

<table>
  <tr>
    <td valign="top" width="50%">

**⚡ Right now**

- 🔭 Building **TapRide**, a digital wallet & QR fare system for buses
- 🧾 Shipping business apps — a **POS system** and an **online store**
- 🌱 Learning **Machine Learning**, system design and testing
- 👯 Open to collaborating on **web & open-source** projects

</td>
    <td valign="top" width="50%">

**💡 How I work**

- 🧩 Component-based, type-safe code with **TypeScript**
- 🔐 Security in mind — auth, roles and encrypted data
- 🌿 Team workflow with **GitHub** & **Jira**
- 🎯 Goal: build reliable software that solves real problems

</td>
  </tr>
</table>

<details>
<summary><b>👨‍💻 Me, in TypeScript</b> (click to expand)</summary>

```ts
type Project = { name: string; about: string; stack: string[] };

class Developer {
  readonly name = "Manuka Ilangasinghe";
  readonly role = "Software Engineering Undergraduate @ OUSL";
  readonly location = "Sri Lanka 🇱🇰";

  stack = {
    frontend: ["React", "Next.js", "TypeScript", "Tailwind CSS"],
    backend:  ["FastAPI", "Node.js", "Supabase", "Firebase"],
    database: ["PostgreSQL", "MySQL"],
    tools:    ["Git", "Docker", "GitHub Actions", "Figma"],
  };

  projects: Project[] = [
    { name: "TapRide",          about: "Digital wallet & QR bus fares", stack: ["React", "FastAPI"] },
    { name: "EECO POS",         about: "Point-of-sale & orders",        stack: ["Next.js", "Firebase"] },
    { name: "EECO AROMA Store", about: "Online store",                   stack: ["Next.js", "Supabase"] },
  ];

  learning = ["System design", "Testing", "Machine Learning"];

  sayHi(): string {
    return `Hi, I'm ${this.name}! Let's build something together 🚀`;
  }
}

console.log(new Developer().sayHi());
```

</details>

<!-- ═══════════════════════════════ STACK ═══════════════════════════════ -->

## 🛠️ Tech Stack

<div align="center">
<table>
  <tr><td align="center"><b>Languages</b></td><td><img src="https://skillicons.dev/icons?i=ts,js,python,html,css,php&theme=dark" alt="TypeScript, JavaScript, Python, HTML, CSS, PHP" height="44" /></td></tr>
  <tr><td align="center"><b>Frontend</b></td><td><img src="https://skillicons.dev/icons?i=react,nextjs,vite,tailwind&theme=dark" alt="React, Next.js, Vite, Tailwind CSS" height="44" /></td></tr>
  <tr><td align="center"><b>Backend</b></td><td><img src="https://skillicons.dev/icons?i=fastapi,nodejs,express,supabase,firebase&theme=dark" alt="FastAPI, Node.js, Express, Supabase, Firebase" height="44" /></td></tr>
  <tr><td align="center"><b>Databases</b></td><td><img src="https://skillicons.dev/icons?i=postgres,mysql&theme=dark" alt="PostgreSQL, MySQL" height="44" /></td></tr>
  <tr><td align="center"><b>DevOps &amp; Tools</b></td><td><img src="https://skillicons.dev/icons?i=git,github,githubactions,docker,vscode,figma&theme=dark" alt="Git, GitHub, GitHub Actions, Docker, VS Code, Figma" height="44" /></td></tr>
</table>
</div>

<!-- ═══════════════════════════════ PROJECTS ═══════════════════════════════ -->

## 🚀 Featured Projects

### 🚌 TapRide — Digital Wallet & Bus Fare System

<table>
  <tr>
    <td width="45%" valign="top">
      <a href="https://github.com/manukailangasinghe1-spec/TapRide-system">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=manukailangasinghe1-spec&repo=TapRide-system&theme=tokyonight&hide_border=true&border_radius=10" alt="TapRide repository card" />
      </a>
    </td>
    <td width="55%" valign="top">

An installable **Progressive Web App** that brings a stored-value wallet and **QR-based fare collection** to private buses in Sri Lanka — built as a team for OUSL's *Software Design in Group* module.

- 🎫 Entry / exit QR scans with fare holds & digital receipts
- 👥 Five roles: passenger, conductor, driver, bus owner, admin
- 🔐 JWT + role-based access, AES-encrypted personal data, audit log
- 💳 Stripe (test mode) top-ups and email notifications

`React` `TypeScript` `Tailwind CSS` `FastAPI` `PostgreSQL` `Docker`

</td>
  </tr>
</table>

### 💼 Business Applications

<table>
  <tr>
    <td width="50%" valign="top">

#### 🧾 EECO POS System

A **point-of-sale & order-management** app for daily business operations.

- 📦 Product, order and sales management
- 📈 Sales dashboards with charts
- 📄 PDF & Excel report export

`Next.js` `TypeScript` `Firebase` `Tailwind CSS`

<sub>🔒 Private repository</sub>

</td>
    <td width="50%" valign="top">

#### 🌿 EECO AROMA Store

An **online store** for the EECO AROMA brand.

- 🛍️ Product catalogue & storefront
- 🗄️ Supabase (PostgreSQL) backend
- ✅ Type-safe data validation with Zod

`Next.js` `TypeScript` `Supabase` `Tailwind CSS`

<sub>🔒 Private repository</sub>

</td>
  </tr>
</table>

<!-- ═══════════════════════════════ STATS ═══════════════════════════════ -->

## 📊 GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=manukailangasinghe1-spec&show_icons=true&theme=tokyonight&hide_border=true&border_radius=10&rank_icon=github" alt="GitHub stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=manukailangasinghe1-spec&layout=compact&theme=tokyonight&hide_border=true&border_radius=10" alt="Most used languages" />

<img src="https://streak-stats.demolab.com?user=manukailangasinghe1-spec&theme=tokyonight&hide_border=true&border_radius=10" alt="GitHub contribution streak" />

</div>

<!-- ═══════════════════════════════ CONNECT ═══════════════════════════════ -->

## 🤝 Let's Connect

<div align="center">

**I'm always happy to collaborate, learn from others and build something useful together.**

<p>
  <a href="https://github.com/manukailangasinghe1-spec?tab=repositories"><img src="https://img.shields.io/badge/Explore-My_Repositories-181717?style=for-the-badge&logo=github" alt="Explore my repositories" /></a>
  <a href="https://github.com/manukailangasinghe1-spec?tab=followers"><img src="https://img.shields.io/github/followers/manukailangasinghe1-spec?label=Follow&style=for-the-badge&logo=github&color=1e3a8a" alt="Follow on GitHub" /></a>
  <img src="https://komarev.com/ghpvc/?username=manukailangasinghe1-spec&style=for-the-badge&color=06b6d4&label=Profile+views" alt="Profile views" />
</p>

<!-- Add your LinkedIn / portfolio here when ready, e.g.:
<a href="https://www.linkedin.com/in/YOUR-HANDLE"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
-->

<br />

<img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" alt="Random dev quote" />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:06b6d4,55:1e3a8a,100:0f172a&height=120&section=footer" alt="" width="100%" />

</div>
