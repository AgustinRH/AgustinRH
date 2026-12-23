<div align="center">

# Hi, I'm Agustín 👋

### Java & PHP Developer · Infrastructure & DevOps

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&pause=1000&color=20C20E&center=true&vCenter=true&width=650&lines=Java+%26+PHP+Developer;Infrastructure+%26+DevOps;Proxmox+HA+%C2%B7+Linux+%C2%B7+Docker+%C2%B7+AWS+%28in+progress%29)](https://git.io/typing-svg)

**I build and run** web products end-to-end: from backend code to the high-availability infrastructure it runs on.

📍 Almería, Spain · 🇩🇪 Open to Backend / DevOps / Infrastructure roles in **Berlin from summer 2027**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/agustin-rubi-hernandez)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:agusrubher@gmail.com)

</div>

---

## About me

Full-stack developer with an **ownership mindset**. I don't just ship features: I take part in **functional design**, **architecture** and **deployment** on resilient infrastructure.

I like connecting three layers that usually live in silos:

- **Software Engineering**: robust, maintainable web applications (Java / Spring Boot, PHP / Laravel)
- **Architecture**: technical decisions aligned with scalability and reliability
- **DevOps / SysAdmin**: running real production systems with high availability

A good system doesn't end at the merge: it ends when it survives failures, recovers on its own and the team can sleep well.

🌱 **Currently learning:** AWS (Solutions Architect Associate), Kubernetes, German (aiming for B1)

---

## Featured: High-Availability Infrastructure

Designed, provisioned and configured **from scratch** a 3-site cluster of company-owned servers to migrate the corporate infrastructure to a **high-availability** environment.

📂 **Full write-up, design decisions, failure scenarios and sanitized example configs:** [proxmox-ha-lab](https://github.com/AgustinRH/proxmox-ha-lab)

### Production stack

| Layer | Technology | Role |
|------|------------|-----|
| Virtualization & HA | **Proxmox VE** HA Cluster + **Proxmox Backup Server** | Hypervisor, VM failover and backups |
| Databases | **MariaDB Galera Cluster** (3 nodes) | Synchronous multi-node replication |
| Load balancing & failover | **HAProxy** + **Keepalived** | Load balancing + virtual / floating IPs |
| Code & sync | **Gitea** + **Syncthing** + pipelines | Repos, sync and automation |
| Network & security | **WireGuard** site-to-site VPN, VLANs, 2x 10GbE per server | Encrypted inter-site connectivity |

### Topology (production)

```mermaid
flowchart TB
  subgraph Edge["Entry / Failover"]
    VIP["Virtual IP<br/>Keepalived"]
    LB["HAProxy<br/>Load Balancer"]
    VIP --> LB
  end

  subgraph Compute["Proxmox VE HA Cluster"]
    N1["Node 1"]
    N2["Node 2"]
    N3["Node 3"]
  end

  subgraph Data["Data"]
    GALERA["MariaDB Galera Cluster<br/>synchronous replication"]
    PBS["Proxmox Backup Server"]
  end

  subgraph Platform["Platform"]
    GITEA["Gitea"]
    SYNC["Syncthing"]
    PIPE["Pipelines"]
  end

  subgraph Network["Secure access"]
    VPN["WireGuard site-to-site VPN"]
  end

  Clients["Clients / Users"] --> VIP
  VPN --> VIP
  LB --> N1
  LB --> N2
  LB --> N3
  N1 & N2 & N3 --> GALERA
  N1 & N2 & N3 --> PBS
  N1 & N2 & N3 --> GITEA
  GITEA --> SYNC
  PIPE --> N1 & N2 & N3
```

**Outcome:** company-owned infrastructure, full control of the stack and the ability to survive node failures without service downtime.

---

## Featured projects

| Project | Stack | What it shows |
|---------|-------|---------------|
| [Proxmox HA Lab](https://github.com/AgustinRH/proxmox-ha-lab) | Proxmox VE, PBS, MariaDB Galera, HAProxy, Keepalived, WireGuard | Anonymized docs and example configs of the 3-site HA cluster I run in production: architecture, failover, backups and runbook |
| [HookRelay](https://github.com/AgustinRH/hookrelay) · [live](https://hookrelay.agustinrh.me) · [Swagger](https://hookrelay.agustinrh.me/swagger-ui.html) | Java 21, Spring Boot, PostgreSQL, RabbitMQ, Kubernetes, Prometheus | Reliable webhook delivery engine with transactional outbox, HMAC-SHA256 signing, idempotency, backoff retries, circuit breakers and DLQ replay |
| [Kivoo](https://github.com/AgustinRH/kivoo) · [live](https://kivoo.pro) | Next.js, TypeScript, Prisma, PostgreSQL, Stripe webhooks, Docker | Multi-tenant booking software with a public page per business, weekly agenda, and deposits confirmed only by signed Stripe webhooks |
| [DishToday](https://github.com/AgustinRH/dishtoday) · [live](https://dishtoday.eu) | NestJS, TypeORM, PostgreSQL, Flutter, Firebase Auth, Docker | Production app that matches your pantry against 500+ recipes, with shopping list, weekly planner and admin panel |
| [FestivAll](https://github.com/AgustinRH/FestivAll) · [live](https://festivall.club) | Angular 19, NestJS 11, MariaDB, Stripe, Docker, k6 | Final degree project: full-stack event ticketing platform with payments, QR/PDF tickets and admin panel |
| [CI/CD with Flask](https://github.com/AgustinRH/ci-cd-flask) | Python, Flask, GitHub Actions | Automated testing and deployment pipeline |
| [Middle-earth REST API](https://github.com/AgustinRH/API-REST-sobre-la-Tierra-Media-del-universo-Tolkien) | Laravel 11, PHP, Eloquent | REST API for heroes, creatures, kingdoms and artefacts |
| [Simple Laravel CMS](https://github.com/AgustinRH/simple-laravel-cms) | Laravel, Breeze, Eloquent, Blade | Blog/CMS with authentication and user roles |

---

## Tech Stack

### Backend
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)

### Frontend
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

### DevOps / Infrastructure
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![HAProxy](https://img.shields.io/badge/HAProxy-1E54A4?style=for-the-badge&logo=haproxy&logoColor=white)
![Keepalived](https://img.shields.io/badge/Keepalived-2C3E50?style=for-the-badge&logo=linux&logoColor=white)
![Gitea](https://img.shields.io/badge/Gitea-609926?style=for-the-badge&logo=gitea&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

### Networking / Databases
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Galera](https://img.shields.io/badge/Galera_Cluster-00ADEF?style=for-the-badge&logo=mariadb&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=for-the-badge&logo=wireguard&logoColor=white)
![Syncthing](https://img.shields.io/badge/Syncthing-1464F4?style=for-the-badge&logo=syncthing&logoColor=white)

---

## GitHub Stats

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=AgustinRH&theme=radical" height="200" alt="GitHub Stats" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=AgustinRH&theme=radical" height="200" alt="Top Languages" />
</div>

---

## Contact

Want to talk about backend, high availability or infrastructure?

<p align="center">
  <a href="https://linkedin.com/in/agustin-rubi-hernandez" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:agusrubher@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>
