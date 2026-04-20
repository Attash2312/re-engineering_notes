# 10 Re-Architecting and Rewrite Decisions

> **Learning Outcomes:** Understand re-architecting vs refactoring, design modular architectures, learn service-oriented architecture (SOA), understand microservices, master database migration strategies, and make informed refactor vs rewrite decisions.

---

## Re-Architecting vs Refactoring

These are on a spectrum, not binary choices:

**Refactoring:** Method/class-level structural improvements. Preserve externally visible functionality. Small-scale changes.

**Re-Architecting:** System-wide structural improvements. Preserve externally visible functionality. Large-scale changes affecting modules, services, entire subsystems.

**Same coin, different scale.** Both preserve behavior while improving structure. Re-architecting just operates at larger scope.

---

## Goals of Splitting a Monolithic Application into Modules/Services

### **Goal 1: Quality Through Modularity**
Smaller software has lower defect density. Smaller modules are easier to understand, test, verify.

**Empirical fact:** Defect density tends to decrease as module size decreases (up to a point; extremely small modules add overhead).

### **Goal 2: Maintainability Through Good Design**
Separation of concerns means each component does one thing well.

**Examples:**
- Customer service handles all customer-related logic
- Order service handles all order logic
- Payment service handles all payment logic

Change to one doesn't require understanding others.

### **Goal 3: Autonomy Through Independence**
Separate teams, separate tools, separate release cycles, separate deployment.

**Business benefit:** Development velocity increases. Team A can release Customer service updates without waiting for Team B to finish Payment service.

---

## Drawbacks of Modularity

Splitting into modules has costs:

1. **Source code management becomes complex** — Multiple modules, multiple version branches, multiple build configurations, multiple test suites. Integration between modules is harder.

2. **Build scripts proliferate** — Every module has its own build, test, packaging script. Coordinating builds becomes complex.

3. **For service-oriented architecture:** Must write and maintain client code for inter-service communication — HTTP libraries, API clients, serialization/deserialization, error handling, timeouts, retries.

**Trade-off:** Benefits of modularity (faster development, less coupling) must outweigh complexity costs.

---

## Key Terminology

| Term | Definition | Example |
|------|-----------|---------|
| **Monolithic Codebase** | All source code in one folder, built as one binary | Single src/ folder, builds to app.jar |
| **Module/Component** | Part separate from others, built separately, provides interface | Maven module, npm package, plugin |
| **Monolithic Application** | Runs entirely in one process on one machine | Traditional desktop app, traditional web app |
| **Service** | Isolated piece communicating only via async messages | REST API, message queue consumer |
| **Microservice** | Very focused service with specific business capability | Netflix Movies service; Orders service |

### **Visual Spectrum**

```
Monolithic          →  Modular          →  Service-Oriented  →  Microservices
Codebase            Codebase             Architecture          Architecture
(all in src/)       (multiple modules)   (separate processes) (tiny focused services)
```

---

## Service-Oriented Architecture (SOA)

**Concept:** Application functionality distributed across many services. Each service is responsible for one business capability.

**Back-end services** expose data/functionality through APIs (HTTP REST, gRPC, message queues).

**Front-end** (web/mobile app) consumes from these services.

