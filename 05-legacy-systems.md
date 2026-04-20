# 05 Legacy Systems

> **Learning Outcomes:** Define legacy systems, understand their structure (6 components), assess legacy systems using quality and business value matrices, identify strategic options, and evaluate when to keep, reengineer, or replace a legacy system.

---

## Definitions of Legacy Systems

You must know these definitions for the exam:

### **Bennett (late 1990s)**
"Large software systems that we don't know how to cope with but that are vital to our organization"

### **Brodie and Stonebraker (1995)**
"Any information system that significantly resists modification and evolution to meet new and constantly changing business requirements"

### **General Definition**
A large software system, usually built many years ago, that:
- Is still in use (often business-critical)
- Resists modification and evolution
- Has accumulated many changes over its lifetime
- Often has poor documentation
- May be built in obsolete technology
- Is expensive to maintain

> ⚠️ **Exam Trap:** Legacy systems are not "ancient" or "broken." They're often business-critical and working perfectly. The "problem" is that change is expensive and risky, not that they're non-functional.

---

## Why Replacing Legacy Systems is Risky

Many organizations try to replace legacy systems. Most fail. Here's why:

### **Risk 1: Incomplete Specification**
The existing system's behavior is documented (at best) in the code itself. Documentation is often out-of-date or missing. A replacement system must understand what the legacy system actually does, including undocumented quirks and workarounds that users depend on.

**Example:** Banking system has special handling for "zero-value transfers" (transfer $0 to trigger an account reconciliation). This behavior is not in any spec, but users depend on it. New system must replicate it or broke user workflows.

### **Risk 2: Business Process Change Costs**
An organization's business processes are built around the legacy system's behavior. Replacing the system means changing business processes, training users, updating procedures. This is expensive and disruptive.

**Example:** Hospital billing system defines "admission date" as the date the bed is assigned, not the date the patient arrives. 20-year-old hospital processes depend on this. New system must replicate this definition or break existing workflows.

### **Risk 3: Embedded Business Rules**
Important business rules are embedded in the code rather than documented. These rules are critical to business logic but not obvious in system specification.

**Example:** Insurance claim system has rules: "Claims over $10,000 require supervisor approval. BUT boss's expense policy says supervisors ARE the rule, so any claim IS approved if boss reviews it." This logic is embedded in code, not documented. New system might implement a simpler rule-based engine that breaks this.

### **Risk 4: Delivery and Cost Problems**
Development from scratch is risky. New systems are often delivered late, cost more than estimated, and don't function properly. All while old system is still running (parallel costs).

**Example:** Large government replacement project budgets $50M for 3 years. Actual cost becomes $80M and takes 5 years. Existing system must be maintained the whole time, so costs are $50M + $80M = $130M, not the planned $50M.

---

## What Makes Legacy System Changes Expensive

### **Large Size and Complexity**
Legacy systems are typically large (100K-10M lines of code), built by many teams over decades, without consistent coding style or architecture. Finding relevant code takes time.

### **Staff Skill Shortage**
The system might be written in an obsolete language (COBOL, FoxPro, Fortran). Few developers know these languages anymore. The few who do are expensive. Junior developers get lost trying to understand old code.

### **Documentation Deficit**
The only documentation may be the code itself. Comments may be wrong or outdated. Original designers have retired. Documentation effort is high.

### **Data Complexity**
Data structures are difficult to understand and manipulate. Data might be redundant (same data in multiple places), obsolete (fields no longer used but not removed), or inconsistent (same data different format in different systems).

---

## Legacy System Structure: Six Components

A legacy system is MORE than just software code. It's an integrated ecosystem of six components:

### **The Six Components of a Legacy System**

```mermaid
graph TB
    subgraph LS["LEGACY SYSTEM (Integrated Ecosystem)"]
        HW["1. System Hardware<br/>Physical machines<br/>Servers, storage,<br/>network equipment"]
        
        SS["2. Support Software<br/>Operating System<br/>Middleware<br/>Runtime environment<br/>Compiler/interpreter"]
        
        AS["3. Application Software<br/>The actual programs<br/>Business logic<br/>Accumulated code"]
        
        AD["4. Application Data<br/>Databases<br/>Data files<br/>Data redundancy<br/>Data organization"]
        
        BP["5. Business Processes<br/>Organizational procedures<br/>Workflows<br/>Rules for using system"]
        
        BR["6. Business Policies<br/>Organizational policies<br/>Rules embedded in code<br/>Undocumented constraints"]
    end
    
    HW -->|runs| SS
    SS -->|runs| AS
    AS -->|uses| AD
    BP -->|depends on| AS
    BR -->|embedded in| AS
    BR -->|constrains| BP
    
    style HW fill:#e3f2fd,stroke:#1976d2,color:#1a1a1a
    style SS fill:#f3e5f5,stroke:#7b1fa2,color:#1a1a1a
    style AS fill:#fce4ec,stroke:#c2185b,color:#1a1a1a
    style AD fill:#f1f8e9,stroke:#558b2f,color:#1a1a1a
    style BP fill:#fff3e0,stroke:#e65100,color:#1a1a1a
    style BR fill:#ffe0b2,stroke:#e65100,color:#1a1a1a
    style LS fill:#f5f5f5,stroke:#999,color:#1a1a1a
```

