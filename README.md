# Azure PaaS Database Deployment & Secrets Management with Key Vault + Managed Identity

A hands-on Azure project that deploys a fully managed **Azure SQL Database (PaaS)** and eliminates hardcoded credentials by storing the database password in **Azure Key Vault**, retrieved at runtime by a web server using a **System-Assigned Managed Identity** and **RBAC**.

![Architecture Diagram](./screenshots/architecture-diagram.svg)

---

## Table of Contents

- [Project Summary](#project-summary)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [What I Built](#what-i-built)
  - [1. Deployed Azure SQL Database (PaaS)](#1-deployed-azure-sql-database-paas)
  - [2. Deployed Azure Key Vault](#2-deployed-azure-key-vault)
  - [3. Stored the SQL Password as a Secret](#3-stored-the-sql-password-as-a-secret)
  - [4. Enabled Managed Identity & Granted RBAC Access](#4-enabled-managed-identity--granted-rbac-access)
  - [5. Validated with Azure Monitor](#5-validated-with-azure-monitor)
- [Key Concepts Demonstrated](#key-concepts-demonstrated)
- [Troubleshooting Notes](#troubleshooting-notes)
- [Cleanup](#cleanup)
- [Skills Demonstrated](#skills-demonstrated)

---

## Project Summary

| | |
|---|---|
| **Goal** | Deploy a managed PaaS database and remove hardcoded credentials from the infrastructure entirely |
| **Cloud Provider** | Microsoft Azure |
| **Region** | East US |
| **Identity Model** | System-Assigned Managed Identity + Azure RBAC |
| **Secret Management** | Azure Key Vault |

A web server VM (`vm-web-01`) connects to a fully managed **Azure SQL Database**, retrieving its password at runtime from **Azure Key Vault** using a Managed Identity — no password is ever stored in code, in a config file, or on disk.

---

## Tech Stack

- **Azure SQL Database** — Managed PaaS relational database (Basic tier, 5 DTU)
- **Azure Key Vault** — Secrets management (RBAC permission model)
- **Azure Managed Identity** — System-assigned identity on the web VM
- **Azure RBAC** — `Key Vault Secrets User` role assignment for least-privilege access
- **Azure Monitor (Metrics)** — DTU percentage monitoring for observability
- **Azure Virtual Machines** — Existing web server VM (`vm-web-01`)

---

> **Note:** Screenshots are not included in this repo by default to keep it lightweight. Add your own to the `screenshots/` folder using the filenames above — see [What I Built](#what-i-built) for exactly what each one should capture.

---

## Prerequisites

- An active Azure subscription
- A web server VM (`vm-web-01`) already running
- Basic familiarity with the Azure Portal

---

## What I Built

### 1. Deployed Azure SQL Database (PaaS)

Created a fully managed **Azure SQL Database**. This required first creating a logical **SQL Server** container (which holds the admin login and firewall rules), then a database inside it.

Key configuration decisions:
- **Server:** `sql-server-jaydenh` (globally unique, lowercase)
- **Database:** `sqldb-app`
- **Authentication:** SQL authentication (admin login + password)
- **Pricing tier:** Basic (DTU-based) — ~$4.99/month, after explicitly removing the default "Free offer" banner, which otherwise locks the form into the General Purpose Serverless tier
- **Workload environment:** Development (avoids defaulting to the $320+/month Hyperscale tier)
- **Networking:** Public endpoint enabled, with "Allow Azure services to access this server" set to **Yes** so `vm-web-01` can reach it, and my own client IP added for management access
- **Backup redundancy:** Locally-redundant storage (LRS) — sufficient for a non-production workload

![Database creation](./screenshots/01-sql-database-create-basics-tab.png)
![Server creation](./screenshots/02-sql-server-creation-panel.png)
![Selected DTU tier](./screenshots/03-free-offer-removed-dtu-tier-selected.png)
![Database Networking tab](./screenshots/04-sql-database-networking-tab.png)
![Database deployed](./screenshots/05-sql-database-deployed-overview.png)

---

### 2. Deployed Azure Key Vault

Created an **Azure Key Vault** to securely store the SQL admin password, removing it from code, config files, and source control entirely.

Key configuration decisions:
- **Vault name:** `kv-lab03-jaydenh`
- **Pricing tier:** Standard (secrets, keys, and certificates — no HSM needed)
- **Permission model:** Azure RBAC (rather than the legacy Vault Access Policy model) — the modern, auditable approach
- **Purge protection:** Disabled, to allow clean teardown during cleanup
- **Networking:** Public access enabled from all networks, with access controlled by RBAC role assignments rather than network restrictions

Immediately after deployment, RBAC means **nobody** has access by default — including the creator. I assigned myself the **Key Vault Administrator** role on the vault before I could create or view secrets.

![Key Vaults creation basics tab](./screenshots/06-key-vault-create-basics-tab.png)
![Key Vault Access configuration](./screenshots/07-key-vault-access-configuration-rbac.png)
![Key Vault deployed](./screenshots/08-key-vault-deployed-overview.png)
![RBAC Key Vault Admin](./screenshots/09-self-rbac-key-vault-administrator.png)

---

### 3. Stored the SQL Password as a Secret

Created a secret named `SqlAdminPassword` inside the Key Vault containing the SQL admin password. From this point forward, the password exists in exactly one secure, audited location instead of being remembered, typed into config files, or committed to source control.

![Secret for SQL password created](./screenshots/10-secret-created-sqladminpassword.png)

---

### 4. Enabled Managed Identity & Granted RBAC Access

This was the core of the "no password in code" goal:

1. **Enabled a System-Assigned Managed Identity** on `vm-web-01` — Azure now manages a secure credential for the VM automatically, with no username/password to configure or store
2. **Granted that identity the `Key Vault Secrets User` role** on the Key Vault, scoped only to read access on secret values — following the principle of least privilege (the VM can *read* secrets but cannot create, modify, or delete them)

This is the same least-privilege pattern used in production environments: a human administrator gets broad management rights (`Key Vault Administrator`), while an application identity gets only the narrow permission it needs to function (`Key Vault Secrets User`).

![Managed Identity Enabled](./screenshots/11-managed-identity-enabled-vm-web-01.png)
![RBAC Role Assignment](./screenshots/12-rbac-role-assignment-key-vault-secrets-user.png)
![Role Assignments confirmed](./screenshots/13-role-assignments-confirmed.png)

---

### 5. Validated with Azure Monitor

Confirmed the database was live, reachable, and observable using **Azure Monitor Metrics** — a core DevOps/SRE habit, not an optional extra. Configured a metrics chart on the `sqldb-app` database tracking **DTU percentage** (a blended measure of CPU, memory, and I/O capacity) with **Max** aggregation.

Even near-zero utilization on the chart confirms the database is alive and correctly monitored — the same technique used in production to catch problems before they become outages.

![Azure Monitor DTU Percentage](./screenshots/14-azure-monitor-dtu-percentage-chart.png)

---

### Final State

![Resource Group Final State](./screenshots/15-lab03-resource-group-final-state.png)

---

## Key Concepts Demonstrated

| Concept | What It Means |
|---|---|
| **PaaS** | Platform as a Service — Azure SQL Database means Microsoft manages the OS, patching, and backups, instead of me running SQL Server on a VM. |
| **Managed Identity** | An Azure AD identity automatically tied to a resource (like a permanent access badge) — no password to create, store, or rotate. |
| **RBAC Role Assignment** | Connects a *who* (identity), a *what* (built-in role), and a *where* (resource) — the standard, auditable Azure permission model. |
| **Least Privilege** | My own account got full `Key Vault Administrator` rights to manage the vault; the VM only got `Key Vault Secrets User` — read-only access to secret values. |
| **DTU (Database Transaction Unit)** | A blended measure of CPU, memory, and I/O capacity for Azure SQL Database's DTU-based pricing tiers. |
| **Observability** | Confirming system health through metrics rather than assuming it — the same habit used to catch production issues early. |

---

## Troubleshooting Notes

| Issue | Cause | Fix |
|---|---|---|
| Database deployed on Serverless tier instead of Basic | "Free offer" banner wasn't removed before configuring the database | The DTU Basic tier can't be applied after deployment without major cost risk — best practice is to fully dismiss the Free offer banner *before* clicking Configure database |
| `vm-web-01` doesn't appear when assigning the Managed Identity role | Identity wasn't saved, or hasn't propagated yet | Confirm the Object (principal) ID is present on the VM's Identity page, then wait ~60 seconds and retry |
| "You are unauthorized to view these contents" in Key Vault Secrets | RBAC means nobody has default access, including the creator | Assign yourself `Key Vault Administrator` via Access control (IAM), then wait 1–2 minutes for propagation |
| SQL Server name creation fails | Server names are globally unique across all of Azure | Add a unique suffix (e.g., a birth year or initials) to the server name |

---

## Cleanup

To avoid ongoing charges, delete the resource group when finished:

1. Navigate to **Resource groups** → `rg-lab03-jaydenh`
2. Click **Delete resource group**
3. Type the resource group name to confirm, then click **Delete**

This removes the SQL Server, SQL Database, and Key Vault in a single action.

---

## Skills Demonstrated

- Azure SQL Database (PaaS) provisioning and configuration
- Azure Key Vault deployment and RBAC-based access control
- System-Assigned Managed Identity configuration
- Least-privilege role assignment (`Key Vault Administrator` vs. `Key Vault Secrets User`)
- Secrets management without hardcoded credentials
- Azure Monitor metrics-based observability validation
