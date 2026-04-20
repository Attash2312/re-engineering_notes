# 07 Code Smells

> **Learning Outcomes:** Define code smells and distinguish them from bugs, identify Fowler's 22 code smell categories, learn detection methods and fixes, understand linguistic anti-patterns, and prepare for Q3 exam code refactoring scenarios.

---

## What is a Code Smell?

A code smell is not a bug. A code smell is a **hint that something has gone wrong** somewhere in your code which **may cause problems** making software hard to evolve and maintain.

### **Three Definitions**

1. **Informal:** "Any symptom indicating something wrong"

2. **Practical:** "A hint that something has gone wrong somewhere in your code which may cause problems"

3. **Academic (Martin Fowler):** "Structural characteristics of software that may indicate a code or design problem that makes software hard to evolve and maintain, and may trigger refactoring of code"

### **Critical Distinction: Code Smell ≠ Bug**

| Code Smell | Bug |
|-----------|-----|
| Code works correctly | Code does not work correctly |
| Produces correct output | Produces wrong output or crashes |
| Problem is in design/structure | Problem is in logic |
| Doesn't break anything now | Broken now |
| Makes future changes hard | Doesn't prevent using it now |
| Should be refactored | Must be fixed immediately |

**Example:** Method named `getData()` that actually calculates complex business logic is a code smell (misleading name, violates single responsibility). But it works — if you call it, you get correct data. It's a smell, not a bug.

**Another example:** Field `public int[] employee_salary` directly exposed is a code smell (violates encapsulation). It works fine, but it's bad design for future changes.

> ⚠️ **Exam Trap:** Students sometimes say "this code has a bug." Look carefully: does it produce wrong results? If the results are correct, it's a SMELL not a bug. You can refactor smells; you must fix bugs.

> 💡 **Key Point:** Code smells don't cause system failure. They cause high maintenance costs and high risk when changing code.

---

## Why Code Smells Occur

Eight reasons code smells appear in otherwise well-intentioned projects:

1. **Frequent changes and enhancements** — Each change slightly degrades the structure
2. **Violation of standard design and coding principles** — Developers skip best practices for speed
3. **Deadline pressure** — "Just make it work" beats "make it maintainable"
4. **Priority to features over quality** — Users want features, not clean code
5. **Inexperience of developers** — Junior developers don't know better patterns
6. **Inappropriate refactoring operations** — Refactoring done wrong can create smells
7. **Poor human resource planning** — Staff changes cause loss of design knowledge
8. **Framework constraints** — Framework architecture forces certain patterns (sometimes bad ones)

> 💡 **Key Point:** Code smells are not moral failings. They're natural consequences of software evolution. Every system develops them. The question is whether you fix them before they become catastrophic.

---

## Motivation for Refactoring When Smells Appear

Over time, as code smells accumulate, system properties worsen:

- **Understandability ↓** — Takes longer to understand what code does
- **Testability ↓** — Harder to unit test (dependencies everywhere)
- **Extensibility ↓** — Adding new features requires touching many components
- **Reusability ↓** — Components can't be extracted and reused

**Refactoring addresses this:** Clean up smells → system becomes easier to understand → easier to test → easier to extend → easier to reuse.

---

## Fowler's 22 Code Smells: Comprehensive Catalog

Martin Fowler's book "Refactoring: Improving the Design of Existing Code" identifies 22 code smells organized into five categories. For the exam, you must recognize them by name and suggest fixes.

---

### **CATEGORY 1: BLOATERS** — Code Grown Too Large

#### **1.1 Large Class**

**What it is:** A class trying to do too much. Too many instance variables, too many methods. The class monopolizes the application; it should distribute responsibilities.

