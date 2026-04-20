# 11 Past Paper Questions and Solutions

**Course:** CSE327 — Software Re-Engineering  
**Exam:** MIDTERM SP2025  
**Date:** 16-04-2025  
**Total Marks:** 25 | Time: 90 Minutes  
**Instructor:** Dr. Junaid Akram

---

## COMPLETE MIDTERM SP2025 PAPER WITH FULL MODEL ANSWERS

---

## Q1: Understanding — CLO-1 [5 marks]

### Part A: Legacy System Structure [2 marks]

> **Question:** "Elaborate on the legacy system structure and list its six components. Explain briefly why each component is important when considering system replacement or re-engineering."

---

### **MODEL ANSWER — Part A**

A legacy system is more than just software code. It's an integrated ecosystem of **six interconnected components**:

#### **Component 1: System Hardware**
The physical machines, servers, storage devices, and network equipment.

**Why important:** Hardware ages and becomes obsolete. End-of-life hardware has no vendor support, spare parts become unavailable, vendors discontinue updates. When replacing a system, you might need to port it to newer hardware, which is expensive and risky.

#### **Component 2: Support Software**
The operating system, middleware, database management system, runtime environment, compilers, interpreters.

**Why important:** Support software may be obsolete (Windows XP, Oracle 8i). Unsupported software has security vulnerabilities, performance issues, incompatibility with modern hardware. Migration requires updating or replacing support software.

#### **Component 3: Application Software**
The actual legacy program code — accumulated business logic from years of changes.

**Why important:** The code itself may be in obsolete languages (COBOL, FoxPro), poorly documented, tightly coupled, difficult to understand. Re-engineering must address code quality, pattern modernization, and structure improvement.

#### **Component 4: Application Data**
Databases, data files, data structures, accumulated data over years.

**Why important:** Data is often the hardest component to migrate. Data may be redundant (same data stored multiple places), inconsistent (different formats in different systems), obsolete (fields no longer used but not removed). Data migration is typically 30-50% of re-engineering effort.

#### **Component 5: Business Processes**
Organizational procedures, workflows, how users interact with the system.

**Why important:** Users have adapted their workflows to the legacy system's behavior. Replacing the system means changing business processes, which requires training, process reengineering, and change management. Without considering this, replacement fails.

#### **Component 6: Business Policies and Rules**
Organizational policies and business rules, often undocumented and embedded in the code.

**Why important:** Critical business rules live only in the code (not in documentation). Examples: "deny claims over $50K without approval," "apply 0.18 tax rate," "flag transactions over $10,000 for review." Missing these rules in a new system breaks business logic.

---

### **Part B: Case Study — Printed Circuit Board Program [3 marks]**

> **Scenario:** "A software company built a system for designing and simulating printed circuit boards. The system was originally designed and built by two senior architects who no longer work at the company. Maintenance tasks proved impossible for new programmers to understand or transfer to others. The system is still critical for business operations, but the inability to transfer knowledge to new staff is becoming a serious risk."

> **Question:** "Analyze this situation and recommend a suitable re-engineering approach (Big Bang, Incremental, or Evolutionary). Justify your recommendation and explain how your recommended approach would solve the knowledge transfer problem."

---

### **MODEL ANSWER — Part B**

#### **Analysis of the Situation**

The core problem is **not that the system is broken**, but that **knowledge is concentrated in the heads of the original developers**. The system functions correctly and is business-critical, but maintainability has become prohibitively risky due to:
- New staff cannot understand the system without original architects
- Knowledge has not been documented or transferred
- System structure is complex enough that source code alone doesn't explain design intent
- New programmers attempt fixes without full understanding, risking cascading failures

#### **Recommended Approach: EVOLUTIONARY RE-ENGINEERING**

#### **Why Evolutionary (Not Big Bang or Incremental)**

**Why NOT Big Bang:**
- System is functioning well. Big Bang approach is for systems that are broken or must migrate urgently. PCB system is not in crisis; just hard to maintain.
- Big Bang creates unnecessary risk. We'd build entire replacement system in parallel (expensive, lengthy).
- No architectural imperative to throw away working code.

