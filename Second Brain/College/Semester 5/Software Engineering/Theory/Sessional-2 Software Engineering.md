---

course: "[[Software Engineering]]"  
course_code: "24BTCS3104R / 24BCSM3104R"  
exam: "2nd Sessional Examination, November 2026"  
semester: 5  
total_marks: 30  
tags:

- software-engineering
    
- sessional-exam
    
- notes
    

---

# Software Engineering — 2nd Sessional Examination (November 2026)

## Section A: Short Answer Questions ($2 \times 4 = 08$ Marks)

### Q1. Differentiate between functional and non-functional requirements with one example each. (2 Marks)

|Aspect|[[Functional Requirements]]|[[Non-Functional Requirements]]|
|---|---|---|
|**Definition**|Define **what** the system must do (specific behaviours, functions, and services).|Define **how** the system performs (quality attributes, constraints, and operational standards).|
|**Focus**|User tasks and business logic.|System performance, security, usability, and reliability.|
|**Example**|A user must be able to log in using a valid email and password.|The login authentication process must complete within (t \leq 2) seconds under a load of 10,000 concurrent users.|

---

### Q2. Which user interface type—GUI, CLI, or VUI—is best suited for a Smart Home Assistant (like Amazon Echo) and a Smartphone Banking App? Justify your choice for each. (2 Marks)

**1. Smart Home Assistant (e.g., Amazon Echo)**

- **Best Interface:** [[Voice User Interface]] (VUI)
    
- **Justification:** Smart home assistants are designed for hands-free, eyes-free operation across a room. VUI allows users to execute commands naturally while multitasking without needing physical contact with a screen or keyboard.
    

**2. Smartphone Banking App**

- **Best Interface:** [[Graphical User Interface]] (GUI)
    
- **Justification:** Banking involves sensitive financial data, complex transaction workflows, and visual verification (account balances, transaction histories, PIN/biometric prompts). A GUI provides intuitive visual feedback, structured navigation, and reduced error rates compared to voice or text-only commands.
    

---

### Q3. A developer wrote the following function to calculate the average speed of a vehicle. Identify two coding standards or guidelines violated in this code, and rewrite the function using proper variable names and basic error handling. (2 Marks)

**Original Code:**

```
#include <stdio.h>

void calc(float x, float y) {
    float z;
    z = x / y;
    printf("Result: %f\n", z);
}
```

**Violated [[Coding Standards]]:**

1. **Non-Descriptive Identifiers:** Function and variable names (`calc`, `x`, `y`, `z`) fail to convey their purpose, reducing code readability and maintainability.
    
2. **Lack of Error Handling / Input Validation:** There is no check for division by zero (`y == 0`) or negative physical quantities before performing the division.
    
    The formula for average speed is:
    $$
    [  
    \text{Speed} = \frac{\text{Distance}}{\text{Time}}  
    ]
    $$

**Rewritten Code:**

```
#include <stdio.h>

void calculateAverageSpeed(float distanceKm, float timeHours) {
    if (timeHours <= 0.0f || distanceKm < 0.0f) {
        printf("Error: Distance must be non-negative and time must be greater than zero.\n");
        return;
    }

    float averageSpeed = distanceKm / timeHours;
    printf("Average Speed: %.2f km/h\n", averageSpeed);
}
```

---

### Q4. Define requirements traceability. What is a Requirement Traceability Matrix (RTM)? (2 Marks)

**1. [[Requirements Traceability]]**

The ability to describe, follow, and verify the life of a requirement in both forward and backward directions—from its origin, through specification and design, to implementation, testing, and deployment.

**2. [[Requirement Traceability Matrix]] (RTM)**

A structured table or document that maps and links user requirements with corresponding system components, design artifacts, and [[Test Cases]].

It ensures that every requirement is accounted for and verified during testing, preventing unverified features or scope creep.

---

## Section B: Medium Answer Questions ($4 \times 3 = 12$ Marks)

### Q5. A university plans to develop an online student admission system. Apply any four requirements elicitation techniques to identify the requirements of the system. Give one example of information that could be collected using each technique. (4 Marks)

**1. [[Interviews]]**

- **Application:** Conducting structured or semi-structured one-on-one discussions with key stakeholders such as the Dean of Admissions and administrative staff.
    
- **Example Information Collected:** Rules for minimum eligibility criteria, reservation quotas, and merit list generation formulas.
    

