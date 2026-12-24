# Data Flow — Open Waters Vessel Intelligence Platform

## 1. Purpose

This document describes how AIS vessel-position events move through the Open Waters Vessel Intelligence Platform.

The platform follows the Medallion Architecture:

**Open Waters AIS → Python Ingestion → Bronze → Silver → Gold → Analytics Dashboard**

The same ingestion and processing foundation supports all four platform demos. Each demo adds its own analytical capabilities without duplicating the source ingestion pipeline.

---

## 2. Data Source

The platform uses the Open Waters AIS API to receive vessel-position events.

**WebSocket endpoint**

`wss://ais.openwaters.io/v1/stream`

**REST snapshot endpoint**

`https://ais.openwaters.io/v1/vessels`

**API documentation**

https://openwaters.io/api/ais/

### Initial monitoring region

Mumbai Harbour and surrounding waters.

```python
subscription = {
    "type": "subscribe",
    "bbox": [
        [18.80, 72.70, 19.40, 73.20]
    ]
}
```

The bounding box defines the initial geographical monitoring area.

### Observed AIS event fields

The received event contains fields such as:

- `type`
- `id`
- `time`
- `source`
- `station`
- `channel`
- `nmea`
- `mmsi`
- `msg_type`
- `lat`
- `lon`
- `message`
- `synthesized`

The nested `message` object may contain decoded AIS information, including:

- `MessageID`
- `UserID`
- `NavigationalStatus`
- `RateOfTurn`
- `Sog`
- `PositionAccuracy`
- `Longitude`
- `Latitude`
- `Cog`
- `TrueHeading`
- `Timestamp`
- `Raim`
- `CommunicationState`

The actual event structure and optional fields will be verified against captured source events.

---

## 3. End-to-End Data Flow

### Stage 1 — AIS Data Ingestion

**Input:** Open Waters AIS WebSocket.

A Python ingestion component connects to the WebSocket and subscribes to the selected geographical region.

Its responsibilities are:

- Establish and maintain the WebSocket connection.
- Subscribe to the configured bounding box.
- Receive AIS events.
- Preserve the complete original event payload.
- Attach ingestion metadata.
- Handle connection failures and reconnections.
- Deliver captured events to the Bronze storage layer.

The ingestion component acts as the source adapter between the external AIS API and Databricks.

### Stage 2 — Bronze Layer: Raw AIS Events

**Purpose:** Preserve the original source data.

Bronze stores incoming AIS events with minimal transformation.

Proposed table:

`bronze_ais_events`

| Column | Description |
|---|---|
| `event_id` | Source event identifier |
| `event_time` | Timestamp reported by the source |
| `ingestion_time` | Timestamp when our platform received the event |
| `mmsi` | Vessel Maritime Mobile Service Identity |
| `source` | Source metadata |
| `station` | Receiving station metadata |
| `raw_payload` | Complete original AIS event in JSON form |
| `ingestion_date` | Date the event was ingested |

**Bronze design principles:**

- Preserve the complete raw event.
- Do not discard unknown or additional source fields.
- Keep source event time separate from ingestion time.
- Retain source and station metadata.
- Support replay and reprocessing from stored raw events.

Bronze is a shared foundation for all four demos. We do not create a separate Bronze pipeline for each demo.

### Stage 3 — Silver Layer: Validated AIS Events

**Purpose:** Convert raw events into reliable, structured records.

Proposed table:

`silver_ais_events`

Silver processing performs the following operations:

**Data validation**
- Validate MMSI availability and format.
- Validate latitude and longitude ranges.
- Check required event fields.
- Identify missing or invalid values.

**Data standardization**
- Standardize column names and data types.
- Convert source timestamps into consistent timestamp types.
- Extract useful fields from the nested AIS message.
- Retain relevant source metadata.

**Deduplication**
- Identify duplicate source events.
- Use a source-aware event identity, initially considering `(event_id, event_time)`.
- Avoid assuming that `event_id` alone is globally unique.

**Event-time handling**
- Preserve the source event timestamp.
- Preserve ingestion timestamp.
- Identify delayed or stale events without automatically treating them as current vessel positions.

Invalid records should be handled through an appropriate quarantine or rejected-record strategy rather than silently discarded.

