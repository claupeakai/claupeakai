<div align="center">

<sub> C L A U P E A K &nbsp; / &nbsp; E N G I N E E R I N G </sub>

# Building infrastructure that holds up.

**AI infrastructure &nbsp;·&nbsp; Backend systems &nbsp;·&nbsp; Platform engineering**

Reliable by design. Measurable by default. Operable in practice.

<img src="https://raw.githubusercontent.com/claupeakai/claupeakai/5000957f1e9ee71e872604d6b9535c5bbfed44c6/assets/signal-lab.svg" width="100%" alt="ClauPeak Signal Lab — animated snake, terminal cursor, and network waveform (decorative animation)" />


[Repositories](https://github.com/claupeakai?tab=repositories) &nbsp; / &nbsp; [Engineering focus](#engineering-focus) &nbsp; / &nbsp; [Toolbox](#toolbox)

</div>

---

### About

I build and operate AI application infrastructure, focusing on request routing, tenant boundaries, performance, and the systems that keep services available when things go wrong. My interest lies in the intersection of software and operations: shipping changes that are easy to reason about, observe, and roll back.

### Engineering focus

<table>
<tr>
<td width="50%" valign="top">
<h4>AI infrastructure</h4>
API gateways, provider interoperability, streaming APIs, request lifecycle, and model routing.
</td>
<td width="50%" valign="top">
<h4>Systems reliability</h4>
Tail latency, graceful degradation, capacity planning, observability, and incident recovery.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h4>Platform engineering</h4>
Containerized workloads, reproducible releases, private networks, traffic migration, and CI/CD.
</td>
<td width="50%" valign="top">
<h4>Security & data</h4>
Multi-tenant isolation, trust boundaries, state consistency, access control, backup and recovery.
</td>
</tr>
</table>

### Toolbox

**Application & automation**

<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-245B8E?style=flat-square&logo=typescript&logoColor=white" /> <img alt="Python" src="https://img.shields.io/badge/Python-245B8E?style=flat-square&logo=python&logoColor=white" /> <img alt="Bash" src="https://img.shields.io/badge/Bash-245B8E?style=flat-square&logo=gnubash&logoColor=white" />

**Data & runtime**

<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-334155?style=flat-square&logo=postgresql&logoColor=white" /> <img alt="Redis" src="https://img.shields.io/badge/Redis-334155?style=flat-square&logo=redis&logoColor=white" /> <img alt="Docker" src="https://img.shields.io/badge/Docker-334155?style=flat-square&logo=docker&logoColor=white" /> <img alt="Linux" src="https://img.shields.io/badge/Linux-334155?style=flat-square&logo=linux&logoColor=white" />

**Networking & delivery**

<img alt="Nginx" src="https://img.shields.io/badge/Nginx-0F766E?style=flat-square&logo=nginx&logoColor=white" /> <img alt="HAProxy" src="https://img.shields.io/badge/HAProxy-0F766E?style=flat-square" /> <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-0F766E?style=flat-square&logo=githubactions&logoColor=white" />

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

<div align="center">
<sub>Design for failure. Build for the long run.</sub>
</div>
