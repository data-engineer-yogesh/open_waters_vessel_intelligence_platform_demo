# System Architecture — Open Waters Vessel Intelligence Platform

## 1. Project Overview

The Open Waters Vessel Intelligence Platform is a data engineering and analytics platform designed to ingest, process, and analyze Automatic Identification System (AIS) vessel-position data.

The platform uses AIS events to monitor vessel traffic, understand movement patterns, monitor geographical zones, and identify unusual movement indicators for further investigation.

The system is built using Databricks and follows the Medallion Architecture, separating raw data ingestion, data validation, and business-level analytics.

**Initial monitoring region:** Mumbai Harbour and surrounding waters, India.

## 2. Business Problem

Maritime operations teams need visibility into vessel movements across geographical areas.

AIS data provides information about vessel identity, position, speed, course, and navigation status. However, raw AIS messages alone are not sufficient for operational analytics.

A data platform is needed to:

- Collect AIS events from an external data source.
- Preserve historical vessel-position events.
- Validate and standardize incoming data.
- Track vessel positions and traffic patterns.
- Monitor vessel activity within geographical zones.
- Calculate vessel movement metrics.
- Highlight potentially unusual movement patterns for further investigation.

The platform transforms raw AIS events into structured, analytics-ready datasets.

## 3. Platform Objectives

The primary objectives are:

1. Build a reusable AIS data ingestion pipeline.
2. Store raw AIS events in Delta Lake.
3. Develop reliable Silver-layer data processing.
4. Create Gold-layer datasets for maritime analytics.
5. Build interactive dashboards using Databricks SQL.
6. Demonstrate practical data engineering concepts through four analytical use cases.

## 4. High-Level System Architecture

```
                    AIS Data Source
                   Open Waters API
                          |
                          v
                 Python Ingestion Layer
                          |
                          v
                 Bronze Layer (Delta)
                  Raw AIS Events
                          |
                          v
                 Silver Layer (Delta)
              Validated and Standardized
                          |
                          v
                  Gold Layer (Delta)
                 Business Analytics
                          |
                          v
                Databricks SQL Dashboard
```


The architecture separates ingestion, data processing, storage, and analytics responsibilities.

Each component has a defined responsibility, allowing the platform to evolve without duplicating the entire pipeline.

## 5. Architecture Components

### 5.1 Data Source — Open Waters AIS

Open Waters provides AIS vessel data through external API interfaces.

The platform initially uses:

**WebSocket endpoint**

`wss://ais.openwaters.io/v1/stream`

**REST snapshot endpoint**

`https://ais.openwaters.io/v1/vessels`

**API documentation**

https://openwaters.io/api/ais/

The WebSocket connection is the primary source for receiving vessel events. The REST endpoint may be used for snapshots or additional recovery capabilities, subject to source API behaviour.

The initial subscription is configured for Mumbai Harbour and surrounding waters.


```python
subscription = {
    "type": "subscribe",
    "bbox": [
        [18.80, 72.70, 19.40, 73.20]
    ]
}
```

AIS event data may include vessel identifiers, coordinates, timestamps, speed, course, and navigation information.

Source metadata such as receiver station and data source must also be preserved.

### 5.2 Ingestion Layer — Python

A Python ingestion component connects to the Open Waters WebSocket API from the Databricks environment.

Its responsibilities include:

- Establishing the WebSocket connection.
- Subscribing to the configured geographical region.
- Receiving AIS events.
- Preserving complete source event payloads.
- Attaching ingestion metadata.
- Handling connection failures and reconnections.
- Persisting received events into the Bronze layer.

The ingestion component acts as an adapter between the external API and the Databricks data platform.

### 5.3 Storage Layer — Delta Lake

Delta Lake provides the storage foundation for the Medallion Architecture.

The platform organizes data into three layers:

**Bronze — Raw data**

Stores original AIS events with ingestion metadata. The objective is to preserve source information for traceability and future reprocessing.

**Silver — Refined data**

Stores validated, standardized, and deduplicated AIS events. It provides a consistent foundation for analytical processing.

**Gold — Business data**

Stores aggregated and analytical datasets designed for dashboards and specific maritime use cases.

### 5.4 Processing Layer — Apache Spark

Apache Spark is used to process AIS data within Databricks.

Processing responsibilities include:

- Data validation.
- Schema handling and standardization.
- Deduplication.
- Timestamp processing.
- Geographical calculations.
- Vessel movement calculations.
- Aggregations and analytical transformations.

Reusable transformation logic should be separated from notebook orchestration wherever practical.

### 5.5 Analytics Layer — Databricks SQL

Databricks SQL is used to query Gold datasets and build dashboards.

The dashboards will provide visibility into vessel traffic, geographical activity, movement patterns, and unusual movement indicators.

The analytics layer consumes curated datasets rather than depending directly on raw source events.

## 6. Medallion Architecture

The platform follows a Bronze, Silver, and Gold data architecture.

| Layer | Table | Responsibility |
|---|---|---|
| Bronze | `bronze_ais_events` | Preserve raw AIS events |
| Silver | `silver_ais_events` | Validate and standardize AIS events |
| Gold | Demo-specific tables | Provide business analytics |

Bronze and common Silver processing are shared across the platform.

Each demo introduces additional transformations and Gold datasets according to its analytical requirements.

This avoids building separate ingestion pipelines for each use case.

## 7. Platform Use Cases

The platform evolves through four analytical use cases.

### Demo 1 — Live Vessel Traffic Monitoring

**Objective:** Understand vessel traffic in the selected geographical region.

Capabilities:

- Display latest known vessel positions.
- Track vessel activity.
- Summarize traffic by geographical area.
- Provide a vessel traffic dashboard.

### Demo 2 — Geographic Zone Monitoring