**Why NOT Incremental:**
- Incremental approach would break system into sections based on existing structure (existing module boundaries).
- PCB system structure might not align with functional decomposition. Incremental approach would preserve structural issues.
- Problem is comprehension/knowledge transfer, not structural modularity. Breaking structure-based sections doesn't help understanding.

**Why YES Evolutionary:**
- Evolutionary approach identifies **functionality** (not structure) and re-engineers around functional units
- Forces deep analysis: "What does this code actually do?" → Extract functional capabilities
- Produces best possible design: PCB functionality organized around natural business concepts (schematic design, simulation, validation, rendering)
- Knowledge transfer happens naturally through refactoring process

#### **How Evolutionary Approach Solves Knowledge Transfer Problem**

**Phase 1: Functional Analysis**
- New team systematically reads code, documents what each part does
- Identify core functions: "These 500 lines handle schematic parsing," "These lines handle simulation," "These lines handle rendering"
- Document business logic and design intent
- **Result:** Understanding of what system does, even if original architects unavailable

**Phase 2: Functional Re-Organization**
- Consolidate similar functions scattered throughout codebase
- Create functional modules/classes: `SchematicParser`, `CircuitSimulator`, `DesignValidator`, `PCBRenderer`
- Apply OO design patterns to achieve clarity

**Phase 3: Knowledge Capture**
- During re-engineering, document design decisions, architectural choices, business rules
- New code is cleaner, easier to understand
- Comments explain *why*, not *what*
- **Result:** System now self-documenting; new programmers can learn from code

**Phase 4: Incremental Transfer**
- As modules are re-engineered, assign new programmers to maintain them
- Clear, modern code is much easier to learn than legacy code
- Senior architect can hand off responsibility module-by-module
- **Result:** Knowledge systematically transferred to new team

#### **Expected Outcomes**

1. **Knowledge transfer succeeds** — New programmers understand re-engineered system through clean code and documentation
2. **System remains in production** — Never need to stop using old system; can run old and new in parallel
3. **Risk is minimized** — Evolutionary approach distributes risk across multiple phases; no single catastrophic failure point
4. **System improves** — Not just transferring knowledge; actually improving the system's maintainability

#### **Timeline**
- Phase 1-2 (Analysis/Re-org): 3-6 months
- Phase 3-4 (Implementation/Transfer): 6-12 months
- Total: 9-18 months (vs 18-24 months for Big Bang or Incremental)

---

---

## Q2: Applying — CLO-2 [10 marks]

### **Scenario: Library Management System (LMS)**

A university library is struggling with a legacy Library Management System originally built in 2005. The system is a monolithic desktop application running on a local server. Current challenges:

- **All functionality tightly coupled:** Changes require modifying multiple parts of the system
- **Outdated technology:** Database is MSSQL 2005, UI is built with old Windows Forms, no web/mobile support
- **Hardcoded business rules:** Business rules like "late fees = $2/day", "max 5 books per checkout", "membership valid 1 year" are hardcoded throughout the application
- **Limited role support:** Only two user roles (Admin, User); cannot easily add specialized roles like Librarian, Student, Faculty
- **No reporting capability:** Custom business reports must be generated manually via SQL queries; cannot be accessed through UI
- **No integration ability:** Library system cannot share data with campus management system; no APIs

---

### **Part A: Architecture Redesign [5 marks]**

> **Question:** "Design a suitable software architecture for the re-engineered LMS that would address the above challenges. Draw/describe the architecture model. Justify why your recommended architecture is suitable and how it addresses each challenge listed above."

---

### **MODEL ANSWER — Part A**

#### **Recommended Architecture: Microservices-Based Architecture**

I recommend **Service-Oriented Architecture with Microservices** for the following reasons:

1. **Decoupling:** Microservices naturally separate concerns; changes to one service don't ripple through system
2. **Technology flexibility:** Each service can use different technology as appropriate
3. **Independent deployment:** Teams can deploy Library Service updates without coordinating with Report Service
4. **Role-based services:** Architecture naturally supports role-based services and capabilities
5. **Integration-friendly:** APIs make it easy for campus systems to integrate

