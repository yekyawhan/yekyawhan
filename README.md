<!-- ═══════════════════════════════════════════════════════════ -->
<!--                    Y3KH · GitHub Profile                  -->
<!--         Cloud Infrastructure · Security · AI              -->
<!-- ═══════════════════════════════════════════════════════════ -->

<p align="center">
  <img src="./y3kh-banner.svg" alt="Y3KH — Cloud Infrastructure" width="100%">
</p>

<p align="center">
  <a href="https://y3kh.site"><img src="https://img.shields.io/badge/Y3KH%20Cloud-y3kh.site-00E5FF?style=for-the-badge&labelColor=0d1117" alt="Y3KH Cloud"/></a>
</p>

<p align="center">
  <a href="https://github.com/yekyawhan?tab=followers"><img src="https://img.shields.io/github/followers/yekyawhan?label=Followers&style=flat&logo=github&color=1e293b&labelColor=0d1117" alt="Followers"/></a>&nbsp;
  <a href="mailto:support@y3kh.site"><img src="https://img.shields.io/badge/Support-support%40y3kh.site-7C3AED?style=flat&labelColor=0d1117" alt="Support"/></a>&nbsp;
  <img src="https://komarev.com/ghpvc/?username=yekyawhan&label=Profile%20Views&color=00E5FF&style=flat" alt="Profile Views"/>
</p>

---

```
$ whoami
───────────────────────────────────────────────
  Ye Kyaw Han (Y3KH)
  Infrastructure Security Engineer
  Security Automation · Detection Engineering · AI Systems
───────────────────────────────────────────────
```

I build and run infrastructure that has to defend itself: a multi-tenant cloud
with real kernel-level isolation, automated SOC and detection pipelines, and AI
agents that operate the platform on their own.

---

### `> ls -la ~/projects/`

<table>
  <tr>
    <td width="50%" valign="top">

**⚙️ [y3kh-home-lab](https://github.com/yekyawhan/y3kh-home-lab)**
<sub>Proxmox + Docker homelab build — cluster, storage and
service stack as code.</sub>
<br/><sub>`Shell` `Proxmox` `Docker`</sub>

**🖥️ [zshell](https://github.com/yekyawhan/zshell)**
<sub>Catppuccin Mocha zsh + terminal + desktop setup for
Ubuntu 24.04 / Linux Mint.</sub>
<br/><sub>`Shell` `Zsh` `Linux`</sub>

**🌐 [omni-proxy](https://github.com/yekyawhan/omni-proxy)**
<sub>Authenticated cloud proxy provisioner for OmniRouter.</sub>
<br/><sub>`Shell` `Proxy` `Automation`</sub>

  </td>
  <td width="50%" valign="top">

**🛡️ [wazuh](https://github.com/yekyawhan/wazuh)**
<sub>Wazuh detection content — custom YARA rules and
rule/decoder sets.</sub>
<br/><sub>`YARA` `Detection Engineering`</sub>

**📊 [abuseip](https://github.com/yekyawhan/abuseip)**
<sub>Abuse-IP dashboard for triaging reported source addresses.</sub>
<br/><sub>`HTML` `Threat Intel` `Dashboard`</sub>

**📓 [home](https://github.com/yekyawhan/home)**
<sub>Personal knowledge base, published at
[y3kh.vercel.app](https://y3kh.vercel.app/).</sub>
<br/><sub>`SCSS` `Documentation`</sub>

  </td>
  </tr>
</table>

> Commercial work — the Y3KH Cloud control plane and the Wazuh Active Response
> framework — stays private.

---

### `> cat active_focus.yml`

```yaml
engineering:
  - SOC Automation & Active Response Workflows
  - Detection Engineering & Threat Monitoring
  - AI-Powered Infrastructure Agents
  - Endpoint Security Engineering

infrastructure:
  - Proxmox VE Clusters & Virtualization
  - Docker Swarm Orchestration
  - Wazuh SIEM/XDR Operations
  - Multi-Tenant Network Isolation

control_plane:
  - In-house billing, provisioning, client dashboard
  - Order → isolated VM, zero touch
```

---

### `> echo $TECH_STACK`

<p align="center">

**Development**

<img src="https://skillicons.dev/icons?i=python,bash,powershell,php,laravel,nodejs&theme=dark" alt="Dev"/>

**Infrastructure**

<img src="https://skillicons.dev/icons?i=linux,docker,git,github,nginx,postgres,mysql,redis&theme=dark" alt="Infra"/>

</p>

**Security Engineering**

<p align="center">

`Wazuh` `Sysmon` `Elastic Stack` `Suricata` `YARA` `nftables` `Active Response` `SOC Automation`

</p>

---

### `> show metrics --github`

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=yekyawhan&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&icon_color=00E5FF&title_color=00E5FF&text_color=94A3B8&ring_color=7C3AED" alt="GitHub Stats"/>
  &nbsp;
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=yekyawhan&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00E5FF&text_color=94A3B8" alt="Top Languages"/>
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=yekyawhan&theme=tokyonight&hide_border=true&background=0D1117&ring=00E5FF&fire=7C3AED&currStreakLabel=00E5FF" alt="Streak Stats"/>
</p>

---

### `> cat lab_specs.json`

```json
{
  "name": "Y3KH Cloud — production estate",
  "compute": "Proxmox VE cluster, KVM + LXC",
  "storage": "ZFS + Ceph, enterprise NVMe",
  "network": "SDN VXLAN overlay, per-tenant VLAN + /29",
  "provisioning": "in-house control plane — order to booting VM, zero touch",
  "siem": "Wazuh XDR + Sysmon + Elastic",
  "ai": "Autonomous agent platforms",
  "monitoring": "End-to-end observability stack"
}
```

---

<p align="center">
  <img src="./y3kh-isolation.svg" alt="How an order becomes an isolated machine — ORDER → PROVISIONER → PROXMOX → ISOLATION" width="100%">
</p>

---

## ☁️ Work With Me

**[Y3KH Cloud](https://y3kh.site)** is the part of this that pays for itself —
hosting and cloud VPS on my own Proxmox VE cluster, built so no two tenants
share a broadcast domain.

- **Isolation you can check** — own VLAN and `/29` per service, `nftables` drops
  tenant-to-tenant traffic at the kernel, CPU/RAM/IO capped with Cgroups v2.
- **Migration handled** — free moves from cPanel, Plesk or DirectAdmin, free SSL,
  30-day money-back, support in Burmese and English.

<p align="center">
  <a href="https://y3kh.site/client/store"><img src="https://img.shields.io/badge/Order%20now-y3kh.site%2Fclient%2Fstore-00E5FF?style=for-the-badge&labelColor=0d1117" alt="Order now"/></a>
</p>

<sub>Also available: **[SOC Automation Template Pack](https://soc-templates.vercel.app)** — production-ready n8n workflows for Wazuh alerting, triage and response.</sub>

---

### `> cat philosophy.md`

> **Build reliable systems. Automate repetitive work.**
> **Secure everything by design. Continuously improve.**
>
> *Reduce chaos. Increase execution. Remove everything unnecessary.*

---

### `> cat contact.txt`

```
website   https://y3kh.site
support   support@y3kh.site
console   https://y3kh.site/client/login
```

---

<p align="center">
  <sub>
    <code>y3kh@infra:~$</code> Building secure infrastructure through automation.
  </sub>
</p>
