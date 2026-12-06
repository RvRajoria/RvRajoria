<div align="center">

<img src="assets/profile-banner.svg" width="100%" alt="Ravi Rajoria — DevSecOps Engineer | Azure, Terraform, CI/CD and Cloud Security" />

<br/>

[![Azure](https://img.shields.io/badge/Azure-Cloud%20Infrastructure-1F6FEB?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![Terraform](https://img.shields.io/badge/Terraform-Infrastructure%20as%20Code-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![DevSecOps](https://img.shields.io/badge/DevSecOps-Secure%20Delivery-168B78?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/features/actions)

<br/>

[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:ravi.noreboot@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ravi-r-5094513aa/)
![Profile Views](https://komarev.com/ghpvc/?username=RvRajoria&color=168B78&style=flat-square&label=PROFILE+VIEWS)

</div>

---

## About Me

I'm a **DevSecOps Engineer and Cloud Solutions Architect** focused on designing, automating, and securing cloud infrastructure.

My hands-on work includes **Microsoft Azure, Terraform, GitHub Actions, CI/CD pipelines, cloud networking, infrastructure security, and governance**. I enjoy turning infrastructure requirements into repeatable, maintainable solutions using Infrastructure as Code and automation.

## Core Skills

| Domain | Technologies & Focus |
|---|---|
| **Cloud Platform** | Microsoft Azure, Virtual Networks, Azure Front Door, Application Gateway, Load Balancers, VPN Gateway |
| **Infrastructure as Code** | Terraform, reusable modules, infrastructure provisioning |
| **CI/CD & DevSecOps** | GitHub Actions, YAML workflows, pipeline automation, validation and security scanning |
| **Cloud Security** | WAF, Azure Firewall, NSGs, Azure Bastion, Key Vault, Zero-Trust principles |
| **Governance & Operations** | Azure Policy, monitoring, FinOps automation |
| **Scripting & Tools** | PowerShell, Linux, Git, GitHub |

## Featured Projects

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
      Migration decision matrix, wave planning, migration checklists, and Front Door + Application Gateway WAF cutover runbooks.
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

## Architecture & Engineering

### Multi-Region Azure Architecture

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

### Security & Governance

| Layer | Azure Service | Role |
|---|---|---|
| Global edge | Azure Front Door | Global routing and regional health probing |
| Web ingress | Application Gateway + WAF | Inspect and protect inbound web traffic |
| Network perimeter | Azure Firewall | Centralized network traffic filtering |
| Hybrid connectivity | VPN Gateway | Encrypted site-to-site connectivity |
| Workload isolation | Network Security Groups | Control traffic between subnet tiers |
| Admin access | Azure Bastion | Browser-based VM administration without public SSH/RDP exposure |
| Secrets & governance | Key Vault + Azure Policy | Secret management and policy-based compliance |

## Technology Stack

<div align="center">

![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

## GitHub Statistics

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=RvRajoria&show_icons=true&hide_border=true&bg_color=0D1726&title_color=42D6C5&icon_color=42D6C5&text_color=C9D1D9" alt="GitHub statistics" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=RvRajoria&layout=compact&hide_border=true&bg_color=0D1726&title_color=42D6C5&text_color=C9D1D9" alt="Most used languages" />

<br/>

<img src="https://streak-stats.demolab.com?user=RvRajoria&hide_border=true&background=0D1726&ring=42D6C5&fire=E6B566&currStreakLabel=42D6C5&sideLabels=C9D1D9&dates=8B949E" alt="GitHub contribution streak" />

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=RvRajoria&bg_color=0D1726&color=42D6C5&line=42D6C5&point=E6B566&area=true&hide_border=true" width="100%" alt="GitHub contribution activity graph" />

</div>

---

<div align="center">

**Open to connecting with cloud, DevOps, and engineering professionals.**

*Build reliably. Automate thoughtfully. Secure by design.*

</div>