**Objective:** Understand vessel activity within defined geographical zones.

Capabilities:

- Define geographical monitoring zones.
- Identify AIS positions associated with those zones.
- Calculate zone-level vessel traffic.
- Summarize vessel activity by zone.

### Demo 3 — Vessel Movement Analytics

**Objective:** Analyze vessel movement behaviour using historical AIS events.

Capabilities:

- Calculate movement metrics.
- Analyze speed and course patterns.
- Measure movement over time.
- Summarize vessel movement behaviour.

### Demo 4 — Unusual Movement Indicators

**Objective:** Identify potentially unusual vessel movement patterns for further investigation.

Capabilities:

- Define analytical movement indicators.
- Identify unusual speed or movement patterns.
- Detect selected deviations from expected activity.
- Produce investigation-oriented analytical datasets.

These indicators are not proof of illegal activity or unsafe behaviour.

## 8. Shared Platform Architecture

All four demos use the same underlying platform.

| Component | Shared or demo-specific? |
|---|---|
| Open Waters API connection | Shared |
| Python ingestion component | Shared |
| Bronze raw AIS table | Shared |
| Common Silver processing | Shared |
| Zone processing | Demo-specific extension |
| Movement analytics | Demo-specific extension |
| Unusual movement indicators | Demo-specific extension |
| Gold analytical tables | Demo-specific |
| Dashboards | Evolve with each demo |

For example, `bronze_ais_events` is created once and accumulates incoming events. It is not recreated separately for each demo.

This design keeps the platform modular and avoids unnecessary duplication.

## 9. Technology Stack

| Technology | Purpose |
|---|---|
| Python | WebSocket ingestion and reusable application logic |
| Open Waters AIS API | External AIS data source |
| Databricks | Data engineering and execution environment |
| Apache Spark | Distributed data processing |
| Delta Lake | Reliable data storage |
| Spark SQL | Data transformation and analytics |
| Databricks SQL | Dashboard queries and visualization |
| GitHub | Source code management and version control |

The project will initially use Databricks Free Edition.

Implementation choices must respect its runtime, serverless, networking, and storage limitations.

## 10. Architecture Decisions

### Decision 1 — Use a shared ingestion pipeline

**Decision:** All four demos use the same AIS ingestion component.

**Reason:** The source data and ingestion requirements are common across the use cases. Separate ingestion pipelines would create unnecessary duplication.

### Decision 2 — Preserve raw events in Bronze

**Decision:** Store the complete original AIS event payload.

**Reason:** Retaining source information supports traceability, debugging, schema evolution, and reprocessing.

### Decision 3 — Separate source event time and ingestion time

**Decision:** Maintain both timestamps independently.

**Reason:** AIS events may arrive late or out of order. The platform must distinguish when an event was reported from when it was received.

### Decision 4 — Use source-aware deduplication

**Decision:** Evaluate event identity using source event identifiers and timestamps, initially considering `(event_id, event_time)`.

**Reason:** An event identifier alone may not be globally unique across sources or time.

### Decision 5 — Reuse Bronze and Silver across demos

**Decision:** Maintain common raw and refined data foundations.

**Reason:** The analytical use cases differ, but their underlying AIS event data is shared.

### Decision 6 — Keep business logic in Gold transformations

**Decision:** Create separate Gold datasets for each analytical use case.

**Reason:** Each demo has distinct business requirements and dashboard needs.

## 11. Architecture Boundaries and Constraints

The platform is an analytics and data engineering system. It is not a vessel navigation or collision-avoidance system.

The following boundaries apply:

- AIS coverage may be incomplete or delayed.
- Missing AIS reports do not prove a vessel has stopped or left an area.
- Analytical indicators require human investigation.
- The platform does not guarantee complete vessel visibility.
- The external API controls its own connection limits and data availability.
- The initial implementation must be validated against Databricks Free Edition limitations.

### Execution model

The initial ingestion implementation uses a Python WebSocket client running in Databricks notebooks.

This does not automatically constitute a native Spark Structured Streaming source.

The actual ingestion lifecycle, notebook execution duration, outbound connectivity, persistence behaviour, and recovery strategy must be tested in the target environment before making stronger reliability or real-time processing claims.

## 12. Reliability and Observability

The platform should be designed to account for ingestion failures and data quality issues.

Key considerations:

- WebSocket reconnection with controlled backoff.
- Tracking ingestion timestamps.
- Preserving source metadata.
- Detecting duplicate events.
- Monitoring invalid and missing fields.
- Tracking ingestion failures and data gaps.
- Supporting reprocessing from Bronze data.

These capabilities will be implemented and validated as the platform develops.

## 13. Repository Structure

The project source code and technical documentation are maintained in GitHub and developed through a Databricks Git folder.


```text
open_waters_vessel_intelligence_platform_demo/
│
├── README.md
│
├── docs/
│   ├── architecture/
│   │   ├── system_architecture.md
│   │   └── data_flow.md
│   │
│   ├── data-model/
│   │   ├── ais_event_schema.md
│   │   └── table_definitions.md
│   │
│   └── demos/
│       ├── demo_1_live_vessel_traffic.md
│       ├── demo_2_geographic_zone_monitoring.md
│       ├── demo_3_vessel_movement_analytics.md
│       └── demo_4_unusual_movement_indicators.md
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

The repository separates technical documentation, notebook orchestration, reusable source code, and tests.

## 14. Final Architecture Principle

The platform is designed as one evolving data product rather than four independent projects.

It uses:

- One external AIS data source.
- One shared ingestion foundation.
- One Bronze raw-event layer.
- One common Silver processing foundation.
- Multiple analytical Gold datasets.
- Dashboards that evolve as new use cases are introduced.

The architecture should remain modular, testable, reproducible, and suitable for explaining real data engineering decisions in technical interviews.