**2. [[Questionnaires]] / Surveys**

- **Application:** Distributing digital forms to a large group of prospective applicants and current students to gather broad feedback efficiently.
    
- **Example Information Collected:** Preferred payment gateways, mobile responsiveness needs, and common pain points faced during past registration cycles.
    

**3. [[Document Analysis]]**

- **Application:** Reviewing existing university prospectuses, physical admission forms, fee structures, and regulatory guidelines.
    
- **Example Information Collected:** Exact data fields required on the application form (e.g., registration numbers, academic transcripts, document file formats).
    

**4. [[Prototyping]]**

- **Application:** Building low-fidelity wireframes or interactive mockups of the student portal to validate workflows with admission clerks and students early.
    
- **Example Information Collected:** UI layout adjustments, step-by-step form validation behaviour, and real-time status tracking visibility.
    

---

### Q6. Explain the differences between unit testing, integration testing, system testing, and acceptance testing with suitable examples from a Student Attendance Management System. (4 Marks)

|Testing Level|Objective & Scope|Primary Performer|Example|
|---|---|---|---|
|**[[Unit Testing]]**|Verifies individual functions, methods, or classes in isolation to ensure logic accuracy.|Developer|Testing the `calculateAttendancePercentage()` function with 38 attended classes out of 50 total classes to verify it outputs 76%.|
|**[[Integration Testing]]**|Verifies data flow and interfaces between combined modules.|Developer / QA Engineer|Testing whether marking attendance in the **Faculty Portal Module** correctly updates records in the **Database Module** and triggers alerts in the **Notification Module**.|
|**[[System Testing]]**|Evaluates the complete, fully integrated application against all functional and non-functional requirements.|QA Testing Team|Testing the end-to-end workflow under peak load (e.g., 500 faculty members submitting attendance simultaneously at 9:00 AM) to verify response times and security.|
|**[[Acceptance Testing]]**|Validates whether the system satisfies business needs and is ready for real-world deployment.|End Users / Stakeholders|University administrators and professors testing the live staging build to confirm it meets academic audit regulations before official semester rollout.|

---

### Q7. Write a short note on UML Activity Diagrams. Draw and explain any four commonly used symbols of an activity diagram with a suitable example. (4 Marks)

**[[UML Activity Diagram]]**

A behavioural diagram in the [[Unified Modeling Language]] (UML) that models the dynamic flow of control and data from one activity to another within a system.

It represents business processes, workflows, sequential steps, conditional branching, and concurrent operations.

**Four Commonly Used Symbols:**

**1. Initial Node (Filled Black Circle** `**●**`**)**

- **Explanation:** Marks the starting point of the workflow.
    

**2. Action / Activity State (Rounded Rectangle** `**[ Action ]**`**)**

- **Explanation:** Represents a single atomic step or task performed within the workflow.
    

**3. Decision Node (Diamond** `**◇**`**)**

- **Explanation:** Represents a conditional branch where flow splits based on guard conditions (e.g., `[True]` or `[False]`).
    

**4. Activity Final Node (Bullseye** `**◉**`**)**

- **Explanation:** Terminates the entire activity flow.
    

**Example Workflow: Student Exam Login**

```
       (●) Initial Node
              |
              v
     [ Enter Credentials ]
              |
              v
        ◇ Decision: [Valid?]
         /             \
      [No]             [Yes]
       |                 |
       v                 v
[ Display Error ]  [ Load Exam Dashboard ]
       |                 |
       v                 v
    (◉) Final Node    (◉) Final Node
```

---

## Section C: Long Answer Question ($10 \times 1 = 10$ Marks)

### Q8. Consider an Online Shopping System.

A customer can browse and search for products without logging in. To purchase a product, the customer must log in to the system.

After logging in, the customer can add one or more products to a shopping cart, view or update the cart, and place an order. Before confirming the order, the customer must make a payment.

#### a) Draw a UML Use Case Diagram for the Online Shopping System. Identify the actor(s) and use cases. Show the appropriate relationships, including `<<include>>` and `<<extend>>`, wherever applicable. (5 Marks)

**Identified Actors:**

1. **Customer (Primary Actor):** Interacts with browsing, cart, and order functionalities.
    
2. **Payment Gateway (Secondary Actor):** Processes external financial transactions.
    

**Identified [[Use Cases]] & Relationships:**