#### **Component 1: System Hardware**
Physical machines the system runs on. Often old, difficult to replace, expensive to maintain (spare parts hard to find).

**Challenge:** Hardware reaches end-of-life. Support discontinues. Vendors stop making replacement parts. Must either maintain old hardware or port to new hardware.

#### **Component 2: Support Software**
Operating system, middleware, runtime environment, compiler that supports the application software.

**Challenge:** System might require old OS (Windows XP, AIX 6.1) that's no longer supported. Or old database version (Oracle 8i) that's incompatible with modern tools.

#### **Component 3: Application Software**
The actual legacycode itself — the application programs that implement business logic. This is what people think of as "the system."

**Challenge:** Large codebase, poor documentation, written in obsolete style or language, maybe undocumented changes, inconsistent code quality.

#### **Component 4: Application Data**
The database or files containing system data. Often poorly organized, with redundancy, obsolete fields, inconsistent formats.

**Challenge:** Data models reflect decades of patches and workarounds. Schema changes are risky (might break old applications that share the database). Data is often the hardest part to migrate.

#### **Component 5: Business Processes**
How the organization uses the system. Workflows, user procedures, interdependencies between departments.

**Challenge:** Users have adapted to system's behavior. Change system → must change user workflows → training required → disruption → resistance.

#### **Component 6: Business Policies and Rules**
Organizational policies and business rules, often undocumented and embedded in code.

**Example:** "System auto-denies claims over $50K and requires manual review by department head" — this rule is in code, not documented, enforced by software not by policy document.

**Challenge:** When replacing system, these rules must be explicitly extracted and documented, then implemented in new system. Many replacement projects fail because these implicit rules were missed.

> 💡 **Key Point:** You can't replace just the code. You must consider all six components. Ignoring business processes, policies, and data will doom a replacement project.

---

## Legacy System Structure Types

Not all legacy systems are structured the same way. Understand the different patterns:

### **Ideal Model: Three-Tier Architecture**
```
┌─────────────────────┐
│   User Interface    │    What users see
└─────────────────────┘
            ↓
┌─────────────────────┐
│   Business Logic    │    What system does
│   (Services)        │
└─────────────────────┘
            ↓
┌─────────────────────┐
│   Database          │    How data is stored
└─────────────────────┘
```

Layers are cleanly separated. Change to UI doesn't affect logic. Change to logic doesn't affect data schema. Easy to maintain.

### **Real Legacy System: Tangled and Coupled**

True legacy systems are messier. Multiple programs access files directly. Tight coupling means changing one component affects many others.

### **File-Based Legacy System**

```mermaid
graph TB
    subgraph PROGS["Programs"]
        P1["Program 1<br/>Payroll"]
        P2["Program 2<br/>Accounting"]
        P3["Program 3<br/>Reports"]
        P4["Program 4<br/>Updates"]
        P5["Program 5<br/>Validation"]
        P6["Program 6<br/>Reconciliation"]
        P7["Program 7<br/>Archive"]
    end
    
    subgraph FILES["Data Files"]
        F1["Employee<br/>File"]
        F2["Salary<br/>File"]
        F3["Tax<br/>File"]
        F4["Deduction<br/>File"]
        F5["GL<br/>File"]
        F6["History<br/>File"]
    end
    
    P1 -->|reads/writes| F1
    P1 -->|reads/writes| F2
    P2 -->|reads/writes| F3
    P2 -->|reads/writes| F4
    P2 -->|reads/writes| F5
    P3 -->|reads| F1
    P3 -->|reads| F5
    P4 -->|writes| F6
    P5 -->|reads| F1
    P6 -->|reads| F2
    P6 -->|reads| F3
    P7 -->|reads/writes| F6
    
    style PROGS fill:#e3f2fd,stroke:#1976d2,color:#1a1a1a
    style FILES fill:#fce4ec,stroke:#c2185b,color:#1a1a1a
```

