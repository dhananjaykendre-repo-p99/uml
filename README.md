#CLASS DIAGRAM

```mermaid
classDiagram
    class User {
        +String userId
        +String name
        +String email
        +askQuery()
        +viewDashboard()
    }

    class QueryProcessor {
        +String prompt
        +String generatedSQL
        +processPrompt()
        +validateQuery()
    }

    class AIEngine {
        +String modelName
        +String schemaContext
        +generateSQL()
        +summarizeResults()
    }

    class DatabaseManager {
        +String connectionString
        +String dbType
        +connectDB()
        +executeQuery()
    }

    class Visualization {
        +String chartType
        +Object dashboardData
        +generateChart()
        +createDashboard()
    }

    User --> QueryProcessor : submits query
    QueryProcessor --> AIEngine : sends prompt
    AIEngine --> DatabaseManager : executes SQL
    DatabaseManager --> Visualization : provides data
```