- **Browsing:**
    
    - `Browse Products`
        
    - `Search Products`
        
    - Can be accessed without login.
        
    - `Search Products` `<<extend>>` `Browse Products` when filtering/searching.
        
- **Authentication & Cart:**
    
    - `Login`
        
    - `Add to Cart`
        
    - `View/Update Cart`
        
- **Checkout & Payment:**
    
    - `Place Order` `<<include>>` `Login` (mandatory authentication).
        
    - `Place Order` `<<include>>` `Make Payment` (mandatory payment before confirmation).
        

**UML Use Case Diagram:**

```
                         +---------------------------------------------------+
                         |              Online Shopping System              |
                         |                                                   |
                         |   ( Browse Products )                             |
                         |          ^                                        |
                         |          | <<extend>>                             |
                         |   ( Search Products )                             |
+----------+             |                                                   |
| Customer |-------------+---> ( Add to Cart )                               |
+----------+             |                                                   |
     |                   |   ( View/Update Cart )                            |
     |                   |                                                   |
     +-------------------+---> ( Place Order )                               |
                         |       /         \                                 |
                         | <<include>>   <<include>>                         |
                         |     /             \                               |
                         |    v               v                              |
                         | ( Login )    ( Make Payment ) --------------------+---> [ Payment Gateway ]
                         +---------------------------------------------------+
```

---

#### b) Draw a UML Class Diagram for the same system. Include at least 4 classes. Show appropriate attributes, methods, and relationships with multiplicities wherever applicable. (5 Marks)

**Identified Classes & [[Class Diagram]] Relationships:**

**1. Customer to ShoppingCart**

- One-to-One composition (`1` to `1`).
    
- A customer owns a dedicated shopping cart.
    

**2. ShoppingCart to Product**

- Many-to-Many aggregation (`0..*` to `0..*`).
    
- A cart holds multiple products, and products exist independently of carts.
    

**3. Customer to Order**

- One-to-Many association (`1` to `0..*`).
    
- A customer can place zero or many orders.
    

**4. Order to Payment**

- One-to-One composition (`1` to `1`).
    
- Every confirmed order requires an associated payment record.
    

**UML Class Diagram:**

```
+--------------------------+          1   1 +--------------------------+
|         Customer         |<>--------------|       ShoppingCart       |
+--------------------------+                +--------------------------+
| - customerId: String     |                | - cartId: String         |
| - name: String           |                | - totalAmount: Float     |
| - email: String          |                +--------------------------+
| - passwordHash: String   |                | + addProduct(): void     |
+--------------------------+                | + updateQuantity(): void |
| + login(): Boolean       |                | + calculateTotal(): Float|
| + browseProducts(): List |                +--------------------------+
| + searchProducts(): List |                             | 0..*
+--------------------------+                             | contains
             | 1                                         v 0..*
             | places                       +--------------------------+
             |                              |         Product          |
             v 0..*                         +--------------------------+
+--------------------------+                | - productId: String      |
|          Order           |                | - title: String          |
+--------------------------+                | - price: Float           |
| - orderId: String        |                | - stockQuantity: Int     |
| - orderDate: Date        |                +--------------------------+
| - status: String         |                | + getDetails(): String   |
+--------------------------+                | + updateStock(): void    |
| + placeOrder(): Boolean  |                +--------------------------+
| + cancelOrder(): void    |
+--------------------------+
             | 1
             | requires
             v 1
+--------------------------+
|         Payment          |
+--------------------------+
| - paymentId: String      |
| - amount: Float          |
| - paymentMethod: String  |
| - paymentStatus: String  |
+--------------------------+
| + processPayment(): Bool |
| + generateReceipt(): Pdf |
+--------------------------+
```

---

## Quick Revision Checklist

- Functional vs. Non-Functional Requirements
    
- GUI vs. CLI vs. VUI
    
- Coding standards and naming conventions
    
- Input validation and error handling
    
- Requirements Traceability and RTM
    
- Requirements elicitation techniques
    
- Interviews
    
- Questionnaires / Surveys
    
- Document Analysis
    
- Prototyping
    
- Unit Testing
    
- Integration Testing
    
- System Testing
    
- Acceptance Testing
    
- UML Activity Diagrams and symbols
    
- UML Use Case Diagrams
    
- `<<include>>` and `<<extend>>` relationships
    
- UML Class Diagrams
    
- Class relationships and multiplicities