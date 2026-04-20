# 09 Anti-Patterns and Object-Oriented Re-Engineering

> **Learning Outcomes:** Distinguish anti-patterns from code smells, understand major anti-patterns (Blob/God Class, Spaghetti Code), learn architectural problems, and apply OO principles to fix poor designs.

---

## What are Anti-Patterns?

**Definition:** "Poor solutions to recurring design and implementation problems."

Anti-patterns are **wrong ways** to solve common problems. They're reusable patterns that lead to negative consequences. Unlike design patterns (good solutions), anti-patterns are documented bad solutions so you can recognize and avoid them.

**Key differences from code smells:**
- **Code smell:** Granular issue (a method, a few lines, local problem)
- **Anti-pattern:** Architectural/design issue (whole subsystem, affects many components, systemic problem)

**Example:**
- Code smell: Feature Envy (method accessing another class's data)
- Anti-pattern: God Class (whole class doing too much)

---

## Why Good Developers Write Bad Software

Even experienced developers find themselves implementing anti-patterns. Three reasons:

1. **Requirements change over time.** You built something for requirements A. Now requirements changed to B. Your original solution no longer fits, but you didn't refactor. Now it's an anti-pattern.

2. **Time and money cause shortcuts.** Deadline pressure forces quick solutions. Quick solutions often become anti-patterns. You plan to refactor later. You don't.

3. **You learn better ways after the fact.** You implement a pattern that seemed good at the time. Later you discover a better approach. But by then, the bad pattern is everywhere in your codebase.

> 💡 **Key Point:** Anti-patterns usually develop gradually, not by deliberate bad design. They're the result of pragmatic choices under pressure.

---

## Two Core Questions of Anti-Pattern Study

1. **How do we fix our software?** Recognize anti-patterns early, refactor before they become systemic problems.

2. **How do we know our software is "bad" when it still works?** Software can work perfectly but be poorly designed. We measure "badness" in maintenance costs,risk, and evolution difficulty — not in correctness.

---

## Common Architectural Problems (Pre-Anti-Pattern Issues)

Before full anti-patterns crystallize, systems exhibit these problems:

1. **Insufficient Documentation** — Non-existent or out-of-date documentation. Knowledge stuck in people's heads.

2. **Improper Layering** — Too few layers (everything tangled) or too many layers (bureaucratic), causing coupling.

3. **Lack of Modularity** — Components not clearly separated. Changing one affects many others.

4. **Strong Coupling** — High interdependencies between components. Changes ripple everywhere.

5. **Duplicated Code** — Same logic in multiple places. Copy-paste-edit and lack of refactoring.

6. **Refactoring Opportunities Missed:**
   - Misuse of inheritance (wrong base class chosen)
   - Missing inheritance (similar code should use inheritance)
   - Misplaced operations (methods in wrong classes)
   - Violation of encapsulation (accessing internals directly)
   - Class abuse (using classes as namespaces)

---

## Major Anti-Patterns for Exam

### **ANTI-PATTERN 1: BLOB / GOD CLASS** (Most Important)

**Definition:** One very large class doing too much. The class is so large and does so many things that it's a point of failure for the entire system.

**Symptoms:**
- Class with 50+ methods, many instance variables
- Low cohesion (methods do unrelated things)
- Lack of OO design (one huge monolithic class instead of many cooperating classes)
- Class name is vague ("Manager," "Processor," "System," "Handler")

**Consequences:**
- Lost OO advantage — system is still procedural despite using OO language
- Too complex to reuse — depends on everything
- Too complex to test — too many things to test
- Expensive to load — loading one small piece requires loading entire God Class
- Single point of failure — bug in God Class affects entire system

**Visual representation:**
```mermaid
graph TB
    GOD["🐋 GOD CLASS<br/>(5000 lines of code)<br/>50+ methods<br/>20+ fields<br/>Low cohesion<br/>Handles everything<br/>in the system"]
    
    C1["Customer<br/>(100 lines)"]
    C2["Order<br/>(80 lines)"]
    C3["Payment<br/>(120 lines)"]
    
    GOD -.->|should be split into| C1
    GOD -.->|should be split into| C2
    GOD -.->|should be split into| C3
    
    style GOD fill:#ff6b6b,stroke:#c92a2a,color:#ffffff
    style C1 fill:#d3f9d8,stroke:#2b8a3e,color:#1a1a1a
    style C2 fill:#d3f9d8,stroke:#2b8a3e,color:#1a1a1a
    style C3 fill:#d3f9d8,stroke:#2b8a3e,color:#1a1a1a
```

**Real-world example:** A MonitoringSystem class with 2000+ lines covering system monitoring, logging, alerting, dashboard generation, data aggregation, performance tracking — all in ONE class.

**Fix:** Extract Class pattern — break God Class into multiple focused classes:
1. Identify groups of related methods
2. Create new class for each group
3. Move methods and fields to appropriate classes
4. Update other classes to use the new delegation

**Example refactoring:**
```cpp
// BEFORE: God Class
class OrderProcessor {
    // Customer methods
    bool verifyCustomer() { ... }
    void storeCustomer() { ... }
    
    // Payment methods
    bool processPayment() { ... }
    void logTransaction() { ... }
    
    // Shipping methods
    void calculateShipping() { ... }
    void printLabel() { ... }
    
    // Reporting methods
    void generateReport() { ... }
    void sendEmail() { ... }
    
    // ... 30 more methods doing different things
};
```

**AFTER: Decomposed Classes**
```cpp
class Customer {
    bool verify() { ... }
    void store() { ... }
};

class PaymentProcessor {
    bool processPayment() { ... }
    void logTransaction() { ... }
};

class ShippingCalculator {
    void calculateShipping() { ... }
    void printLabel() { ... }
};

class OrderReporter {
    void generateReport() { ... }
    void sendEmail() { ... }
};

class OrderProcessor {
    Customer customer;
    PaymentProcessor payment;
    ShippingCalculator shipping;
    OrderReporter reporter;
    
    void processOrder() {
        customer.verify();
        payment.processPayment();
        shipping.calculateShipping();
        reporter.generateReport();
    }
};
```

**What improved:**
- Each class has one responsibility
- Classes are reusable (PaymentProcessor can be used elsewhere)
- Classes are testable (test PaymentProcessor independently)
- Easier to understand (small, focused classes)
- Lower risk when changing (change affects fewer things)

---

### **ANTI-PATTERN 2: SPAGHETTI CODE**

**Definition:** Code with many control flow paths, little structure, no clear logic. Like uncooked spaghetti — tangled, hard to follow.

**Symptoms:**
- Many object methods with no parameters (bad design)
- Lack of inheritance and polymorphism (not using OO)
- Lack of structure (no clear pattern)
- Low cohesion (methods do unrelated things)
- Procedural thinking in an OO language (using classes like namespaces)

**Consequences:**
- Very predictable usage pattern — you must understand the entire system to use one part
- Code difficult to reuse — can't extract one part without the rest
- OO benefits lost — despite using OO language, system is procedural
- Follow-on maintenance worsens problem (poor structure → harder to change → changes make it worse)

**Real-world example:** A class with 100 methods, each calling 5-6 other methods, with no clear entry point, using global state and side effects everywhere.

**Fix:** Extract Method, introduce proper classes, add inheritance/polymorphism:

```cpp
// BEFORE: Spaghetti Code
class ProcessOrder {
    void process() {
        int status = 1;
        string msg;
        
        if (status == 1) getCustomer();
        if (status == 1) validateCustomer();
        if (status == 1) getCreditCard();
        if (status == 1) validateCard()
        if (status == 1) getInventory();
        if (status == 1) checkStock();
        // ... 50 more if statements, no clear structure
    }
};
```

**AFTER: Structured with Clear Phases**
```cpp
class OrderProcessor {
    void process() {
        Customer customer = getAndValidateCustomer();
        PaymentMethod payment = getAndValidatePayment();
        verifyInventory();  // Phase 1: Validation
        chargeCustomer(payment);  // Phase 2: Payment
        shipOrder();  // Phase 3: Fulfillment
        notifyCustomer();  // Phase 4: Notification
    }
    
    private Customer getAndValidateCustomer() { ... }
    private PaymentMethod getAndValidatePayment() { ... }
    private void verifyInventory() { ... }
    private void chargeCustomer(PaymentMethod payment) { ... }
    private void shipOrder() { ... }
    private void notifyCustomer() { ... }
};
```

---

## OO-Specific Bad Design Patterns

### **Pattern 1: Inappropriate Naming**
Names don't reflect what code does. Method named `getData()` but calculates complex business logic.

**Fix:** Rename methods to accurately reflect what they do.

---

### **Pattern 2: Misuse of Inheritance**
Using inheritance when composition would be better, or inheriting from wrong class.

**Example (Bad):**
```cpp
class Stack : public Vector {  // Stack IS-A Vector? Wrong!
    // Inherits 100 Vector methods, uses maybe 5
};
```

**Fixed:**
```cpp
class Stack {  // Stack HAS-A Vector
    private Vector items;
    void push(int x) { items.add(x); }
    int pop() { return items.removeLast(); }
};
```

---

### **Pattern 3: Missing Inheritance**
Similar classes with duplicated code should use inheritance but don't.

**Example (Bad):**
```cpp
class Manager {
    string name, salary, department;
    void print() { cout << name << salary << department; }
};

class Employee {
    string name, salary, department;  // Duplicated!
    void print() { cout << name << salary << department; }  // Duplicated!
};
```

**Fixed:**
```cpp
class Person {
    string name, salary, department;
    virtual void print() { cout << name << salary << department; }
};

class Manager : public Person { };
class Employee : public Person { };
```

---

### **Pattern 4: Misplaced Operations**
Methods in wrong class. Should be in a different class based on data access.

**Example:** Customer.calculateDiscount() should be in Order (when called with an Order).

---

### **Pattern 5: Violation of Encapsulation**
Accessing object internals directly instead of through interface. Using public fields or friend declarations (C++).

**Example (Bad):**
```cpp
class Employee {
public:
    float salary;  // Public field - anyone can modify!
    int yearsWorked;
};

void giveRaise(Employee emp) {
    emp.salary *= 1.05;  // Direct access - dangerous!
}
```

**Fixed:**
```cpp
class Employee {
private:
    float salary;
    int yearsWorked;
    
public:
    void giveRaise(float percent) {
        salary *= (1 + percent/100);
        // Validation, logging, other business logic possible
    }
};
```

---

### **Pattern 6: Class Abuse**
Using classes purely as namespaces (static methods collection) instead of modeling domain concepts.

**Example (Bad):**
```cpp
class UtilityFunctions {  // Not a real concept; just a grouping
    static float calculateTax(float amount) { ... }
    static void logEvent(string msg) { ... }
    static float convertCurrency(float amount) { ... }
};
```

Better (but still not ideal):
```cpp
namespace utility {
    float calculateTax(float amount) { ... }
    void logEvent(string msg) { ... }
    float convertCurrency(float amount) { ... }
}
```

---

## Evolution Patterns and Visual Smells (Code Evolution Over Versions)

By analyzing how classes change across software versions, you can spot patterns:

| Pattern | Description | Meaning | Action |
|---------|-------------|---------|--------|
| **Dead Code** | Class exists 1-2 versions, disappears | Tried idea, abandoned | Remove it safely |
| **Persistent Dead Code** | Exists throughout lifecycle | No one dares remove it | Investigate; if safe, remove |
| **Pulsar** | Grows and shrinks repeatedly | System hotspot, frequently changing | Refactor, reduce coupling |
| **Supernova** | Sudden large increase in size | Massive feature addition or becomes data holder | Decompose into smaller classes |
| **White Dwarf** | Small, lost functionality | Possibly dead code | Remove or inline |
| **Red Giant** | Permanently large across versions | Permanent God Class | Extract Class pattern |
| **Idle** | Constant size over versions | Possibly good code (OK) or unused code (bad) | Evaluate necessity |

---

## Code Smell Detection Tools

Several tools help detect anti-patterns and smells:

- **JDeodorant** — Eclipse plugin detecting Long Method, Feature Envy, God Class, Type Checking, State Checking smells
- **SonarQube** — Continuous code quality analysis, large catalog of detectable issues
- **PMD** — Static analysis tool with configurable rules
- **Moose/MooseFinder** — Visualization-based analysis showing evolution patterns

---

## Practice Questions

### **Q1: Understanding Type (2 marks)**

> **Q:** "Define anti-pattern and explain how it differs from a code smell."

**Model Answer:**

**Anti-Pattern:** A poor solution to a recurring design problem; a documented bad design pattern showing negative consequences.

**Code Smell:** A structural indicator that might signal a problem; granular issue in a method or class.

**Key difference:**
- **Scope:** Smell is local (one method/class); Anti-pattern is systemic (affects architecture)
- **Scale:** Smell is granular; Anti-pattern is large-scale
- **Impact:** Smell makes future changes expensive; Anti-pattern makes system nearly impossible to change

**Example:**
- Smell: Feature Envy (method accessing another class's data)
- Anti-pattern: God Class (entire class doing too much)

---

### **Q2: Applying Type (4 marks)**

> **Q:** "Describe the Blob/God Class anti-pattern. What are its symptoms and how would you refactor it?"

**Model Answer:**

**What is Blob/God Class:** One very large class doing too much; low cohesion; violates Single Responsibility Principle.

**Symptoms:**
- 50+ methods, 20+ fields
- Vague name: "Manager," "System," "Processor"
- Multiple unrelated responsibilities
- Hard to test, hard to reuse, hard to understand

**Real example:** OrderManager class with 100 methods: handles customer info, inventory, payments, shipping, reporting, logging — everything related to orders.

**Refactoring approach (Extract Class):**
1. Identify groups of related methods (customer methods, payment methods, shipping methods, etc.)
2. Create separate class for each group
3. Move methods and fields to appropriate classes
4. Update God Class to delegate to new classes

**After refactoring:**
- CustomerHandler class (handles customer info)
- PaymentProcessor class (handles payments)
- ShippingCalculator class (handles shipping)
- OrderReporter class (handles reports)
- OrderManager class (coordinates the above)

**Benefits:**
- Each class is small and focused
- Easy to test independently
- Easy to reuse classes in other contexts
- Easy to change one aspect without affecting others

---

*End of File 09*
