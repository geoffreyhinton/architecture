# Live Scoreboard API - Execution Flow Diagram

## Main Score Update Flow

```mermaid
sequenceDiagram
    participant Client as Web Client
    participant API as API Gateway
    participant Auth as Auth Middleware
    participant Validator as Score Validator
    participant DB as Database
    participant Cache as Redis Cache
    participant WS as WebSocket Manager
    participant Users as Connected Users

    Note over Client, Users: Score Update Flow
    
    Client->>API: POST /api/v1/scores/update
    Note right of Client: {actionId, actionType, scoreIncrement, timestamp}
    
    API->>Auth: Validate JWT Token
    Auth-->>API: Token Valid / Invalid
    
    alt Token Invalid
        API-->>Client: 401 Unauthorized
    else Token Valid
        API->>Validator: Validate Action
        Note right of Validator: - Check action type<br/>- Verify score increment<br/>- Check for duplicates<br/>- Apply rate limiting
        
        alt Validation Failed
            Validator-->>Client: 400 Bad Request
        else Validation Passed
            Validator->>DB: Begin Transaction
            DB->>DB: Update user_scores
            DB->>DB: Insert score_history
            DB-->>Validator: Transaction Complete
            
            Validator->>Cache: Update Leaderboard Cache
            Cache-->>Validator: Cache Updated
            
            Validator->>WS: Broadcast Score Update
            WS->>Users: Real-time Update
            Note right of Users: WebSocket message with<br/>new leaderboard data
            
            Validator-->>Client: 200 Success
            Note right of Client: {newScore, currentRank, previousRank}
        end
    end
```

## WebSocket Connection Flow

```mermaid
sequenceDiagram
    participant Client as Web Client
    participant WS as WebSocket Server
    participant Auth as Auth Service
    participant Cache as Redis Cache
    participant DB as Database

    Note over Client, DB: WebSocket Connection & Real-time Updates
    
    Client->>WS: WebSocket Connection Request
    WS->>Auth: Validate Connection (Optional)
    Auth-->>WS: Connection Authorized
    
    WS-->>Client: Connection Established
    
    Client->>WS: Subscribe to Leaderboard
    Note right of Client: {type: "subscribe", channel: "leaderboard"}
    
    WS->>Cache: Get Current Leaderboard
    Cache-->>WS: Top 10 Scores
    
    WS-->>Client: Initial Leaderboard Data
    
    Note over Client, DB: Score Update Occurs (from another user)
    
    DB->>WS: Score Update Event
    WS->>Cache: Get Updated Leaderboard
    Cache-->>WS: Updated Top 10 Scores
    
    WS-->>Client: Broadcast Score Update
    Note right of Client: Real-time leaderboard update
```

## System Architecture Data Flow

```mermaid
graph TD
    A[Web Clients] -->|HTTP/WebSocket| B[Load Balancer]
    B --> C[API Gateway]
    
    C --> D[Authentication Middleware]
    D --> E{Valid Token?}
    E -->|No| F[Return 401]
    E -->|Yes| G[Score Validation Engine]
    
    G --> H{Valid Action?}
    H -->|No| I[Return 400]
    H -->|Yes| J[Rate Limiter]
    
    J --> K{Within Limits?}
    K -->|No| L[Return 429]
    K -->|Yes| M[Database Transaction]
    
    M --> N[(PostgreSQL Database)]
    N --> O[Update user_scores]
    N --> P[Insert score_history]
    
    P --> Q[Update Redis Cache]
    Q --> R[(Redis Cache)]
    R --> S[Leaderboard Cache]
    
    S --> T[WebSocket Manager]
    T --> U[Broadcast to Clients]
    U --> A
    
    M --> V[Return Success Response]
    V --> A
    
    style A fill:#e1f5fe
    style N fill:#fff3e0
    style R fill:#f3e5f5
    style T fill:#e8f5e8
```

## Database Schema Relationships

```mermaid
erDiagram
    USER_SCORES {
        string user_id PK
        string username
        bigint current_score
        integer current_rank
        integer total_actions
        timestamp created_at
        timestamp updated_at
    }
    
    SCORE_HISTORY {
        serial id PK
        string user_id FK
        string action_id
        string action_type
        integer score_increment
        bigint score_before
        bigint score_after
        jsonb metadata
        timestamp created_at
    }
    
    ACTION_TYPES {
        serial id PK
        string action_type
        integer base_score
        integer max_score
        integer cooldown_seconds
        integer daily_limit
        boolean is_active
        timestamp created_at
    }
    
    USER_SCORES ||--o{ SCORE_HISTORY : "has many"
    ACTION_TYPES ||--o{ SCORE_HISTORY : "defines"
```

## Security & Validation Flow

```mermaid
flowchart TD
    A[Score Update Request] --> B{JWT Token Valid?}
    B -->|No| C[Return 401 Unauthorized]
    B -->|Yes| D{User Authorized?}
    D -->|No| E[Return 403 Forbidden]
    D -->|Yes| F{Rate Limit OK?}
    F -->|No| G[Return 429 Too Many Requests]
    F -->|Yes| H{Action Type Valid?}
    H -->|No| I[Return 400 Invalid Action]
    H -->|Yes| J{Score Increment Valid?}
    J -->|No| K[Return 400 Invalid Score]
    J -->|Yes| L{Action ID Unique?}
    L -->|No| M[Return 409 Duplicate Action]
    L -->|Yes| N{Cooldown Period OK?}
    N -->|No| O[Return 400 Cooldown Active]
    N -->|Yes| P{Daily Limit OK?}
    P -->|No| Q[Return 400 Daily Limit Exceeded]
    P -->|Yes| R[Process Score Update]
    
    R --> S[Update Database]
    S --> T[Update Cache]
    T --> U[Broadcast to WebSocket]
    U --> V[Return Success]
    
    style A fill:#e3f2fd
    style R fill:#e8f5e8
    style V fill:#e8f5e8
    style C fill:#ffebee
    style E fill:#ffebee
    style G fill:#fff3e0
    style I fill:#ffebee
    style K fill:#ffebee
    style M fill:#fff3e0
    style O fill:#fff3e0
    style Q fill:#fff3e0
```

## Cache Strategy Flow

```mermaid
graph LR
    A[Score Update] --> B{Leaderboard Affected?}
    B -->|No| C[Update User Cache Only]
    B -->|Yes| D[Invalidate Leaderboard Cache]
    
    D --> E[Recalculate Top 100]
    E --> F[Update Redis Cache]
    F --> G[Set TTL: 30 seconds]
    
    C --> H[Update User Score Cache]
    H --> I[Set TTL: 5 minutes]
    
    G --> J[Broadcast to WebSocket]
    I --> J
    
    J --> K[Update Client Displays]
    
    style A fill:#e3f2fd
    style F fill:#f3e5f5
    style H fill:#f3e5f5
    style J fill:#e8f5e8
    style K fill:#e1f5fe
```

---

These diagrams illustrate the complete execution flow of the Live Scoreboard API system, showing how requests are processed, validated, and broadcasted to maintain real-time updates while ensuring security and performance.
