# System Architecture & Database Design Diagrams

**Course:** GMT 352 – Geographical Information Systems (Final Project)  
**Milestone:** 15 December – Entity-Relationship (ER) & UML Diagrams  

This document presents the conceptual database schema and object-oriented behavioral models for the **Urban Green Space & Public Facility Equity System**.

---

## 1. Entity–Relationship (ER) Diagram
The database schema comprises **6 core entities** designed for **PostgreSQL/PostGIS** (`EPSG:5254` – TUREF / TM30):
* **`URBAN_ZONES` (Polygon):** Neighborhoods or administrative zones with population and elevation attributes.
* **`GREEN_SPACES` (Polygon):** Parks and public recreational spaces evaluated for area, slope, and wheelchair accessibility.
* **`TRANSIT_STOPS` (Point):** EGO public bus stops acting as multimodal access nodes.
* **`STAKEHOLDERS`:** Anonymized system actors (Citizens, Urban Planners, Transit Authorities, Accessibility Auditors).
* **`ACCESSIBILITY_AUDITS`:** Field inspection records linking auditors to green spaces with DEM-derived slope and ramp metrics.
* **`CITIZEN_REQUESTS` (Point):** Participatory spatial requests submitted by residents for new parks, accessibility upgrades, or transit links.

```mermaid
erDiagram
    URBAN_ZONES ||--o{ GREEN_SPACES : "contains"
    URBAN_ZONES ||--o{ TRANSIT_STOPS : "serves"
    URBAN_ZONES ||--o{ CITIZEN_REQUESTS : "receives"
    STAKEHOLDERS ||--o{ CITIZEN_REQUESTS : "submits"
    STAKEHOLDERS ||--o{ ACCESSIBILITY_AUDITS : "conducts"
    GREEN_SPACES ||--o{ ACCESSIBILITY_AUDITS : "evaluated_in"
    GREEN_SPACES ||--o{ CITIZEN_REQUESTS : "referenced_by"

    URBAN_ZONES {
        int zone_id PK
        varchar zone_name
        varchar district_name
        int population
        float pop_density_km2
        float mean_elevation_m
        geometry geom "Polygon, EPSG:5254"
    }

    GREEN_SPACES {
        int space_id PK
        int zone_id FK
        varchar space_name
        varchar space_type
        float area_sqm
        float mean_slope_pct
        boolean wheelchair_accessible
        geometry geom "Polygon, EPSG:5254"
    }

    TRANSIT_STOPS {
        int stop_id PK
        int zone_id FK
        varchar stop_code
        varchar stop_name
        int route_count
        boolean accessible_platform
        float elevation_m
        geometry geom "Point, EPSG:5254"
    }

    STAKEHOLDERS {
        int stakeholder_id PK
        varchar role_type
        varchar organization
        varchar anonymized_hash
        timestamp created_at
    }

    ACCESSIBILITY_AUDITS {
        int audit_id PK
        int space_id FK
        int auditor_id FK
        date audit_date
        float measured_slope_pct
        boolean has_ramp
        boolean has_tactile_paving
        int equity_score
    }

    CITIZEN_REQUESTS {
        int request_id PK
        int stakeholder_id FK
        int zone_id FK
        int nearest_space_id FK
        varchar category
        varchar priority
        varchar status
        timestamp submitted_at
        geometry geom "Point, EPSG:5254"
    }
```

---

## 2. UML Class Diagram
Illustrates the static object-oriented structure of the geospatial system, including **Inheritance (`IS-A`)** from an abstract `SpatialFeature` base class, **Aggregation (`HAS`)** between `UrbanZone` and `GreenSpace`, and **Associations** across operational entities.

