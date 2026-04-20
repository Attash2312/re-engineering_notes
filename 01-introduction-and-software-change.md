# 01 Introduction and Software Change

> **Learning Outcomes:** Understand why software must change, recognize types of change at different abstraction levels, identify change implementation processes, and distinguish between maintenance, transformation, and re-engineering strategies.

---

## Why Software Changes

Software development never ends at system delivery. Once a system is deployed and used by real people in a real organization, the environment around it constantly changes. Users discover they need features they didn't ask for at first. Business rules change. Hardware gets upgraded. Competitors release new features. The organization restructures.

When these things happen, the software must change or it becomes obsolete. The software may still execute perfectly, but if it doesn't meet current needs, it's worthless. This is why most of an organization's software costs come from **maintaining and evolving** software after it's delivered — not from building it in the first place.

> 💡 **Key Point:** 85-90% of a software system's total cost is spent in changing it after deployment, not building it initially.

---

## Software Change is Inevitable

There are **five fundamental reasons** why software must change after deployment:

### 1. **New Requirements**
The user organization discovers they need features never discussed in original requirements. A banking system added ATM support 20 years after the core system was built. A hospital billing system added insurance claims processing years later. Business needs evolve, and software must follow.

### 2. **Business Environment Changes**
Markets shift, policies change, laws are enacted. A tax system must be updated every time tax rates or regulations change. An e-commerce system must adapt when payment methods change (new credit card types, cryptocurrencies). Companies merge and need to integrate disparate systems.

### 3. **Error Repair (Defect Fixing)**
Users report bugs and defects that must be fixed. Every software system of any size in production has bugs — some critical, some minor. The maintenance team must fix them while keeping the system running.

### 4. **Hardware and Platform Accommodation**
Companies retire old hardware and upgrade to new platforms. A mainframe COBOL system might need to move to microservices on cloud infrastructure. Technology choices become obsolete — Windows 7 support ends, so legacy applications must migrate. New hardware demands new databases and frameworks.

### 5. **Performance and Reliability Improvement**
Users expect faster response times and more stable systems as technology advances. A query that took 5 seconds in 2005 is unacceptable in 2025 on modern hardware. Systems must be optimized both for speed and for zero-downtime availability.

> ⚠️ **Exam Trap:** Students sometimes confuse these five reasons with the four types of change. These are **why** change is needed; the types describe **what level** changes target. Don't mix them up on Q1.

---

## Four Types of Change by Abstraction Level

When software must change, the change might target different levels of abstraction. Understanding these levels helps decision-makers choose the right re-engineering strategy.

### **The Type-Change Table**

| Change Type | What Changes | Abstraction Level | Examples | Cost |
|-------------|--------------|-----------------|----------|------|
| **Recode** | Source code characteristics | Implementation | Code normalization, optimization, refactoring, language translation (FORTRAN → C) | Low |
| **Redesign** | Design characteristics | Design | Restructure architecture, modify data model, replace algorithms | Medium |
| **Respecify** | Requirement characteristics | Requirements | Change form or scope of requirements, new features | Medium-High |
| **Rethink** | Conceptual characteristics | Concept | Move to completely different problem domain (e.g., wired phone → mobile phone) | Highest |

### **Understanding the Hierarchy**

```mermaid
graph TD
    A["🎯 Rethink<br/>Concept Level<br/>Highest Abstraction"] --> B["📋 Respecify<br/>Requirement Level"]
    B --> C["📐 Redesign<br/>Design Level"]
    C --> D["💻 Recode<br/>Implementation Level<br/>Lowest Abstraction"]
    
    style A fill:#ff6b6b,stroke:#c92a2a,color:#1a1a1a
    style B fill:#ffa94d,stroke:#d9480f,color:#1a1a1a
    style C fill:#74c0fc,stroke:#1971c2,color:#1a1a1a
    style D fill:#b197fc,stroke:#7950f2,color:#ffffff
    
    E["Each change can target<br/>only its level or expand<br/>downward to include<br/>lower levels"] --> A
    
    style E fill:#f0f0f0,stroke:#999,color:#1a1a1a
```

