<div align="center">

<sub>C L A U P E A K &nbsp; / &nbsp; E N G I N E E R I N G</sub>

# Building infrastructure that holds up.

**AI infrastructure &nbsp;·&nbsp; Backend systems &nbsp;·&nbsp; Platform engineering**

Reliable by design. Measurable by default. Operable in practice.

[Repositories](https://github.com/claupeakai?tab=repositories) &nbsp; / &nbsp; [Engineering focus](#engineering-focus) &nbsp; / &nbsp; [Technology stack](#technology-stack) &nbsp; / &nbsp; [Activity](#github-activity)

<img src="https://raw.githubusercontent.com/claupeakai/claupeakai/main/assets/github-stats.svg" width="100%" alt="GitHub statistics from the public contribution calendar" />

<img src="https://raw.githubusercontent.com/claupeakai/claupeakai/main/assets/contribution-snake.svg" width="100%" alt="Animated snake traversing real GitHub contributions" />

</div>

### About

I build and operate AI application infrastructure, focusing on request routing, tenant boundaries, performance, and systems that keep services available when things go wrong. I care about software that is easy to reason about, observe, and roll back.

### Engineering focus

<table>
<tr>
<td width="50%" valign="top"><h4>AI infrastructure</h4>API gateways, provider interoperability, streaming APIs, request lifecycle, and model routing.</td>
<td width="50%" valign="top"><h4>Systems reliability</h4>Tail latency, graceful degradation, capacity planning, observability, and incident recovery.</td>
</tr>
<tr>
<td width="50%" valign="top"><h4>Platform engineering</h4>Containerized workloads, reproducible releases, private networks, traffic migration, and CI/CD.</td>
<td width="50%" valign="top"><h4>Security & data</h4>Multi-tenant isolation, trust boundaries, state consistency, access control, backup and recovery.</td>
</tr>
</table>

### Technology stack

<div align="center">

**Languages & runtime**

<img height="36" alt="TypeScript" src="https://img.shields.io/badge/TypeScript-245B8E?style=for-the-badge&logo=typescript&logoColor=white" /> <img height="36" alt="Node.js" src="https://img.shields.io/badge/Node.js-387446?style=for-the-badge&logo=nodedotjs&logoColor=white" /> <img height="36" alt="Python" src="https://img.shields.io/badge/Python-336B9D?style=for-the-badge&logo=python&logoColor=white" /> <img height="36" alt="Bash" src="https://img.shields.io/badge/Bash-334155?style=for-the-badge&logo=gnubash&logoColor=white" />

**Data & infrastructure**

<img height="36" alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-335D87?style=for-the-badge&logo=postgresql&logoColor=white" /> <img height="36" alt="Redis" src="https://img.shields.io/badge/Redis-A63746?style=for-the-badge&logo=redis&logoColor=white" /> <img height="36" alt="Docker" src="https://img.shields.io/badge/Docker-167CB5?style=for-the-badge&logo=docker&logoColor=white" /> <img height="36" alt="Linux" src="https://img.shields.io/badge/Linux-334155?style=for-the-badge&logo=linux&logoColor=white" />

**Networking & delivery**

<img height="36" alt="Nginx" src="https://img.shields.io/badge/Nginx-176B54?style=for-the-badge&logo=nginx&logoColor=white" /> <img height="36" alt="HAProxy" src="https://img.shields.io/badge/HAProxy-334155?style=for-the-badge" /> <img height="36" alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-C66B24?style=for-the-badge&logo=cloudflare&logoColor=white" /> <img height="36" alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-245B8E?style=for-the-badge&logo=githubactions&logoColor=white" />

**Operations & security tooling**

<img height="36" alt="Dokploy" src="https://img.shields.io/badge/Dokploy-334155?style=for-the-badge" /> <img height="36" alt="SafeLine WAF" src="https://img.shields.io/badge/SafeLine%20WAF-176B54?style=for-the-badge" /> <img height="36" alt="Restic" src="https://img.shields.io/badge/Restic-245B8E?style=for-the-badge" />

</div>

### GitHub activity

<div align="center">

<img src="https://raw.githubusercontent.com/claupeakai/claupeakai/main/assets/contribution-3d.svg" width="100%" alt="Animated 3D isometric skyline of actual daily public GitHub contributions" />

<sub>Daily public contribution data · refreshed by <a href="https://github.com/claupeakai/claupeakai/actions/workflows/profile-activity.yml">GitHub Actions</a>. Private repository details are not included.</sub>

</div>

### System design mindset

A reference pattern for AI request lifecycles:

```text
  Client → Gateway → Policy → Router → Provider
              │                  │
              └──── telemetry ───┘
                       ↓
                  Observability
```

| Principle | Practice |
| :--- | :--- |
| Correctness first | Explicit trust boundaries; fail closed on unknown ownership. |
| Performance with evidence | Measure p50, p95, p99, throughput, and resource usage. |
| Reversible delivery | Small changes, staged rollout, independent health checks. |
| Operability | Good runbooks, recovery drills, and clear ownership. |

### On my radar

Public forks I keep around for reference.

| Repository | Area | Source |
| :--- | :--- | :--- |
| [hindsight](https://github.com/claupeakai/hindsight) | Agent memory · Python | [upstream](https://github.com/hindsightai/hindsight) |
| [ascii-reveal](https://github.com/claupeakai/ascii-reveal) | Interface experiments · TypeScript | [upstream](https://github.com/quanhoangindex/ascii-reveal) |

---

<div align="center"><sub>Design for failure. Build for the long run.</sub></div>
