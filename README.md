# Enterprise IoT Telemetry Analytics & ETL Pipeline

[![Laravel](https://img.shields.io/badge/Laravel-12.x-FF2D20?style=flat-square&logo=laravel)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=flat-square&logo=php)](https://php.net)
[![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?style=flat-square&logo=mysql)](https://mysql.com)
[![Vite](https://img.shields.io/badge/Vite-6.x-646CFF?style=flat-square&logo=vite)](https://vitejs.dev)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE.md)

A high-performance, real-time analytics backend designed to ingest, process, and analyze millions of telemetry records from IoT sensor arrays. Built with Laravel 12.x, optimized database indexing strategies, streaming ETL processes, and stateful multi-sensor anomaly detection algorithms.

---

## 🏗️ Architectural Overview

The system is designed with a **decoupled data pipeline architecture** that separates high-frequency ingestion nodes from the analytical reporting databases. This guarantees sub-second API responses even while analyzing millions of records.

```mermaid
graph TD
    A[External DB Telemetry Nodes] -->|High-Speed Streaming ETL| B[(Primary DB: Raw Telemetry)]
    B -->|Sliding Window Bulk Extract| C[(Memory Staging Table)]
    C -->|Multi-Sensor Diagnostic Engine| D[State Resolution Resolver]
    D -->|Aggregated Analytics Schema| E[(Stateful Analytics DB)]
    E -->|Laravel Sanctum Secure APIs| F[Admin / Client Dashboard]
    
    subgraph Data Processing Pipeline
        B
        C
        D
        E
    end
```

---

## ⚡ Key Engineering & Performance Solutions

### 1. High-Speed Direct Stream ETL Pipeline
To sync telemetry data from external databases, the system implements a direct stream data pipe. Rather than writing SQL dumps to disk (which causes high I/O latency) or loading records into application memory (which runs the risk of `OutOfMemory` exceptions), the pipeline streams data directly from the source server to the local database using standard POSIX pipes combined with stream editing:

```bash
mysqldump [Credentials] --no-tablespaces --no-create-info --single-transaction --quick --skip-extended-insert --compact \
  | sed 's/INSERT INTO `TestMuguhwa` VALUES/INSERT INTO `TestMuguhwa` (...) VALUES/' \
  | mysql [Local Credentials]
```
> [!TIP]
> **Performance Impact:** By using `--single-transaction --quick --skip-extended-insert` and piping the output directly through `sed` to re-align dynamic fields, the system achieves **high-throughput telemetry sync in sub-seconds**, bypassing the local file system entirely.

### 2. High-Read / High-Write Database Decoupling
Running analytical aggregation queries directly on tables containing millions of rows causes table locks and query degradation. The pipeline resolves this by:
* **Staging Tables**: Data for a given sliding window (e.g., 6 hours) is bulk-inserted into a lightweight staging table (`device_logs_6h_staging`) via a fast `INSERT INTO ... SELECT` operation.
* **Aggregated Target Schemas**: Analytics are computed in the staging table and stored in a stateful consolidated schema (`device_6h_analytics`).
* **Optimized Composite Indexing**: Primary telemetry tables use composite indexes on `(DEVICE, TIME)` to speed up ranges and filter scans.

### 3. Stateful Multi-Sensor Anomaly Detection
The backend implements a granular, multi-stage diagnostic engine that runs across staged sliding windows to evaluate hardware health:

| Anomaly Class | Fault Logic | Resolved Alert State |
| :--- | :--- | :---: |
| **Connectivity Outages** | Detection of telemetry silence / zero records across a 6-hour sliding window. | `BLUE` (Offline) |
| **TOF (Distance) Faults** | Identification of stuck or out-of-range sensor readings in a persistent distance band. | `YELLOW` (TOF Issue) |
| **Thermal Anomalies** | Detection of ambient temperature extremes outside standard hardware thresholds. | `ORANGE` (Temp Issue) |
| **Sensor Decay & Degradation** | Analysis of signal activity (e.g. UV ON/OFF events) across historical logs (last 30, 200, or 3,000 records). | `MAGENTA` (UV Inactive) |
| **Passive Infrared (PIR) Failures** | Identification of inactive PIR sensor lines (< 10 OFF pulses) occurring concurrently with dead UV signals. | `RED` (PIR Fault) |

### 4. Paired Device Stateful Inheritance
For mission-critical deployments where devices are deployed in redundant pairs (Primary and Secondary/Backup), the engine enforces stateful pair-link rules:
* If both devices are offline for > 72 hours, they enter a system-wide dead state (`CYAN`).
* If a device goes offline but its partner is active, it flags a localized device-only failure (`BLUE`).
* For temporary disconnects, the device inherits its last-known healthy state and diagnostic parameters dynamically.

---

## 🛠️ Technology Stack

* **Framework:** Laravel 12.x
* **Language:** PHP 8.2+
* **Database:** MySQL 8.x / MariaDB
* **Authentication:** Laravel Sanctum (Token-Based Security)
* **Access Control:** Spatie Laravel Permission (RBAC)
* **Build System:** Vite 6.x & Tailwind CSS (if UI configured)
* **Task Scheduling:** Laravel Artisan Scheduler

---

## 📁 Key File Structure

The project code is organized clean-room style:

* **[AnalyticsService.php](file:///d:/Projects/My%20project/iot-backend_dev/app/Services/Analytics/AnalyticsService.php)**: The main entry point for the analytics execution pipeline, containing the ETL streaming script, staging routines, and math-logical anomaly algorithms.
* **[DataLogRepository.php](file:///d:/Projects/My%20project/iot-backend_dev/app/Http/Repository/DataLog/DataLogRepository.php)**: The data access repository layer, abstracting queries and filtering logic from the controller.
* **[RunPostAnalyticsTask.php](file:///d:/Projects/My%20project/iot-backend_dev/app/Jobs/RunPostAnalyticsTask.php)**: The queued background worker job responsible for running analytical calculations asynchronously.
* **[api.php](file:///d:/Projects/My%20project/iot-backend_dev/routes/api.php)**: Secure REST API routing definitions, separating public webhooks, user routes, and admin overrides.

---

## 🔒 Security & API Integration

All API endpoints are protected using secure header tokens:
* **API Authentication**: Laravel Sanctum tokens are passed via `Authorization: Bearer <token>`.
* **Role-Based Access (RBAC)**: Custom middlewares enforce admin privileges for configuration and device link modifications.

### Primary Endpoint List

```http
# Authentication
POST /api/login                - User / Administrator Authentication
POST /api/register             - Register new user profile

# Telemetry Log & Device Management (Authenticated)
GET  /api/datalogs             - Fetch paginated telemetry data logs (Supports filtering by device)
GET  /api/devices              - List registered hardware devices
GET  /api/devicelinks          - List pair-link associations between redundant hardware

# Analytics Control & Automation
POST /api/analytics/load6hrawdata - Syncs raw telemetry logs & triggers analysis
GET  /api/analytics/getDeviceColors - Retrieves the resolved color statuses of all devices
```

---

## 🚀 Setup & Installation

Follow these steps to deploy and run the backend server:

### Prerequisites
* PHP >= 8.2
* Composer
* MySQL >= 8.0
* Node.js & NPM

### Installation Steps

1. **Clone the repository and enter directory**:
   ```bash
   git clone <repository-url>
   cd iot-backend_dev
   ```

2. **Run the unified project builder**:
   The project contains a pre-configured shortcut script to install dependencies, run database migrations, build assets, and generate application security keys:
   ```bash
   composer run setup
   ```

3. **Configure Environment Variables**:
   Open the generated `.env` file and set your database connection details along with external synchronization credentials:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=
   DB_USERNAME=
   DB_PASSWORD=

   # External Telemetry Ingestion Databases
   DB_EXTERNAL_HOST=...
   DB_EXTERNAL_DATABASE=...
   # ...
   ```

4. **Start the application and background services**:
   Run the dev server, background queue listener, and front-end bundle bundler concurrently:
   ```bash
   composer run dev
   ```

5. **Schedule Cron Executions**:
   To run automated analytics and clean old data, configure a cron job on your server:
   ```cron
   * * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1
   ```

---

## 📝 License
This project is open-source software licensed under the [MIT License](LICENSE.md).