### **Examples of Each Type**

**Recode Example:** A Java integer sorting method works correctly but is slow. You recode it using a faster algorithm. The **requirement** (sort integers) doesn't change. The **design** (method signature, return type) doesn't change. Only the **implementation** changes.

**Redesign Example:** Your application uses a file-based data store and is slow. You redesign the data model to use a relational database. The system still does the same job from the user's perspective, but the **design** has changed significantly.

**Respecify Example:** Your customer originally asked for a library management system. Now they want to add mobile app access. The **requirements** have changed, but you're not rethinking the fundamental nature of library management.

**Rethink Example:** Feature phones (you press multiple times on one button to type letters) are no longer viable. Mobile devices completely rethink the interaction model with touchscreens. The concept of "how we interact with phones" fundamentally changes.

> 💡 **Key Point:** Rethink is the most expensive and risky because it can invalidate all lower-level work. Recode is cheapest because it assumes requirements and design are still valid.

---

## Change Implementation Process

When a change is requested, organizations follow one of two paths depending on urgency:

### **Path 1: Normal Change (Planned)**

```mermaid
graph LR
    A["Proposed<br/>Changes"] --> B["Requirements<br/>Analysis"]
    B --> C["Requirements<br/>Updating"]
    C --> D["Update<br/>Development Plan"]
    D --> E["Implement in<br/>Normal Cycle"]
    
    C -.->|if analysis<br/>reveals issues| B
    
    style A fill:#e3f2fd,stroke:#1976d2,color:#1a1a1a
    style B fill:#f3e5f5,stroke:#7b1fa2,color:#1a1a1a
    style C fill:#fce4ec,stroke:#c2185b,color:#1a1a1a
    style D fill:#f1f8e9,stroke:#558b2f,color:#1a1a1a
    style E fill:#fff3e0,stroke:#e65100,color:#1a1a1a
```

Planned changes go through proper analysis. Requirements are analyzed for impact, documented, and integrated into the normal development cycle. This is the ideal approach for non-urgent changes.

### **Path 2: Emergency Change (Unplanned)**

```mermaid
graph LR
    A["Change<br/>Request<br/>Emergency"] --> B["Analyze<br/>Source Code"]
    B --> C["Modify<br/>Source Code"]
    C --> D["Deliver<br/>Modified System"]
    
    style A fill:#ffebee,stroke:#c62828,color:#ffffff
    style B fill:#fce4ec,stroke:#ad1457,color:#1a1a1a
    style C fill:#f3e5f5,stroke:#6a1b9a,color:#1a1a1a
    style D fill:#fff3e0,stroke:#e65100,color:#1a1a1a
```

Emergency changes (critical bug, urgent feature, security vulnerability) bypass normal planning. The developer analyzes the existing code directly and makes a quick fix. This approach is riskier but necessary for emergencies.

> ⚠️ **Exam Trap:** Students confuse the normal process with the emergency process. Know which requirements are handled by each path, and why emergency changes are riskier.

---

## Three Software Change Strategies

Organizations can choose how to handle ongoing change. There are three main strategies:

### **1. Software Maintenance**
The system's fundamental structure remains stable. You fix defects, add small features, adapt to new platforms. The basic architecture doesn't change. 

**When to use:** System is well-designed, relatively young, serves business well. Structure is not a barrier to change.

**Example:** Adding a new payment method to an e-commerce API doesn't require redesigning the entire order processing system if it's already well-architected.

### **2. Architectural Transformation**
The system's architecture changes significantly. You might move from a tightly coupled monolith to distributed microservices. From centralized to peer-to-peer. From file-based to database-driven.

**When to use:** Current architecture is becoming a barrier to change. Every requirement now requires touching every component.

**Example:** Netflix moved from monolithic application to microservices when a single change to one feature required redeploying the entire system.

### **3. Software Re-Engineering**
No new functionality is added. Instead, the system is restructured to **enable future changes** more easily. You reverse-engineer the current system to understand it, alter its structure, and forward-engineer a cleaner version. This is expensive but done when maintenance becomes prohibitively expensive.

