# Architecture Documentation

This folder contains detailed architectural documentation for the Live Scoreboard API Service.

## Documentation Index

### 📊 [Execution Flow Diagrams](./EXECUTION_FLOW.md)
Comprehensive visual documentation including:
- **Main Score Update Flow** - Step-by-step sequence diagram
- **WebSocket Connection Flow** - Real-time communication patterns
- **System Architecture Data Flow** - High-level system interactions
- **Database Schema Relationships** - Entity relationship diagrams
- **Security & Validation Flow** - Security checkpoint flowchart
- **Cache Strategy Flow** - Performance optimization patterns

## Quick Reference

### Key Architecture Components:
- **API Gateway** - Request routing and load balancing
- **Authentication Middleware** - JWT token validation
- **Score Validation Engine** - Business logic and fraud prevention
- **WebSocket Manager** - Real-time communication hub
- **Database Layer** - PostgreSQL for persistent storage
- **Cache Layer** - Redis for performance optimization

### Security Layers:
1. JWT Authentication
2. Rate Limiting
3. Input Validation
4. Action Authorization
5. Anomaly Detection

### Performance Features:
1. Redis Caching (30s TTL for leaderboard)
2. Database Query Optimization
3. WebSocket Broadcasting
4. Connection Pooling

---

For implementation details and API specifications, see the main [README.md](../README.md)
