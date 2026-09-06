<h1 align="center">Hi, I'm Dino 👋</h1>

<p align="center">
  <b>Electrical Engineering Student · Backend-Focused Full-Stack Developer</b><br/>
  <sub>Bosnia and Herzegovina 🇧🇦</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-Backend_&_APIs-2F6FEB?style=flat-square" alt="Focus"/>
  <img src="https://img.shields.io/badge/Ecosystems-.NET_%7C_JVM-7B61FF?style=flat-square" alt="Ecosystems"/>
  <img src="https://img.shields.io/badge/Always-Learning-2EA043?style=flat-square" alt="Learning"/>
</p>

---

## About Me

I'm an Electrical Engineering student who ended up falling for software — specifically for the part where you take a messy real-world process and turn it into a system that actually holds up under load.

My core is **backend engineering**: REST APIs, relational data modelling, authentication and authorization, clean service layers. I started in the **.NET ecosystem** and I'm now building on the **JVM side** with Java and Spring Boot — because the principles that matter (architecture, security, separation of concerns) travel across stacks, and the frameworks are just dialects.

On the frontend I work with **React + TypeScript**, and I'm currently picking up **Angular**.

```csharp
public class Dino
{
    public string   Role         => "Backend Developer";
    public string[] Ecosystems   => [".NET", "JVM"];
    public string[] Focus        => ["Clean architecture", "API security", "Multi-tenancy"];
    public string[] Learning     => ["Spring Boot", "Angular", "System design"];
    public string   Philosophy   => "Frameworks are dialects. Principles are the language.";
    public string   FunFact      => "Electrical engineering taught me to debug before I ever wrote code.";
}
```

- 💼 Trying to be a **developer** while finishing my degree
- 🔭 Building **multi-tenant SaaS applications**, REST APIs and real-time systems
- 📫 Reach me at **dinoruznic77@gmail.com**

---

## Tech Stack

### Languages
<p>
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white" alt="C#"/>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/SQL-CC2927?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL"/>
</p>

### Backend
<p>
  <img src="https://img.shields.io/badge/ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="ASP.NET Core"/>
  <img src="https://img.shields.io/badge/Entity_Framework-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="EF Core"/>
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/Liquibase-2962FF?style=for-the-badge&logo=liquibase&logoColor=white" alt="Liquibase"/>
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT"/>
</p>

### Frontend
<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular"/>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind"/>
</p>

### Data & Infrastructure
<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black" alt="Swagger"/>
</p>

### Tools
<p>
  <img src="https://img.shields.io/badge/Visual_Studio-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white" alt="Visual Studio"/>
  <img src="https://img.shields.io/badge/IntelliJ_IDEA-000000?style=for-the-badge&logo=intellijidea&logoColor=white" alt="IntelliJ IDEA"/>
  <img src="https://img.shields.io/badge/Rider-000000?style=for-the-badge&logo=rider&logoColor=white" alt="Rider"/>
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" alt="Postman"/>
</p>

---

## Featured Projects

### 💈 [Barber Shop Management System](https://github.com/dinoruznic/BarberShop)
A **production-oriented multi-tenant SaaS platform** for barber shops and appointment-based businesses. Multiple shops run on a single instance with strict data isolation between them.

**Highlights:**
- Multi-tenant architecture with tenant isolation enforced at the service layer
- JWT authentication with refresh token rotation and revocation
- Role-based authorization (`CLIENT` / `EMPLOYEE` / `OWNER`) with ownership validation
- Real-time appointment slot calculation and snapshot pricing
- Progressive account lockout, rate limiting, security audit logging
- Generic service architecture — Template Method, Facade, Strategy and Factory patterns
- In-app + email notifications (MailKit), inventory, reviews, time-off approval workflow

`ASP.NET Core` `EF Core` `PostgreSQL` `React` `TypeScript` `Docker`

---

### 🎮 [EsportsHub](https://github.com/dinoruznic/EsportsHub)
An **eSports tournament platform** for League of Legends (multi-game ready) — a player transfer market, tournaments with live brackets, and real-time match tracking. My first serious project on the **JVM**.

**Highlights:**
- Generic multi-game domain model — adding a game is a row, not a schema change
- Database schema fully versioned with **Liquibase** migrations
- Event + broadcast architecture: bracket, referee input and in-game data over one **WebSocket** layer
- **State machines** for match & tournament lifecycles
- Classic design patterns mapped to real components — Strategy, Builder, Facade, Observer

`Java` `Spring Boot` `PostgreSQL` `Liquibase` `Docker` `WebSocket` `Angular`

---

### 💰 [Expense Tracker API](https://github.com/dinoruznic/ExpenseTracker)
REST API for personal expense tracking — budgets, categories and a dashboard, with a separated backend and frontend client.

`C#` `ASP.NET Core` `REST API` `Docker`

---

## Currently Learning

Expanding beyond a single ecosystem — the goal is to reach for the right tool, not just the familiar one.

| | |
|---|---|
| ☕ **Java / Spring Boot** | Applying my backend experience on the JVM — currently building EsportsHub |
| 🅰️ **Angular** | Adding a second frontend framework alongside React |
| 🏛️ **Architecture & patterns** | Clean architecture, DDD concepts, system design |
| 🔐 **Application security** | Auth flows, threat modelling, secure API design |

---

## GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=dinoruznic&show_icons=true&hide_border=true&theme=tokyonight" alt="Dino's GitHub stats" height="165"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=dinoruznic&layout=compact&hide_border=true&theme=tokyonight" alt="Top languages" height="165"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=dinoruznic&hide_border=true&theme=tokyonight" alt="GitHub streak"/>
</p>

---

## Get in Touch

<p align="center">
  <a href="mailto:dinoruznic77@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://github.com/dinoruznic">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>
