<!-- ═══════════════════════════════════════════════════════════ -->
<!--                    Y3KH · GitHub Profile                  -->
<!--         Cloud Infrastructure · Security · AI              -->
<!-- ═══════════════════════════════════════════════════════════ -->

<p align="center">
  <img src="./y3kh-banner.svg" alt="Y3KH — Cloud Infrastructure" width="100%">
</p>

<p align="center">
  <a href="https://y3kh.site"><img src="https://img.shields.io/badge/Y3KH%20Cloud-y3kh.site-00E5FF?style=flat&labelColor=0d1117" alt="Y3KH Cloud"/></a>&nbsp;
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
  Founder — Y3KH Cloud
  Security Automation · Detection Engineering · AI Systems
───────────────────────────────────────────────
```

I build and sell the infrastructure I would want to use myself: hosting and
cloud VPS with real kernel-level isolation, automated SOC and detection
pipelines, and AI agents that operate the platform on their own.

---

## ☁️ What I Build & Sell

**[Y3KH Cloud](https://y3kh.site)** is my hosting and cloud business — a full
billing and provisioning control plane I built and run on my own Proxmox VE
cluster. An order provisions a real, isolated machine in minutes; nothing is
oversold and nothing is shared.

```yaml
# https://y3kh.site/client/store  ·  current pricing lives there
company:        Y3KH Cloud  (y3kh.site)
control_plane:  in-house billing, provisioning, client dashboard
web_hosting:    NVMe + Nginx/PHP-FPM, Cgroups v2 limits     from $1.99/mo
wordpress:      managed WordPress stack                     from $3.99/mo
cloud_vps:      KVM, full root, dedicated CPU + RAM         from $2.50/mo
n8n_hosting:    managed n8n automation                      from $4.99/mo
agentic_ai:     AI agent hosting                            from $7.99/mo
ai_llm_stack:   self-hosted LLM serving                     from $9.99/mo
domains:        .com .net .org .co .io + free SSL           from $6.99/yr
```

**Why customers move to it**

- **Per-customer isolation, not a shared bucket** — every service gets its own
  VLAN (`1000 + service_id`) and its own `/29` subnet, with `nftables` rules
  that drop customer-to-customer traffic at the kernel. No ARP spoofing, no
  neighbour scanning, no noisy-tenant neighbours.
- **Dedicated resources, enforced** — CPU, memory and I/O capped with Linux
  Cgroups v2, so you get the capacity you paid for.
- **NVMe everywhere** — no spinning disks in the storage path.
- **Free SSL, free migration, 30-day money-back** — moves from cPanel, Plesk or
  DirectAdmin are handled end to end.
- **Bilingual support** — Burmese and English, from the person who builds it.

<table>
  <tr>
    <td align="center" width="50%">

**Need a server, a site, or an AI stack running?**

<a href="https://y3kh.site/client/store"><img src="https://img.shields.io/badge/Order%20now-y3kh.site%2Fclient%2Fstore-00E5FF?style=for-the-badge&labelColor=0d1117" alt="Order now"/></a>

  </td>
    <td align="center" width="50%">

**Want a security or automation build?**

<a href="mailto:support@y3kh.site"><img src="https://img.shields.io/badge/Talk%20to%20me-support%40y3kh.site-7C3AED?style=for-the-badge&labelColor=0d1117" alt="Contact"/></a>

  </td>
  </tr>
</table>

<sub>Also available: **[SOC Automation Template Pack](https://soc-templates.vercel.app)** — production-ready n8n workflows for Wazuh alerting, triage and response.</sub>

---

<p align="center">
  <img src="./y3kh-isolation.svg" alt="How an order becomes an isolated machine — ORDER → PROVISIONER → PROXMOX → ISOLATION" width="100%">
</p>

---

### `> cat active_focus.yml`

```yaml
business:
  - Y3KH Cloud — hosting, cloud VPS, AI stacks
  - Control-plane engineering — billing, provisioning, dashboards

engineering:
  - SOC Automation & Active Response Workflows
  - Detection Engineering & Threat Monitoring
  - AI-Powered Infrastructure Agents
  - Endpoint Security Engineering

infrastructure:
  - Proxmox VE Clusters & Virtualization
  - Docker Swarm Orchestration
  - Wazuh SIEM/XDR Operations
  - VPN & Network Security
```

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

> The Y3KH Cloud control plane and the Wazuh Active Response framework
> are commercial work and stay private.

---

### `> cat lab_specs.json`

```json
{
  "name": "Y3KH Cloud — production estate",
  "purpose": "Hosting business + security automation R&D",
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
billing   info@y3kh.site
console   https://y3kh.site/client/login
```

---

<p align="center">
  <sub>
    <code>y3kh@infra:~$</code> Building secure infrastructure through automation.
  </sub>
</p>