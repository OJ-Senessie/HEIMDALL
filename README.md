# HEIMDALL 
### Geospatial Hazard Intelligence & Travel Risk Platform

**Status: Under Development**

HEIMDALL is an early-stage travel-risk intelligence platform designed to help backpackers, digital nomads and independent travellers make more informed decisions about natural hazards when planning and undertaking journeys.

The platform aims to integrate international disaster monitoring, environmental and climate data to identify potential hazards, assess geographical exposure and provide location-based warnings.

Its development is particularly motivated by increasing climate-related travel uncertainty, including the potential implications of an anticipated strong El Niño event in 2027.

The long-term objective is to develop a decision-support tool that enables travellers to assess destination risks, adapt itineraries and receive relevant warnings as conditions change.

---

## 1. Project Objectives

HEIMDALL aims to:

- Integrate natural hazard and climate information from multiple international and national data providers.
- Monitor hazards including earthquakes, floods, droughts, wildfires, storms and other extreme events.
- Assess geographical exposure at national, regional and subnational levels.
- Provide location-based hazard information and warnings.
- Support travellers in evaluating destinations and adapting itineraries.
- Develop an interactive global hazard map.
- Translate complex environmental information into accessible travel-risk intelligence.

## 2. Proposed System Architecture

The intended data pipeline follows this structure:

**External Data Sources → Python Data Ingestion → Supabase / PostgreSQL → Spatial Analysis → Risk Assessment → HEIMDALL Application**

### Initial data sources

| Provider | Intended data |
|---|---|
| GDACS | Global disaster alerts |
| USGS | Earthquake and seismic data |
| NASA | Satellite and environmental observations |
| NOAA | Weather and climate information |
| National agencies | National and subnational hazard information |

Additional providers will be considered as the platform develops.

## 3. Technology Stack

| Technology | Intended application |
|---|---|
| Python | Data extraction, transformation and ingestion |
| PostgreSQL | Relational database management |
| Supabase | Hosted database and backend infrastructure |
| PostGIS | Geospatial data storage and analysis |
| SQL | Database queries and data management |
| GitHub | Version control and project documentation |
| Power BI | Potential analytical and development dashboards |

## 4. Database Architecture

The initial database architecture consists of seven core tables.

| Table | Function |
|---|---|
| `data_sources` | Registers external data providers |
| `hazard_events` | Stores individual hazard events |
| `event_sources` | Links hazards to original source reports |
| `ingestion_logs` | Records data ingestion activity |
| `geographic_areas` | Stores geographical entities and hierarchical relationships |
| `hazard_event_areas` | Connects hazard events to affected geographical areas |
| `event_geometries` | Stores spatial representations of hazard events |

### Geographical modelling

A central design consideration is the varying geographical resolution of international data sources.

Some providers supply country-level information, while others provide state, provincial, municipal or coordinate-level information.

HEIMDALL's database is being designed to accommodate these differences without assuming geographical precision that the original data does not support.

The geographical architecture incorporates:

- Hierarchical administrative areas.
- Parent-child geographical relationships.
- Source-reported and coordinate-derived locations.
- Spatial geometry types including points, lines and polygons.
- PostGIS geographical boundaries using EPSG:4326.

### Planned database expansion

Three additional tables have been proposed:

| Table | Intended function |
|---|---|
| `climate_observations` | Stores rainfall, temperature, soil moisture and other environmental measurements |
| `climate_indices` | Stores large-scale climate indicators, including ENSO |
| `risk_assessments` | Stores HEIMDALL-generated geographical risk assessments |

These tables have not yet been implemented.

## 5. Current Development Progress

### Completed / established

- Established the initial project concept and technical architecture.
- Tested the GDACS API using Python.
- Retrieved a dataset containing 100 hazard-event records.
- Extracted and transformed API responses into structured Python records.
- Created seven core relational database tables in Supabase.
- Established primary keys, foreign keys and relational relationships.
- Implemented data integrity constraints, including CHECK and UNIQUE constraints.
- Designed geographical hierarchies to support national and subnational analysis.
- Enabled PostGIS and incorporated spatial geometry into the database design.
- Designed initial database indexes.

### Currently in development

- Final database schema review and validation.
- Establishing the Python-to-Supabase database connection.
- Building the first automated GDACS ingestion workflow.
- Testing the storage and retrieval of real hazard-event records.
- Planning integration with additional international data providers.
- Developing the climate observation and risk assessment data models.

**Important:** The initial GDACS records have been retrieved and transformed in Python but have not yet been imported into the Supabase database.

## 6. Future Development Roadmap

**Phase 1 — Database Foundation**
- Finalise relational database architecture.
- Validate foreign keys, constraints and indexes.
- Complete geographical data modelling.

**Phase 2 — Data Integration**
- Connect Python to Supabase.
- Implement API ingestion (GDACS fisrst).
- Integrate additional international and national data sources.
- Establish data validation and duplicate-event handling.

**Phase 3 — Climate Intelligence**
- Integrate climate observations.
- Incorporate climate indices and ENSO monitoring.
- Develop geographical climate-risk analysis.

**Phase 4 — Risk Intelligence**
- Develop geographical risk assessment methodologies.
- Combine hazard events, climate observations and geographical exposure.
- Establish risk scoring and warning mechanisms.

**Phase 5 — Application Development**
- Develop an interactive global hazard map.
- Introduce destination and travel-date inputs.
- Develop location-based notifications.
- Build itinerary-aware travel-risk decision support.

## 7. Long-Term Vision

HEIMDALL aims to bridge the gap between international disaster monitoring and practical travel decision-making.

Rather than simply displaying disaster information, the platform intends to make complex hazard and climate intelligence accessible to people travelling across different geographical regions.

The ultimate ambition is to help travellers understand not only what hazards are occurring, but where they are occurring, how conditions may evolve and how those developments could affect their journeys.

---

**Project status:** Early-stage development.

**Repository:** HEIMDALL

**Developer:** OJ Senessie
