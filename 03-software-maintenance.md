# 03 Software Maintenance

> **Learning Outcomes:** Understand maintenance definition and distinguish it from evolution, identify four maintenance types with correct examples, understand maintenance cost drivers, memorize the IEEE 7-phase maintenance process, and distinguish between maintenance-focused and evolution-focused software lifecycle models.

---

## Definition of Software Maintenance

**ISO/IEC 14764 Definition:** "The set of activities required to provide cost-effective support to a software system, including corrective and adaptive maintenance and enhancements."

**Practical Definition:** Modifying a program after deployment to fix errors, adapt to changing environments, and improve performance while the system remains in use.

**Important:** Maintenance includes both **predelivery activities** (preparing the code to be maintainable after delivery) and **postdelivery activities** (fixing problems after users are using the system).

> ⚠️ **Exam Trap:** Maintenance does NOT normally involve major changes to system architecture. Large architectural changes are re-engineering or transformation, not maintenance.

---

## Why Modifications Are Required

Five key reasons software must be modified after deployment (from earlier file 01, but important to repeat):

### **1. Market Conditions Change**
Business policies, taxation laws, legal regulations, business rules evolve. A payroll system must update when minimum wage increases. An insurance system must adapt when regulations change.

### **2. Client Requirements Change**
Users discover during system use that they need features they didn't ask for initially, or they want existing features changed. A project management tool adds time tracking after realizing teams needed it.

### **3. Host Modifications**
The hardware platform or operating system changes. Moving to newer operating systems, new hardware capabilities (like touchscreen support), new database versions (PostgreSQL 12 → 14).

### **4. Organization Changes**
Business restructuring, mergers, new business units, changing organizational policies. A merged company must integrate two separate inventory systems.

### **5. Performance and Reliability Improvement**
Users expect faster systems and higher availability as technology advances. System response time optimization, database tuning, reliability improvements.

> 💡 **Key Point:** These are the **drivers** of all software change. Every modification falls into one of these five categories.

---

## Four Types of Maintenance (ISO/IEC 14764)

The standard ISO/IEC 14764 defines four maintenance types, refining Swanson's original three:

### **Type 1: Corrective Maintenance**

**Purpose:** Fix defects reported by users after deployment.

**What it includes:** Bug fixes, error correction, crash fixes, calculation errors.

**Typical scenario:** User reports "When I click the Delete button twice, the system crashes." Developer finds null pointer exception and fixes it.

**Cost level:** Medium (isolated fixes, limited scope)

**Example in real system:** Banking app: User reports "Balance shows wrong after transfer." QA finds rounding error. Developer fixes calculation logic.

---

### **Type 2: Adaptive Maintenance**

**Purpose:** Adapt software to changing environment (OS, hardware, platforms, libraries).

**What it includes:** Porting to new operating system, adapting to new database version, updating for new hardware, compliance with new standards.

**Typical scenario:** "Windows 7 support is ending. We must port our accounting system to Windows 10." Developers update UI code, drivers, and APIs to work with Windows 10.

**Cost level:** Medium-High (affects system broadly, requires understanding platform internals)

**Example in real system:** E-commerce website: Browser no longer supports Flash. Developers rewrite Flash animations to JavaScript. Site now works on all browsers.

---

### **Type 3: Perfective Maintenance**

**Purpose:** Add new features or improve existing functionality for long-term use; enhance system for users' pleasure and business value.

**What it includes:** Add new features requested by users, improve user interface, optimize performance, improve reliability and maintainability.

**Typical scenario:** "Users asked for mobile app support." Developers add responsive design and mobile APIs. Or: "System is too slow for large datasets." Developers add caching and database indexing.

**Cost level:** High (largest percentage of all maintenance work, approximately 50%)

**Example in real system:** LibreOffice adds new data visualization features. Gmail adds new email templates. Instagram adds Stories feature.

> 💡 **Key Point:** Perfective maintenance is **not bug fixing**. It's adding value. Users love perfective maintenance but it's the most expensive type.