Silver is also shared infrastructure. Demo-specific transformations can extend this layer when required.

### Stage 4 — Gold Layer: Business Analytics

**Purpose:** Produce analytics-ready datasets for dashboards and investigation.

Gold contains business-oriented tables. Different demos introduce different Gold datasets while reusing the same Bronze and Silver foundations.

#### Demo 1 — Live Vessel Traffic Monitoring

| Gold table | Purpose |
|---|---|
| `gold_latest_vessel_positions` | Latest known position for each vessel |
| `gold_vessel_traffic_summary` | Vessel traffic summaries by geographical area and time |

#### Demo 2 — Geographic Zone Monitoring

| Gold table | Purpose |
|---|---|
| `gold_zone_events` | Vessel events associated with configured geographical zones |
| `gold_zone_traffic_summary` | Vessel traffic activity summarized by zone |

#### Demo 3 — Vessel Movement Analytics

| Gold table | Purpose |
|---|---|
| `gold_vessel_movement_metrics` | Derived movement metrics for vessels |
| `gold_movement_summary` | Aggregated vessel movement patterns |

#### Demo 4 — Unusual Movement Indicators

| Gold table | Purpose |
|---|---|
| `gold_unusual_movement_indicators` | Indicators of potentially unusual vessel movement |

These indicators are intended for further investigation. They are not proof of illegal activity or unsafe behaviour.

---

## 4. Analytics and Dashboard Layer

Gold tables provide the data consumed by Databricks SQL dashboards.

The dashboard capabilities evolve with each demo:

- **Demo 1:** Vessel positions and traffic overview.
- **Demo 2:** Geographic zone activity.
- **Demo 3:** Vessel movement patterns and metrics.
- **Demo 4:** Unusual movement indicators for investigation.

The dashboard layer consumes curated Gold datasets rather than querying the raw ingestion stream directly.

---

## 5. Shared Data Architecture

The platform uses one common ingestion and data-processing foundation.

```text
                 Open Waters AIS
                       |
                       v
              Python Ingestion
                  Component
                       |
                       v
                Bronze Layer
              bronze_ais_events
                       |
                       v
                 Silver Layer
               silver_ais_events
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Demo 1        Demo 2       Demo 3
       Gold          Gold         Gold
          |            |            |
          +------------+------------+
                       |
                       v
                 Demo 4 Gold
                       |
                       v
               Analytics Layer
                       |
                       v
             Databricks SQL Dashboard
```

The diagram represents the logical data architecture. Each demo extends the platform with additional transformations and Gold datasets.

---

## 6. Data Quality and Reliability

The platform must account for the characteristics of AIS data and the limitations of the external connection.

### Data quality

- Missing or invalid vessel identifiers.
- Invalid geographical coordinates.
- Duplicate source events.
- Missing or delayed position reports.
- Inconsistent or optional AIS fields.

### Ingestion reliability

- Handle WebSocket disconnections.
- Implement controlled reconnection with backoff.
- Preserve events already received before a connection failure.
- Track ingestion timestamps and source metadata.
- Monitor ingestion failures and data gaps.

### Data limitations

AIS coverage may be incomplete or delayed. A missing report does not prove that a vessel has stopped moving or left an area.

Movement indicators must be interpreted as analytical signals, not definitive conclusions.

---

## 7. Databricks Execution Considerations

The ingestion component will initially be implemented and tested inside Databricks notebooks.

The Python WebSocket adapter is responsible for receiving events and persisting them to Delta tables.

This approach should not automatically be described as native Spark Structured Streaming. The actual execution model, notebook runtime limits, outbound connectivity, persistence behaviour, and serverless restrictions must be validated in Databricks Free Edition.

The architecture may evolve as these constraints are tested.

---

## 8. Design Principles

1. Preserve raw source events in Bronze.
2. Keep ingestion logic separate from transformation logic.
3. Reuse common Bronze and Silver processing across demos.
4. Build separate Gold datasets for distinct analytical requirements.
5. Preserve source event time and ingestion time independently.
6. Make transformations reproducible from stored Bronze data.
7. Treat AIS-derived indicators as signals requiring investigation.
8. Document actual implementation behaviour separately from proposed design.