```mermaid
classDiagram
    class SpatialFeature {
        <<abstract>>
        #featureId : int
        #crs : String
        +transformCRS(targetEPSG) Geometry
        +validateGeometry() boolean
    }

    class UrbanZone {
        -zoneName : String
        -districtName : String
        -population : int
        -meanElevation : float
        -geom : Polygon
        +calcGreenSpacePerCapita() float
        +isGreenSpaceDesert() boolean
    }

    class GreenSpace {
        -spaceName : String
        -spaceType : String
        -areaSqm : float
        -meanSlopePct : float
        -wheelchairAccessible : boolean
        -geom : Polygon
        +calcArea() float
        +checkSlopeCompliance() boolean
    }

    class TransitStop {
        -stopCode : String
        -stopName : String
        -routeCount : int
        -accessiblePlatform : boolean
        -geom : Point
        +findParksWithinBuffer(meters) List
    }

    class Stakeholder {
        -stakeholderId : int
        -roleType : String
        -anonymizedHash : String
        +submitRequest() CitizenRequest
        +performAudit() AccessibilityAudit
    }

    class AccessibilityAudit {
        -auditId : int
        -auditDate : Date
        -measuredSlopePct : float
        -hasRamp : boolean
        -equityScore : int
        +computeEquityScore() int
    }

    class CitizenRequest {
        -requestId : int
        -category : String
        -priority : String
        -status : String
        -location : Point
        +updateStatus(newStatus) void
    }

    SpatialFeature <|-- UrbanZone
    SpatialFeature <|-- GreenSpace
    SpatialFeature <|-- TransitStop

    UrbanZone "1" o-- "0..*" GreenSpace : contains
    UrbanZone "1" --> "0..*" TransitStop : serves
    Stakeholder "1" --> "0..*" CitizenRequest : submits
    Stakeholder "1" --> "0..*" AccessibilityAudit : conducts
    GreenSpace "1" --> "0..*" AccessibilityAudit : audited_in
    TransitStop "0..*" -- "0..*" GreenSpace : connects_within_300m
```

---

## 3. UML Sequence Diagram
Models the time-ordered interaction when a **Citizen** submits a new green space or accessibility request through the WebGIS portal, triggering spatial containment checks (`ST_Within`), DEM slope extraction, proximity queries (`ST_DWithin`), and database persistence.

```mermaid
sequenceDiagram
    autonumber
    actor Citizen
    participant WebGIS as :WebGISPortal
    participant Controller as :EquityController
    participant DEM as :DEMSlopeService
    participant DB as :PostGISDatabase

    Citizen->>WebGIS: submitGreenSpaceRequest(lat, lon, category)
    activate WebGIS
    WebGIS->>WebGIS: validateCoordinates(lat, lon)
    WebGIS->>Controller: processRequest(coords, category, userHash)
    activate Controller

    Controller->>DB: ST_Within(point, urban_zones.geom)
    activate DB
    DB-->>Controller: zone_id, zone_name
    deactivate DB

    alt Point is inside valid Urban Zone
        Controller->>DEM: calculateLocalSlope(coords)
        activate DEM
        DEM-->>Controller: slope_pct, elevation_m
        deactivate DEM

        Controller->>DB: ST_DWithin(point, green_spaces.geom, 500)
        activate DB
        DB-->>Controller: nearest_space_id, distance_m
        deactivate DB

        Controller->>DB: INSERT INTO citizen_requests (...)
        activate DB
        DB-->>Controller: request_id (status = 'Submitted')
        deactivate DB

        Controller-->>WebGIS: confirmation(request_id, priority)
        WebGIS-->>Citizen: displaySuccessReceipt(request_id)
    else Point is outside Urban Zone boundaries
        Controller-->>WebGIS: error("Location outside service area")
        WebGIS-->>Citizen: displayValidationError()
    end

    deactivate Controller
    deactivate WebGIS
```

---

## 4. UML State-Machine Diagram
Visualizes the permitted states, transition events, guard conditions, and entry/exit actions for a **`CitizenRequest`** object throughout its lifecycle in the municipal planning workflow.

```mermaid
stateDiagram-v2
    [*] --> Submitted : citizenSubmitsRequest()

    Submitted --> UnderReview : assignToPlanner()
    Submitted : entry / logTimestamp()
    Submitted : entry / anonymizeUserHash()

    UnderReview --> Approved : spatialDeficitConfirmed [slope <= 8% || priority == 'High']
    UnderReview --> Rejected : duplicateOrInvalid [outsideZone == true]
    UnderReview : entry / runPostGISEquityCheck()

    Approved --> FieldAuditScheduled : scheduleSiteInspection()
    Approved : entry / notifyMunicipalTeam()

    FieldAuditScheduled --> Completed : auditPassedAndImplemented()
    FieldAuditScheduled --> UnderReview : revisionRequired [budgetExceeded]

    Rejected --> [*]
    Completed --> [*] : exit / updateGreenSpaceCoverage()
```