**Characteristics:**
- Services communicate through well-defined APIs
- Each service can use different technology (service A in Java, service B in Python)
- Services can be deployed independently
- Easier to scale individual services (run 10 instances of Payment service if it's bottleneck)

**Example Architecture:**
```
Web Browser/Mobile Client
    ↓
API Gateway (routing, auth, rate limiting)
    ↓ (calls)
[Catalog Service]  [Membership Service]  [Loan Service]  [Payment Service]
       ↓                   ↓                   ↓               ↓
   Catalog DB          Member DB          Loan DB         Payment DB
```

---

## Microservices

**Definition:** SOA taken to extreme, with very strong focus on decoupling and **bounded contexts** (business unit boundaries).

**Key rules:**
1. Services must be independently deployable
2. Services communicate ONLY through APIs (no direct database access to another service's data)
3. Breaking API changes avoided at all costs
4. Each service owns exactly one database
5. Each service has own data model
6. Service can choose any technology (language, frameworks)

**Mindset change required:** Organizations must shift from "deploy entire monolith" to "deploy individual microservices independently."

**Netflix example:** Netflix has microservices for Movies, Members, Recommendations, Billing, CDN, etc. Each developed by separate team, deployed independently. Members service failure doesn't take down entire Netflix.

---

## Database Migration Strategies

Critical for re-engineering projects. When replacing legacy database with new one, execute data migration carefully.

### **Option A: Share the Existing Database**

**Concept:** Both legacy and new system access the same database.

**Pros:**
- ✓ Simplicity — no migration needed
- ✓ No need to update other applications that use legacy DB
- ✓ No data sync issues (single source of truth)

**Cons:**
- ✗ Stuck with legacy DB technology (can't upgrade to modern DB)
- ✗ Can't refactor database schema (breaking change for legacy system)
- ✗ Risk of data corruption (legacy system might assume old schema)

**When to use:** Temporary solution while phasing out legacy system. Both systems must tolerate shared DB design.

---

### **Option B: Create New Database**

**Concept:** New system uses new database. Must synchronize data between legacy and new.

**Pros:**
- ✓ Freedom to choose modern DB technology
- ✓ Freedom to design clean schema without legacy constraints
- ✓ Legacy system isolated (not disrupted)

**Cons:**
- ✗ Data must stay synchronized (complex problem)
- ✗ Queries spanning both DBs require aggregation logic

---

### **Four Synchronization Approaches** (When Both DBs Coexist)

#### **Approach 1: Database Trigger to Direct Copy**
```
Legacy DB ← [Trigger] ← Whenever data changes
New DB ← [Direct write from trigger]
```

**How:** When legacy DB updates, a database trigger automatically writes to new DB.

**Pros:** Simple, automatic, real-time.

**Cons:** Legacy DB must support triggers (old systems might not), legacy code can't be changed.

---

#### **Approach 2: Database Trigger to Message Queue**
```
Legacy DB ← [Trigger] ← Whenever data changes
Message Queue ← [Write message from trigger]
Message Consumer ← [Reads from queue]
New DB ← [Consumer writes]
```

**How:** Trigger writes change notification to message queue. Separate consumer reads queue, writes to new DB.

**Pros:** Decoupled, survives if new DB is offline temporarily (messages queued), prevents data loss.

**Cons:** Slight delay (near real-time, not instant), requires message queue infrastructure.

---

#### **Approach 3: Application Writes to Queue**
```
Legacy Application ← [Writes change to queue]
Legacy DB ← [Legacy app writes]
Message Queue ← [Change notification]
New DB ← [Consumer reads queue, writes]
```

**How:** Modify legacy application code to write to message queue whenever it updates DB.

**Pros:** Reliable, decoupled.

**Cons:** Requires modifying legacy code (risky, legacy system might be in COBOL or other obsolete language).

---

#### **Approach 4: Polling Tool (Near Real-Time Sync)**
```
Legacy DB ← [Every second, polling tool queries]
New DB ← [Detected changes are replicated]
```

**How:** A separate polling tool periodically queries legacy DB for changes (timestamp columns, change tracking), replicates to new DB.

**Pros:**
- ✓ No changes to legacy code needed (CRITICAL for fragile legacy systems)
- ✓ Avoids trigger/queue infrastructure
- ✓ Polling tool is separate (legacy system unaffected if tool fails)

**Cons:**
- ✗ Slight delay in synchronization (eventual consistency, not real-time)
- ✗ Must track changes somehow (timestamp columns, etc.)
- ✗ Needs to detect what changed since last poll

**When to use:** Fragile legacy systems where modifying code is risky, parallel DB approach needed during migration.

---

### **Synchronization Approaches Diagram**

```mermaid
graph TB
    subgraph "Approach 1: Trigger to Direct Copy"
        T1L["Legacy DB<br/>Trigger fires"]
        T1N["New DB<br/>Gets direct copy"]
        T1L -->|Synchronous| T1N
    end
    
    subgraph "Approach 2: Trigger to Queue"
        T2L["Legacy DB"]
        T2Q["Message Queue"]
        T2N["New DB"]
        T2L -->|Trigger writes| T2Q
        T2Q -->|Consumer reads| T2N
    end
    
    subgraph "Approach 3: App Writes to Queue"
        T3A["Legacy App"]
        T3L["Legacy DB"]
        T3Q["Message Queue"]
        T3N["New DB"]
        T3A -->|Write to both| T3L
        T3A -->|Write change| T3Q
        T3Q -->|Consumer| T3N
    end
    
    subgraph "Approach 4: Polling Tool (Most practical)"
        T4L["Legacy DB"]
        T4P["Polling Tool<br/>Every 1 sec"]
        T4N["New DB"]
        T4L -->|Query for changes| T4P
        T4P -->|Replicate| T4N
    end
    
    style T1L fill:#ffcccc,stroke:#c62828,color:#1a1a1a
    style T1N fill:#d3f9d8,stroke:#2b8a3e,color:#1a1a1a
    style T2L fill:#ffcccc,stroke:#c62828,color:#1a1a1a
    style T2Q fill:#fff3e0,stroke:#e65100,color:#1a1a1a
    style T2N fill:#d3f9d8,stroke:#2b8a3e,color:#1a1a1a
    style T3A fill:#e3f2fd,stroke:#1976d2,color:#1a1a1a
    style T3L fill:#ffcccc,stroke:#c62828,color:#1a1a1a
    style T3Q fill:#fff3e0,stroke:#e65100,color:#1a1a1a
    style T3N fill:#d3f9d8,stroke:#2b8a3e,color:#1a1a1a
    style T4L fill:#ffcccc,stroke:#c62828,color:#1a1a1a
    style T4P fill:#fff3e0,stroke:#e65100,color:#1a1a1a
    style T4N fill:#d3f9d8,stroke:#2b8a3e,color:#1a1a1a
```

---

## Refactoring vs Rewriting

Both are expensive operations. When to choose which?

### **The Case FOR Refactoring**

- Existing code has business logic you don't fully understand
- Existing data models encode years of business rules
- Reusing existing functionality saves months of development
- Incremental improvement reduces risk (small changes easier to validate)
- Can deliver value sooner (some components working in weeks, not months)

**Rule:** If system mostly works and structure is main problem → refactoring.

---

### **The Case FOR Rewriting**

- Codebase is so broken that incremental changes can't proceed
- Technology stack is so obsolete that refactoring is impossible (no tools exist)
- Architecture is fundamentally incompatible with new requirements
- Cost-benefit analysis shows rewrite is cheaper than maintaining old system

**Reality warning:** Rewriting is riskier than refactoring.

**The typical rewrite failure pattern:**
1. Estimate $5M for rewrite, 2 years
2. Actually costs $10M and takes 4 years
3. New system works, but users miss features from old system
4. New architecture might not be right either (learning happens during rewrite)

> ⚠️ **Exam Trap:** Students often recommend "complete rewrite" without considering these risks. Always consider refactoring first.

---

## Types of Rewrites

### **Black-Box Rewrite**
Keep exact functionality of original system. Re-implement internals from scratch.

**Ideal case:** User interface and functionality identical; system is now on modern platform.

**Challenge:** Finding all undocumented features and business rules.

---

### **Brush-Up Rewrite**
Rewrite is opportunity to update and improve.

**Includes:** Fix bugs, update documentation, normalize specification, improve UI/UX.

**Challenge:** New system functions differently (hopefully better). Must manage change carefully.

> ⚠️ **Exam Trap:** Brush-up rewrite is usually NOT pure refactoring (behavior changes are allowed). Reengineering without new functionality.

---

## Documenting Rewrite Scope

If rewrite is approved, document scope clearly:

1. **New features to add** — Both must-haves and nice-to-haves
2. **Old features to remove** — What functionality is no longer needed
3. **Timeliness vs feature-completeness priority** — What matters more: getting system done fast, or having 100% of features?
4. **Phased release plan** — Will rewrite happen all-at-once or incremental releases?

---

## Practice Questions

### **Q1: Understanding Type (2 marks)**

> **Q:** "Explain the difference between re-architecting and refactoring."

**Model Answer:**

Both preserve externally visible behavior but improve internal quality.

**Refactoring:** Method/class-level improvements. Small scope. Extract Method, Rename Variable, Move Method.

**Re-Architecting:** System-level improvements. Large scope. Split monolith into modules/services, change architecture from file-based to database-driven.

**Scale:** Refactoring is incremental; re-architecting is systemic.

---

### **Q2: Applying Type (4 marks)**

> **Q:** "When a legacy system is being migrated to a new database, what synchronization approach would you recommend for a fragile legacy system written in COBOL? Why?"

**Model Answer:**

**Recommendation:** Approach 4 — Polling Tool (Near Real-Time Synchronization)

**Why:**
1. **Avoids modifying legacy code:** COBOL is fragile. Changing 20-year-old COBOL code is risky. Polling approach doesn't require code changes.

2. **No database triggers:** Old COBOL systems might not have trigger support. Polling is external, independent of legacy DB.

3. **Decoupled:** Polling tool failure doesn't affect legacy system. Legacy system continues running normally.

4. **Flexible timing:** Control sync frequency (every 1 second, every 10 seconds, etc.) based on consistency requirements.

**How it works:**
- Build external polling tool that queries legacy database every 1 second for changes (using timestamp columns or change tracking)
- Detect new/modified records since last poll
- Replicate changes to new database
- Legacy system completely unaware anything is happening

**Trade-off:** Near real-time (1-2 second delay) rather than instant, but for legacy system migration this is acceptable.

---

*End of File 10*
