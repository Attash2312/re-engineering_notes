# 08 Refactoring

> **Learning Outcomes:** Define refactoring precisely, learn 10+ refactoring techniques with before/after examples, understand when to and when NOT to refactor, and master the connection between code smells and refactoring fixes.

---

## Definition of Refactoring

**"The process of making a change to the internal structure of software to make it easier to understand and cheaper to modify WITHOUT changing its observable behavior."**

### **Two Mandatory Aspects**

1. **Must preserve observable behavior:** External functionality must remain identical. System must work exactly the same from user/caller perspective. Verified through regression testing.

2. **Must improve internal structure:** Make code easier to understand, reduce complexity, improve maintainability.

**Key insight:** Refactoring is NOT adding new features. It's restructuring existing code. NOT bug fixing (that's fixing broken behavior). NOT optimization (that changes performance requirements). Pure internal improvement.

---

## Goals of Refactoring

Why do it? Eight goals from the literature:

1. **Reduce code size** — Remove duplication, eliminate dead code
2. **Restructure confusing code** — Make tangled code linear and clear
3. **Improve maintainability** — Make future changes easier
4. **Remove duplicate code** — DRY principle (Don't Repeat Yourself)
5. **Simplify code** — Reduce complexity
6. **Make code easier to understand** — Clear naming, explicit structure
7. **Help find defects** — Understanding code while refactoring often reveals bugs
8. **Add flexibility for faster future development** — Good structure enables quick changes

---

## When to Refactor

Three triggers that indicate refactoring is needed:

### **1. When Adding a Function**
Existing code structure doesn't allow easy feature addition. Before adding the feature, refactor the code to make the feature addition trivial.

**Example:** You need to add monthly rate calculation. Current code has annual rate calculation scattered across five methods. Refactor to consolidate rate calculation logic first, then add monthly version.

### **2. When Fixing a Bug**
Bug report signals code wasn't clear enough to prevent the bug. During fixing, refactor the area to make it clearer so similar bugs don't occur.

**Example:** Bug: "Transfer doesn't work for accounts in foreign currency." Fix: Refactor currency handling to be explicit and centralized rather than scattered.

### **3. When Code Review or Metrics Spot a Problem**
Code review identifies smell, or automated tool reports high complexity. Use this as trigger to refactor.

**Example:** Tool reports: "calculateTax() has cyclomatic complexity = 12." Refactor to reduce complexity.

---

## When NOT to Refactor

Refactoring is not always the right choice:

- **When deadline is imminent.** Refactoring takes time for no visible feature. Don't refactor week before release.

- **Don't refactor every spaghetti code you come across.** Choose your battles. Focus on code you'll touch again.

- **Don't plan days of refactoring for its own sake.** Refactoring should be part of implementing a feature or fixing a bug, not a standalone activity.

- **Make refactoring part of regular development.** Small, continuous refactoring. Not big refactoring project separate from features.

- **Don't refactor the first time you write code.** Write it first (get it working), then refactor if needed.

---

## Costs and Dangers of Refactoring

### **Costs**

1. **Language/Environment:** Basic text modifications (rename variable, rename method) usually cheap because IDE supports automated refactoring

2. **Testing:** Requires testing after each small modification. Without good test coverage, refactoring is risky.

3. **Documentation:** Updating docs after refactoring is often forgotten and underestimated.

### **Dangers**

1. **Can introduce bugs** — Modifying software always has risk. Careless refactoring breaks things.

2. **Management perception** — Managers see: adds risk, expensive, no customer-visible benefit, requires retesting. They ask: "Why are we doing this?"

3. **The visibility problem** — Users don't see refactoring benefits (no new features). But they see refactoring costs (delays, bugs). Hence resistance.

**Mitigation:** Regression testing catches most bugs. Refactoring incrementally (small changes) reduces risk. Include refactoring as part of feature development (visible value).

---

## Catalog of Essential Refactoring Techniques

### **Technique 1: Extract Method** (Most fundamental)

**When to use:** Code fragment can be grouped together into a meaningful unit.

**How:** Create new method, give it a name that explains purpose, call it from original location.

**Example (Before):**
```cpp
void printOwing(float amount) {
    printBanner();
    
    // Print details...
    cout << "Amount owed: " << amount << endl;
    cout << "Due date: " << dueDate << endl;
    cout << "Interest: " << amount * 0.05 << endl;
}
```

**After:**
```cpp
void printOwing(float amount) {
    printBanner();
    printDetails(amount);
}

void printDetails(float amount) {
    cout << "Amount owed: " << amount << endl;
    cout << "Due date: " << dueDate << endl;
    cout << "Interest: " << amount * 0.05 << endl;
}
```

**What improved:** `printOwing()` is now clearer. The detail-printing responsibility is extracted.

---

### **Technique 2: Move Method**

**When to use:** Method uses or is heavily used by more features of another class than its own.

**How:** Create method in the class it belongs in, delegate or remove from original.

**Example (Before):**
```cpp
class AccountHolder {
    float getNumberOfOverdraftMonths() {  // Why in AccountHolder?
        return account.monthsOverdrawn;   // Accessing account's data
    }
};
```

**After:**
```cpp
class BankAccount {
    float getNumberOfOverdraftMonths() {  // Belongs here
        return monthsOverdrawn;
    }
};

class AccountHolder {
    BankAccount account;
    float getNumberOfOverdraftMonths() {
        return account.getNumberOfOverdraftMonths();  // Delegate
    }
};
```

**What improved:** Method is in class it belongs in. Clearer responsibility.

---

### **Technique 3: Introduce Null Object**

**When to use:** Code contains many null checks scattered throughout.

**How:** Create null object (special case object) that does "the right thing" for null.

**Example (Before):**
```cpp
string getName(Customer customer) {
    if (customer == null) {
        return "occupant";
    } else {
        return customer.getName();
    }
}

// Similar check in 10 other places...
```

**After:**
```cpp
class NullCustomer : public Customer {
    string getName() override {
        return "occupant";
    }
};

// Now, every Customer object (including NullCustomer) has getName()
string getName(Customer customer) {
    return customer.getName();  // No null check needed!
}
```

**What improved:** Eliminated scattered null checks. Code is simpler.

---

### **Technique 4: Consolidate Conditionals**

**When to use:** Multiple conditions all leading to same result.

**How:** Combine into one condition using AND/OR.

**Example (Before):**
```cpp
if (age > 65) return true;
if (age < 18) return true;
if (status == DISABLED) return true;
if (status == VETERAN) return true;
return false;
```

**After:**
```cpp
if (age > 65 || age < 18 || status == DISABLED || status == VETERAN) {
    return true;
}
return false;
```

**Or better:**
```cpp
return isEligibleForDiscount();  // Extract into named method

bool isEligibleForDiscount() {
    return age > 65 || age < 18 || status == DISABLED;
}
```

**What improved:** Logic is consolidated and named clearly.

---

### **Technique 5: Decompose Conditional**

**When to use:** Complex if-then-else is hard to understand.

**How:** Extract condition and branches into named methods.

**Example (Before):**
```cpp
float charge(Date date, int quantity) {
    if (date.isSummer(date) && quantity > 100) {
        return summerRate * quantity * 0.95;  // Summer discount
    } else if (!date.isSummer(date) && quantity > 50) {
        return winterRate * quantity * 0.90;  // Winter discount
    } else {
        return regularRate * quantity;
    }
}
```

**After:**
```cpp
float charge(Date date, int quantity) {
    if (isSummer(date)) {
        return summerCharge(quantity);
    } else {
        return winterCharge(quantity);
    }
}

private boolean isSummer(Date date) {
    return date.isSummer();
}

private float summerCharge(int quantity) {
    return quantity > 100 ? summerRate * quantity * 0.95 : summerRate * quantity;
}

private float winterCharge(int quantity) {
    return quantity > 50 ? winterRate * quantity * 0.90 : winterRate * quantity;
}
```

**What improved:** Logic is explicit and named. Easy to understand and test.

---

### **Technique 6: Extract Class**

**When to use:** Large class doing too many things.

**How:** Create new class with related fields/methods extracted from original.

**Example (Before):**
```cpp
class Order {
    string customerName, address, phone, email;
    float amount;
    // ...other order fields
    
    void sendEmail() { /* uses email, customerName */ }
    void printLabel() { /* uses address, customerName */ }
    void recordSale() { /* uses amount */ }
    // ...20 more methods
};
```

**After:**
```cpp
class Customer {
    string name, address, phone, email;
    void sendEmail() { /* */ }
    void printLabel() { /* */ }
};

class Order {
    Customer customer;
    float amount;
    void recordSale() { /* */ }
};
```

**What improved:** Responsibilities are separated. Classes have clear concerns.

---

### **Technique 7: Replace Parameter with Method**

**When to use:** Long parameter list can be reduced by calling another method.

**How:** Remove parameter, call method inside to get value.

**Example (Before):**
```cpp
float getPrice(Product product, int quantity, float basePrice) {
    if (quantity > 100) {
        return basePrice * 0.90;
    } else {
        return basePrice;
    }
}

// Called as:
float price = getPrice(product, 50, product.basePrice);  // basePrice parameter unnecessary
```

**After:**
```cpp
float getPrice(Product product, int quantity) {
    float basePrice = product.getBasePrice();  // Get it inside
    if (quantity > 100) {
        return basePrice * 0.90;
    } else {
        return basePrice;
    }
}

// Called as:
float price = getPrice(product, 50);  // Simpler call
```

**What improved:** Method signature is simpler. Less parameter passing.

---

### **Technique 8: Replace Switch with Polymorphism**

**When to use:** Switch statement distinguishes between types and calls different code.

**How:** Create subclasses, each overriding method with type-specific implementation.

**Example (Before):**
```cpp
string getSkin(string animalType) {
    switch(animalType) {
        case "mammal": return "fur";
        case "bird": return "feathers";
        case "reptile": return "scales";
    }
}
```

**After:**
```cpp
class Animal {
    virtual string getSkin() = 0;
};

class Mammal : public Animal {
    string getSkin() override { return "fur"; }
};

class Bird : public Animal {
    string getSkin() override { return "feathers"; }
};

class Reptile : public Animal {
    string getSkin() override { return "scales"; }
};

// No switch needed. Use polymorphism:
Animal* animal = new Mammal();
cout << animal->getSkin();  // Calls correct version
```

**What improved:** No switch. Adding new animal type requires new class, not modifying existing code.

---

### **Technique 9: Replace Inheritance with Delegation**

**When to use:** Subclass uses only part of superclass (Refused Bequest).

**How:** Create field of superclass type in subclass; delegate to it instead of inheriting.

**Example (Before):**
```cpp
class Stack : public Vector {  // Stack IS-A Vector? Wrong!
    // Vector has 100 methods; Stack uses only push, pop, peek
    // Refuses most of Vector's methods (smells like Refused Bequest)
};
```

**After:**
```cpp
class Stack {  // Stack HAS-A Vector (composition)
    private Vector items;
    
    void push(int x) { items.add(x); }
    int pop() { return items.removeLast(); }
    int peek() { return items.getLast(); }
};
```

**What improved:** Clear that Stack uses Vector internally. Doesn't pretend to be a Vector.

---

### **Technique 10: Introduce Parameter Object**

**When to use:** Multiple parameters representing related values.

**How:** Create object grouping the parameters.

**Example (Before):**
```cpp
float calculatePrice(string productId, int quantity, 
                     float basePrice, float taxRate,
                     string shippingMethod,
                     float shippingCost) {
    // ...
}
```

**After:**
```cpp
class PricingRequest {
    string productId;
    int quantity;
    float basePrice;
    float taxRate;
    string shippingMethod;
    float shippingCost;
};

float calculatePrice(PricingRequest request) {
    // ...
}
```

**What improved:** Method signature simpler. Parameters grouped logically.

---

## Named Constants Replace Magic Numbers

**Example (Before):**
```cpp
float tax = amount * 0.18;  // What is 0.18? Tax rate? Hard to know
```

**After:**
```cpp
const float TAX_RATE = 0.18;
float tax = amount * TAX_RATE;  // Clear!
```

**What improved:** Self-documenting. Easy to change tax rate in one place.

---

## DRY Principle: Don't Repeat Yourself

Never copy-paste code. Extract common logic into a single method.

**Example (Bad):**
```cpp
// In ReportA:
float sum = 0;
for (int i = 0; i < arrayA.length; i++) {
    sum += arrayA[i];
}
float avg = sum / arrayA.length;

// In ReportB:
float sum = 0;
for (int i = 0; i < arrayB.length; i++) {
    sum += arrayB[i];
}
float avg = sum / arrayB.length;  // Duplicated!
```

**Fixed:**
```cpp
float calculateAverage(float[] array) {
    float sum = 0;
    for (int i = 0; i < array.length; i++) {
        sum += array[i];
    }
    return sum / array.length;
}

// Use it:
float avgA = calculateAverage(arrayA);
float avgB = calculateAverage(arrayB);
```

**What improved:** No duplication. Change algorithm once; both uses updated.

---

## Practice Questions

### **Q1: Understanding Type (2 marks)**

> **Q:** "Define refactoring. What are the two mandatory aspects of refactoring?"

**Model Answer:**

Refactoring is the process of making a change to the internal structure of software to make it easier to understand and cheaper to modify WITHOUT changing its observable behavior.

Two mandatory aspects:

1. **Must preserve observable behavior:** The system must work exactly the same from the user/caller perspective. External functionality is unchanged. Verif through regression testing.

2. **Must improve internal structure:** Make code easier to understand, reduce complexity, improve maintainability. Internal quality improves.

Key insight: Refactoring is NOT adding features (that's enhancement), NOT fixing bugs (that's defect correction), NOT optimizing (that changes performance requirements). Pure internal improvement while behavior stays identical.

---

### **Q2: Applying Type (3 marks)**

> **Q:** "Given a method with 8 parameters, suggest a refactoring approach and explain why it improves the code."

**Model Answer:**

**Approach:** Introduce Parameter Object

**How:** Group related parameters into an object.

**Before:**
```
method(custName, custAddr, custPhone, 
       prodId, quantity, price,
       shippingMethod, rushDelivery)
```

**After:**
```
method(CustomerInfo customer, OrderInfo order)
    where CustomerInfo groups (name, addr, phone)
    and OrderInfo groups (prodId, quantity, price, shipping, rush)
```

**Why it improves code:**
1. Method signature is simpler (2 parameters vs 8)
2. Related parameters grouped logically
3. Easier to add new related parameters (just add to object, not to method signature)
4. Object can add validation, getters/setters
5. Method intent clearer (takes customer info and order info)

---

*End of File 08*
