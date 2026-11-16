<div align="center">

# Hola, soy Agustín 👋

### Full-Stack Developer · Java & PHP Developer · Infrastructure & DevOps

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&pause=1000&color=20C20E&center=true&vCenter=true&width=520&lines=Full-Stack+%26+Infrastructure+Architect;Code+%C2%B7+Architecture+%C2%B7+High+Availability;PHP+%7C+JS%2FTS+%7C+Docker+%7C+Proxmox)](https://git.io/typing-svg)

**Diseño, construyo y opero** productos end-to-end: del código a la infraestructura crítica en alta disponibilidad.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/agustin-rubi-hernandez)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:agusrubher@gmail.com)

</div>

---

## Sobre mí

Desarrollador web full-stack con mentalidad de **ownership**: no me limito a entregar features. Participo en el **diseño funcional**, la **arquitectura del producto** y el **despliegue** sobre infraestructuras resilientes.

Mi valor está en conectar tres capas que suelen vivir en silos:

- **Software Engineering** — aplicaciones web robustas y mantenibles  
- **Architecture** — decisiones de producto alineadas con escalabilidad y fiabilidad  
- **DevOps / SRE / SysAdmin** — operación real de sistemas en producción con HA  

Creo que un buen sistema no termina en el merge: termina cuando aguanta fallos, se recupera solo y el equipo puede dormir tranquilo.

---

## Featured Infrastructure Architecture

Diseñé, aprovisioné y configuré **de cero** un clúster de servidores propios para migrar la infraestructura corporativa de la empresa a un entorno de **alta disponibilidad**.

### Stack de producción

| Capa | Tecnología | Rol |
|------|------------|-----|
| Virtualización & HA | **Proxmox VE** + Proxmox HA Cluster | Hypervisor y failover de VMs |
| Bases de datos | **MariaDB Galera Cluster** | Replicación síncrona multi-nodo |
| Balanceo & failover | **HAProxy** + **Keepalived** | Load balancing + VIP / Floating IP |
| Código & sync | **Gitea** + **Syncthing** + pipelines | Repos, sincronización y automatización |
| Redes & seguridad | **WireGuard** / **OpenVPN** | VPN corporativa interna |

### Topología (producción)

```mermaid
flowchart TB
  subgraph Edge["Entrada / Failover"]
    VIP["Virtual IP<br/>Keepalived"]
    LB["HAProxy<br/>Load Balancer"]
    VIP --> LB
  end

  subgraph Compute["Proxmox VE HA Cluster"]
    N1["Nodo 1"]
    N2["Nodo 2"]
    N3["Nodo 3"]
  end

  subgraph Data["Datos"]
    GALERA["MariaDB Galera Cluster<br/>replicación síncrona"]
  end

  subgraph Platform["Plataforma"]
    GITEA["Gitea"]
    SYNC["Syncthing"]
    PIPE["Pipelines"]
  end

  subgraph Network["Acceso seguro"]
    VPN["WireGuard / OpenVPN"]
  end

  Clients["Clientes / Usuarios"] --> VIP
  VPN --> VIP
  LB --> N1
  LB --> N2
  LB --> N3
  N1 & N2 & N3 --> GALERA
  N1 & N2 & N3 --> GITEA
  GITEA --> SYNC
  PIPE --> N1 & N2 & N3
```

**Outcome:** infraestructura propia, control total del stack y capacidad de absorber fallos de nodo sin downtime de servicio.

---

## Tech Stack

### Backend
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)

### Frontend
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

### DevOps / Infraestructura
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![HAProxy](https://img.shields.io/badge/HAProxy-1E54A4?style=for-the-badge&logo=haproxy&logoColor=white)
![Keepalived](https://img.shields.io/badge/Keepalived-2C3E50?style=for-the-badge&logo=linux&logoColor=white)
![Gitea](https://img.shields.io/badge/Gitea-609926?style=for-the-badge&logo=gitea&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

### Redes / Bases de datos
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Galera](https://img.shields.io/badge/Galera_Cluster-00ADEF?style=for-the-badge&logo=mariadb&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=for-the-badge&logo=wireguard&logoColor=white)
![OpenVPN](https://img.shields.io/badge/OpenVPN-EA7E20?style=for-the-badge&logo=openvpn&logoColor=white)
![Syncthing](https://img.shields.io/badge/Syncthing-1464F4?style=for-the-badge&logo=syncthing&logoColor=white)

---

## GitHub Stats

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=AgustinRH&theme=radical" height="200" alt="GitHub Stats" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=AgustinRH&theme=radical" height="200" alt="Top Languages" />
</div>

---

## Contacto

¿Hablamos de arquitectura, HA o productos full-stack?

<p align="center">
  <a href="https://linkedin.com/in/agustin-rubi-hernandez" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:agusrubher@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>