---

#### **Proposed Microservices Architecture**

```mermaid
graph TB
    subgraph CLIENT["Client Layer"]
        WEB["Web Portal<br/>(React/Angular)"]
        MOBILE["Mobile App<br/>(React Native)"]
    end
    
    subgraph GATEWAY["Integration Layer"]
        APIGW["API Gateway<br/>(Authentication, Routing,<br/>Rate Limiting)"]
    end
    
    subgraph SERVICES["Microservices"]
        BOOK["📚 Catalog Service<br/>(Books, searches,<br/>availability)"]
        MEMBER["👥 Membership Service<br/>(Members, roles,<br/>registration)"]
        LOAN["📋 Circulation Service<br/>(Checkouts, returns,<br/>reservations)"]
        FINE["💰 Fines Service<br/>(Fees, payments,<br/>calculations)"]
        REPORT["📊 Report Service<br/>(Queries,<br/>analytics)"]
        NOTIFY["📧 Notification Service<br/>(Emails, SMS,<br/>reminders)"]
    end
    
    subgraph DATABASES["Data Layer"]
        DB1["Book<br/>Database"]
        DB2["Member<br/>Database"]
        DB3["Loan<br/>Database"]
        DB4["Fine<br/>Database"]
        DB5["Analytics<br/>Database"]
    end
    
    subgraph EXTERNAL["External Systems"]
        CAMPUS["Campus Management<br/>System"]
        EMAIL["Email Service"]
        SMS["SMS Gateway"]
    end
    
    WEB --> APIGW
    MOBILE --> APIGW
    
    APIGW --> BOOK
    APIGW --> MEMBER
    APIGW --> LOAN
    APIGW --> FINE
    APIGW --> REPORT
    APIGW --> NOTIFY
    
    BOOK --> DB1
    MEMBER --> DB2
    LOAN --> DB3
    FINE --> DB4
    REPORT --> DB5
    
    LOAN -.->|queries| BOOK
    FINE -.->|queries| LOAN
    NOTIFY -.->|queries| LOAN
    
    NOTIFY --> EMAIL
    NOTIFY --> SMS
    APIGW -.->|integration| CAMPUS
    
    style CLIENT fill:#e3f2fd,stroke:#1976d2,color:#1a1a1a
    style GATEWAY fill:#f3e5f5,stroke:#7b1fa2,color:#1a1a1a
    style SERVICES fill:#fce4ec,stroke:#c2185b,color:#1a1a1a
    style DATABASES fill:#f1f8e9,stroke:#558b2f,color:#1a1a1a
    style EXTERNAL fill:#fff3e0,stroke:#e65100,color:#1a1a1a
    style BOOK fill:#d3f9d8,stroke:#2b8a3e,color:#1a1a1a
    style MEMBER fill:#d3f9d8,stroke:#2b8a3e,color:#1a1a1a
    style LOAN fill:#d3f9d8,stroke:#2b8a3e,color:#1a1a1a
    style FINE fill:#d3f9d8,stroke:#2b8a3e,color:#1a1a1a
    style REPORT fill:#d3f9d8,stroke:#2b8a3e,color:#1a1a1a
    style NOTIFY fill:#d3f9d8,stroke:#2b8a3e,color:#1a1a1a
```

---

#### **How This Architecture Addresses Each Challenge**

| Challenge | Solution |
|-----------|----------|
| **Tight coupling** | Microservices are loosely coupled. Changes to Catalog Service don't affect Circulation Service. Each service owns its domain logic. |
| **Outdated technology** | Each service can use modern technology. Catalog Service uses PostgreSQL, Circulation uses MongoDB, etc. No forced use of old MSSQL 2005. |
| **Hardcoded business rules** | Business rules now in services. Fine rates, max books, membership validity defined in Fines Service, Circulation Service, Membership Service respectively. Easy to change without touching code (config files or rule engines). |
| **Limited roles** | Membership Service can define unlimited roles (Admin, Librarian, Student, Faculty, etc.). Role-based access control (RBAC) implemented at API Gateway. Easy to add new roles. |
| **No reporting** | Dedicated Report Service with own analytics database (populated from operational databases). Reports accessible through web UI/API. Real-time or scheduled reporting possible. |
| **No integration** | API Gateway and individual service APIs make integration easy. Campus system calls LMS APIs via HTTP REST. Data sharing via APIs, not direct database access. |