---

### **Type 4: Preventive Maintenance**

**Purpose:** Prevent future problems before they occur; improve system structure to reduce future maintenance costs.

**What it includes:** Refactoring code before it becomes problematic, improving documentation, updating outdated components, adding tests, fixing architectural issues that will cause future problems.

**Typical scenario:** Code review reveals: "This method is 500 lines with 12 parameters. If we don't refactor now, every future change will be risky." Team refactors the method into smaller, clearer methods.

**Cost level:** Low-Medium (prevents higher costs later, minimal immediate visible benefit)

**Example in real system:** Python team adds type hints to old code before it causes type-related bugs. Database team normalizes denormalized tables that are causing inconsistency. Development team adds automated tests to critical but untested modules.

> ⚠️ **Exam Trap:** Students often confuse Type 3 (Perfective = adding features) with Type 4 (Preventive = preventing future problems). Perfective = new features users see. Preventive = structural improvements users don't see.

---

### **Maintenance Types Comparison Table**

| Type | Purpose | Example | Cost Level | User-Visible |
|------|---------|---------|-----------|--------------|
| **Corrective** | Fix bugs | Null pointer exception crash | Medium | Yes (bug is gone) |
| **Adaptive** | Adapt to environment | Port to Windows 10 | Medium-High | Usually Yes |
| **Perfective** | Add features/improve | Add mobile support | High | Yes (new feature) |
| **Preventive** | Prevent future issues | Refactor untested code | Low-Medium | No (users don't see it) |

---

### **Maintenance Effort Distribution**

In typical organizations, effort divides approximately:

- **Perfective: ~50%** — Adding new features takes half the maintenance budget
- **Adaptive: ~25%** — Adapting to environment changes takes a quarter
- **Corrective: ~20%** — Bug fixes take a fifth (less routine work once quality improves)
- **Preventive: ~5%** — Structural improvements (often neglected) take smallest portion

> 💡 **Key Point:** Perfective dominates. Users always want more features, so most maintenance work is adding value, not fixing problems.

```mermaid
pie title Typical Maintenance Effort Distribution
    "Perfective (50%)" : 50
    "Adaptive (25%)" : 25
    "Corrective (20%)" : 20
    "Preventive (5%)" : 5
```

---

## Maintenance Costs

### **General Cost Principle**

Maintenance costs usually **exceed development costs** because:
1. System must be maintained for 10-15 years to gain ROI
2. Over that time, costs compound (more changes = more complexity = higher costs)
3. Maintenance team is often less experienced than development team

**Typical breakdown:**
- Development cost: 30-40% of lifetime cost
- Maintenance cost: 60-70% of lifetime cost

**Average:** 67% of total software lifecycle cost is spent in maintenance (McGarry et al., 1994).

> 💡 **Key Point:** At 10-year system lifespan, you're spending 2-3x more on maintenance than development. Design for maintainability from the start!

---

### **Maintenance Cost Increases with Age**

```mermaid
graph LR
    A["Year 1"] -->|Low initial<br/>cost| B["Year 5"]
    B -->|Cost growing<br/>Structure degrades| C["Year 10"]
    C -->|High costs<br/>Difficult changes| D["Year 15"]
    D -->|Very high<br/>Consider replacement| E["Year 20"]
    
    style A fill:#90ee90,stroke:#2d5016,color:#ffffff
    style B fill:#ffeb3b,stroke:#f57f17,color:#1a1a1a
    style C fill:#ffa726,stroke:#e65100,color:#1a1a1a
    style D fill:#ff7043,stroke:#bf360c,color:#ffffff
    style E fill:#e53935,stroke:#b71c1c,color:#ffffff
```

**Why costs increase:**
- Code becomes harder to understand (structure degrades with each change)
- Team turnover means new developers learning old code slowly
- Old compiler, old frameworks, old hardware support becomes rare
- Accumulated technical debt makes each change riskier

---

### **Four Factors Affecting Maintenance Cost**

| Factor | Impact | Explanation |
|--------|--------|-------------|
| **Team Stability** | Reduces cost | Stable team understands the system deeply; new people learn faster in stable teams |
| **Contractual Responsibility** | Can increase cost | If developers not responsible for maintenance (hired contractor), they have no incentive to design clearly |
| **Staff Skills** | Reduces cost | Experienced maintenance staff find root causes quickly; inexperienced staff use trial-and-error causing more damage |
| **Program Age and Structure** | Increases cost | Old programs with degraded structure are harder to modify safely; complex dependencies everywhere |

---

## Real-World Factors Making Maintenance Expensive

1. **Long-living software:** Standard software is maintained 10-15 years. Those early features haunted the code for a decade.

2. **Hardware obsolescence:** Systems built for old hardware can't leverage modern hardware capabilities. Databases built for 1GB of RAM are slow on servers with 256GB.

3. **Developer turnover:** Most engineers maintaining a 10-year-old system weren't there when it was built. They learn slowly, make mistakes, misunderstand the original design intent.

4. **Code degradation:** Each change, even if well-intentioned, slightly degrades the code's structure. Like a garden, without constant weeding, structure becomes wild.

5. **Undocumented changes:** Someone modified code years ago but didn't update documentation. New developers misunderstand what the code does, break it with their changes.

6. **Conflicting changes:** Multiple teams making changes that conflict. One team optimized for speed; other team optimized for reliability. The two optimizations fight each other.

---

## IEEE/EIA 1219 Seven-Phase Maintenance Process

The IEEE/EIA standard defines a formal, rigorous maintenance process with seven distinct phases. This is the gold standard for professional maintenance management.

### **Phase 1: Problem Identification and Analysis**

**What happens:** System receives a change request (bug report, feature request, adaptation need). Team identifies what needs to change.

**Inputs:**
- Problem report (description of issue, how to reproduce, when it was discovered)
- Change request (what feature is wanted)
- Environment status (what's available to work with)

**Output:** Problem analysis report; assignment to appropriate maintenance team; classification of maintenance type.

**Key questions:**
- Is this a bug fix (Corrective) or a feature request (Perfective)?
- How urgent is this change?
- Which system components are affected?

---

### **Phase 2: Analysis**

**What happens:** Deep analysis of the impact of the change. What will change if we make this modification? Will anything break?

**Key activities:**
- Impact analysis: What parts of the code/database/architecture will be affected?
- Safety analysis: Could this change cause harm? (Important for safety-critical systems)
- Cost estimation: How long will this take? How much will it cost?
- Requirement analysis: Write precise specification of what must be changed

**Output:** Impact analysis report, safety assessment, cost estimate, updated requirements specification

**Why it matters:** Bad impact analysis means surprise problems appear during implementation, causing rework.

---

### **Phase 3: Design**

**What happens:** Design the solution to the required change. How will you implement the change?

**Key activities:**
- Design new or modified modules against the updated requirements
- Design interfaces between changed modules and unchanged modules
- Create test cases/scenarios for validating the change
- Update design documentation

**Output:** Design specification for changed modules, integration points, test plan

**Tricky part:** Must design so that change integrates smoothly with existing system without breaking other parts.

---

### **Phase 4: Implementation**

**What happens:** Developers code the changes.

**Key activities:**
- Code new modules against design specification
- Code modifications to existing modules
- Unit testing: each programmer tests their modules individually
- Update code comments and internal documentation

**Output:** Modified/new source code, compiled binaries, unit test results

**Quality checkpoint:** Code must match design; unit tests pass. If design is wrong, fix it before proceeding (don't code your way out of bad design).

---

### **Phase 5: System Testing**

**What happens:** Test the modified system as a whole.

**Key activities:**
- Integration testing: verify changed modules integrate with unchanged modules
- Regression testing: verify existing functionality still works (you didn't break anything)
- System-level testing: test the entire system as a user would use it
- Performance testing: verify changes don't degrade performance

**Output:** Test results, identified new defects, regression test suite

**Critical:** Regression testing is essential. Many "fixes" actually break something else. Automated regression test suite is critical.

---

### **Phase 6: Acceptance Testing**

**What happens:** User acceptance testing. Does the change actually solve the problem the user had?

**Key activities:**
- Alpha testing: Users try the modified system in controlled environment
- Address user complaints and issues
- Verify change meets original requirements
- User sign-off (user agrees the change is acceptable)

**Output:** User acceptance testing report, resolved issues list, user approval

**Reality check:** Sometimes during user testing you discover the requirements were wrong. The fix solves the stated requirement but doesn't actually solve the user's real problem. Go back to Phase 2 if needed.

---

### **Phase 7: Delivery**

**What happens:** Deploy the change to production.

**Key activities:**
- Create update package or fresh installation
- Deploy to production (or make available to user)
- Final on-site testing at user location
- Train users on new features
- Update user documentation and help systems

**Output:** Updated system in production, release notes, updated documentation

---

### **Seven Phases As Flow Diagram**

```mermaid
graph TD
    A["1. Problem Identification<br/>What needs to change?<br/>INPUT: Problem/change request<br/>OUTPUT: Analysis report"]
    
    B["2. Analysis<br/>What's the impact?<br/>INPUT: Problem analysis<br/>OUTPUT: Impact analysis,<br/>cost estimate"]
    
    C["3. Design<br/>How to implement?<br/>INPUT: Requirements spec<br/>OUTPUT: Design document,<br/>test plan"]
    
    D["4. Implementation<br/>Code the changes<br/>INPUT: Design spec<br/>OUTPUT: Code, unit tests"]
    
    E["5. System Testing<br/>Test as whole<br/>INPUT: Modified code<br/>OUTPUT: Test results"]
    
    F["6. Acceptance Testing<br/>User test<br/>INPUT: Tested system<br/>OUTPUT: User approval"]
    
    G["7. Delivery<br/>Deploy to production<br/>INPUT: Approved system<br/>OUTPUT: Production system"]
    
    A --> B --> C --> D --> E --> F --> G
    
    style A fill:#e3f2fd,stroke:#1976d2,color:#1a1a1a
    style B fill:#f3e5f5,stroke:#7b1fa2,color:#1a1a1a
    style C fill:#fce4ec,stroke:#c2185b,color:#1a1a1a
    style D fill:#f1f8e9,stroke:#558b2f,color:#1a1a1a
    style E fill:#fff3e0,stroke:#e65100,color:#1a1a1a
    style F fill:#e0f2f1,stroke:#00796b,color:#1a1a1a
    style G fill:#f8bbd0,stroke:#880e4f,color:#ffffff
```

> 💡 **Key Point:** This process is **formal and documented**. Every step produces artifacts. This is not agile (no iterations), but it's thorough and appropriate for critical systems.

---

## Maintenance Prediction

One major challenge: **Which parts of the system will cause problems and require expensive modifications in the future?**

**Key insight:** Maintainability of a system determines what changes are easy and what changes are risky.

**Feedback loop:**
1. System has low maintainability (tangled code, poor design)
2. Making changes is risky and difficult
3. Developers make small, conservative changes to minimize risk
4. But small conservative changes often don't fully solve problems
5. Result: more bugs, more change requests, more modifications
6. Each modification further reduces maintainability

**Opposite positive loop:**
1. Refactoring improves maintainability
2. Changes become easier and safer
3. Developers can make larger, more thorough changes
4. Fewer bugs result, fewer change requests occur
5. System quality improves

> 💡 **Key Point:** Investment in maintainability pays dividends in reduced future maintenance effort.

---

## Software Maintenance Life Cycle (SMLC) Models

Organizations use different models for how maintenance and evolution happen:

### **Model 1: Iterative Enhancement Model**
- Used for: Systems that need continuous improvement
- Process: Maintain current version, develop next version in parallel, release at intervals
- Advantage: Users get updates continuously
- Challenge: Team must manage current and future versions simultaneously

### **Model 2: Staged Model (Bennet and Rajlich)**
- Based on the three phases we saw earlier (Evolution → Servicing → Phase-Out)
- Evolution stage: significant changes, architectural improvements possible
- Servicing stage: only essential fixes, architecture frozen
- Phase-Out: no changes, replacement in development
- Advantage: Clear decisions about when to stop investing in old system
- Challenge: Determining which stage a system is in

### **Model 3: Quick Fix Model**
- Emergency response to critical problems
- Minimal impact analysis, immediately deploy fix
- Advantage: Solves problem fast
- Disadvantage: May introduce new problems, not comprehensive, creates technical debt

### **Model 4: Full Reuse Model**
- Uses COTS (Commercial Off The Shelf) components
- Maintenance partly done by vendor, partly by organization
- Advantage: Vendor handles maintenance for some parts, reducing your team load
- Challenge: Vendor may not fix what you need; license agreements may be restrictive

> 💡 **Key Point:** Different maintenance models for different situations. Choose appropriate model for your system type.

---

## Key Distinction: Maintenance is Event-Driven

**Development:** Requirements-driven. Developers work from specifications. "Build this feature."

**Maintenance:** Event-driven. Changes are triggered by external events (bug reports, user requests, environment changes). "Fix this crash," "adapt to new OS," "add this feature user requested."

This distinction changes management approach:
- Development: plan sprints, deadlines, features
- Maintenance: prioritize change requests, handle emergencies, plan regular releases

---

## Practice Questions

### **Q1: Understanding Type (3 marks)**

> **Q:** "Define software maintenance and distinguish it from software evolution. Give an example of each."

**Model Answer:**

**Maintenance:** Activities to fix defects, adapt to environment changes, and improve functionality after a system is deployed. Maintenance is event-driven and preserves the system from failure.

Example: e-Commerce site gets bug report: "Discount codes don't work with international shipping." Developer investigates, finds the discount calculation doesn't account for international taxes, fixes the code.

**Evolution:** The continuous change of software over its lifetime, including both planned maintenance and unplanned changes. Evolution is the overall trajectory of software.

Example: Same e-commerce site over 10 years: starts as web-only (1st year), adds mobile app (3rd year), adds live chat support (5th year), adds AR product preview (8th year). This entire trajectory is evolution.

**Key difference:** Maintenance = responses to specific problems. Evolution = overall long-term change.

---

### **Q2: Applying Type (4 marks)**

> **Q:** "A banking system reports that each year, maintenance costs increase by 15% even though staff size is constant and the number of change requests is stable. Using maintenance cost theory, explain why this is happening and what should be done."

**Model Answer:**

**Why costs increase:** This pattern is explained by **Law 7 (Declining Quality)** and **increasing code complexity**. 

Over time:
- Code structure degrades with each change
- System become harder to understand
- Finding root causes of problems takes longer
- Changes become riskier
- Developers must test more thoroughly to avoid breaking things

With stable staff and stable change request volume, each request now takes longer to implement, costs more, and is riskier.

**What should be done:** Invest in **preventive maintenance**:
1. Allocate 10-15% of maintenance budget to refactoring
2. Improve automated testing coverage
3. Update outdated components (old frameworks, libraries, databases)
4. Improve documentation
5. Apply Rajlich's "Servicing" model — freeze architecture and stabilize on current platform

Without action, costs will continue rising until someone decides to replace the system entirely.

---

### **Q3: Understanding Type (2 marks)**

> **Q:** "Explain the four types of maintenance with a single real example for each."

**Model Answer:**

1. **Corrective:** Social media app crashes when sharing large videos. Developer fixes memory leak. (Bug fix)

2. **Adaptive:** Same app must support iOS 15. Developer updates deprecated API calls. (Adapt to new OS)

3. **Perfective:** Users request dark mode. Developer adds dark theme throughout app. (New feature)

4. **Preventive:** Database stores dates without timezone, causing future bugs. Developer updates schema and timestamps throughout. (Prevent future issues)

---

*End of File 03*
