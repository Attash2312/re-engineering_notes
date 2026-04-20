# 04 Re-Engineering Concepts

> **Learning Outcomes:** Master the reengineering definition and formula, understand when to re-engineer, identify advantages and cost factors, learn the three principles (Abstraction/Alteration/Refinement), and distinguish re-engineering from standard software development.

---

## Definition of Re-Engineering

Two key definitions you must memorize for the exam:

### **Chikofsky and Cross II (1990)**
"The examination and alteration of a subject system to reconstitute it in a new form and the subsequent implementation of the new form"

### **General Definition (ISO/IEC 14764)**
"The examination, analysis and restructuring of an existing software system to reconstitute it in a new form"

**Plain English:** You look at how something is built (reverse engineering), you change it at some level (alteration), and you build it again in an improved form (forward engineering).

---

## 🔑 THE REENGINEERING FORMULA

This formula WILL appear on your exam. **You must memorize it and be able to explain each component.**

```
╔═══════════════════════════════════════════════════════════════════╗
║                                                                   ║
║              Reengineering = Reverse Engineering                  ║
║                            + Δ                                    ║
║                     + Forward Engineering                         ║
║                                                                   ║
║   Where Δ (Delta) = Alteration = The changes made to the system  ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

### **Component 1: Reverse Engineering**

**Definition:** The process of examining an existing system to understand it and create a **more abstract representation**.

**What it does:** Takes detailed implementation (code, data structures, control flow) and creates higher-level descriptions (architecture, design, requirements).

**Important:** Reverse engineering is **EXAMINATION ONLY**. It's not a process of change. You're just understanding what exists.

**Example:** Given source code of a payment processing system, reverse engineering produces:
- Architecture diagram showing modules and their relationships
- Data flow diagram showing how money moves through the system
- State diagram showing payment states (pending, authorized, captured, failed)
- Design document describing how the system achieves security

**Real-world use:** When you inherit code from someone else, you must reverse engineer it to understand what it does.

---

### **Component 2: Δ (Delta/Alteration)**

**Definition:** The change made to the system at the appropriate abstraction level.

**What it includes:** Addition of new components, deletion of unused components, modification of existing components.

**Important:** Alteration is **NOT creating new functionality**. It's restructuring without changing what the system does externally.

**Example (on same payment system):**
- Remove redundant payment validation that's now handled by standards
- Consolidate three nearly-identical payment processors into one generic processor
- Restructure database from denormalized to normalized form
- Change from monolithic to microservices architecture

**What it does NOT include:** Adding new features users don't have, changing business logic, modifying requirements. Those would be Evolution or Perfective Maintenance, not Re-Engineering.

---

### **Component 3: Forward Engineering**

**Definition:** Traditional process of designing and implementing software from high-level representations.

**What it does:** Takes the altered abstract representation and builds it into new implementation code.

**Example:** After altering the architecture (the Δ), you:
1. Design new microservices structure (architecture-level design)
2. Implement each microservice (implementation)
3. Compile, test, deploy the new system

**Plain English:** It's normal software development — from design to implementation.

---

### **The Formula Illustrated**

```mermaid
graph LR
    A["EXISTING<br/>SYSTEM<br/>(Code, data,<br/>structure)"]
    
    B["REVERSE<br/>ENGINEERING<br/>(Understand<br/>Analyze<br/>Extract design)"]
    
    C["ABSTRACT<br/>REPRESENTATION<br/>(Architecture<br/>Design<br/>Requirements)"]
    
    D["ALTERATION<br/>(Δ)<br/>(Restructure<br/>Reorganize<br/>Refactor)"]
    
    E["MODIFIED<br/>ABSTRACT<br/>REPRESENTATION<br/>(Improved<br/>architecture<br/>design)"]
    
    F["FORWARD<br/>ENGINEERING<br/>(Design<br/>Implement<br/>Build)"]
    
    G["NEW<br/>SYSTEM<br/>(Improved code<br/>structure<br/>Quality)"]
    
    A -->|Examination<br/>No change in system<br/>yet| B
    B --> C
    C --> D
    D --> E
    E -->|Implementation<br/>Build new system| F
    F --> G
    
    style A fill:#e3f2fd,stroke:#1976d2,color:#1a1a1a
    style B fill:#f3e5f5,stroke:#7b1fa2,color:#1a1a1a
    style C fill:#fce4ec,stroke:#c2185b,color:#1a1a1a
    style D fill:#fff59d,stroke:#fbc02d,color:#1a1a1a
    style E fill:#fce4ec,stroke:#c2185b,color:#1a1a1a
    style F fill:#f3e5f5,stroke:#7b1fa2,color:#1a1a1a
    style G fill:#e8f5e9,stroke:#388e3c,color:#1a1a1a