**Problems:**
- Many programs sharing files directly
- No encapsulation (any program can modify any file)
- No data integrity guarantees (concurrent writes can corrupt data)
- Adding new field to file requires updating all programs that use it
- Tight coupling means any change affects many programs

**Maintenance nightmare:** Add a field to Employee File → find all programs that read it → update each one → test them all → update file creation scripts → update backup procedures → …

---

### **Database-Centered Legacy System**

Programs access data through DBMS, not directly accessing files.

**Advantages:**
- Logical and physical data models separated (can reorganize files without changing programs)
- Reduced redundancy (DBMS enforces constraints)
- Better data integrity
- Queries are standardized

**Issues:**
- DBMS might be obsolete (Oracle 8i not compatible with modern tools)
- DBMS proprietary features make migration hard (Oracle SQL != PostgreSQL SQL)
- Programs may have embedded SQL using old syntax

---

## Legacy System Design Patterns

### **Function-Oriented, Not Object-Oriented**

Old systems (built in 1980s-1990s) predate OO technology. Design patterns reflect procedural/functional approach:
- Programs are procedures/functions, not classes
- Data is in files, separate from code
- No encapsulation

### **Batch Processing Systems**

System processes data in batches, not responding to real-time user requests.

**Example:** Payroll system:
- Input: CSV file with hours worked each day
- Process: Calculate pay, deductions, taxes (all at once, overnight)
- Output: Employee pay stubs, accounting reports

**IPO Model:** Input → Process → Output

```mermaid
graph LR
    A["Input<br/>Batch data file<br/>Hours worked"] --> 
    B["Process<br/>Payroll calculation<br/>Tax calculation"] --> 
    C["Output<br/>Pay stubs<br/>GL accounts"]
    
    style A fill:#e3f2fd,stroke:#1976d2,color:#1a1a1a
    style B fill:#f3e5f5,stroke:#7b1fa2,color:#1a1a1a
    style C fill:#fce4ec,stroke:#c2185b,color:#1a1a1a
```

---

### **Transaction Processing Systems**

System responds to real-time user requests, updates database based on each transaction.

**Example:** Airline reservation system:
- Input: User request "Book flight 123 for John Doe"
- Process: Check seat availability, update database, confirm booking
- Output: Confirmation number, update to availability

System responds immediately to each request rather than waiting for batch.

---

## Legacy System Categories: The 2×2 Matrix

Use the quality vs business value matrix to decide what to do with a legacy system:

### **The Matrix**

```mermaid
graph TB
    subgraph PERFECT["Quality: HIGH ✓<br/>Business Value: HIGH ✓"]
        QV1["KEEP & MAINTAIN<br/>(Normal maintenance)<br/><br/>System is well-built<br/>and business-critical<br/>No transformation needed<br/>Just keep it running"]
    end
    
    subgraph WASTE["Quality: LOW ✗<br/>Business Value: LOW ✗"]
        QV2["SCRAP COMPLETELY<br/><br/>System is poorly built<br/>and not important<br/>No business case for<br/>investing in it<br/>Retire or replace"]
    end
    
    subgraph CRITICAL["Quality: LOW ✗<br/>Business Value: HIGH ✓"]
        QV3["RE-ENGINEER OR REPLACE<br/>(Expensive but necessary)<br/><br/>System is critical but<br/>maintenance is expensive<br/>High cost to keep,<br/>high cost to replace<br/>Choose carefully"]
    end
    
    subgraph STABLE["Quality: HIGH ✓<br/>Business Value: LOW ✗"]
        QV4["MAINTAIN CAREFULLY<br/>(Not urgent)<br/><br/>System works well but<br/>not critical to business<br/>Cost goes up over time<br/>But okay to keep while<br/>replacement is in progress"]
    end
    
    style QV1 fill:#c8e6c9,stroke:#388e3c,color:#1a1a1a
    style QV2 fill:#ffcccc,stroke:#c62828,color:#1a1a1a
    style QV3 fill:#ffe0b2,stroke:#e65100,color:#1a1a1a
    style QV4 fill:#bbdefb,stroke:#1976d2,color:#1a1a1a
    style PERFECT fill:#f0f0f0,stroke:#999,color:#1a1a1a
    style WASTE fill:#f0f0f0,stroke:#999,color:#1a1a1a
    style CRITICAL fill:#f0f0f0,stroke:#999,color:#1a1a1a
    style STABLE fill:#f0f0f0,stroke:#999,color:#1a1a1a
```

---

## Strategic Approaches for Legacy Systems: Six Options

When a legacy system must change, you have six strategic options:

### **1. Freeze**
Stop all new development. No changes allowed. System continues to run as-is.

**When appropriate:** System is truly obsolete, but no replacement is in place yet. Users are switching to new system gradually, so old system must continue working for a while.

**Cost:** Very low (minimal maintenance only)

**Consequence:** System becomes increasingly obsolete; cannot adapt to changes.

---

### **2. Outsource**
Hand the system to a specialist maintenance organization. They take responsibility for fixing bugs, adapting to environment, keeping it running.

**When appropriate:** You don't have expertise to maintain the system, but system is still valuable.

**Cost:** Moderate (paying external vendor, but shifting burden off your team)

**Risk:** Vendor might go out of business or abandon service.

---

### **3. Carry On Maintenance**
Continue normal maintenance. Fix bugs, adapt to new environments, add small features. Accept that maintenance costs are high and will increase.

**When appropriate:** System is still valuable, you have staff who understand it, costs are manageable (for now).

**Cost:** High and increasing. At some point, becomes unaffordable.

**Reality:** Many organizations choose this option, intending to replace the system later, but "later" never comes.

---

### **4. Discard and Redevelop**
Throw away the legacy system completely. Build a brand-new system from scratch.

**When appropriate:** Legacy system is fundamentally broken, or business requirements are so different that reusing code doesn't help.

**Cost:** Very high (full development cost for new system, plus parallel running costs)

**Risk:** Very high (all the risks of development from scratch).

**Reality:** Often disappoints. New system takes longer than estimated, costs more, and doesn't do what users expected. Meanwhile, old system still running consuming resources.

---

### **5. Wrap (Black-Box Modernization)**
Surround the legacy system with new software that hides its complexity. Users interact with a modern wrapper; wrapper communicates with legacy system.

**Example:** Old mainframe COBOL system still implements business logic, but new web interface wraps it. Users see modern web interface; system calls COBOL programs underneath.

**When appropriate:** Legacy business logic is correct but interface/accessibility is the problem.

**Cost:** Moderate (writing wrapper, not restructuring legacy system)

**Benefit:** Quick improvement in user experience without touching fragile legacy code.

**Limitation:** Doesn't fix the fragile legacy code; just hides it.

---

### **6. Migrate**
Move the legacy system to a new platform or technologies while retaining all functionality.

**Example:** Customer relationship management system migrates from on-premise server to cloud infrastructure. From MSSQL to PostgreSQL. From Windows to Linux.

**When appropriate:** System is well-designed but runs on obsolete technology. You can migrate without major rewrite.

**Cost:** Moderate-to-high (data migration is expensive, testing is extensive)

**Benefit:** System runs on modern platform, easier to find support, better security, new hardware capabilities.

---

### **Comparison Table of Six Options**

| Option | Cost | Risk | Timeline | Effort | When Used |
|--------|------|------|----------|--------|-----------|
| **Freeze** | Very Low | Low | Immediate | Minimal | Temporary buffer while replacing |
| **Outsource** | Moderate | Moderate | Ongoing | Shifts to vendor | No internal expertise |
| **Carry On** | High & Rising | Increases | Years | Increasing | Intended temporary, becomes permanent |
| **Discard/Redevelop** | Very High | Very High | 3+ years | Massive | Broken legacy system, different requirements |
| **Wrap** | Moderate | Low | Months | Medium | Interface is problem, logic is okay |
| **Migrate** | Moderate-High | Moderate | 1-2 years | High | Good code, obsolete platform |

---

## Legacy System Assessment

Deciding whether to keep, maintain, re-engineer, or replace requires systematic assessment from four perspectives:

### **Four Stakeholder Perspectives**

1. **End-Users:** Do you like using this system? Is it fast enough? Does it have the features you need?

2. **Customers:** From customer perspective, what's the quality and functionality of services provided?

3. **Business Managers:** Does this system support our business? Does it provide competitive advantage? What's the ROI?

4. **IT Managers:** Can we find vendors who support this technology? How expensive is it to operate? Are performance and availability acceptable?

All four perspectives must be considered. A system might be great for users but terrible from vendor support perspective.

---

## Environment Assessment Factors

Detailed factors to assess when evaluating a legacy system (support hardware, OS, middleware, etc.):

