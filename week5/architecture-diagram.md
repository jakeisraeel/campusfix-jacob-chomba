
# CampusFix Architecture Diagram
## Layered Architecture Pattern

```mermaid
flowchart TB

    Student["Student"]
    Staff["University Staff"]
    Maintenance["Maintenance Personnel"]
    Management["University Management"]

    subgraph CAMPUSFIX["CAMPUSFIX SYSTEM — LAYERED ARCHITECTURE"]
        
        subgraph PRESENTATION["PRESENTATION LAYER"]
            UI["User Interface Component<br/>Displays forms, requests and reports"]
        end

        subgraph APPLICATION["APPLICATION LAYER"]
            Access["Access Control Component<br/>Checks user roles and permissions"]
            Request["Request Management Component<br/>Records and retrieves maintenance requests"]
            Priority["Prioritization and Assignment Component<br/>Prioritizes and assigns requests"]
            Workflow["Maintenance Workflow Component<br/>Updates status, records resolution and closes requests"]
            Monitoring["Monitoring and Reporting Component<br/>Tracks unresolved requests, waiting time and response"]
        end

        subgraph DATA["DATA LAYER"]
            Repository["Maintenance Request Repository<br/>Stores and retrieves request information"]
        end

        UI -->|"User actions and request details"| Access
        Access -->|"Authorized requests"| Request
        Request -->|"Requests requiring prioritization"| Priority
        Priority -->|"Prioritized and assigned requests"| Workflow
        Workflow -->|"Status and resolution updates"| Repository
        Request -->|"Request information to store or retrieve"| Repository
        Monitoring -->|"Monitoring data queries"| Repository
        Repository -->|"Stored request information"| Monitoring
        Repository -->|"Request records"| Request
    end

    Student -->|"Problem reports and enquiries"| UI
    Staff -->|"Problem reports and request enquiries"| UI
    Maintenance -->|"Request handling and status updates"| UI
    Management -->|"Maintenance monitoring enquiries"| UI

    External["External systems<br/>None included in the current prototype"]

    classDef external fill:#ffffff,stroke:#555555,stroke-dasharray:5 5,color:#333333
    class External external

    style PRESENTATION fill:#eaf2f8,stroke:#2874a6
    style APPLICATION fill:#e8f5e9,stroke:#388e3c
    style DATA fill:#fff3e0,stroke:#ef6c00
    style CAMPUSFIX fill:#ffffff,stroke:#1f4e79,stroke-width:2px
```

### Diagram Legend

- Rectangular boxes represent software components.
- Grouped boxes represent architectural layers.
- Solid arrows represent information or requests travelling between components.
- Actors outside the system boundary represent external users.
- The dashed box represents external systems not included in the current prototype.
