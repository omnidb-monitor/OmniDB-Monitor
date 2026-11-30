# OmniDB Monitor

<div align="center">

![OmniDB Monitor Banner](https://img.shields.io/badge/OmniDB%20Monitor-v1.0.0-0284c7?style=for-the-badge&logo=databricks&logoColor=white)
![Runtime Rust](https://img.shields.io/badge/Runtime-Rust%20Native%20(win--x64)-ea580c?style=for-the-badge&logo=rust&logoColor=white)
![SQL Server Storage](https://img.shields.io/badge/SQL%20Server-Tiered%20Storage-cc2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20Server%202019--2025-0ea5e9?style=for-the-badge)
![License](https://img.shields.io/badge/License-Enterprise-3b82f6?style=for-the-badge)

<p align="center">
  <strong>Unified Database Observability &amp; Autonomous Performance Intelligence</strong>
</p>

<p align="center">
  Real-time observability across <strong>Microsoft SQL Server</strong> (2008 R2–2025), <strong>PostgreSQL</strong> (14+), <strong>MySQL / MariaDB</strong> (8.0+), and <strong>Cloud Telemetry</strong> (Azure Monitor &amp; AWS CloudWatch).<br/>
  Self-contained native Rust services (~203 MB total RSS across the 4-service stack) with measured steady-state repository growth of ~12.3 MB/server/day.
</p>

</div>

---

## Download & Documentation

- **Latest Release (`v1.0.0`)**: Download `OmniDB-Setup-1.0.0.exe` and `OmniDB-InstallCollector-1.0.0.exe` (with `.sha256` checksums) from [**Releases**](https://github.com/omnidb-monitor/OmniDB-Monitor/releases/tag/v1.0.0).
- **User Guide (`v1.0.0`)**:
  - [OmniDB-Monitor_User-Guide_v1.0.0.pdf](docs/user-guide/OmniDB-Monitor_User-Guide_v1.0.0.pdf)
  - [OmniDB-Monitor_User-Guide_v1.0.0.docx](docs/user-guide/OmniDB-Monitor_User-Guide_v1.0.0.docx)
- **Security Policy**: [SECURITY.md](SECURITY.md)

---

## Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Tiered Storage Pipeline](#tiered-storage-pipeline)
- [Collector Engine & Concurrency Lanes](#collector-engine--concurrency-lanes)
- [Core Observability Capabilities](#core-observability-capabilities)
- [Prerequisites & Hardware Sizing](#prerequisites--hardware-sizing)
- [Installation Guide](#installation-guide)
- [Security & Governance](#security--governance)
- [Technical FAQ](#technical-faq)
- [License](#license)

---

## Overview

OmniDB Monitor is an enterprise database monitoring and observability platform engineered for hundreds of heterogeneous database targets. Built on **native Rust (`win-x64`)** services and **Microsoft SQL Server**, it delivers internal database engine diagnostics, hardware host telemetry, execution plan analysis, and continuous performance auditing with minimal memory and CPU footprint.

Key architectural characteristics:

- **Multi-Engine Observability**: Unified monitoring for Microsoft SQL Server (2008 R2 through 2025), PostgreSQL, and MySQL / MariaDB from a single unified Collector service, plus AWS CloudWatch and Azure Monitor connectors.
- **Single-Database Tiered Storage**: All operational telemetry, configuration, and long-term aggregations reside within one database (`OmniDB_Central`). High-volume snapshot metrics are retained for 7 days, raw historical samples for 14 days, hourly rollups for 90 days, and daily aggregates for 365 days on the dedicated `FG_REPORT` filegroup.
- **Distributed Orchestrator Engine**: Native Rust collector daemons execute isolated concurrency pools with SQLite WAL failover buffering (`buffer.db`) for zero-loss store-and-forward telemetry ingestion.
- **Fleet Scale NOC Views**: Monitor up to 300 targets on a single screen using compact rows, NOC heatmaps, and live hover inspector overlays.

---

## System Architecture

```mermaid
flowchart TB
    subgraph ClientLayer["Client & Administration Layer"]
        UI["Web Console (REST /api/v2 & WebSocket /hub/live)"]
    end

    subgraph IngressLayer["Edge & Reverse Proxy Layer"]
        Gateway["OmniDB.Gateway (Port 6300, Rust)<br/>Reverse Proxy · TLS Termination · Health Monitor"]
    end

    subgraph ServiceLayer["Central Application Core (Port 6301, Rust)"]
        Central["OmniDB.Central<br/>REST /api/v2 · SignalR /hub/live · JWT Auth · Rollup & Alert Workers"]
    end

    subgraph StorageLayer["Enterprise Storage Layer"]
        CentralDb[("SQL Server: OmniDB_Central<br/>Monthly Partitions · Schemas: metric, report, mgmt, ops, finops")]
    end

    subgraph WorkerFleet["Distributed Orchestrator Fleet (Rust)"]
        Orchestrator["OmniDB.Collector (Unified Orchestrator)<br/>56 Scheduled MSSQL Collectors + On-Demand Plan Capture<br/>+ PostgreSQL & MySQL Probes + Native Windows MI Host Probe"]
        LocalBuffer[("SQLite WAL: buffer.db<br/>Store-and-Forward Failover Buffer")]
    end

    subgraph TargetFleet["Monitored Infrastructure Fleet"]
        MssqlTargets["Microsoft SQL Server (2008 R2 - 2025)"]
        PgTargets["PostgreSQL (14+)"]
        MyTargets["MySQL / MariaDB (8.0+)"]
        HostOs["Windows Server Hosts (MI / CIM / WMI)"]
    end

    UI --> Gateway --> Central --> CentralDb
    Orchestrator --> Gateway
    Orchestrator -. Network Outage .-> LocalBuffer
    LocalBuffer -. Reconnect Drain .-> Gateway
    Orchestrator --> MssqlTargets
    Orchestrator --> PgTargets
    Orchestrator --> MyTargets
    Orchestrator --> HostOs
```

---

## Tiered Storage Pipeline

```mermaid
flowchart LR
    Ingest["Orchestrator Ingestion<br/>(10s - 3600s intervals)"] --> Raw["Raw Tier (7-14 Days)<br/>OmniDB_Central.metric.*"]
    Raw --> Hourly["Hourly Rollup (90 Days)<br/>report.server_hourly"]
    Hourly --> Daily["Daily Aggregate (365 Days)<br/>report.server_daily"]
    Daily --> Purge["Automated Partition Purge<br/>ops.sp_truncate_metric_partitions"]
```

| Tier | Retention | Target Table / Schema | Filegroup |
|---|---|---|---|
| **Raw Telemetry** | 7 days (high-volume snapshots) / 14 days (historical) | `OmniDB_Central.metric.*` | `PRIMARY` / Monthly Partitions |
| **Hourly Summaries** | 90 days | `report.server_hourly` | `FG_REPORT` |
| **Daily Summaries** | 365 days (1 year) | `report.server_daily` | `FG_REPORT` |

---

## Collector Engine & Concurrency Lanes

The unified Orchestrator worker daemon (`OmniDB.Collector`, native Rust) schedules 56 SQL Server collectors and 1 on-demand collector (`plan_capture`), plus native Windows host probes and PostgreSQL/MySQL collectors in the same service:

| Lane | Interval | Execution Characteristics | Key Collectors |
|---|---|---|---|
| **Fast Lane** | 5s–15s | Non-blocking DMVs, memory ring buffers, active sessions, CPU scheduler | `cpu`, `memory`, `active_requests`, `waiting_tasks`, `sessions`, `tempdb`, `hadr` |
| **Medium Lane** | 30s–60s | Extended Events, storage IO, wait stats, query plan statistics | `waitstats`, `fileio`, `query_stats`, `trace_analysis`, `database_size`, `log_space`, `deadlocks`, `spinlock`, `latch`, `memory_clerks`, `memory_grants`, `sql_agent_jobs` |
| **Heavy Lane** | 2h–6h | Deep database scans, index fragmentation, security audit, buffer pool | `server_audit` (MegaAudit), `index_fragmentation`, `index_usage_stats`, `buffer_pool_stats`, `buffer_pool_summary`, `checkdb_history`, `backup_history`, `security_features`, `server_inventory` |
| **Host OS Probe** | 15s–60s | Hardware utilization via native Windows Management Infrastructure (`mi.dll`) with SQL DMV fallback | `mi_client` (native `mi.dll`), `HostOsSqlFallbackCollector` |
| **Open Source (Unified)** | 15s–300s | Integrated PostgreSQL and MySQL/MariaDB probes inside `OmniDB.Collector` | `pg_snapshot`, `mysql_status`, `mysql_replication`, `mysql_db_size`, `mysql_error_log` |

Fast Lane runs on its own dedicated queue, while Medium and Heavy lanes share one FIFO queue with adaptive backpressure. During Central API or network outages, batches spill over to `buffer.db` (SQLite WAL) and drain automatically once connectivity returns.

---

## Core Observability Capabilities

- **Fleet NOC Operations**: Compact 300-target grid, micro-tile heatmap, and multi-repository federation.
- **Deep Server Workspaces**: Top SQL & Query Store, interactive `.sqlplan` visualizer, Extended Events deadlock graph viewer, and wait statistics correlation.
- **Database Engine Intelligence**: Consolidated covering index synthesizer, per-file I/O latency analytics, and AlwaysOn HADR topology matrix.

---

## Prerequisites & Hardware Sizing

### Software & OS Prerequisites
- **Operating System**: Windows Server 2019 / 2022 / 2025 (`x64`), or Windows 10 / 11 (`x64`) for evaluation/lab setups.
- **Runtime**: **None required** — all Rust binaries and installers are self-contained native executables.
- **Repository Database**: Microsoft SQL Server 2019, 2022, or 2025 (`OmniDB_Central`).
- **Privileges**: Administrator privileges for Windows Service registration and firewall configuration.

### Hardware Sizing (CPU, Memory & Disk — 1-Year Retention)

**1. OmniDB Application Host (Gateway + Central + Collector Orchestrator)**

| Scale | Minimum (vCPU / RAM / Disk OS+App) | Optimal (vCPU / RAM / Disk OS+App) | Orchestrator Count |
|---|---|---|---|
| **50 Servers** (*Standard*) | **4 vCPU** / **8 GB RAM** / **80 GB SSD** | **6–8 vCPU** / **16 GB RAM** / **100 GB NVMe** | 1–3 Orchestrators |
| **100 Servers** (*Professional*) | **4–6 vCPU** / **12 GB RAM** / **100 GB SSD** | **8–12 vCPU** / **16–24 GB RAM** / **120 GB NVMe** | 2–5 Orchestrators |
| **200 Servers** (*Enterprise*) | **6–8 vCPU** / **12–16 GB RAM** / **100 GB NVMe** | **12–16 vCPU** / **24–32 GB RAM** / **150 GB NVMe** | 4–10 Orchestrators (≤20–25 targets each) |

**2. SQL Server Repository Host (`OmniDB_Central`)**

| Scale | Minimum (vCPU / RAM / Disk / IOPS) | Optimal (vCPU / RAM / Disk / IOPS) |
|---|---|---|
| **50 Servers** | **4 vCPU** / **16 GB RAM** / **120 GB SSD** (≥ 1,500 IOPS) | **8 vCPU** / **32 GB RAM** / **250 GB NVMe** (≥ 3,000 IOPS) |
| **100 Servers** | **6–8 vCPU** / **24–32 GB RAM** / **250 GB NVMe** (≥ 3,000 IOPS) | **12 vCPU** / **48 GB RAM** / **400–500 GB NVMe** (≥ 5,000 IOPS) |
| **200 Servers** | **8 vCPU** / **32 GB RAM** / **300 GB NVMe** (≥ 5,000 IOPS) | **16 vCPU** / **64 GB RAM** / **500 GB NVMe** (≥ 10,000 IOPS) |

**3. All-in-One Topology (Single Host: App + SQL Repository Combined)**

| Scale | Minimum (All-in-One) | Optimal (All-in-One) |
|---|---|---|
| **50 Servers** | **6 vCPU / 20 GB RAM / 200 GB SSD** | **12 vCPU / 32 GB RAM / 350 GB NVMe** |
| **100 Servers** | **8 vCPU / 32 GB RAM / 350 GB NVMe** | **16 vCPU / 48–64 GB RAM / 600 GB NVMe** |
| **200 Servers** | **12 vCPU / 40 GB RAM / 400 GB NVMe** | **24 vCPU / 64–96 GB RAM / 700 GB NVMe** |

> Add a separate backup volume (~150–300 GB or NAS/network share) if storing local SQL backups on the same host.

---

## Installation Guide

1. Download **`OmniDB-Setup-1.0.0.exe`** (and optionally `OmniDB-Setup-1.0.0.exe.sha256` to verify integrity) from the [v1.0.0 Release](https://github.com/omnidb-monitor/OmniDB-Monitor/releases/tag/v1.0.0).
2. Right-click `OmniDB-Setup-1.0.0.exe` → **Run as administrator**.
3. Follow the Setup Wizard steps (each field includes inline English guidance):
   - Choose **Standalone (All-in-One)**, **Standalone (Split Roles)**, **Federation**, or **Add Node**.
   - Enter your license certificate (`OMNI-C1-...`) or start a **3-day Evaluation Trial**.
   - Configure Gateway port (default `6300`), HTTPS certificate (self-signed or `.pfx`), Admin account, and SQL Server repository connection.
4. Once complete, open `https://localhost:6300` in your browser and sign in with your Administrator account.
5. For remote collector-only hosts, use **`OmniDB-InstallCollector-1.0.0.exe`** from the same release.

---

## Security & Governance

- **Zero Plaintext Secrets**: Passwords and connection strings are encrypted with AES-256-GCM; master keys are protected by Windows DPAPI.
- **HMAC Collector Authentication**: Ingestion payloads between Orchestrator and Central are signed with HMAC-SHA256 and nonce replay protection.
- **Least-Privilege Target Monitoring**: Monitored database instances require only minimal read-only permissions (`VIEW SERVER STATE` / `VIEW DATABASE PERFORMANCE STATE`).

---

## Technical FAQ

#### How is data loss prevented during network outages?
When the Orchestrator cannot reach the Gateway on port `6300`, it buffers telemetry batches locally in `buffer.db` (SQLite WAL mode) and drains them sequentially once connectivity is restored.

#### What network ports are required?
- `6300` (Inbound on Gateway host): Web Console and remote Orchestrator ingestion (HTTPS).
- `6301` (Loopback/internal on Central host): Central API behind Gateway.
- `1433` (Inbound on SQL Server target): Database telemetry collection.
- `5985` / `5986` (Inbound on Target Windows Host, if using WinRM/MI): Host hardware telemetry.

---

## License

Copyright © 2026 **OmniDB Monitor Development Team**. All rights reserved.  
Licensed under commercial enterprise terms. See [LICENSE](LICENSE) and [`installer/legal/EULA.txt`](installer/legal/EULA.txt) for license conditions.
