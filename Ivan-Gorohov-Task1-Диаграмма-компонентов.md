```mermaid
graph TB
    subgraph UI
        Console[Console UI]
    end
    
    subgraph Backend
        API[API Controller]
        DataAccess[Data Access Layer]
    end
    
    subgraph Database
        DB[(Database)]
        Migrations[Database Migrations]
    end
    
    subgraph Documentation
        Docs[API Documentation]
        UML[UML Diagrams]
    end
    
    Console --> API
    API --> DataAccess
    DataAccess --> DB
    Migrations --> DB
```