**When to use:** Maintenance costs are too high despite the system still being business-critical. Refactoring the structure will pay for itself in future maintenance savings.

**Example:** A 30-year-old COBOL banking system that still handles critical transactions but costs $5M/year to maintain. Re-engineering it to modern architecture might cost $15M upfront but saves $2M/year thereafter.

> 💡 **Key Point:** These three strategies can be applied **separately or together**. You might maintain most of your system while re-engineering one module and transforming the architecture of another. They're not mutually exclusive.

---

## Change Request Form Documentation

When change is requested, it should be formally documented:

**A Change Request Form Includes:**
- ID and date of request
- Requestor name and department
- **Description:** What should change and why
- **Priority:** Critical, High, Medium, Low
- **Type:** New feature, defect fix, performance improvement, adaptation
- **Estimated effort:** How long will this take
- **Risk assessment:** What could go wrong
- **Testing requirements:** How will we verify this works
- **Dependencies:** What other changes must happen first

Good documentation prevents miscommunication and helps prioritize work when dozens of change requests arrive simultaneously.

> 💡 **Key Point:** Good change management process = less rework = lower total costs

---

## Practice Questions

### **Q1: Understanding Type (2 marks)**

> **Q:** "Explain why software changes are inevitable after deployment. Give three reasons from the course material."

**Model Answer:**

Software changes are inevitable because the business environment around software is dynamic. Three key reasons:

1. **New Requirements:** Users discover needs during operation that weren't apparent in initial requirements. A banking system initially handles checking accounts but later needs mortgage support. Business needs evolve continuously.

2. **Business Environment Changes:** External factors force change. Tax laws are modified, regulations change, hardware becomes obsolete requiring platform migration. Companies cannot control these external factors.

3. **Performance and Reliability Improvements:** As technology advances, user expectations increase. A query response time of 5 seconds in 1995 is unacceptable in 2025. Hardware capabilities improve, and systems must leverage them.

These are **why** maintenance costs exceed development costs — software organizations spend 85-90% of effort maintaining and changing systems, not building them initially.

---

### **Q2: Applying Type (4 marks)**

> **Q:** "A library management system was built in 1995 using a file-based data store. Today, users report slow performance, and the organization wants to "upgrade" to a database-driven system. Classify this change type and explain what it means."

**Model Answer:**

This is a **Redesign type change** at the **Design level of abstraction**.

**Why Redesign?** The external requirements haven't changed — the system still manages books, members, loans, and returns. The user-visible functionality remains the same. What's changing is the **design** — specifically, the data model and architecture. Moving from file-based to database-driven is a fundamental redesign of how data is organized and accessed.

**Implications:**
- The system's concept and requirements (Rethink/Respecify levels) are stable
- The design structure (database schema, query methods, transaction handling) must be completely redesigned
- Implementation code will change significantly to use database APIs
- Cost is medium — not as expensive as Rethink (which might invalidate everything), but more expensive than just Recode

This is a good candidate for re-engineering because restructuring the data model will make future maintenance cheaper.

---

### **Q3: Applying Type (3 marks)**

> **Q:** "In an emergency, a critical calculation bug is discovered in production. The bug causes incorrect financial reports. Describe the change implementation process that should be followed."

**Model Answer:**

This is an **Emergency Change**, so follow the **Emergency Change Path**:

1. **Analyze Source Code:** The duty programmer immediately locates the buggy calculation code. They don't have time for formal requirements analysis.

2. **Modify Source Code:** The calculation is fixed directly. If the bug is `tax = amount * 0.18` but should be `tax = amount * 0.18 + surcharge`, the developer fixes it directly.

3. **Deliver Modified System:** The fixed code is immediately recompiled, tested against a few test cases, and deployed to production. Formal documentation might happen later.

4. **Later Verification:** Once the emergency is resolved, a full post-mortem occurs to understand how the bug entered production and how to prevent similar issues.

**Why this process?** For emergencies, the cost of incomplete analysis is lower than the cost of continued incorrect behavior. Formal requirements analysis would take too long when money is being lost every second.

---

*End of File 01*
