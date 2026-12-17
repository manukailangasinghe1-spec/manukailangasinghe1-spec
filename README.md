<!-- ============================== HEADER ============================== -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:06b6d4&height=200&section=header&text=Manuka%20Ilangasinghe&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=Software%20Engineering%20Undergraduate%20%E2%80%A2%20Full-Stack%20Web%20Developer&descAlignY=58&descSize=16&animation=fadeIn" alt="Manuka Ilangasinghe" width="100%" />

<a href="https://github.com/manukailangasinghe1-spec">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=06B6D4&center=true&vCenter=true&width=620&lines=Building+real-world+web+applications;React+%E2%80%A2+Next.js+%E2%80%A2+TypeScript+%E2%80%A2+FastAPI;Exploring+AI+%26+Machine+Learning;Based+in+Sri+Lanka+%F0%9F%87%B1%F0%9F%87%B0" alt="Typing intro" />
</a>

<p>
  <img src="https://img.shields.io/badge/OUSL-Software%20Engineering-1e3a8a?style=flat-square&logo=bookstack&logoColor=white" alt="OUSL Software Engineering" />
  <img src="https://img.shields.io/badge/Sri%20Lanka-0f172a?style=flat-square&logo=googlemaps&logoColor=white" alt="Sri Lanka" />
  <img src="https://img.shields.io/badge/Open%20to-Internships%20%26%20Collaboration-06b6d4?style=flat-square" alt="Open to internships and collaboration" />
  <img src="https://komarev.com/ghpvc/?username=manukailangasinghe1-spec&style=flat-square&color=1e3a8a&label=Profile+views" alt="Profile views" />
</p>

</div>

---

## 👋 About Me

I'm a **Software Engineering undergraduate at the Open University of Sri Lanka (OUSL)** who enjoys turning ideas into working software. Most of my time goes into full-stack web apps — from React and Next.js frontends to Python and Supabase/PostgreSQL backends — and lately I'm exploring **AI & Machine Learning**.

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
  goal = "Build reliable software that solves real problems";

  sayHi(): string {
    return `Hi, I'm ${this.name}! Let's build something together 🚀`;
  }
}

console.log(new Developer().sayHi());
```

---

## 🛠️ Tech Stack

<table>
  <tr>
    <td align="center" width="140"><b>Languages</b></td>
    <td><img src="https://skillicons.dev/icons?i=ts,js,python,html,css,php&theme=dark" alt="TypeScript, JavaScript, Python, HTML, CSS, PHP" /></td>
  </tr>
  <tr>
    <td align="center"><b>Frontend</b></td>
    <td><img src="https://skillicons.dev/icons?i=react,nextjs,vite,tailwind&theme=dark" alt="React, Next.js, Vite, Tailwind CSS" /></td>
  </tr>
  <tr>
    <td align="center"><b>Backend &amp; Data</b></td>
    <td><img src="https://skillicons.dev/icons?i=fastapi,nodejs,postgres,supabase,firebase,mysql&theme=dark" alt="FastAPI, Node.js, PostgreSQL, Supabase, Firebase, MySQL" /></td>
  </tr>
  <tr>
    <td align="center"><b>Tools</b></td>
    <td><img src="https://skillicons.dev/icons?i=git,github,githubactions,docker,vscode,figma&theme=dark" alt="Git, GitHub, GitHub Actions, Docker, VS Code, Figma" /></td>
  </tr>
</table>

---

## 🚀 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🚌 <a href="https://github.com/manukailangasinghe1-spec/TapRide-system">TapRide</a></h3>
      <p>A Progressive Web App that brings a <b>digital wallet and QR-based fare collection</b> to private buses in Sri Lanka. Built as a group project for OUSL's Software Design module.</p>
      <ul>
        <li>Roles for passengers, conductors, drivers, bus owners and admins</li>
        <li>Entry/exit QR scanning with fare holds and digital receipts</li>
        <li>JWT auth, encrypted personal data and an audit log</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61dafb" alt="React" />
        <img src="https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
        <img src="https://img.shields.io/badge/PostgreSQL-4169e1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
        <img src="https://img.shields.io/badge/PWA-5a0fc8?style=flat-square&logo=pwa&logoColor=white" alt="PWA" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🧾 EECO POS System</h3>
      <p>A <b>point-of-sale and order-management</b> app for day-to-day business operations.</p>
      <ul>
        <li>Product, order and sales management</li>
        <li>Sales dashboards and charts</li>
        <li>PDF and Excel report export</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
        <img src="https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
        <img src="https://img.shields.io/badge/Firebase-dd2c00?style=flat-square&logo=firebase&logoColor=white" alt="Firebase" />
        <img src="https://img.shields.io/badge/Tailwind-06b6d4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
      </p>
      <sub>🔒 Private repository</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🌿 EECO AROMA Store</h3>
      <p>An <b>online store</b> for the EECO AROMA brand, with a product catalogue and a Supabase-backed data layer.</p>
      <p>
        <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
        <img src="https://img.shields.io/badge/Supabase-3ecf8e?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
        <img src="https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
      </p>
      <sub>🔒 Private repository</sub>
    </td>
    <td width="50%" valign="top">
      <h3>🔭 Coming next</h3>
      <p>Experiments with <b>AI &amp; Machine Learning</b> in Python, and more open-source projects. Follow along to see what I build next!</p>
    </td>
  </tr>
</table>

---

## 📊 GitHub Activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=manukailangasinghe1-spec&theme=tokyonight&hide_border=true&border_radius=10" alt="GitHub contribution streak" />

</div>

---

## 🤝 Let's Connect

<div align="center">

I'm always happy to collaborate on interesting projects, learn from others and grow together.

<a href="https://github.com/manukailangasinghe1-spec?tab=repositories"><img src="https://img.shields.io/badge/Explore-My%20Repositories-181717?style=for-the-badge&logo=github" alt="Explore my repositories" /></a>
<a href="https://github.com/manukailangasinghe1-spec?tab=followers"><img src="https://img.shields.io/github/followers/manukailangasinghe1-spec?label=Follow&style=for-the-badge&logo=github&color=1e3a8a" alt="Follow on GitHub" /></a>

<!-- Add your LinkedIn or portfolio link here, e.g.:
<a href="https://www.linkedin.com/in/YOUR-HANDLE"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
-->

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:06b6d4,50:1e3a8a,100:0f172a&height=110&section=footer" alt="" width="100%" />

</div>
