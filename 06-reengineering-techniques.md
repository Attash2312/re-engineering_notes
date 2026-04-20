# 06 Re-Engineering Techniques and Transformation Approaches

> **Learning Outcomes:** Choose appropriate re-engineering transformation strategy (Big Bang vs Incremental vs Evolutionary), understand five-phase re-engineering process, identify feasibility criteria, and apply transformation strategies to legacy systems.

---

## Re-Engineering Objectives

Before starting re-engineering, clarify WHAT the re-engineering should achieve. Four main objectives:

### **1. Improve Quality**
System quality degrades over time (Lehman's Law 7). Low quality due to multiple unmanaged modifications. Objective: Apply quality improvement practices, design patterns, OO technology to achieve higher maintainability.

**Metrics:** Reduce code complexity, improve code readability, increase test coverage, reduce defect density.

---

### **2. Improve Reliability**
Reliability decreases with each unmanaged change. Accumulated bug fixes and patches introduce new bugs. Objective: Redesign with appropriate error handling, transaction support, recovery mechanisms.

**Result:** System is more stable; fewer crashes; better recovery from failures.

---

### **3. Improve Maintainability**
System becomes harder to maintain as complexity increases (Lehman's Law 2). Objective: Redesign with functional modules with clear boundaries, explicit interfaces, reducedcoupling.

**Metrics:** Reduced effort to add new features, reduced time to fix bugs, reduced risk of regression when changing code.

---

### **4. Preparation for Functional Enhancement**
System should be restructured to facilitate future enhancements. If system design prevents adding new features easily, restructure the design to enable future growth.

**Result:** New features can be added faster, with lower risk.

---

## Migration: Moving to New Platform or Language

**Migration** is re-engineering focused on moving existing software to a newer platform or language while retaining all functionality.

**Why migration is needed:**
- Hardware platform becomes obsolete
- Programming language goes out of support
- OS updates break compatibility
- Organizational policy shift (e.g., "migrate all Java systems to cloud")

**Challenges of migration:**
- Must understand existing system completely
- Must preserve ALL functionality (even undocumented features)
- May require extensive rewriting of platform-specific code
- Data migration can be most time-consuming part

**Example:** Migration of COBOL system running on mainframe to Java system running on Linux servers. Every program, every file operation, every database access must be ported or abstracted.

---

## Three System Transformation Approaches

When starting re-engineering, choose ONE of three approaches: **Big Bang, Incremental, or Evolutionary**. Each has different cost, risk, and benefit profile.

### **APPROACH 1: Big Bang Transformation**

**Concept:** Replace entire system at once. Old system is completely replaced by new system in a single transition.

**When used:** 
- Immediate problem that needs solving (e.g., system must move from mainframe to cloud immediately)
- System is fundamentally broken and needs complete overhaul
- Complete system replacement deadline imposed by business

**Process:**
1. Analyze entire legacy system
2. Build entire new system in parallel with old system
3. On cutover day, stop using old system; start using new system
4. Old system is retired

```mermaid
graph LR
    T1["Time T1<br/>Release Day 1"]  
    T2["Time T2<br/>Day 2"]
    T3["Time T3<br/>Day 3+"]
    
    T1 --> LEGACY1["Legacy System<br/>Running"]
    T1 --> NEW1["New System<br/>Being built<br/>Hidden from users"]
    
    T2 --> LEGACY2["Old System<br/>Stopped ❌"]
    T2 --> NEW2["New System<br/>Activated ✓<br/>Cutover!"]
    
    T3 --> NEW3["New System<br/>Running<br/>Old system<br/>decommissioned"]
    
    style LEGACY1 fill:#ffcccc,stroke:#c62828,color:#1a1a1a
    style NEW1 fill:#e3f2fd,stroke:#1976d2,color:#1a1a1a
    style LEGACY2 fill:#ffcccc,stroke:#c62828,color:#1a1a1a
    style NEW2 fill:#c8e6c9,stroke:#388e3c,color:#1a1a1a
    style NEW3 fill:#c8e6c9,stroke:#388e3c,color:#1a1a1a
```

**Advantages:**
- ✓ System brought to new environment all at once
- ✓ No need to interface old and new system
- ✓ No need to synchronize data between systems
- ✓ Clear cutover point; old system support stops immediately

**Disadvantages:**
- ✗ **High risk** — if new system has bugs on day 1, entire business is impacted
- ✗ **Monolithic result** — replacing monolith with similar monolith doesn't fix underlying problems
- ✗ Lengthy parallel running period (old system must run in parallel while new built, consuming resources)
- ✗ Testing cannot be complete before cutover (users will find bugs after go-live)
- ✗ Requires temporary coexistence of both systems, consuming IT resources
- ✗ Data cutover is all-or-nothing; risky for large datasets

**Risk Profile:** Highest risk. Single point of failure. If cutover fails, severe impact.

---

### **APPROACH 2: Incremental Transformation**

**Concept:** System sections re-engineered and added incrementally as new versions needed. Project broken into sections based on existing system structure.

**When used:**
- Large system where complete rewrite is impractical
- System has modular structure already obvious
- Want to deliver usable product incrementally
- Can change old system in parallel during development

**Process:**
1. Analyze existing system structure (identify modules, subsystems)
2. Prioritize sections (which are most important to replace first?)
3. For one section: reverse engineer, re-engineer, forward engineer, test, deploy
4. Move to next section
5. Repeat until entire system is transformed

```mermaid
graph TB
    V1["Version 1<br/>Section A re-engineered<br/>Section B-Z on old system"]
    V2["Version 2<br/>Sections A+B re-engineered<br/>Section C-Z on old system"]
    V3["Version 3<br/>Sections A+B+C re-engineered<br/>Section D-Z on old system"]
    VN["Version N<br/>Entire system<br/>re-engineered"]
    
    V1 --> V2 --> V3 --> VN
    
    style V1 fill:#fff3e0,stroke:#e65100,color:#1a1a1a
    style V2 fill:#fff3e0,stroke:#e65100,color:#1a1a1a
    style V3 fill:#fff3e0,stroke:#e65100,color:#1a1a1a
    style VN fill:#c8e6c9,stroke:#388e3c,color:#1a1a1a
```

**Advantages:**
- ✓ Components produced faster; quicker to see results
- ✓ Errors easier to trace (changed one section at a time)
- ✓ Customer sees concrete progress (new version each sprint/month)
- ✓ Can adjust scope as you learn from early sections
- ✓ Easier to change old system as requirements evolve
- ✓ Risk distributed across multiple releases (failure in one release doesn't kill entire project)

**Disadvantages:**
- ✗ Longer overall project duration (multiple versions released, integration time)
- ✗ Multiple interim versions must be tested and maintained
- ✗ Integration of new and old sections can be complex
- ✗ Cannot change overall system structure (limited by existing modular boundaries)
- ✗ Dependencies between sections can be problematic
- ✗ Data migration happens piecemeal (may require conversion tools)

**Risk Profile:** Moderate risk. Distributed over multiple releases. Easier to recover from individual failures.

---

### **APPROACH 3: Evolutionary Transformation**

**Concept:** Sections chosen based on **FUNCTIONALITY** not based on existing system structure. Components refactored into new components around functional boundaries.

**When used:**
- Converting from procedural to object-oriented design
- System has tangled structure; existing modules don't correspond to functional boundaries
- Want to achieve best possible re-engineered architecture (not constrained by existing structure)

**Process:**
1. Analyze existing system to understand FUNCTIONALITY (not structure)
2. Identify similar functions scattered throughout codebase
3. Group functions by what they do (not where they physically exist)
4. Re-engineer these functional groups into new components
5. May require extensive redesign; system parts reordered/consolidated

```mermaid
graph TB
    OLD["Legacy System<br/>Program A (1000 LOC)<br/>Program B (2000 LOC)<br/>Program C (1500 LOC)<br/>Program D (800 LOC)<br/>(Procedural, tangled)"]
    
    ANALYSIS["Functional Analysis<br/>Payroll functions scattered across A,B,C<br/>Reporting functions scattered across B,D<br/>Validation scattered across A,C,D"]
    
    NEW["Re-engineered System<br/>PayrollService class<br/>ReportingService class<br/>ValidationService class<br/>(OO, modular)"]
    
    OLD --> ANALYSIS --> NEW
    
    style OLD fill:#ffebee,stroke:#c62828,color:#1a1a1a
    style ANALYSIS fill:#fff3e0,stroke:#e65100,color:#1a1a1a
    style NEW fill:#e8f5e9,stroke:#388e3c,color:#1a1a1a
```

**Advantages:**
- ✓ Results in truly modular design (not limited by existing structure)
- ✓ Similar functions consolidated (eliminate duplication)
- ✓ Works well when converting to OO technology
- ✓ Final system structure is clean and modern

**Disadvantages:**
- ✗ **Most complex approach** — must identify similar functions throughout system
- ✗ Longer, more intellectually demanding analysis phase
- ✗ Requires deep understanding of system (not just structure, but functionality)
- ✗ Can't verify correctness until refactoring is complete
- ✗ Hard to release incrementally (can't release parts of a redesigned module)
- ✗ Riskier if analysis of functionality is wrong

**Risk Profile:** High risk during analysis/design, but if done well, lowest risk during implementation.

---

## Comparison of Three Approaches

| Aspect | Big Bang | Incremental | Evolutionary |
|--------|----------|-------------|--------------|
| **Transformation Method** | Complete replacement | Partial, phased | Continuous improvement by function |
| **Scope** | Entire system at once | Sections based on structure | Functions grouped by business logic |
| **Risk Level** | Highest | Moderate | Moderate-High |
| **Timeline** | Long single project | Multiple interim releases | Iterative, ongoing |
| **System Downtime** | Required (cutover day) | Minimal (new version releases) | None (gradual transition) |
| **Complexity Management** | Simple (single transition) | Medium (multiple integrations) | High (mixed old/new for long time) |
| **Data Migration** | All-at-once, risky | Piecemeal, can be incremental | Gradual, can use sync tools |
| **Structure Constraints** | None (clean break) | Limited by existing structure | Structured by functionality |
| **Best For** | Obsolete/unstable systems, urgent deadlines | Large modular systems, visible progress needed | Systems needing best architecture, OO conversion |
| **When Old/New Coexist** | Short period | Long period | Longest period |

> 💡 **Key Point:** Choice of approach affects entire project. Big Bang is risky but fast. Incremental is safer but longer. Evolutionary produces best result but is most complex.

---

## Five Phases of Re-Engineering Process

All re-engineering projects (regardless of approach) follow five phases:

### **Phase 1: RE-ENGINEERING TEAM FORMATION**

**Who is involved?**
- Project manager (leads effort from start to conclusion)
- Senior architects (define goals, strategies, plan)
- Technical team (implements changes)
- QA team (validates changes)
- Business analysts (represent user needs)

**What this phase does:**
- Establish clear goals (what should re-engineering achieve?)
- Define strategy (Big Bang? Incremental? Evolutionary?)
- Create action plan (detailed steps)
- Identify tools needed (analysis tools, refactoring tools, testing tools)
- Purchase/install tools; train team on tools
- Internal marketing (convince organization why re-engineering is needed)
- Resolve rejection of new concepts (some stakeholders resist change)
- Continue research (stay current on evolving re-engineering practices)

**Output:** Team structure, project plan, tool list, goal document.

**Duration:** 1-4 weeks.

---

### **Phase 2: PROJECT FEASIBILITY ANALYSIS**

**What this phase does:**
- Evaluate organizational needs (does re-engineering align with business strategy?)
- Analyze ROI (will it pay for itself? How long will it take?)
- Identify risks (what could go wrong?)
- Estimate effort and cost (how long? how expensive?)
- Establish measurable expectations (what concrete metrics show success?)

**Example expectations:**
- 30% reduction in maintenance costs
- 50% reduction in defect density
- Performance improvement to < 2 second response time
- Ability to deploy new features within 2 weeks (currently takes 2 months)

**Input:** Legacy system analysis, business requirements, cost estimates.

**Output:** Feasibility report with recommendations (go/no-go decision).

**Duration:** 2-8 weeks.

---

### **Phase 3: ANALYSIS AND PLANNING**

**Three key steps:**

#### **Step 3a: Analyze Existing Legacy System**
- Locate all source code (sometimes spread across multiple places!)
- Locate all documentation (often scattered and incomplete)
- Specify current condition (what's the baseline?)
- Create architecture diagrams of existing system
- Identify components, interfaces, dependencies
- Document existing data structures and schemas

**Effort:** Intensive analysis, often takes 20-30% of project time.

#### **Step 3b: Specify Target System Characteristics**
- Define what MUST change (architecture, OS, language, design patterns)
- Define what SHOULD change (nice-to-haves)
- Define constraints (budget, timeline, staff availability)
- Design target architecture (what will new system look like?)
- Design target data model (if changing database)

**Example target:** Monolithic → Microservices architecture; MSSQL → PostgreSQL; Procedural → OO design.

#### **Step 3c: Create Standard Test/Validation Suite**
- Extract test cases that demonstrate existing system functionality
- Create acceptance criteria (how do we know the new system works?)
- Build regression test suite (use to validate that new system preserves all old functionality)

**Critical:** Test suite created here is used throughout project to validate every phase.

**Output:** Analysis document, target architecture design, test plan.

**Duration:** 4-12 weeks.

---

### **Phase 4: RE-ENGINEERING IMPLEMENTATION**

**What this phase does:**
- Actual reverse and forward engineering work
- Use tools to:
  - Extract structure from existing code
  - Visualize architecture
  - Identify refactoring opportunities
  - Automatically perform safe refactorings where possible

**Key principle:** NO new functionality should be added during this phase. This is pure restructuring.

**Process:**
1. **Reverse engineering:** Use tools to extract design from code
2. **Alteration:** Decide what to change in the design
3. **Forward engineering:** Implement the new design in code

**Quality assurance:**
- Code reviews (pair programming)
- Static analysis (complexity, style checking)
- Unit testing (test each module individually)
- Regression testing (ensure existing functionality preserved)

**Configuration management:**
- Track all changes (version control)
- Maintain baseline of what's been tested
- Ability to roll back if needed

**Output:** Re-engineered source code, updated design documentation, test results.

**Duration:** 20-50% of total project time (longest phase).

---

### **Phase 5: TESTING AND TRANSITION**

**What this phase does:**
- Comprehensive testing (not just unit testing)
- Validation that new system equals old system in functionality

**Testing activities:**
- **Integration testing:** Verify that re-engineered modules integrate correctly
- **Regression testing:** Run full regression test suite against both legacy and new system
- **System testing:** Test entire system end-to-end
- **Performance testing:** Verify new system meets performance requirements
- **User acceptance testing:** Users validate that system works

**Transition activities:**
- Create deployment plan
- Prepare databases for migration
- Train IT support
- Train users (if interface changed)
- Create rollback plan (in case new system has critical bugs)

**Documentation:**
- Update system documentation to apply to new system
- Create migration guide
- Update user manuals/help system if interface changed

**Output:** Test results, deployment logs, updated documentation, lessons learned report.

**Duration:** 10-15% of total project time.

---

### **Five Phases Flow Diagram**

```mermaid
graph TD
    P1["PHASE 1: Re-Engineering Team Formation<br/>Form team, establish goals, select strategy<br/>Duration: 1-4 weeks"]
    
    P2["PHASE 2: Project Feasibility Analysis<br/>Evaluate ROI, establish measurable expectations<br/>Duration: 2-8 weeks"]
    
    P3["PHASE 3: Analysis and Planning<br/>Analyze legacy system, specify target<br/>Create test/validation suite<br/>Duration: 4-12 weeks"]
    
    P4["PHASE 4: Re-Engineering Implementation<br/>Reverse, alter, forward engineer<br/>Duration: 20-50% of total project time<br/>(Longest phase)"]
    
    P5["PHASE 5: Testing and Transition<br/>Comprehensive testing, user validation<br/>Deploy to production<br/>Duration: 10-15% of total project time"]
    
    DELIVER["✓ Deliver Re-Engineered System"]
    
    P1 --> P2 --> P3 --> P4 --> P5 --> DELIVER
    
    style P1 fill:#e3f2fd,stroke:#1976d2,color:#1a1a1a
    style P2 fill:#f3e5f5,stroke:#7b1fa2,color:#1a1a1a
    style P3 fill:#fce4ec,stroke:#c2185b,color:#1a1a1a
    style P4 fill:#fff3e0,stroke:#e65100,color:#1a1a1a
    style P5 fill:#f1f8e9,stroke:#558b2f,color:#1a1a1a
    style DELIVER fill:#c8e6c9,stroke:#388e3c,color:#1a1a1a
```

---

## Practice Questions

### **Q1: Understanding Type (2 marks)**

> **Q:** "List the five phases of re-engineering and briefly state what happens in each phase."

**Model Answer:**

1. **Phase 1 — Re-Engineering Team Formation:** Form project team, establish goals, select transformation approach (Big Bang/Incremental/Evolutionary), identify tools needed.

2. **Phase 2 — Project Feasibility Analysis:** Analyze ROI, estimate costs and effort, establish measurable success criteria.

3. **Phase 3 — Analysis and Planning:** Analyze existing legacy system, specify target system characteristics, create test suite to validate changes.

4. **Phase 4 — Re-Engineering Implementation:** Reverse engineer existing system to understand it, alter its structure, forward engineer new implementation. Longest phase (20-50% of project).

5. **Phase 5 — Testing and Transition:** Comprehensive testing of new system, user acceptance testing, deployment to production, update documentation.

---

### **Q2: Applying Type (4 marks)**

> **Q:** "A large e-commerce system needs to be re-engineered to support mobile apps. The system is currently a monolith with tightly coupled modules. Which transformation approach would you recommend: Big Bang, Incremental, or Evolutionary? Justify your answer."

**Model Answer:**

**Recommended:** Evolutionary transformation.

**Justification:**

1. **Supports OO redesign:** Evolutionary approach groups functions by business logic, resulting in service-oriented architecture (paymentService, inventoryService, shippingService). Mobile apps need clean APIs; Evolutionary approach achieves this best.

2. **Existing structure doesn't map to functionality:** Modules are tightly coupled, not functional units. Incremental approach (based on existing structure) would preserve poor separation of concerns. Evolutionary approach breaks these bonds by grouping functions.

3. **Right complexity level:** Incremental is simpler but results in monolith-like structure. Big Bang is too risky (all-or-nothing). Evolutionary requires deep analysis but results in cleanest architecture.

4. **Timeline acceptable:** System needs mobile support, but not emergency. Evolutionary approach takes longer than Big Bang, but results justify timeline.

---

### **Q3: Applying Type (2 marks)**

> **Q:** "What is the primary difference between Incremental and Evolutionary transformation approaches?"

**Model Answer:**

**Incremental:** Sections chosen based on **existing system structure**. Project broken into modules as they physically exist. Less analysis-heavy.

**Evolutionary:** Sections chosen based on **functionality**. Similar functions scattered across system are grouped together and re-engineered as functional units. Requires deeper analysis.

**Example:** Legacy system has Program A, B, C. Incremental approach: re-engineer Program A completely, then B, then C. Evolutionary approach: identify all payroll functions (scattered across A,B,C), all reporting functions (scattered across B,C), and re-engineer them separately.

---

*End of File 06*