| Factor | Key Questions to Ask |
|--------|----------------------|
| **Supplier stability** | Is the hardware/OS supplier still in business? Financially stable? Will they continue to support this version? |
| **Failure rate** | How frequently does hardware fail? Does support software crash? Is reliability high or low? |
| **Age** | How old is the hardware/software? Economic benefits of modernizing? Spare parts still available? |
| **Performance** | Is performance adequate for users? Significant effect on productivity? Can be improved? |
| **Support requirements** | What local support is required? Can only specialists support this? High costs? |
| **Maintenance costs** | Are hardware maintenance contracts expensive? Are software license costs rising? Support lifecycle ending soon? |
| **Interoperability** | Can new systems/users interface with this? Isolated from rest of organization's IT? |

---

## Application Software Assessment Factors

Detailed factors to assess when evaluating the actual legacy application code:

| Factor | Key Questions to Ask |
|--------|----------------------|
| **Understandability** | How difficult is it to understand the source code? Complex control structures? Meaningful variable names? |
| **Documentation** | Is documentation complete, consistent, up-to-date? Can new developers understand what code does? |
| **Data models** | Is there an explicit data model? Is data duplicated across systems? Is data current and consistent? Redundant fields? |
| **Performance** | Is application performance adequate? User complaints about speed? Can be improved? |
| **Programming language** | Are modern compilers available? Language still used for new development industry-wide? Can hire developers? |
| **Configuration management** | Are all versions managed? Is there explicit description of component versions? Build reproducible? |
| **Test data** | Does test data exist? Are regression tests recorded? Can you reproduce user scenarios? |
| **Personnel skills** | Are developers available who know this technology? Only one person understands this code? Knowledge concentrated? |

---

## Working Effectively with Legacy Systems: Feathers' Principles

Michael Feathers, author of "Working Effectively with Legacy Code," proposes key principles:

1. **Focus beyond source code**
   - Solution isn't just refactoring code
   - Also fix documentation, toolchain, infrastructure, automation, team culture

2. **Information leaks away**
   - Without guards, knowledge disappears (people retire, documentation becomes stale)
   - Must actively preserve information

3. **Build from discardable components**
   - Design software from small components that can be discarded and rewritten
   - Don't build monoliths that can't be changed

4. **Automate everything**
   - Build, deploy, testing, environment setup must be automated
   - Reduces friction, reduces risk, enables changes

---

## Practice Questions

### **Q1: Understanding Type (3 marks)**

> **Q:** "A legacy system has six components. Name all six and briefly explain why each is part of the legacy system."

**Model Answer:**

1. **System Hardware:** Physical machines, servers, storage that system runs on. Legacy hardware reaches end-of-life; replacement required.

2. **Support Software:** OS, middleware, runtime, compiler. Must be compatible; old versions reach end-of-life.

3. **Application Software:** The actual program code. Contains business logic, may be in obsolete language, difficult to change.

4. **Application Data:** Databases, data files, data models. Often poorly organized, redundant, difficult to migrate.

5. **Business Processes:** How organization uses the system. Users have adapted to system behavior; changing system requires changing user workflows.

6. **Business Policies and Rules:** Organizational rules and policies embedded in code. Undocumented constraints that must be replicated in any new system.

---

### **Q2: Applying Type (4 marks)**

> **Q:** "A legacy insurance claim processing system has HIGH quality code (well-written, well-documented) but LOW business value (company is moving to a different business model where this system is no longer useful). Using the 2x2 matrix, recommend a strategy and justify it."

**Model Answer:**

**Matrix Position:** High quality, Low business value → Quadrant 4 (top-right)

**Recommended Strategy:** Maintain carefully, or freeze new development

**Justification:**
- System is well-built, so it's not expensive to maintain (unlike the catastrophic Low/Low quadrant)
- System is not critical (low business value), so maintaining it is not urgent
- Cost of maintaining goes up over time, but for a low-business-value system, that's acceptable
- Use this as a bridge while new system is being developed
- Eventually retire it once replacement is in place

**Alternative:** If company can freeze all new development on this system, freeze it. Stop all changes, minimal maintenance only, let it run until replacement is ready.

---

### **Q3: Understanding Type (2 marks)**

> **Q:** "Distinguish between file-based legacy systems and database-centered legacy systems. Give one advantage of each."

**Model Answer:**

**File-Based Legacy System:**
- Programs access files directly
- Each program can read and write any file
- No data encapsulation or integrity guarantees

Advantage: Simple [No! That's actually a disadvantage]

**Better answer:**

**Advantage of File-Based:** Doesn't depend on complex DBMS; can work with basic file operations; sometimes has better performance for simple sequential access.

**Database-Centered Legacy System:**
- Programs access data through DBMS (database management system)
- DBMS enforces integrity, handles concurrent access, provides query language
- Logical/physical data model separation

**Advantage:** Better data integrity, reduced redundancy, concurrent access control, standardized access through SQL.

---

*End of File 05*