```

> 💡 **Key Point:** Reverse engineering = read-only examination. No changes happen yet. Changes (Δ) happen after understanding the system.

---

## When to Re-Engineer

Re-engineering is expensive, so you should only do it when necessary. Three situations justify re-engineering:

### **1. Changes Confined to Part of System**
When system changes are mostly confined to one module or subsystem, but that part is hard to change due to poor structure:

- **Scenario:** Data persistence layer has become a bottleneck. Adding any new field to the database requires modifying 20 different classes.
- **Re-engineer:** Just the data layer. Re-engineer it into a cleaner architecture, then the rest of the system stays the same.
- **Result:** New features now take 1 week instead of 3 weeks to implement.

### **2. Hardware or Software Support Becomes Obsolete**
When the platform a system runs on stops being supported:

- **Scenario:** Legacy system requires Windows XP and MSSQL 2005. Both are end-of-life. No security patches. Cannot run on modern hardware.
- **Re-engineer:** Port to modern platform (Windows 11, PostgreSQL 15) while preserving functionality.
- **Result:** System still works, but now runs on modern, supported infrastructure.

### **3. Tools to Support Re-structuring Are Available**
When modern tools make re-engineering practical:

- **Scenario:** 20-year-old COBOL system. Manual refactoring would take 2 years. But now COBOL refactoring tools exist that can automatically extract common procedures.
- **Re-engineer:** Use tools to systematically restructure the COBOL code.
- **Result:** System structure improves, reducing maintenance burden.

---

## Re-Engineering Advantages

### **Reduced Risk**
Re-engineering spreads risk across many small decisions rather than one big rewrite decision. You understand the existing system before changing it, so fewer surprises.

**Avoids development problems:** Development from scratch has specification problems, design problems, staffing problems. Re-engineering avoids these by understanding existing system first.

### **Reduced Cost**
Significantly less expensive than developing software from scratch. Why?
- You preserve existing functionality (don't re-invent the wheel)
- You leverage existing test cases (know what the system must do)
- You preserve existing data models (don't redesign data from scratch)
- You can reuse parts that work well (don't throw away good code)

**Cost rule of thumb:** Re-engineering costs ~40-50% of rewriting from scratch.

**Example:** Rewriting a 10-year-old system from scratch might cost $5M and take 3 years. Re-engineering the same system might cost $2-3M and take 1.5 years.

---

## Re-Engineering Cost Factors

Four factors determine how expensive re-engineering will be:

### **1. Quality of Software to be Re-Engineered**

**High-quality existing code:** Easy to reverse engineer, understand, and restructure. Cleaner design makes alteration easier.

**Low-quality spaghetti code:** Difficult to understand, risky to modify, harder to create abstract representation. More costly.

---

### **2. Tool Support Available**

**With good tools:** Automated refactoring, code analysis, architecture visualization tools make work faster and safer.

**Without tool support:** Manual code inspection, manual restructuring, high risk of introducing bugs. Much slower and more expensive.

**Example:** Java has excellent refactoring tools in IDEs; COBOL has limited tooling (more expensive). C++ somewhere in between.

---

### **3. Extent of Data Conversion Required**

**Minimal data changes:** If the data model stays mostly the same, re-engineering is simpler.

**Extensive data conversion:** If re-engineering requires reorganizing data (schema changes, denormalization → normalization, migration from one database to another), cost increases significantly.

**Example:**
- Simple re-engineering: Monolith → Microservices with data layout mostly unchanged = moderate cost
- Complex re-engineering: File-based data → Relational database = high cost (data migration is expensive)

---

### **4. Availability of Expert Staff**

**Expert staff:** Experienced developers who understand system internals, who've worked on similar re-engineering projects, who know the patterns. They work much faster and make fewer mistakes.

**Inexperienced staff:** Juniors attempting re-engineering often introduce bugs, misunderstand system requirements, don't know best practices. Work slower, less reliable.

---

## The Three Principles of Reengineering

Eric J. Byrne proposed three fundamental principles describing different directions change can happen:

### **Principle 1: Abstraction** (Going UP)

**What it is:** Moving up the abstraction ladder. Replacing detailed implementation-level information with more abstract, higher-level information.

**Direction:** Implementation → Design → Requirements → Concept

**Example:** Instead of code that calculates `salary * 0.12 + salary * 0.005 + salary * 0.03`, abstract it to `calculateTotalDeductions(salary)`

**Reverse Engineering is mainly Abstraction:** Examining code (detailed), creating design (more abstract), describing requirements (even more abstract).

---

### **Principle 2: Alteration** (Staying LEVEL)

**What it is:** Making changes without changing the degree of abstraction. You're at the same abstraction level, just restructuring.

**Types of alterations:**
- Addition: Add new component
- Deletion: Remove unused component
- Modification: Change existing component

**Examples:**
- At Design level: Add new module, remove unused module, reorganize module relationships
- At Requirement level: Change requirement detail (not concept), add new feature requirement, remove feature requirement
- At Implementation level: Refactor code (Extract Method, Rename Variable), reorganize file structure

**Important:** Alteration does NOT add functionality (that's Evolution). It restructures to make code easier to understand and change.

---

### **Principle 3: Refinement** (Going DOWN)

**What it is:** Moving down the abstraction ladder. Replacing high-level, abstract information with lower-level, detailed information.

**Direction:** Concept → Requirements → Design → Implementation

**Example:** Architecture design "Payment Processing Service" becomes implementation code with methods, classes, error handling, optimizations.

**Forward Engineering is mainly Refinement:** Taking abstract design, implementing detailed code, writing optimized algorithms.

---

### **Three Principles Illustrated: The Abstraction Pyramid**

```mermaid
graph TD
    REQ["REQUIREMENTS<br/>Highest Abstraction<br/>What system must do"]
    
    DESIGN["DESIGN<br/>Mid-Level Abstraction<br/>How we solve it"]
    
    IMPL["IMPLEMENTATION<br/>Lowest Abstraction<br/>Detailed code"]
    
    REVERSE["Reverse Engineering<br/>Goes UP<br/>Examines details,<br/>creates abstractions"]
    
    ALTER["Alteration<br/>Stays LEVEL<br/>At each abstraction,<br/>restructure"]
    
    FORWARD["Forward Engineering<br/>Goes DOWN<br/>Implements abstract<br/>designs in code"]
    
    REQ -->|Alteration<br/>Δ at requirement<br/>level| REQ
    DESIGN -->|Alteration<br/>Δ at design<br/>level| DESIGN
    IMPL -->|Alteration<br/>Δ at implementation<br/>level| IMPL
    
    IMPL -->|Reverse<br/>Engineering| DESIGN
    DESIGN -->|Reverse<br/>Engineering| REQ
    
    REQ -->|Forward<br/>Engineering| DESIGN
    DESIGN -->|Forward<br/>Engineering| IMPL
    
    style REQ fill:#e3f2fd,stroke:#1976d2,color:#1a1a1a
    style DESIGN fill:#f3e5f5,stroke:#7b1fa2,color:#1a1a1a
    style IMPL fill:#fce4ec,stroke:#c2185b,color:#1a1a1a
    style REVERSE fill:#fff59d,stroke:#fbc02d,color:#1a1a1a
    style ALTER fill:#c8e6c9,stroke:#388e3c,color:#1a1a1a
    style FORWARD fill:#ffccbc,stroke:#d84315,color:#1a1a1a
