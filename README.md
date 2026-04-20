# CSE327 Software Re-Engineering — Midterm Study Notes

**Course:** CSE327 Software Re-Engineering  
**Instructor:** Dr. Junaid Akram  
**Institution:** COMSATS University Islamabad (Lahore Campus)  
**Exam Weight:** Midterm = 25 marks | Terminal = 50 marks | Quizzes = 15 | Assignments = 10  
**Credit Hours:** 3(3,0) — Theory only

---

## 📚 Study Materials Index

| File | Topic | Focus |
|------|-------|-------|
| **01-introduction-and-software-change.md** | Why software changes, types of change, change strategies | Change fundamentals, rethink/respecify/redesign/recode |
| **02-software-evolution.md** | Evolution vs maintenance, Lehman's 8 laws, evolution models | History, 8 laws (MUST MEMORIZE), Rajlich-Bennett phases |
| **03-software-maintenance.md** | 4 types of maintenance, maintenance costs, IEEE 7-phase process | Corrective/adaptive/perfective/preventive, SMLC models |
| **04-reengineering-concepts.md** | Reengineering definition, formula, principles, goals | RE = Reverse Eng + Δ + Forward Eng formula |
| **05-legacy-systems.md** | Legacy system structure (6 components), assessment, categories | Quality vs business value matrix, 6 strategic options |
| **06-reengineering-techniques.md** | Big Bang/Incremental/Evolutionary approaches, 5 phases, tools | Transformation strategy selection, feasibility analysis |
| **07-code-smells.md** | 22 code smells, Fowler's categories, linguistic anti-patterns | Bloaters, OO-abusers, dispensables, couplers, change preventers |
| **08-refactoring.md** | Refactoring definition, 10+ techniques, naming, DRY principle | Extract method, move method, polymorphism, null objects |
| **09-anti-patterns-and-oo-reengineering.md** | Bad design patterns, God class, spaghetti code, evolution patterns | Detection, fixes, visualization tools, refactoring tree |
| **10-re-architecting-and-rewrite.md** | Modularity, SOA, microservices, database migration, rewrite decisions | Service architecture, 4 synchronization approaches |
| **11-past-paper-qa.md** | Complete Midterm SP2025 with full model answers | Q1 (legacy structure), Q2 (LMS architecture), Q3 (refactoring) |

---

## 🎯 How to Use These Notes

### **For Understanding (CLO-1)**
1. Read the definition and explanation sections
2. Study the real-world analogies
3. Review the Mermaid diagrams to visualize concepts
4. Memorize the **Key Point** boxes (💡 marked)

### **For Applying (CLO-2 & CLO-3)**
1. Study the Q2 and Q3 sections in file 11-past-paper-qa.md first
2. Practice identifying code smells in files 07-code-smells.md
3. Work through refactoring examples in file 08-refactoring.md
4. Try the practice questions at the end of each file
5. Attempt past paper questions without looking at answers first

### **Time Management**
- **Week 1:** Read files 01-05 (foundational concepts)
- **Week 2:** Read files 06-10 (techniques and patterns)
- **Week 3:** Study file 11 (past papers) and do practice questions
- **Final Week:** Review key points, do timed practice exams

---

## 📋 Exam Pattern Summary

### **Q1: Understanding Type (5 marks)**
**Pattern:** Definition + Elaboration  
**Tested Topics:**
- Legacy system structure (6 components)
- Software change types (rethink/respecify/redesign/recode)
- Maintenance categories (corrective/adaptive/perfective/preventive)
- Lehman's 8 laws (MUST know all 8 names)
- Reengineering definition and formula

**Exam Tip:** Expect 2+3 split — 2 marks for quick definition, 3 marks for detailed explanation with examples.

---

### **Q2: Applying Type (10 marks)**
**Pattern:** Scenario Given → Recommend Approach + Justify + Design

**Typical Scenario:** Legacy system with problems (monolith, tight coupling, outdated tech, hardcoded rules)

**You Must Do:**
1. **Recommend a re-engineering approach:** Big Bang / Incremental / Evolutionary (justify why)
2. **Propose architecture model:** Monolithic / Modular / SOA / Microservices (with pros/cons)
3. **Draw the architecture:** API gateway, services, databases, communication links
4. **Suggest database migration:** Share existing DB vs create new DB vs synchronization approach

**Exam Tip:** Expect 5+5 split — first 5 marks for architecture recommendation and diagram, second 5 marks for database migration strategy.

---

### **Q3: Applying Type (10 marks)**
**Pattern:** Code Snippet Given → Identify Smells → Refactor → Explain

**You Will Be Given:** C++ or Java code (10-20 lines) with code smells embedded

**You Must Do:**
1. **Identify 2-3 smells by name:** (e.g., Data Class, Long Method, Magic Number, God Class, Feature Envy)
2. **Refactor the code:** Write improved version showing your fixes
3. **Explain each change:** What you changed, why, what principle/smell you fixed

**Exam Tip:** Expect 2+6+2 split — 2 marks identify smells, 6 marks refactored code, 2 marks explanation.

---

## 🔑 Key Definitions to Memorize

### **Software Change**
The modification of software after deployment to meet new requirements, fix errors, or adapt to changing environments.

### **Software Maintenance**
Activities required to provide cost-effective support to a program after deployment; preserves system from failure.

### **Software Evolution**
Continuous change of software from lesser to higher state; includes both maintenance and new functionality.