---

### **Part B: Database Migration Strategy [5 marks]**

> **Question:** "The legacy LMS system must continue operating during the migration period. Design a database migration strategy that minimizes disruption to the library's operations and avoids requiring extensive changes to the legacy system code (which is in an unmaintained language). Explain your chosen approach and why it's appropriate for this situation."

---

### **MODEL ANSWER — Part B**

#### **Situation Analysis**

- **Legacy system must continue running** — Library cannot afford downtime
- **Parallel running period** — Both old and new systems must exist simultaneously during migration
- **Code is fragile** — Legacy code in unmaintained language; modifying it is risky
- **Minimized legacy changes** — Cannot require extensive modifications to legacy system

#### **Recommended Strategy: Polling-Based Near Real-Time Synchronization (Approach 4)**

Why this approach? Because it avoids modifying fragile legacy code while keeping systems synchronized.

---

#### **How Polling Synchronization Works**

```mermaid
graph TB
    LEGACY["Legacy LMS<br/>(Still in production)<br/>Using old database"]
    
    POLL["Polling Tool<br/>(Runs every 1 second)<br/>Detects changes<br/>Replicates to new DB"]
    
    NEWDB["New Database<br/>(PostgreSQL,<br/>MongoDB,<br/>Modern tech)"]
    
    NEWAPP["New Microservices<br/>(Using new DB)"]
    
    LEGACY -->|queries/updates| LEGACY
    POLL -->|SELECT * WHERE<br/>timestamp > last_poll| LEGACY
    POLL -->|INSERT/UPDATE| NEWDB
    NEWAPP -->|reads/writes| NEWDB
    
    style LEGACY fill:#ffebee,stroke:#c62828,color:#ffffff
    style POLL fill:#fff3e0,stroke:#e65100,color:#1a1a1a
    style NEWDB fill:#e8f5e9,stroke:#388e3c,color:#1a1a1a
    style NEWAPP fill:#e3f2fd,stroke:#1976d2,color:#1a1a1a
```

---

#### **Implementation Steps**

**Step 1: Add Change Tracking to Legacy Database**
- Add `last_modified` timestamp columns to all legacy tables
- No code changes required in legacy application; just schema extension
- Timestamps automatically updated by database (via DEFAULT GETDATE() in MSSQL)

**Step 2: Build Polling Tool**
- Separate application (not part of legacy system)
- Runs every 1 second (configurable)
- Queries legacy database: "SELECT * FROM Books WHERE last_modified > @last_poll_time"
- Detects new/modified records since last poll
- Replicates changes to new database

**Step 3: Handle Initial Data Load**
- One-time bulk copy of all data from legacy to new database
- Run validation queries to ensure all data copied correctly
- Run matching queries: verify record counts, checksums

**Step 4: Dual Writing During Transition**
- As microservices are implemented, they write to new database
- Polling tool continues reading from legacy database
- Both systems stay synchronized through combination of:
  - Polling tool syncing legacy → new
  - New services writing directly to new database
  - API Gateway routing requests appropriately

**Step 5: Gradual Workload Migration**
- Phase 1: New Catalog Service reads library microservice APIs
- Phase 2: New Circulation Service handles checkout/returns
- Phase 3: Old application stops being used; rely entirely on new microservices
- Phase 4: Decommission legacy database and application

---

#### **Why This Approach is Ideal for LMS**

| Aspect | Benefit |
|--------|---------|
| **No legacy code changes** | Legacy system completely unaffected. Adding timestamp columns requires no application changes. |
| **Simple, decoupled** | Polling tool is separate from both legacy and new systems. Failure of tool doesn't crash any system. |
| **Handles continuous operation** | Library stays open during migration. Both systems running simultaneously. |
| **Flexible timing** | Control sync frequency (every 1 sec, 10 sec) based on consistency needs. No complex transaction synchronization. |
| **Zero data loss** | Polling approach captures all changes, prevents data from being lost if new system temporarily unavailable. |
| **Reversible** | If new system has problems, can revert to legacy system WITHOUT losing data (polling tool continues working). |
| **Low infrastructure cost** | No message queues, no triggers, no complex infrastructure needed. Just a polling tool and direct database copy. |

