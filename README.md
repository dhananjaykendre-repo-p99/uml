#USE CASE DIAGRAM

```mermaid
flowchart LR

    %% Actors
    User([User])
    Admin([Admin])
    AI[AI LLM]

    %% System Boundary
    subgraph QueryTalkAI [QueryTalk AI]

        UC1((Connect Database))
        UC2((Prompt))
        UC3((Generate SQL Query))
        UC4((View Generated SQL Query))
        UC5((Run Query))
        UC6((Visualize Results))
        UC7((Manage DB Connections and User))

    end

    %% User interactions
    User --> UC1
    User --> UC2
    User --> UC4
    User --> UC6

    %% AI interactions
    UC2 --> AI
    AI --> UC3
    AI --> UC5

    %% Admin interactions
    Admin --> UC7

    %% Include relationships
    UC3 -. "<<include>>" .-> UC4
    UC4 -. "<<include>>" .-> UC5
```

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

