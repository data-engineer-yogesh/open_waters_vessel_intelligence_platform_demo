# Open Waters Vessel Intelligence Platform

A Databricks-based maritime vessel monitoring and intelligence platform built using live AIS (Automatic Identification System) data from Open Waters.

The platform transforms continuously arriving vessel position reports into structured maritime traffic information through data ingestion, processing, analytics and visualization.

## Project Overview

Maritime operations teams need visibility into vessel movements around ports and coastal regions.

AIS provides information such as vessel identity, geographical position, speed, course and navigational status. However, raw AIS messages alone do not provide an easily accessible operational picture.

This project aims to solve that problem by building a data platform that ingests live AIS events, processes vessel movement information and makes the results accessible through analytical dashboards.

**Initial monitoring area:** Mumbai Harbour and surrounding waters, India.

## Project Objectives

- Ingest live AIS events through a WebSocket connection.
- Store original vessel events for traceability.
- Build reliable data processing pipelines using PySpark and Delta Lake.
- Validate and deduplicate vessel position reports.
- Maintain the latest observed vessel positions.
- Analyse vessel traffic and movement patterns.
- Monitor geographic zones and unusual movement indicators.
- Present operational insights through Databricks SQL dashboards.

## Technology Stack

| Technology | Purpose |
|---|---|
| Databricks Free Edition | Data engineering platform |
| Python | WebSocket ingestion |
| PySpark | Data processing |
| Spark Structured Streaming | Incremental event processing, where supported |
| Unity Catalog | Data governance and organization |
| Delta Lake | Reliable data storage |
| Databricks SQL | Analytics and dashboards |
| GitHub | Version control and documentation |

## Data Source

**Open Waters AIS**

WebSocket endpoint:

`wss://ais.openwaters.io/v1/stream`

Official documentation:

https://openwaters.io/api/ais/

Initial monitoring bounding box:

```python
{
    "type": "subscribe",
    "bbox": [
        [18.80, 72.70, 19.40, 73.20]
    ]
}
```

The platform preserves original AIS event payloads and relevant source metadata before applying transformations.

## Project Demonstrations

This project will be developed in four incremental demonstrations.

### Demo 1 — Live Vessel Traffic Monitoring

**Status: In Development**

Business question:

What vessels are currently being observed around Mumbai Harbour, and where are they located?

Planned capabilities:

- Live AIS WebSocket ingestion.
- Raw event storage in Bronze.
- Data validation and deduplication in Silver.
- Latest vessel position processing in Gold.
- Vessel traffic summary.
- Vessel position and movement dashboard.
- Data freshness and ingestion monitoring.

Expected Gold datasets:

- `gold_latest_vessel_positions`
- `gold_vessel_traffic_summary`

### Demo 2 — Geographic Zone Monitoring

**Status: Planned**

Business question:

Which vessels enter or leave designated maritime monitoring zones?

Planned capabilities:

- Geographic zone configuration.
- Vessel position and geofence processing.
- Entry and exit event detection.
- Geofence activity analytics.

### Demo 3 — Vessel Movement Analytics

**Status: Planned**

Business question:

How are vessels moving, and how does their movement change over time?

Planned capabilities:

- Speed and course analysis.
- Distance calculations.
- Stationary vessel identification.
- Movement trend analytics.

### Demo 4 — Unusual Movement Indicators

**Status: Planned**

Business question:

Which vessel movement patterns should be investigated by maritime analysts?

Planned capabilities:

- Sudden speed-change indicators.
- Unusual course-change indicators.
- Stale position detection.
- Rule-based movement alerts.
- Investigation dashboard.

These indicators support further investigation and do not establish illegal or unsafe activity.

## High-Level Architecture

```text
             Open Waters AIS
                    |
              WebSocket API
                    |
                    v
          Databricks Ingestion
                    |
                    v
             Bronze Layer
              Raw Events
                    |
                    v
             Silver Layer
       Validation and Deduplication
                    |
                    v
              Gold Layer
       Vessel Traffic and Analytics
                    |
                    v
           Databricks SQL
                Dashboard
```

## Development Environment

The project is designed around Databricks Free Edition.

No local Kafka cluster, Docker deployment or external virtual machine is required for the intended implementation.

All ingestion and processing designs will be validated against Free Edition's compute, networking and execution constraints.

## Repository Structure

```text
open-waters-vessel-intelligence/
│
├── README.md
│
├── docs/
│   ├── architecture/
│   ├── data-model/
│   └── demos/
│
├── notebooks/
│   ├── 01_source_connectivity/
│   ├── 02_bronze_ingestion/
│   ├── 03_silver_processing/
│   ├── 04_gold_analytics/
│   └── 05_dashboard/
│
├── src/
│   ├── ingestion/
│   ├── transformations/
│   └── utilities/
│
├── tests/
│
└── .gitignore
```

## Engineering Principles

- Preserve raw source data.
- Design idempotent transformations where applicable.
- Validate data before analytical processing.
- Handle duplicate and out-of-order events.
- Track event time separately from ingestion time.
- Implement recovery and reconnection strategies.
- Monitor data freshness and pipeline health.
- Document engineering decisions and limitations.

## Project Status

| Demo | Status |
|---|---|
| Demo 1 — Live Vessel Traffic Monitoring | In Development |
| Demo 2 — Geographic Zone Monitoring | Planned |
| Demo 3 — Vessel Movement Analytics | Planned |
| Demo 4 — Unusual Movement Indicators | Planned |

---

**Project focus:** Real-world data engineering using live maritime AIS data, Databricks, PySpark and Delta Lake.
