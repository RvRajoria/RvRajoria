<div align="center">

<!-- Waving Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A1120,50:0F294A,100:00D2FF&height=220&section=header&text=Ravi%20Rajoria&fontSize=52&fontColor=FFFFFF&fontAlignY=38&desc=Senior%20DevSecOps%20Engineer%20%26%20Cloud%20Solutions%20Architect&descSize=20&descAlignY=62&animation=twinkling&font=Outfit" width="100%" />

<!-- Dual Animated Typing SVGs -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=700&size=24&duration=3000&pause=1000&color=00D2FF&center=true&vCenter=true&width=780&lines=Senior+DevSecOps+Engineer+%26+Cloud+Solutions+Architect;Multi-Region+Azure+Landing+Zone+%26+Zero-Trust+Architect" alt="Typing SVG 1" />
</a>
<br/>
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&duration=3200&pause=1000&color=A78BFA&center=true&vCenter=true&width=780&lines=Azure+Front+Door+%7C+App+Gateway+WAF+%7C+Azure+Firewall+%7C+NSGs;3-Tier+VNet+Segmentation+%7C+Azure+Bastion+%7C+Key+Vault+%7C+Azure+Policy" alt="Typing SVG 2" />
</a>

<br/>

<!-- Executive Impact Metric Badges -->
![Multi-Region](https://img.shields.io/badge/Architecture-Active--Active%20(India%20%26%20USA)-00D2FF?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![Zero Trust](https://img.shields.io/badge/Security-WAF%20%2B%20Firewall%20%2B%20Bastion-A78BFA?style=for-the-badge&logo=cloudflare&logoColor=white)
![IaC](https://img.shields.io/badge/IaC-100%25%20Terraform%20Modular-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Governance](https://img.shields.io/badge/Governance-Azure%20Policy%20Enforced-10B981?style=for-the-badge&logo=azuredevops&logoColor=white)

<br/>

<!-- Contact & Profile Views -->
[![Email](https://img.shields.io/badge/Email-ravi.noreboot%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:ravi.noreboot@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ravi%20Rajoria-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ravi-r-5094513aa/)
![Profile Views](https://komarev.com/ghpvc/?username=RvRajoria&color=00D2FF&style=flat-square&label=PROFILE+VIEWS)

<br/>

**Quick Navigation:**
[Featured Projects](#-featured-enterprise-repositories--architecture-projects) •
[Architectural Pillars](#-executive-summary--architectural-pillars) •
[Multi-Region HLD](#-1-multi-region-active-active-architecture-india--usa) •
[Security & Bastion](#-2-zero-trust-network-security--bastion-access) •
[Toolchain](#-toolchain--technology-stack) •
[GitHub Stats](#-live-github-analytics)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0A1120,50:00D2FF,100:0A1120&height=3" width="100%" />

## 🚀 Featured Enterprise Repositories & Architecture Projects

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>🏗️ <a href="https://github.com/RvRajoria/azure-multiregion-landing-zone">azure-multiregion-landing-zone</a></h3>
      <p>Modular Terraform IaC implementing an <strong>Active-Active Multi-Region Azure 3-Tier Architecture</strong> (India & USA) with Front Door, App Gateway WAF, Azure Firewall, VPN Gateway, NSGs, Bastion, and Key Vault.</p>
      <p><code>Terraform</code> • <code>Azure VNet</code> • <code>WAF</code> • <code>ILB</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ <a href="https://github.com/RvRajoria/azure-devsecops-pipelines">azure-devsecops-pipelines</a></h3>
      <p>Reusable multi-stage DevSecOps YAML pipeline templates featuring <strong>Terraform Validate</strong>, <strong>Checkov Security Scanning</strong>, <strong>Infracost FinOps</strong>, <strong>Multi-Region Apply</strong>, and <strong>Drift Detection</strong>.</p>
      <p><code>GitHub Actions</code> • <code>Checkov</code> • <code>Infracost</code> • <code>PowerShell</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧭 <a href="https://github.com/RvRajoria/azure-active-active-migration-blueprint">azure-active-active-migration-blueprint</a></h3>
      <p>Enterprise migration decision matrix, wave planning, pre/during/post-migration checklists, and <strong>Azure Front Door + App Gateway WAF</strong> zero-downtime cutover runbooks.</p>
      <p><code>Azure Front Door</code> • <code>Cutover Runbook</code> • <code>Failover Testing</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>📊 <a href="https://github.com/RvRajoria/azure-finops-governance-automation">azure-finops-governance-automation</a></h3>
      <p>Production-ready <strong>Azure Policy</strong> definitions (enforcing NSGs on 3-tier subnets) and PowerShell FinOps automation runbooks for non-prod VM lifecycle management.</p>
      <p><code>Azure Policy</code> • <code>FinOps</code> • <code>Azure Monitor</code> • <code>PowerShell</code></p>
    </td>
  </tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0A1120,50:A78BFA,100:0A1120&height=3" width="100%" />

## 🏛️ Executive Summary & Architectural Pillars

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4>🌐 Global Edge & Multi-Region Resilience</h4>
      <ul>
        <li><strong>Azure Front Door</strong> global load balancing across <strong>India</strong> and <strong>USA</strong> regions.</li>
        <li><strong>Application Gateway with WAF</strong> protecting regional ingress before traffic reaches Frontend VMs.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>🛡️ Defense-in-Depth 3-Tier Segmentation</h4>
      <ul>
        <li>Dedicated <strong>Frontend</strong>, <strong>Backend</strong>, <strong>Database</strong>, and <strong>Bastion</strong> subnets.</li>
        <li><strong>NSGs</strong> on every workload subnet + <strong>Internal Load Balancer (ILB)</strong> isolating Backend VMs.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🔐 Zero-Trust Admin & Secrets Management</h4>
      <ul>
        <li><strong>Azure Bastion</strong> for secure, browser-based administrative access to Backend & Database VMs.</li>
        <li><strong>Azure Key Vault</strong> & <strong>Storage Account</strong> integration for secrets and diagnostics.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>📜 Policy-Driven Governance & Connectivity</h4>
      <ul>
        <li><strong>Azure Policy</strong> enforcing compliance across regional Virtual Networks.</li>
        <li><strong>Azure Firewall</strong> & <strong>VPN Gateway</strong> securing perimeter and hybrid connectivity.</li>
      </ul>
    </td>
  </tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0A1120,50:00D2FF,100:0A1120&height=3" width="100%" />

## 🌐 1. Multi-Region Active-Active Architecture (India & USA)

End-to-end traffic flow from global users through **Azure Front Door** into regional **Application Gateway WAF** instances, traversing segmented 3-tier subnets (**Frontend → Internal Load Balancer → Backend → Database**).

```mermaid
graph TD
    Users[Global Users] --> AFD[Azure Front Door]
    AFD --> AGW_IN[Application Gateway WAF - India]
    AFD --> AGW_US[Application Gateway WAF - USA]

    subgraph India_Region [India Virtual Network]
        FW_IN[Azure Firewall]
        VPN_IN[VPN Gateway]
        AGW_IN --> FE_IN[Frontend Subnet + NSG: 2x Frontend VMs]
        FE_IN --> ILB_IN[Internal Load Balancer]
        ILB_IN --> BE_IN[Backend Subnet + NSG: 2x Backend VMs]
        BE_IN --> DB_IN[Database Subnet + NSG: Database VM]
    end

    subgraph USA_Region [USA Virtual Network]
        FW_US[Azure Firewall]
        AGW_US --> FE_US[Frontend Subnet + NSG: 2x Frontend VMs]
        FE_US --> ILB_US[Internal Load Balancer]
        ILB_US --> BE_US[Backend Subnet + NSG: 2x Backend VMs]
        BE_US --> DB_US[Database Subnet + NSG: Database VM]
    end
```

---

## 🔐 2. Zero-Trust Network Security & Bastion Access

Administrative access is strictly routed through **Azure Bastion** in the dedicated **Bastion Subnet**, eliminating public SSH/RDP exposure on Backend and Database VMs.

| Layer / Component | Security Control | Implementation Standard |
| :--- | :--- | :--- |
| **Global Edge** | Azure Front Door | Global routing, TLS termination, and regional health probing |
| **Regional Ingress** | Application Gateway + WAF | Web Application Firewall inspection before Frontend Subnet |
| **Perimeter & Hybrid** | Azure Firewall & VPN Gateway | Centralized egress filtering and encrypted site-to-site VPN (India) |
| **Subnet Isolation** | Network Security Groups (NSGs) | Attached to Frontend, Backend, and Database subnets |
| **Admin Access** | Azure Bastion | Zero public IP exposure for admin access to Backend & Database VMs |
| **Secrets & Governance** | Azure Key Vault & Azure Policy | Centralized secret management and automated policy enforcement |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0A1120,50:A78BFA,100:0A1120&height=3" width="100%" />

## 🛠️ Toolchain & Technology Stack

| Domain | Technologies & Services |
| :--- | :--- |
| **Cloud & Networking** | ![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square&logo=microsoft-azure&logoColor=white) ![Front Door](https://img.shields.io/badge/Azure_Front_Door-0078D4?style=flat-square) ![App Gateway WAF](https://img.shields.io/badge/App_Gateway_WAF-0078D4?style=flat-square) ![Azure Firewall](https://img.shields.io/badge/Azure_Firewall-0078D4?style=flat-square) ![VPN Gateway](https://img.shields.io/badge/VPN_Gateway-0078D4?style=flat-square) |
| **Security & Governance** | ![Azure Bastion](https://img.shields.io/badge/Azure_Bastion-10B981?style=flat-square) ![Key Vault](https://img.shields.io/badge/Azure_Key_Vault-10B981?style=flat-square) ![Azure Policy](https://img.shields.io/badge/Azure_Policy-10B981?style=flat-square) ![NSG](https://img.shields.io/badge/Network_Security_Groups-10B981?style=flat-square) |
| **IaC & Automation** | ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white) |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0A1120,50:00D2FF,100:0A1120&height=3" width="100%" />

## 📈 Live GitHub Analytics

<div align="center">

![GitHub Trophies](https://github-profile-trophy.vercel.app/?username=RvRajoria&theme=tokyonight&no-frame=true&no-bg=true&margin-w=4)

<br/>

<img src="https://github-readme-stats.vercel.app/api?username=RvRajoria&show_icons=true&theme=tokyonight&bg_color=0A1120&hide_border=true" height="170" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=RvRajoria&layout=compact&theme=tokyonight&bg_color=0A1120&hide_border=true" height="170" />

<br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=RvRajoria&theme=tokyonight&background=0A1120&hide_border=true" />

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=RvRajoria&theme=tokyo-night&bg_color=0A1120&hide_border=true" width="100%" />

</div>

<!-- Waving Footer Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A1120,50:0F294A,100:00D2FF&height=120&section=footer" width="100%" />