---

#### **Timeline Example**

- **Month 1:** Add timestamp columns to legacy DB, build polling tool, initial bulk copy
- **Month 2:** Deploy Catalog Service (reads via polling-synced data), polling tool validates synchronization
- **Month 3:** Deploy Circulation Service, route checkout/return traffic to new service
- **Month 4:** Membership Service deployed, all new data synced via polling tool
- **Month 5-6:** Remaining services deployed, gradually migrate users to new interface
- **Month 7:** Legacy system decommissioned, polling tool stopped

---

---

## Q3: Applying — CLO-3 [10 marks]

### **Code Refactoring Scenario**

> **Scenario:** "You are re-engineering a legacy order management system. During code review, you discover the following class handling order creation and invoice printing:"

```cpp
#include <iostream>
#include <string>
using namespace std;

class Order {
public:
    int quantity;
    float price;

    void printInvoice() {
        float tax = price * quantity * 0.18;
        float total = price * quantity + tax;
        
        cout << "===== INVOICE =====" << endl;
        cout << "Quantity: " << quantity << endl;
        cout << "Price per unit: " << price << endl;
        cout << "Tax (18%): " << tax << endl;
        cout << "Total: " << total << endl;
    }
};
```

---

### **Part A: Identify Code Smells [2 marks]**

> **Question:** "Identify at least TWO code smells in this Order class. Name each smell and explain why it is a problem."

---

### **MODEL ANSWER — Part A**

#### **Smell 1: Data Class** [PRIMARY]

**Definition:** Class exposes public fields with no encapsulation; lacks business logic.

