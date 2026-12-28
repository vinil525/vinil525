<p align="center">
  <img src="assets/vinil-profile.png" alt="Vinil Reddy Yeruva" width="128" height="128" style="border-radius: 50%;" />
</p>

<h1 align="center">Vinil Reddy Yeruva</h1>
<p align="center">
  <strong>Principal ServiceNow ITOM &amp; CMDB Enterprise Architect &middot; 16+ Years &middot; Plano, TX</strong>
</p>

<p align="center">
  <a href="https://vinil525.github.io"><img src="https://img.shields.io/badge/Interactive_Portfolio-vinil525.github.io-0d9488?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://vinil525.github.io/resume-ats.html"><img src="https://img.shields.io/badge/ATS_Resume-Single_Column-1e293b?style=for-the-badge" alt="ATS Resume" /></a>
  <a href="https://www.linkedin.com/in/vinilreddyyeruva"><img src="https://img.shields.io/badge/LinkedIn-vinilreddyyeruva-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:yvinilreddy@gmail.com"><img src="https://img.shields.io/badge/Email-yvinilreddy%40gmail.com-334155?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

### Interactive ServiceNow ITOM Engineering Builds (Live on Portfolio)

Explore 4 interactive architecture workbenches live at **[https://vinil525.github.io/#workbenches](https://vinil525.github.io/#workbenches)**:

1. **CMDB IRE & Multi-Source Reconciliation Simulator** — Test Data Source Precedence across ServiceNow Discovery, AWS Service Graph Connector, Flexera ETL, and Intune/SCCM with live attribute resolution and duplicate prevention JSON output.
2. **Automated Stale CI Remediation & CMDB Health Flow** — Execute closed-loop CMDB Health KPI audits with configurable staleness windows and cold-standby grid CI certification protection.
3. **AWS SGC & Amazon EKS (KVA) Diagnostic Console** — Production troubleshooting playbooks & copyable YAML/JS remediations for OAuth/OIDC 401 failures, EKS ClusterRole RBAC 403 denials, AWS SGC IRE drift, and pod-to-EC2 mapping.
4. **Hybrid Service Mapping & AIOps Blast-Radius Visualizer** — Toggle Pattern-Based vs. Tag-Based Service Mapping and inject live SolarWinds, PRTG, AppDynamics, and Azure Monitor event storms to observe correlation and ITSM impact.

---

### Reference Architecture Blueprint

```mermaid
flowchart LR
  subgraph L1[Hybrid & Critical Estate]
    A1[AWS / Azure / PCF]
    A2[Amazon EKS / K8s]
    A3[VMware vCenter]
    A4[Critical Grid & On-Prem]
  end

  subgraph L2[Ingestion & Auth Control Plane]
    B1[HA MID Clusters + CyberArk]
    B2[KVA & OAuth/OIDC]
    B3[Service Graph & Flexera ETL]
    B4[ACC / CIM / Event Connectors]
  end

  subgraph L3[CMDB & CSDM Foundation]
    C1[IRE Reconciliation & Precedence]
    C2[CSDM Data Model & Certification]
    C3[Automated Stale CI Remediation]
  end

  subgraph L4[Service Intelligence & AIOps]
    D1[40+ Service Maps]
    D2[Event Correlation & HLA]
    D3[PA Dashboards & ITSM Impact]
  end

  A1 & A3 & A4 --> B1
  A2 --> B2
  A1 & A4 --> B3
  A1 & A4 --> B4
  B1 & B2 & B3 & B4 --> C1 --> C2 --> C3
  C2 --> D1 & D2 & D3
```

---

### Selected Enterprise Delivery Footprint

| Organization / Client | Role | Architectural Scope |
| :--- | :--- | :--- |
| **NYISO** *(Critical Power Grid — 11,000+ circuit-miles)* | Senior IT Service Operations Engineer (ITOM Lead) | Custom power-utility Discovery patterns, Automated Stale CI Remediation (Flow Designer + Health KPIs), ACC/HLA/CIM modernization, multi-tool Event Management |
| **Advanced Knowledge Tech (AKT)** | ServiceNow ITOM Architect | Service Graph Connectors (Intune, Infoblox, Meraki, Intersight), Flexera & SCCM IntegrationHub ETL, 20+ hybrid Service Maps, custom WAP patterns |
| **Graphic Packaging Int'l (GPI / DuPont)** *(via NTT DATA)* | Infrastructure Architect Advisor – ITOM | Post-merger CSDM 2.0 migration, CyberArk external credential store, 20 BCA Service Maps, Event Correlation migration *(NTT DATA Start Award)* |
| **Synchrony Financial** *(via Capgemini)* | Infrastructure Discovery Lead | Full HP uCMDB → ServiceNow Discovery migration (On-Prem, AWS, Azure, VMware, PCF), HA MID clusters, AWS SNS & vCenter event-driven updates |
| **Axis Capital & Novartis** *(via Wipro)* | Lead Administrator | ServiceNow Discovery + custom probes, HP uCMDB ↔ ServiceNow JDBC integration, HP BSM/SiteScope engineering *(Client Appreciation & Service Excellence Awards)* |

---

### Verified ServiceNow & Enterprise Credentials

- **Validate my certificates:** `Vinilreddy.yeruva@gmail.com`
- **ServiceNow CIS – Discovery** &middot; **CIS – Service Mapping** &middot; **CIS – Data Foundations (CMDB & CSDM)**
- **ServiceNow Certified Application Developer (CAD)** &middot; **Certified System Administrator (CSA)** &middot; **Configure the CMDB**
- **ITIL Certified** &middot; **HP Certification on uCMDB** &middot; **Google Cloud Generative AI Fundamentals**