### **Re-Engineering**
The examination, analysis, and restructuring of an existing software system to reconstitute it in a new form without changing its external behavior.

### **Code Smell**
A structural characteristic that may indicate a code or design problem making software hard to evolve and maintain; NOT a bug, but a signal for refactoring.

### **Refactoring**
The process of changing the internal structure of software to make it easier to understand and maintain WITHOUT changing its observable behavior.

### **Legacy System**
A large software system that resists modification and evolution, is vital to the organization, and is difficult to maintain due to age, poor documentation, and accumulated changes.

### **Anti-Pattern**
A poor solution to a recurring design problem that results in negative consequences for the software system's maintainability and evolution.

---

## 📐 Reengineering Formula

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   Reengineering = Reverse Engineering + Δ + Forward Engineering │
│                                                                 │
│   Where Δ (Delta) = Alteration = The Change Made to the System  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Reverse Engineering:** Examining the system to create a more abstract representation (understanding ONLY — no change)

**Δ (Alteration):** Making changes at the appropriate abstraction level (addition, deletion, modification of components)

**Forward Engineering:** Traditional process of designing and implementing from high-level representations (traditional software development)

---

## ✅ Exam Readiness Checklist

- [ ] I can define all 8 of Lehman's laws and give examples for each
- [ ] I can explain the 4 types of software maintenance with real examples
- [ ] I can recite the reengineering formula and explain each component
- [ ] I can identify code smells by name from code snippets
- [ ] I can refactor code and explain why each change improves it
- [ ] I can distinguish between Big Bang, Incremental, and Evolutionary approaches
- [ ] I can describe the 6 components of a legacy system
- [ ] I can recommend appropriate strategies for managing different legacy systems
- [ ] I can design microservices architecture for a given monolith
- [ ] I can choose and justify any of 4 database migration strategies
- [ ] I can classify code smells and explain how to fix each category

---

## 🚀 Quick Reference: Lehman's 8 Laws

These WILL appear on your exam — memorize all 8.

1. **Continuing Change** — System becomes less satisfying unless continually adapted
2. **Increasing Complexity** — System complexity increases unless effort is spent reducing it
3. **Self-Regulation** — Evolution process is self-regulating; trends are self-stabilizing
4. **Conservation of Organizational Stability** — Average amount of work per release stays constant
5. **Conservation of Familiarity** — Content of successive releases is statistically stable
6. **Continuing Growth** — Functionality increases over time to meet user needs
7. **Declining Quality** — System loses quality unless design is maintained and adapted
8. **Feedback System** — Successful evolution requires multi-loop, multi-agent, multi-level feedback

> 💡 **Mnemonic:** "Can I See Change, Grow and Feel Better" (1-2-3-4-5-6-7, 8 is about feedback)

---

## 📝 Four Types of Maintenance

| Type | Purpose | Example | Cost Level |
|------|---------|---------|-----------|
| **Corrective** | Fix defects reported by users | Fixing a calculation error in production | Medium |
| **Adaptive** | Adapt to changing environment | Updating for new OS version | Medium-High |
| **Perfective** | Improve functionality/performance for long-term use | Adding new features, improving reliability | High (~50% of effort) |
| **Preventive** | Prevent future problems | Refactoring before issues occur | Low-Medium (~5% of effort) |

---

## 📊 Three Re-Engineering Transformation Approaches

| Aspect | Big Bang | Incremental | Evolutionary |
|--------|----------|-------------|--------------|
| **What Changes** | Entire system at once | System sections gradually | Continuous improvement |
| **Risk Level** | Highest | Moderate | Lowest |
| **Timeline** | Long single project | Multiple interim versions | Ongoing process |
| **Downtime Required** | Yes (significant) | Minimal | None |
| **When to Use** | Urgent complete overhaul | Large modular legacy systems | Stable systems needing gradual change |
| **Challenge** | Single point of failure if it fails | Interim versions may not integrate smoothly | Identifying functions across codebase |

---

## 🔴 Legacy System Categories (2x2 Matrix)

| Quality | Business Value | Category | Strategy |
|---------|----------------|----------|----------|
| **Low** | **Low** | Should be scrapped | Discard completely |
| **Low** | **High** | Critical but broken | Re-engineer or replace with COTS |
| **High** | **Low** | Not critical | Continue maintenance; scrap if expensive to change |
| **High** | **High** | Must keep | Continue normal maintenance; high quality = stable |

---

## 📚 Study Tips for Success

1. **Memorize the 8 Lehman's Laws** — You'll lose marks if you miss one
2. **Practice Q3 Code Refactoring** — This requires hands-on practice; don't just read examples
3. **Draw Diagrams** — For Q2, you must draw the architecture; practice your drawing skills
4. **Know the Terminology** — Distinguish between terms (evolution vs maintenance, refactoring vs rewriting)
5. **Understand Why** — Don't just memorize; understand WHY each principle/pattern matters
6. **Use Real Examples** — When explaining, reference the past paper examples (Library Management System, circuit board program)
7. **Time Your Practice** — Do full-length practice exams under time pressure

---

## 🎓 Good Luck!

This guide covers everything tested in CLO-1, CLO-2, and CLO-3. Focus on understanding concepts deeply (not memorizing), practice code refactoring, and familiarize yourself with the past paper questions.

**Your goal:** Be able to explain any concept to someone else (teaching is the best learning method).

---

*Last Updated: April 2025 | For CSE327 Midterm Exam*