**Why it's a problem:**
- Fields are public (`public int quantity; public float price;`)
- No getters/setters for controlled access
- No validation (negative quantity? zero price? system accepts anything)
- No business logic on the data (it's just a container)
- External code directly modifies internal state (brittle, hard to maintain)
- Violates encapsulation principle

**Impact:** If validation rules change (e.g., "quantity must be ≥ 1"), must search entire codebase for all places modifying quantity directly. Multiple places to fix = high maintenance risk.

---

#### **Smell 2: Long Method / Single Responsibility Violation** [SECONDARY]

**Definition:** `printInvoice()` method does multiple distinct jobs (calculation AND output).

**Why it's a problem:**
- Method mixes two concerns: calculating totals AND printing format
- Hard to test (must capture output to test; complex)
- Hard to reuse (if another method needs tax calculation, can't easily call it)
- If tax calculation logic changes, must modify printing method (shouldn't be related)
- Violates Single Responsibility Principle

**Impact:** Changes to tax calculation logic require touching printing code. Risk of breaking output format while changing calculation.

---

#### **Smell 3: Magic Number** [TERTIARY]

**Definition:** Hardcoded numeric value `0.18` (tax rate) appears directly in code.

**Why it's a problem:**
- Not clear what `0.18` means (is it 18%? 0.18x fee?)
- If tax rate changes (new regulation), must search code for all `0.18` values
- May appear in multiple places; easy to miss one; creates inconsistency
- Makes code self-documenting impossible
- Constants should be named and centralized

**Impact:** Tax rate changes from 18% to 20%? Must find every instance of 0.18 in the system.

---

### **Part B: Refactor the Code [6 marks]**

> **Question:** "Refactor the Order class to fix the identified smells. Show the complete refactored code with:"
> - "Proper encapsulation (private fields, getters/setters)"
> - "Separation of calculation and printing concerns"
> - "Named constants instead of magic numbers"
> - "Inline comments explaining the structure"
> - "Include a main() that demonstrates usage"

---

### **MODEL ANSWER — Part B**

```cpp
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

// ============================================================================
// Named constant for tax rate (replaces magic number 0.18)
// Easy to change globally if tax regulations change
// ============================================================================
const float TAX_RATE = 0.18f;

// ============================================================================
// REFACTORED Order Class
// Fixes:
// 1. Encapsulation: private fields with getters/setters
// 2. Separation of concerns: calculations separate from printing
// 3. Named constants: TAX_RATE instead of 0.18
// ============================================================================
class Order {
private:
    // Private fields - controlled access only through methods
    int quantity;
    float price;

public:
    // Constructor: Initialize order with validation
    Order(int qty, float prc) : quantity(qty), price(prc) {
        // Could add validation here: check qty > 0, price > 0
    }

    // ========================================================================
    // GETTER METHODS - Provide safe read access
    // ========================================================================
    int getQuantity() const {
        return quantity;
    }

    float getPrice() const {
        return price;
    }

    // ========================================================================
    // BUSINESS LOGIC METHODS - Separated from printing
    // Each method has single responsibility (calculation)
    // ========================================================================

    // Calculate subtotal: quantity × price
    // This calculation can be reused elsewhere without printing
    float calculateSubtotal() const {
        return price * quantity;
    }

    // Calculate tax based on subtotal and TAX_RATE constant
    // Single responsibility: tax calculation only
    float calculateTax() const {
        return calculateSubtotal() * TAX_RATE;
    }

    // Calculate total: subtotal + tax
    // Reusable calculation logic
    float calculateTotal() const {
        return calculateSubtotal() + calculateTax();
    }

    // ========================================================================
    // PRINTING METHOD - Now has single responsibility (output only)
    // All calculations delegated to calculation methods above
    // ========================================================================
    void printInvoice() const {
        // Fetch calculated values (don't recalculate here)
        float subtotal = calculateSubtotal();  // Reuse calculation logic
        float tax = calculateTax();
        float total = calculateTotal();

        // Print formatted output
        cout << "===== INVOICE =====" << endl;
        cout << "Quantity: " << quantity << endl;
        cout << "Price per unit: $" << fixed << setprecision(2) << price << endl;
        cout << "Subtotal: $" << fixed << setprecision(2) << subtotal << endl;
        cout << "Tax (" << (TAX_RATE * 100) << "%): $" 
             << fixed << setprecision(2) << tax << endl;
        cout << "Total: $" << fixed << setprecision(2) << total << endl;
    }
};

// ============================================================================
// DEMONSTRATION: Usage showing improved design
// ============================================================================
int main() {
    // Create order with constructor (no public field manipulation)
    Order myOrder(5, 100.0f);

    // Print invoice using the refactored method
    myOrder.printInvoice();

    // Can also access calculations independently (useful for reports, APIs, etc.)
    cout << "\nAdditional calculations:" << endl;
    cout << "Just the tax amount: $" << fixed << setprecision(2) 
         << myOrder.calculateTax() << endl;
    cout << "Just the subtotal: $" << fixed << setprecision(2) 
         << myOrder.calculateSubtotal() << endl;

    return 0;
}
```

---

### **Part C: Explain the Refactoring [2 marks]**

> **Question:** "For each smell you identified in Part A, explain:"
> - "What change you made to fix it"
> - "Why this change improves the code"
> - "What software principle or pattern you applied"

---

### **MODEL ANSWER — Part C**

---

#### **Fix 1: Data Class Smell → Encapsulation**

**What changed:**
- `public int quantity, price;` → `private int quantity, price;`
- Added getter methods `getQuantity()`, `getPrice()`
- Added constructor to initialize fields properly

**Why it improves code:**
- External code cannot directly modify quantity/price
- All access goes through methods (can add validation, logging, business logic)
- Easy to add constraints later (e.g., "quantity must be > 0") without breaking callers
- Protects internal state from corruption

**Principle applied:** **Encapsulation** (OO principle) – hide implementation details, expose only necessary interface.

---

#### **Fix 2: Long Method → Separation of Concerns**

**What changed:**
- Split `printInvoice()` into three calculation methods:
  - `calculateSubtotal()` — calculates qty × price
  - `calculateTax()` — calculates subtotal × TAX_RATE
  - `calculateTotal()` — calculates subtotal + tax
- `printInvoice()` now ONLY handles output, calls calculation methods

**Why it improves code:**
- Each method has ONE job (Single Responsibility Principle)
- Calculations can be reused (e.g., REST API returns tax amount without printing)
- Easy to test (test calculation independently of output formatting)
- Easy to change tax logic without touching printing logic
- Easier to understand (reading `calculateTax()` clearly shows tax calculation)

**Principle applied:** **Single Responsibility Principle (SRP)** – each class/method should have one reason to change.

---

#### **Fix 3: Magic Number → Named Constant**

**What changed:**
- Hardcoded `0.18` → `const float TAX_RATE = 0.18f;`
- Used `TAX_RATE` in calculation and in output message

**Why it improves code:**
- Self-documenting: `TAX_RATE` is clearer than `0.18`
- One place to change: if tax rate changes to 20%, modify constant once
- Searchable: search for `TAX_RATE` finds all usages (searching for `0.18` finds unrelated decimals)
- Maintainable: months from now, you'll remember `TAX_RATE` means tax percentage

**Principle applied:** **DRY Principle** (Don't Repeat Yourself) – define values once, use everywhere.

---

### **SUMMARY OF IMPROVEMENTS**

| Issue | Before | After | Benefit |
|-------|--------|-------|---------|
| **Field access** | Public, uncontrolled | Private, with getters | Safe, validated access |
| **Calculation** | Mixed with printing | Separated concerns | Reusable, testable |
| **Tax rate** | Magic number 0.18 | Named constant | Searchable, maintainable |
| **Method length** | 8 lines, 2 jobs | 3 lines each, 1 job | Clear, testable, focused |
| **Extensibility** | Hard to modify | Easy to extend | New tax rules, formats easily added |

---

---

## Quick Reference: All Exam Formulas and Key Facts

### **Reengineering Formula (MUST MEMORIZE)**
```
Reengineering = Reverse Engineering + Δ (Alteration) + Forward Engineering
```

### **Lehman's Eight Laws (MUST MEMORIZE ALL 8)**
1. **Continuing Change** — Must change or become obsolete
2. **Increasing Complexity** — Grows unless work reduces it
3. **Self-Regulation** — Evolution process has patterns
4. **Organizational Stability** — Effort per release constant
5. **Conservation of Familiarity** — Content per release stable
6. **Continuing Growth** — Functionality increases over time
7. **Declining Quality** — Declines without maintenance
8. **Feedback System** — Requires multi-loop, multi-agent feedback

### **Four Types of Maintenance**
| Type | Purpose |
|------|---------|
| **Corrective** | Fix bugs reported by users |
| **Adaptive** | Adapt to environment changes (OS, hardware) |
| **Perfective** | Add new features (~50% of work) |
| **Preventive** | Prevent future problems (~5% of work) |

### **Three Transformation Approaches**
- **Big Bang:** Highest risk, fastest timeline for complete replacement
- **Incremental:** Moderate risk, sections based on structure
- **Evolutionary:** Moderate-high complexity, sections based on functionality, best result

### **Four Code Smell Categories**
- **Bloaters:** Large Class, Long Method, Long Parameters, Primitive Obsession, Data Clumps
- **OO Abusers:** Switch Statements, Refused Bequest
- **Dispensables:** Comments, Duplicate Code, Dead Code, Lazy Class
- **Couplers:** Feature Envy, Message Chains, Inappropriate Intimacy, Middle Man
- **Change Preventers:** Divergent Change, Shotgun Surgery

### **Six Components of Legacy System**
1. System Hardware
2. Support Software
3. Application Software
4. Application Data
5. Business Processes
6. Business Policies and Rules

### **Four Database Synchronization Approaches**
1. **Trigger to Direct Copy** — Synchronous, simple
2. **Trigger to Queue** — Decoupled, reliable
3. **Application Writes to Queue** — Requires code changes
4. **Polling Tool** — No code changes needed (BEST for fragile legacy systems)

---

*End of File 11 — Past Paper Questions and Solutions*