```

---

## Goals of Reengineering

Re-engineering is done to achieve six main business goals:

### **1. Unbundling**
Split a monolithic system into separately marketable or manageable parts.

Example: Large CRM system unbundled into Sales module, Marketing module, Support module. Each sold separately or deployed independently.

---

### **2. Performance**
"First do it, then do it right, then do it fast."

Optimize system performance if current performance is inadequate for user needs.

Example: Database queries taking 5 seconds optimized to 500ms through indexing and restructuring.

---

### **3. Design Extraction and Improvement**
Make the code structure explicit and improve it. Many old systems have design knowledge only in the code (not documented). Extract it and improve.

**Benefits:** Improved maintainability, improved portability, improved reusability.

Example: Legacy system has good design buried in 500K lines of code. Extract the design, document it, remove redundancy, produce cleaner code.

---

### **4. Exploitation of New Technology**
Leverage new language features, new standards, new libraries to improve the system.

Example: Legacy Java code written in 1995 style. Modernize to use Java lambdas, streams, generics to make code more concise and clear.

---

### **5. Improve Overall Quality**
Reduce defect density, improve code clarity, improve structure.

Example: Re-engineer spaghetti code into well-structured, documented, tested code. System works the same externally but is much easier to maintain.

---

### **6. Migration to New Platform or Language**
Port system to new technology stack.

Example: FORTRAN system running on mainframe, re-engineered to Python on cloud infrastructure. Preserves functionality but uses modern tech.

---

## Reverse Engineering Process

Reverse engineering is the **examination phase** — extracting understanding from existing code:

1. **Examine source code**
   - Read the code
   - Trace execution flow
   - Understand data structures
   - Document assumptions

2. **Extract design-level information**
   - Module structure (what modules exist, how they relate)
   - Interfaces (what each module provides, what it requires)
   - Design patterns (what patterns were used, mostly implicitly)

3. **Create more abstract representations**
   - Architecture diagrams
   - Data flow diagrams
   - State diagrams
   - Requirements (what the system does, in user-friendly terms)

4. **Document findings**
   - Design document describing what you learned
   - Annotated code showing important structures
   - Test cases that demonstrate how the system works

**Tools that help:**
- Static analysis tools (extract structure from code)
- Visualization tools (show structure graphically)
- Documentation generators (produce documentation from code)

---

## Source Code Translation

A special case of re-engineering: translating code from one language/version to another while preserving functionality.

### **When it's needed:**
1. **Hardware platform upgrade:** Move from old platform's language requirement to new platform
2. **Staff skill shortages:** No one knows COBOL anymore; must translate to Java
3. **Organizational policy:** "We only hire Python developers; translate legacy Perl system"

### **Realistic translation:**
- **Best case:** Automatic translator available (e.g., FORTRAN → C tools)
- **Good case:** Tools assist (compiler warnings, syntax highlighters, partially automated)
- **Hard case:** Manual translation (read old code, understand it, write new code)

### **Challenge:**
Different languages have different idioms. Translating COBOL to C line-by-line produces bad C code. Good translation reorganizes to use new language's idioms.

**Example:** FORTRAN GOTO-based translation to C produces code with lots of goto statements. Good C translation restructures to use loops and proper control flow.

---

## Data Re-Engineering

**Purpose:** Reorganize data structures and data management to improve system.

### **Common objectives:**
1. **File-based → Database:** Migrate from flat files to managed relational database
   - Advantage: ACID guarantees, query language, integrity constraints
   - Challenge: Data migration, schema design

2. **Consolidate data:** Remove redundancy and inconsistency
   - Divide: Normalize denormalized data
   - Example: Multiple fields for address (addr_line_1, addr_line_2, ...) → Address table

3. **Restructure for performance:** Reorganize data layout for faster queries
   - Denormalize selectively where needed
   - Reorganize indexes
   - Partition data for distributed systems

---

## Practice Questions

### **Q1: Understanding Type (3 marks)**

> **Q:** "Define reengineering and explain the reengineering formula. What does each component represent?"

**Model Answer:**

**Definition:** Reengineering is the examination, analysis, and restructuring of an existing software system to reconstitute it in a new form without changing its external functionality.

**Formula:** Reengineering = Reverse Engineering + Δ + Forward Engineering

**Components:**

1. **Reverse Engineering:** Examining the existing system to understand it and create a more abstract representation (architecture, design, requirements). Pure examination — no modifications to the system itself.

2. **Δ (Delta/Alteration):** The changes made to the system at the appropriate abstraction level. Can be addition, deletion, or modification of components. Does NOT add new functionality.

3. **Forward Engineering:** Traditional software development process. Taking the altered abstract representation and implementing it into new code.

**Example:** Legacy payment system → reverse engineer to understand structure (abstract representation) → alter its architecture from monolithic to microservices (Δ) → forward engineer the new microservices into code.

---

### **Q2: Applying Type (4 marks)**

> **Q:** "A 15-year-old hospital billing system is slow and difficult to maintain, but still critical to operations. Explain whether re-engineering makes sense using the 'When to Re-Engineer' criteria from the lectures."

**Model Answer:**

**Criterion 1 — Changes Confined to Part of System?** Yes. Performance problems are mainly in the billing calculation engine. The patient registration and data input parts work fine.

**Basis for re-engineering:** Re-engineer just the billing calculation module. Leave the rest of the system unchanged. This is more economical than re-engineering the entire system.

**Criterion 2 — Hardware/Software Support Obsolete?** Possibly. The system might run on old OS or require old database. If so, migration is needed anyway.

**Criterion 3 — Tools Available?** Unknown. The system is written in an old language (COBOL?). Tool support varies. If good COBOL re-engineering tools exist, the cost is lower.

**Conclusion:** Re-engineering makes sense if you can isolate the problematic module and tools are available. Cost would be moderate compared to the high cost of ongoing slow system. Risk is low because you preserve most of the system that works.

---

### **Q3: Understanding Type (2 marks)**

> **Q:** "Explain the three principles of re-engineering: Abstraction, Alteration, and Refinement."

**Model Answer:**

**Abstraction (Going UP):** Moving to higher abstraction levels. Reverse engineering moves from detailed code (implementation) to design, then to requirements. More abstract means easier to understand the big picture.

**Alteration (Staying LEVEL):** Making changes at the same abstraction level without moving up or down. Restructuring code (Extract Method), reorganizing modules, removing duplication. All at implementation level.

**Refinement (Going DOWN):** Moving to lower abstraction levels. Forward engineering moves from requirements to design to implementation code. More detailed means closer to what actually executes.

---

*End of File 04*
