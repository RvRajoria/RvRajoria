<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:07110A,50:12351A,100:39FF14&height=220&section=header&text=Ravi%20Rajoria&fontSize=54&fontColor=39FF14&fontAlignY=38&desc=Senior%20DevSecOps%20Engineer%20%7C%20Cloud%20Solutions%20Architect&descSize=18&descAlignY=62&animation=twinkling&font=Outfit" width="100%" alt="Ravi Rajoria header" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=22&duration=3000&pause=900&color=39FF14&center=true&vCenter=true&width=850&lines=Building+Secure+%26+Scalable+Azure+Infrastructure;Terraform+%7C+Azure+%7C+GitHub+Actions;DevSecOps+%7C+Cloud+Networking+%7C+Automation" alt="Typing introduction" />
</a>

<br/>

![Azure Architecture](https://img.shields.io/badge/Azure-Multi--Region%20Architecture-39FF14?style=for-the-badge&logo=microsoftazure&logoColor=07110A)
![Security](https://img.shields.io/badge/Security-Defense%20in%20Depth-39FF14?style=for-the-badge&logo=cloudflare&logoColor=07110A)
![IaC](https://img.shields.io/badge/IaC-Terraform-39FF14?style=for-the-badge&logo=terraform&logoColor=07110A)

<br/>

[![Email](https://img.shields.io/badge/Email-Contact-39FF14?style=flat-square&logo=gmail&logoColor=07110A)](mailto:ravi.noreboot@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-39FF14?style=flat-square&logo=linkedin&logoColor=07110A)](https://www.linkedin.com/in/ravi-r-5094513aa/)
![Profile Views](https://komarev.com/ghpvc/?username=RvRajoria&color=39FF14&style=flat-square&label=PROFILE+VIEWS)

</div>

---

## ` whoami `

I'm a **Senior DevSecOps Engineer and Cloud Solutions Architect** focused on building secure, scalable, and automated cloud environments.

My work and hands-on projects cover Azure infrastructure, multi-region architecture, Terraform-based Infrastructure as Code, CI/CD automation, network security, and cloud governance.

## ⚡ Areas of Focus

| Area | What I work with |
|---|---|
| **Cloud & Networking** | Microsoft Azure, Virtual Networks, Azure Front Door, Application Gateway, Load Balancers, VPN Gateway |
| **Infrastructure as Code** | Terraform, reusable modules, remote infrastructure workflows |
| **DevSecOps & CI/CD** | GitHub Actions, YAML pipelines, validation, security scanning, deployment automation |
| **Security** | WAF, Azure Firewall, NSGs, Azure Bastion, Key Vault, Zero-Trust principles |
| **Governance & FinOps** | Azure Policy, cost visibility, automation, monitoring |
| **Scripting** | PowerShell, Linux |

## 🚀 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🏗️ <a href="https://github.com/RvRajoria/azure-multiregion-landing-zone">Azure Multi-Region Landing Zone</a></h3>
      Modular Terraform IaC for an Active-Active, multi-region Azure 3-tier architecture across India and USA, featuring Front Door, Application Gateway WAF, Azure Firewall, VPN Gateway, NSGs, Bastion, and Key Vault.
      <br/><br/>
      <code>Terraform</code> <code>Azure</code> <code>Networking</code> <code>WAF</code>
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ <a href="https://github.com/RvRajoria/azure-devsecops-pipelines">Azure DevSecOps Pipelines</a></h3>
      Reusable multi-stage YAML pipeline templates covering Terraform validation, Checkov security scanning, Infracost, multi-region deployment, and drift detection.
      <br/><br/>
      <code>GitHub Actions</code> <code>Checkov</code> <code>Infracost</code> <code>PowerShell</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧭 <a href="https://github.com/RvRajoria/azure-active-active-migration-blueprint">Azure Active-Active Migration Blueprint</a></h3>
      Enterprise migration decision matrix, wave planning, migration checklists, and Front Door + Application Gateway WAF cutover runbooks.
      <br/><br/>
      <code>Azure Front Door</code> <code>Migration</code> <code>Failover</code>
    </td>
    <td width="50%" valign="top">
      <h3>📊 <a href="https://github.com/RvRajoria/azure-finops-governance-automation">Azure FinOps & Governance Automation</a></h3>
      Azure Policy definitions for subnet NSG governance, plus PowerShell automation runbooks for non-production VM lifecycle management.
      <br/><br/>
      <code>Azure Policy</code> <code>FinOps</code> <code>Azure Monitor</code> <code>PowerShell</code>
    </td>
  </tr>
</table>

## 🏛️ Architecture Highlights

### 🌐 Multi-Region Active-Active Architecture

A global traffic flow using Azure Front Door to route users to regional Application Gateway WAF instances, followed by segmented application tiers.

```mermaid
flowchart TD
    U[Global Users] --> AFD[Azure Front Door]
    AFD --> AGWI[Application Gateway WAF - India]
    AFD --> AGWU[Application Gateway WAF - USA]

    subgraph INDIA[India Region]
      AGWI --> FEI[Frontend Subnet]
      FEI --> ILBI[Internal Load Balancer]
      ILBI --> BEI[Backend Subnet]
      BEI --> DBI[Database Subnet]
      FWI[Azure Firewall]
      VPNI[VPN Gateway]
    end

    subgraph USA[USA Region]
      AGWU --> FEU[Frontend Subnet]
      FEU --> ILBU[Internal Load Balancer]
      ILBU --> BEU[Backend Subnet]
      BEU --> DBU[Database Subnet]
      FWU[Azure Firewall]
    end
```

### 🔐 Zero-Trust Network Security

| Layer | Component | Purpose |
|---|---|---|
| Global edge | Azure Front Door | Global routing and regional health probing |
| Regional ingress | Application Gateway + WAF | Inspect and protect inbound web traffic |
| Network perimeter | Azure Firewall | Centralized network traffic filtering |
| Hybrid connectivity | VPN Gateway | Encrypted site-to-site connectivity |
| Workload isolation | Network Security Groups | Control traffic between subnet tiers |
| Admin access | Azure Bastion | Browser-based VM administration without public SSH/RDP exposure |
| Secrets & governance | Key Vault + Azure Policy | Secret management and policy-based compliance |

### 🧱 Architectural Pillars

- **Global resilience:** Front Door-based routing across India and USA regions.
- **Defense in depth:** Separate Frontend, Backend, Database, and Bastion subnets.
- **Private administration:** Azure Bastion for administrative access to Backend and Database VMs.
- **Governance:** Azure Policy, NSGs, Key Vault, and diagnostic integrations.

## 🛠️ Technology Stack

<div align="center">

![Azure](https://img.shields.io/badge/Microsoft_Azure-39FF14?style=for-the-badge&logo=microsoftazure&logoColor=07110A)
![Terraform](https://img.shields.io/badge/Terraform-39FF14?style=for-the-badge&logo=terraform&logoColor=07110A)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-39FF14?style=for-the-badge&logo=githubactions&logoColor=07110A)
![PowerShell](https://img.shields.io/badge/PowerShell-39FF14?style=for-the-badge&logo=powershell&logoColor=07110A)
![Linux](https://img.shields.io/badge/Linux-39FF14?style=for-the-badge&logo=linux&logoColor=07110A)
![Git](https://img.shields.io/badge/Git-39FF14?style=for-the-badge&logo=git&logoColor=07110A)

</div>

## 📊 GitHub Analytics

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=RvRajoria&show_icons=true&hide_border=true&bg_color=07110A&title_color=39FF14&icon_color=39FF14&text_color=C9D1D9" alt="GitHub statistics" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=RvRajoria&layout=compact&hide_border=true&bg_color=07110A&title_color=39FF14&text_color=C9D1D9" alt="Most used languages" />

<br/>

<img src="https://streak-stats.demolab.com?user=RvRajoria&hide_border=true&background=07110A&ring=39FF14&fire=39FF14&currStreakLabel=39FF14&sideLabels=C9D1D9&dates=8B949E" alt="GitHub contribution streak" />

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=RvRajoria&bg_color=07110A&color=39FF14&line=39FF14&point=C9D1D9&area=true&hide_border=true" width="100%" alt="GitHub contribution activity graph" />

</div>

---

<div align="center">

**Let's connect and build something secure, scalable, and impactful.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:07110A,50:12351A,100:39FF14&height=120&section=footer" width="100%" alt="Footer banner" />

</div>