**Symptoms:**
- Class with 50+ methods
- Class with 20+ instance variables
- One class name dominates class diagrams (huge box in diagram while others are tiny)
- Difficult to name the class (if name is "Manager" or "Handler" or "System," it's probably doing too much)

**Why it's bad:** Violates Single Responsibility Principle. Hard to test (many things to test). Hard to reuse (depends on many things). Changes to one aspect affect many other aspects.

**Detection:** Too many lines of code, too many responsibilities.

**Example:**
```cpp
class Order {
    // Customer info
    string customerName, address, phone;
    // Product info
    vector<string> productIds;
    vector<int> quantities;
    // Calculation
    float subtotal, tax, total;
    // Shipping
    string shippingMethod, trackingNumber;
    // Stats
    int orderCount, totalRevenue;
    
    void placeOrder() { ... }
    void calculateTax() { ... }
    void calculateShipping() { ... }
    void storeCustomerInfo() { ... }
    void sendConfirmationEmail() { ... }
    void generateReport() { ... }
    // ... and 20 more methods
};
```

This one class handles customer info, products, pricing, shipping, statistics, email, reports. Too many responsibilities!

**Fix:** Extract Class. Create separate classes:
- `Customer` — customer information
- `OrderItem` — product in order (product ID, quantity)
- `Tax` — tax calculation
- `Shipping` — shipping method and cost
- `OrderProcessor` — handles order placement
- `OrderReport` — generates reports

---

#### **1.2 Long Method**

**What it is:** Method too long to understand, change, or extend. No fixed size rule, but methods > 20 lines of code often smell.

**Symptoms:**
- Hard to understand the method's purpose
- Performs multiple distinct operations
- Difficult to extract parts for reuse
- Hard to test individual parts

**Detection rules:**
- ≥ 20-30 lines of code (language-dependent; C++ needs 30+, Python maybe 15)
- PMD threshold: ≥ 10 violations per 1000 metrics
- Cyclomatic Complexity ≥ 10 (too many branches)

**Example:**
```cpp
void printInvoice(Order order) {
    // Calculate taxes
    float tax = order.subtotal * 0.18;
    
    // Calculate shipping
    float shipping = 0;
    if (order.shippingMethod == "express") shipping = 50;
    else if (order.shippingMethod == "overnight") shipping = 75;
    else shipping = 10;
    
    // Calculate total
    float total = order.subtotal + tax + shipping;
    
    // Print header
    cout << "===== INVOICE =====" << endl;
    cout << "Order ID: " << order.id << endl;
    
    // Print details
    cout << "Subtotal: $" << order.subtotal << endl;
    cout << "Tax: $" << tax << endl;
    cout << "Shipping: $" << shipping << endl;
    cout << "Total: $" << total << endl;
    
    // Save to file
    ofstream file("invoice_" + order.id + ".txt");
    file << "Invoice " << order.id << " - " << total << endl;
    file.close();
}
```

**Fix:** Extract Method — break into smaller, focused methods:
```cpp
void printInvoice(Order order) {
    float tax = calculateTax(order);
    float shipping = calculateShipping(order);
    float total = order.subtotal + tax + shipping;
    
    printInvoiceHeader();
    printInvoiceDetails(order, tax, shipping, total);
    saveInvoiceToFile(order.id, total);
}
```

---

#### **1.3 Long Parameter List**

**What it is:** Method with too many parameters. Hard to understand, hard to use, hard to reuse. PMD threshold: ≥ 10 parameters. CheckStyle: ≥ 7.

**Example:**
```cpp
void createOrder(string customerName, string address, 
                 string city, string state, string zip,
                 string productId, int quantity, 
                 float price, string shippingMethod, 
                 float taxRate, bool rushed) {
    // Too many parameters!
}
```

**Fix:** Replace Parameter with Method (use getter) or introduce Parameter Object:
```cpp
class Customer {
    string name, address, city, state, zip;
    // getters...
};

class OrderRequest {
    Customer customer;
    string productId;
    int quantity;
    float price;
    string shippingMethod;
    float taxRate;
    bool rushed;
};

void createOrder(OrderRequest request) {
    // Cleaner signature
}
```

---

#### **1.4 Primitive Obsession**

**What it is:** Over-relying on primitives (int, char, boolean, string) instead of creating small objects to represent domain concepts.

**Example (Bad):**
```cpp
int red = 255, green = 128, blue = 64;  // Color represented as three ints
string phone = "202-555-0173";           // Phone as string (might be invalid)
int[] salary = new int[12];              // Array of ints for monthly salaries
```

**Fixed:**
```cpp
class Color {
    int red, green, blue;
    Color(int r, int g, int b) { ... }
};

class PhoneNumber {
    string areaCode, prefix, lineNumber;
    PhoneNumber(string s) { validate(s); }  // Validates format
};

class SalaryInfo {
    float[] monthlySalaries;  // More meaningful unit
};

Color c(255, 128, 64);      // Clear what these represent
PhoneNumber phone("202-555-0173");
```

**Why it matters:** With objects, you add validation (phone number must be valid format), formatting (phone number  displays as "(202) 555-0173"), and operations (color1.blend(color2)).

---

#### **1.5 Data Clumps**

**What it is:** Multiple related data items that always appear together but aren't grouped into an object.

**Example (Bad):**
```cpp
class Customer {
    string name;
    string address;
    string city;
    string state;
    string zipCode;  // Address parts appear together everywhere
};

class Order {
    string customerName;
    string customerAddress;
    string customerCity;
    string customerState;
    string customerZipCode;  // Same data clump, repeated!
};

void sendInvoice(string custName, string custAddr, 
                 string custCity, string custState, 
                 string custZip, float amount) {
    // Same clump passed as parameters!
}
```

**Fixed:**
```cpp
class Address {
    string street, city, state, zipCode;
};

class Customer {
    string name;
    Address address;
};

class Order {
    string customerName;
    Address shippingAddress;
};

void sendInvoice(Customer customer, Address address, float amount) {
    // Single object instead of five parameters
}
```

---

### **CATEGORY 2: OBJECT-ORIENTATION ABUSERS** — Incomplete or Incorrect OO Use

#### **2.1 Switch Statements**

**What it is:** Switch statement that discriminates based on type to call different methods. This should use polymorphism instead.

**Example (Bad):**
```cpp
class Animal {
    string type;  // "mammal", "bird", "reptile"
    
    string getSkin() {
        switch(type) {
            case "mammal": return "fur";
            case "bird": return "feathers";
            case "reptile": return "scales";
            default: return "unknown";
        }
    }
};

// Now add new animal type?
// Must modify switch statement AND recompile
```

**Why it's bad:**
- Add new animal type → must find AND modify switch statement
- Multiple switch statements may exist (one for each method)
- If you forget one switch statement, inconsistency results
- Violates Open/Closed Principle (open for extension, closed for modification)

**Fixed (Using Polymorphism):**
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

// Add new animal type?
// Just create new class, no modifications to existing code!
```

---

#### **2.2 Refused Bequest**

**What it is:** Subclass uses only a PORTION of the superclass's methods and data. Inheritance is used only to combine common code, not because "IS-A" relationship is true.

**Example (Bad):**
```cpp
class Bird {
    void fly() { ... }      // Fly method
    void sing() { ... }     // Sing method
    void eat() { ... }      // Eat method
};

class Ostrich : public Bird {
    // Ostrich IS-A Bird? No, Ostrich can't fly!
    // Refuses bequest (the fly() method)
    void fly() override { throw "Ostriches can't fly!"; }
};
```

**Why it's bad:** Violates Liskov Substitution Principle. An Ostrich might be substituted for a Bird, but it's incomplete (throws exception instead of flying).

**Fixed:**
```cpp
class Bird {
    virtual void sing() = 0;
    virtual void eat() = 0;
};

class FlyingBird : public Bird {
    virtual void fly() = 0;
};

class Sparrow : public FlyingBird {
    void fly() override { ... }
    void sing() override { ... }
    void eat() override { ... }
};

class Ostrich : public Bird {
    // Doesn't inherit fly()
    void sing() override { ... }
    void eat() override { ... }
};
```

**Or use composition:** Instead of inheritance, have Ostrich contain a Wing object that can be not-flightless.

---

### **CATEGORY 3: DISPENSABLES** — Unnecessary Things

#### **3.1 Comments**

**What it is:** Code that requires extensive comments to explain what it does suggests the code itself is unclear.

**Example (Bad):**
```cpp
// Check if employee is eligible for full benefits
// Employees must have been with company at least 1 year
// AND have less than 5 absences AND full-time status
if (employee.yearsEmployed >= 1 && 
    employee.absenceDays < 5 &&
    employee.status == EmployeeStatus::FULL_TIME) {
    employee.eligibleForFullBenefits = true;
}
```

**Better (Self-Documenting):**
```cpp
if (employee.isEligibleForFullBenefits()) {
    employee.eligibleForFullBenefits = true;
}

// In Employee class:
bool isEligibleForFullBenefits() {
    return yearsEmployed >= 1 && 
           absenceDays < 5 && 
           status == EmployeeStatus::FULL_TIME;
}
```

**Rule:** Good code is self-explanatory. Comments explain WHY, not WHAT. If you need comments explaining WHAT the code does, refactor to make code clearer.

---

#### **3.2 Duplicate Code**

**What it is:** Same code structure appears in more than one place.

**Four types of clones:**
- **Type 1 (Identical):** Exact same code except whitespace/comments
- **Type 2 (Similar):** Same code except identifier names or literals
- **Type 3 (Modified):** Same code with statements added/removed
- **Type 4 (Semantic):** Functionally identical but syntactically different

**Example (Bad):**
```cpp
// In Customer class:
void printReport() {
    cout << "===== CUSTOMER REPORT =====" << endl;
    cout << "Name: " << name << endl;
    cout << "Address: " << address << endl;
    // ... 20 more lines
}

// In Vendor class:
void printReport() {
    cout << "===== VENDOR REPORT =====" << endl;
    cout << "Name: " << name << endl;
    cout << "Address: " << address << endl;
    // ... 20 more lines, almost identical!
}
```

**Fix:** Extract common code:
```cpp
class Entity {
    string name, address;
    void printCommonInfo() {
        cout << "Name: " << name << endl;
        cout << "Address: " << address << endl;
    }
};

class Customer : public Entity {
    void printReport() {
        cout << "===== CUSTOMER REPORT =====" << endl;
        printCommonInfo();
    }
};

class Vendor : public Entity {
    void printReport() {
        cout << "===== VENDOR REPORT =====" << endl;
        printCommonInfo();
    }
};
```

---

#### **3.3 Dead Code**

**What it is:** Code that never executes. Unreachable code, unused variables, disabled features.

**Fix:** Delete it. Version control keeps history; you can retrieve it if needed.

---

#### **3.4 Lazy Class**

**What it is:** Class that doesn't do enough to justify its existence. Should be merged into another class.

**Example:** A class with only one or two trivial methods. Overhead of maintaining a separate class not worth the minimal functionality.

---

### **CATEGORY 4: COUPLERS** — Excessive Coupling Between Classes

#### **4.1 Feature Envy**

**What it is (VERY COMMON EXAM SMELL):** A method is more interested in data/functionality of another class than its own class.

**Example (Bad):**
```cpp
class Order {
    Customer customer;
    float total;
    
    void applyDiscount(float percent) {
        // This method is envious of Customer:
        // It's accessing customer.loyaltyPoints and customer.memberSince
        // But it's in Order class, not Customer class!
        if (customer.loyaltyPoints > 1000 && 
            customer.memberSince < 1) {
            total = total * (1 - percent);
            customer.loyaltyPoints -= 100;
        }
    }
};
```

Problem: The `applyDiscount()` method is clearly more interested in Customer data than Order data. It should be in Customer class!

**Fixed:**
```cpp
class Customer {
    float loyaltyPoints;
    int memberSince;
    float applyDiscount(float amount, float percent) {
        if (loyaltyPoints > 1000 && memberSince < 1) {
            loyaltyPoints -= 100;
            return amount * (1 - percent);
        }
        return amount;
    }
};

class Order {
    Customer customer;
    float total;
    
    void applyDiscount(float percent) {
        total = customer.applyDiscount(total, percent);
    }
};
```

**Fix technique:** Move Method — Move the method to the class it's most interested in.

**Exam implications:** Feature Envy is one of the most common smells to identify and fix in Q3.

---

#### **4.2 Message Chains**

**What it is:** Long list of method calls like `a.getB().getC().getD().getNeededData()`.

**Example (Bad):**
```cpp
Order order = ...;
string city = order.getCustomer().getAddress().getCity();
```

Problem: Order shouldn't know that to get city you must go through Customer, then Address. Too much knowledge of internal structure.

**Fixed:**
```cpp
class Order {
    Customer customer;
    string getCustomerCity() {
        return customer.getCity();  // Delegate
    }
};

class Customer {
    Address address;
    string getCity() {
        return address.getCity();  // Delegate
    }
};

// Now:
string city = order.getCustomerCity();  // Much cleaner!
```

---

#### **4.3 Inappropriate Intimacy**

**What it is:** Classes know too much about each other's internals; strong coupling.

**Example (Bad):**
```cpp
class Customer {
public:
    float salary;  // Public field, exposed!
    vector<string> addresses;
    int accountNumber;
};

class SalaryCalculator {
    void calculateBonus(Customer cust) {
        // Directly accessing Customer internals
        if (cust.salary > 100000) {
            cust.salary *= 1.1;  // Modify directly
        }
    }
};
```

**Fix:** Use proper access modifiers and delegation:
```cpp
class Customer {
private:
    float salary;
    vector<string> addresses;
    int accountNumber;
    
public:
    float getSalary() { return salary; }
    void setSalary(float s) { salary = s; }
    bool hasHighSalary() { return salary > 100000; }
};
```

---

### **CATEGORY 5: CHANGE PREVENTERS** — Make Changes Risky

#### **5.1 Divergent Change**

**What it is:** One class must be changed in multiple different parts when requirements change.

**Example:** Database-specific code is in one class. Now support new database type? Must modify class in 10 different places.

**Fix:** Extract into separate classes or services.

---

#### **5.2 Shotgun Surgery**

**What it is:** Single change requires modifications scattered across many different classes.

**Example:** Add "currency" field to financial system? Must modify 20 different classes that represent money.

**Fix:** Move scattered changes to one place (often by extracting a new concept/class).

---

## Linguistic Anti-Patterns

Poor naming and commenting choices. These are subtle smells related to code clarity.

| LA ID | Name | Problem | Example | Fix |
|-------|------|---------|---------|-----|
| A.1 | "Get" does more than getter | Getter does additional work besides returning value | `getUser()` also updates a counter | Rename to `getUserAndLogAccess()` or separate concerns |
| A.2 | "Is" doesn't return boolean | Method starts with "is" but doesn't return boolean | `isValid()` returns error code (int) | Rename to `getValidationResult()` or return boolean |
| A.3 | "Set" returns value | Setter returns something | `setDimension()` returns new Dimension | Rename to `createDimensionWithBreadth()` |
| B.1 | Condition not implemented | Method documented to check condition but doesn't | `validateInput()` never actually validates | Implement the validation |
| B.3 | Getter returns void | Method called "get" returns nothing | `getMethodBodies()` returns void | Rename to `fillMethodBodies()` |
| C.1 | Name and type opposite | Method name says one thing, return type contradicts | `disableControl()` returns `EnabledState` | Rename to `getControlState()` |
| D.2 | Name suggests boolean, type doesn't | Variable named as boolean but different type | `boolean isActive` declared as `int` | Change to `boolean isActive` or rename to `activeStatus` |

---

## Code Smell Visualization Tools

Several tools detect code smells:

- **JDeodorant** — Eclipse plugin detecting Long Method, Feature Envy, God Class, Type Checking, State Checking
- **SonarQube** — Continuous code quality analysis, detects many smells across many languages
- **PMD** — Static analysis with configurable smell detection rules
- **FindBugs** — Detects common bugs (beyond just smells)
- **Moose/MooseFinder** — Visualization-based analysis platform

---

## Practice Questions

### **Q1: Identifying Code Smells (2 marks)**

> **Q:** "Identify the code smells in this Order class:"

```cpp
class Order {
public:
    int quantity;
    float price;
    
    void printInvoice() {
        float tax = price * quantity * 0.18;
        float total = price * quantity + tax;
        cout << "Quantity: " << quantity << endl;
        cout << "Price: " << price << endl;
        cout << "Tax: " << tax << endl;
        cout << "Total: " << total << endl;
    }
};
```

**Model Answer:**

Three smells identified:

1. **Data Class:** Fields are public with no encapsulation. No getters/setters, no business logic, just data container.

2. **Long Method/Single Responsibility Violation:** `printInvoice()` does both calculation AND output. Should separate calculation from printing.

3. **Magic Number:** The tax rate `0.18` is hardcoded. Should be a named constant. The meaning isn't clear from code.

---

### **Q2: Understanding Code Smells (3 marks)**

> **Q:** "What is Feature Envy? Give an example and explain the fix."

**Model Answer:**

**Definition:** Feature Envy is when a method is more interested in data/methods of another class than its own class. The method should be in the other class.

**Example:**
```cpp
class BankAccount {
    float balance;
    AccountHolder holder;
    
    void assessMonthlyFee() {
        // This method is envious of AccountHolder:
        if (holder.accountAge < 1) {  // More interested in holder
            balance *= 0.99;  // Apply fee
        }
    }
};
```

**The Problem:** `assessMonthlyFee()` is more interested in `holder` than `balance`. It should be in `AccountHolder` class.

**The Fix:** Move the method:
```cpp
class AccountHolder {
    int accountAge;
    void assessMonthlyFee(BankAccount& account) {
        if (accountAge < 1) {
            account.deductFee(0.01);
        }
    }
};
```

---

*End of File 07*
