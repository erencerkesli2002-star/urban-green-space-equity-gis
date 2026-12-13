# Urban Green Space & Public Facility Equity System (GIS & PostGIS)

**Course:** GMT 352 – Geographical Information Systems (Final Project)  
**Institution:** Hacettepe University, Department of Geomatics Engineering  
**Instructor:** Dr. Berk Anbaroğlu  

---

## 1. Project Overview & Problem Definition
Rapid urbanization often leads to an unequal distribution of parks, green spaces, and public facilities, creating **"green space deserts"** where residents lack safe, walkable, or transit-accessible recreational areas. Additionally, topographic barriers (steep slopes) and poor public transit integration prevent vulnerable groups—such as the elderly, children, and individuals with reduced mobility—from accessing existing facilities.

This project designs and implements an **open-source geospatial decision support system** using **PostgreSQL/PostGIS** and **QGIS** to evaluate urban green space equity. The system integrates public transit networks, urban land-use polygons, and terrain elevation models to identify underserved neighborhoods, assess topographic accessibility, and guide inclusive urban planning.

---

## 2. Alignment with UN Sustainable Development Goals (SDGs)
This geospatial engineering process directly supports the following United Nations Sustainable Development Goals:

| UN SDG | Target | Project Contribution |
| :--- | :--- | :--- |
| **SDG 11:** Sustainable Cities and Communities | **Target 11.3:** Enhance inclusive and sustainable urbanization and capacity for participatory, integrated human settlement planning. | Identifies underserved urban zones and supports data-driven, participatory planning for new public facilities. |
| **SDG 11:** Sustainable Cities and Communities | **Target 11.7:** Provide universal access to safe, inclusive, and accessible green and public spaces, particularly for women, children, older persons, and persons with disabilities. | Evaluates spatial proximity (buffer/distance) and topographic accessibility (slope) of parks relative to transit stops and residential areas. |
| **SDG 3:** Good Health and Well-being | **Target 3.4 & 3.9:** Promote mental health, physical well-being, and reduce health impacts from urban air pollution. | Encourages equitable access to urban green infrastructure that mitigates urban heat islands and supports active lifestyles. |

---

## 3. Mini-World Definition & Data Sources
The **mini-world** models a generalized urban green space and public transit ecosystem, demonstrated using open-source pilot datasets:
* **Urban Zones (Polygons):** Residential neighborhoods, campus/district boundaries, and built-up areas representing population demand (OpenStreetMap & provided polygon datasets).
* **Green Spaces & Public Facilities (Polygons):** Parks, recreational areas, and public gathering spaces with attributes such as area, category, and accessibility status.
* **Public Transit Stops (Points):** EGO bus stops serving as multimodal access hubs connecting residents to green spaces.
* **Elevation & Slope Model (Raster / Derived Attributes):** Digital Elevation Model (DEM) of Türkiye used to extract elevation and slope values to detect topographic barriers (e.g., slopes > 8% restricting wheelchair access).
* **Citizen Requests & Accessibility Audits (Relational/Spatial Tables):** Participatory feedback from residents (new park/maintenance requests) and field accessibility inspections.

---

## 4. Stakeholders (Actors) & System Services
1. **Citizens / Urban Residents:** Query the nearest accessible parks, check public transit connections, and submit maintenance or new green space requests.
2. **Urban Planners & Municipal Authorities:** Identify "green space deserts," analyze per-capita green space ratios, and prioritize infrastructure investments based on spatial equity metrics.
3. **Public Transit Authorities (e.g., EGO):** Evaluate transit coverage around major public parks and optimize bus stop locations or routes to improve accessibility.
4. **Accessibility & Environmental Auditors:** Conduct and log physical/topographic accessibility inspections for parks and pedestrian approaches.

---

## 5. System Requirements

### Functional Requirements
1. **Spatial Data Ingestion:** Import and manage vector layers (transit stops, urban zones, green spaces) from GeoPackage (`.gpkg`) into PostGIS using QGIS DB Manager.
2. **Proximity & Coverage Analysis:** Calculate walking/transit service areas (e.g., 300m–500m buffers) around green spaces and EGO stops to detect underserved zones.
3. **Topographic Accessibility Assessment:** Integrate elevation/slope metrics derived from the DEM to classify parks and access routes by physical accessibility.
4. **Participatory Request Tracking:** Store and spatially query citizen requests (minimum 200+ records in sample realization) to correlate public demand with spatial deficits.
5. **Decision Support Queries:** Execute complex spatial SQL queries (joins, aggregations, distance/containment functions) to generate actionable urban equity insights.

### Non-Functional Requirements
* **Open-Source Stack:** Built entirely on open-source software (PostgreSQL/PostGIS, QGIS, Python, Git/GitHub) and open data standards.
* **Spatial Reference Consistency:** All geospatial layers must maintain a unified Coordinate Reference System (CRS) for accurate metric distance and area calculations.
* **Performance:** Spatial indexing (GiST) will be applied to geometry columns in PostGIS to ensure fast query execution.

---

## 6. Legal and Ethical Considerations

### Legal Aspects
* **Personal Data Protection (KVKK – Law No. 6698):** Citizen request locations and user identifiers constitute personal data. The system enforces data minimization and anonymization so that individual identities cannot be traced from spatial request points.
* **Open Data Licensing:** All external datasets (OpenStreetMap under ODbL, municipal open transit data, and elevation models) are used in compliance with their respective attribution and licensing terms. This repository is released under the **MIT License**.

### Ethical Aspects
* **Geoprivacy:** Citizen-submitted coordinates are aggregated at the neighborhood/zone level in public reports to prevent tracking or profiling of individuals.
* **Spatial Justice & Algorithmic Fairness:** Equity metrics are designed to prioritize historically underserved, high-density, or topographically disadvantaged areas rather than favoring only central or affluent districts.
* **Transparency:** All SQL queries, scoring criteria, and data sources are openly documented to ensure reproducible and unbiased urban planning decisions.

---

## 7. Why GeoPackage (`.gpkg`) Instead of Shapefile (`.shp`)?
This project adopts the OGC **GeoPackage (`.gpkg`)** standard over the legacy ESRI Shapefile (`.shp`) format for the following engineering advantages:
* **Single-File Architecture:** A GeoPackage is a single SQLite-based file, eliminating the risk of corrupting or losing mandatory companion files (`.shp`, `.shx`, `.dbf`, `.prj`, `.cpg`).
* **No 2 GB Size Limit:** Unlike Shapefiles (limited to 2 GB), GeoPackage supports very large geospatial datasets.
* **Full Attribute Naming & UTF-8 Support:** Shapefiles truncate column names to 10 characters and struggle with Turkish/Unicode characters; GeoPackage supports full-length field names and native UTF-8 encoding.
* **Multi-Layer & Mixed Geometry Support:** Multiple vector layers (points, polygons) and non-spatial tables can be stored inside a single `.gpkg` container, making PostGIS migration via QGIS DB Manager cleaner and faster.

---

## 8. Project Schedule & Milestones
- [x] **8 December:** Active GitHub repository, UN SDG investigation, problem definition, legal/ethical analysis, requirements, and GeoPackage evaluation.
- [x] **15 December:** Entity-Relationship (ER) diagram (6 entities) and 3 UML diagrams (Class, Sequence, State-Machine) — [View Diagrams](diagrams/README.md).
- [ ] **22 December:** GeoPackage-to-PostGIS database realization, 200+ synthetic records, and 5+ spatial SQL queries.
- [ ] **27 December:** Final engineering report (max 10 pages) submitted via HADI.
