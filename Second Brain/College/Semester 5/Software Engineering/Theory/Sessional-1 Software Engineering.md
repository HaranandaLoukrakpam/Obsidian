---
course: "[[Software Engineering]]"
course_code: "24BTCS3104R / 24BCSM3104R"
exam: "1st Sessional Examination, September 2026"
semester: 5
total_marks: 30
tags:
  - software-engineering
  - sessional-exam
  - notes
---

# Software Engineering — 1st Sessional Examination (September 2026)

## Section A: Short Answer Questions ($2 \times 4 = 08$ Marks)

### Q1. Differentiate between a Program and a Software Product with a suitable example. (2 Marks)

|Aspect|[[Program]]|[[Software Product]]|
|---|---|---|
|**Scope & Size**|Small in size, consisting of source code written to solve a specific computational problem.|Large, complete package comprising executable code, [[Documentation]], user manuals, and installation files.|
|**Users & Development**|Usually written and used by a single developer for personal or experimental use.|Developed by a professional team using systematic engineering principles for a broad base of end users.|
|**Example**|A C++ script written by a student to sort an array using [[Merge Sort]].|Commercial spreadsheet applications like Microsoft Excel or LibreOffice Calc.|

---

### Q2. List any four phases of the Software Development Life Cycle (SDLC) and briefly describe each phase. (2 Marks)

1. **[[Requirements Analysis]] & Specification:** Gathering, analyzing, and documenting functional and non-functional user requirements into a formal [[Software Requirements Specification]] (SRS) document.
    
2. **[[System Design]]:** Translating the SRS into a blueprint for software architecture, database schemas, user interfaces, and module specifications.
    
3. **[[Implementation]] (Coding):** Writing modular, maintainable source code in target programming languages according to established coding standards.
    
4. **[[Software Testing]]:** Verifying and validating the integrated software against requirements to identify and fix defects prior to deployment.
    

---

### Q3. List the four fundamental components of a Data Flow Diagram (DFD) along with their respective symbols. (2 Marks)

|Component|Description|Standard Symbol (Yourdon-Coad / Gane-Sarson)|
|---|---|---|
|**[[External Entity]]**|A source or destination of data outside the system boundary (e.g., Customer, Admin).|Rectangle / Square (`[ Entity ]`)|
|**[[Process]]**|A function or transformation that converts incoming data flows into outgoing data flows.|Circle or Rounded Rectangle (`( Process )`)|
|**[[Data Store]]**|A repository where data is held at rest for later retrieval (e.g., database table, file).|Open-ended Rectangle / Two Parallel Lines (`= Data Store =`)|
|**[[Data Flow]]**|The pathway showing the direction in which data moves between entities, processes, and stores.|Directed Arrow (`──►`)|

---

### Q4. Differentiate between a Level-0 DFD and a Level-1 DFD with a suitable example. (2 Marks)

|Aspect|[[Level-0 DFD]] (Context Diagram)|[[Level-1 DFD]]|
|---|---|---|
|**Abstraction Level**|Highest level of abstraction; represents the entire system as a **single bubble (process)**.|Decomposes the single context process into **multiple major sub-processes** (typically 3 to 7).|
|**Data Stores**|Does not show internal data stores; displays only external entities and system-level inputs/outputs.|Explicitly displays internal [[Data Stores]] and the data flows connecting them to sub-processes.|
|**Example (Library System)**|Shows one process `Library Management System` interacting with `Student` and `Librarian`.|Breaks the system into `1.0 Search Book`, `2.0 Issue Book`, and `3.0 Return Book`, connected to a `Books Database` store.|

---

## Section B: Medium Answer Questions ($4 \times 3 = 12$ Marks)

### Q5. What is Software Engineering? What is the importance of Software Engineering? (4 Marks)

**Definition of [[Software Engineering]]:**

Software Engineering is a systematic, disciplined, and quantifiable engineering approach to the design, development, operation, testing, and maintenance of software systems within defined time and budget constraints.

**Importance of Software Engineering:**

1. **Managing Complexity:** Provides structured methodologies (such as modularization and abstraction) to build large-scale enterprise systems that exceed individual human comprehension.
    
2. **Cost and Schedule Predictability:** Prevents budget overruns and missed deadlines through rigorous project estimation, risk management, and resource planning.
    
3. **High Quality and Reliability:** Ensures software performs safely and consistently in critical domains (e.g., healthcare, aviation, banking) through standardized verification and validation.
    
4. **Ease of [[Software Maintenance]]:** Produces clean architecture and comprehensive documentation, allowing future developers to fix bugs and add features efficiently as user needs evolve.
    

---

### Q6. Explain the Iterative Waterfall Model. Describe how its built-in feedback loops help resolve defects discovered during testing, compared to the rigid one-way flow of the Classical Waterfall Model. (4 Marks)

**[[Iterative Waterfall Model]]:**

An enhancement of the [[Classical Waterfall Model]] that retains the sequential phases (Feasibility, Requirements, Design, Coding, Testing, Maintenance) while introducing **feedback paths** from every phase back to its preceding phases.

**Role of Feedback Loops vs. Classical Waterfall:**

- **Limitation of Classical Waterfall:** Assumes each phase is completed with zero errors before moving forward. Because there are no backward paths, defects introduced during Requirements or Design remain undetected until the Testing phase, making late corrections costly or structurally impossible.
    
- **Advantage of Built-in Feedback Loops:** When a defect is uncovered during [[Software Testing]], the feedback loop allows developers to trace the error directly back to the exact phase where it originated (e.g., Design or Coding), update the corresponding artifacts (SRS, design diagrams, code), and re-verify downstream phases systematically.
    

**Iterative Waterfall Model — Feedback Flow:**

```
[ Requirements ] ◄──┐
       │            │ (Feedback Loop)
       ▼            │
[ System Design ] ◄─┼──┐
       │            │  │
       ▼            │  │
[ Implementation ] ◄┘  │
       │               │
       ▼               │
[    Testing     ] ────┘
       │
       ▼
[  Maintenance   ]
```

---

### Q7. Explain any two of the following Software Quality Attributes with a real-world software example for each: a) Reliability, b) Maintainability, c) Scalability, d) Portability. (4 Marks)

_Note: All four attributes are provided below for complete exam coverage; any two satisfy the prompt._

#### 1. [[Reliability]]

- **Explanation:** The probability that a software system will operate without failure under specified environmental conditions for a given period of time, typically measured using Mean Time Between Failures (MTBF).
    
- **Real-World Example:** Flight control software in commercial aircraft (e.g., Airbus fly-by-wire systems), which utilizes redundant hardware and fault-tolerant algorithms to ensure continuous error-free execution throughout a flight.
    

#### 2. [[Maintainability]]

- **Explanation:** The ease and speed with which a software system can be modified to correct defects, improve performance, or adapt to changing business requirements without introducing regressions.
    
- **Real-World Example:** The [[Linux Kernel]], which uses strict modular driver interfaces and clean subsystem separation so developers can update device drivers or patch security vulnerabilities without rewriting core scheduling logic.
    

#### 3. [[Scalability]]

- **Explanation:** The capability of a system to handle a growing workload—such as increased concurrent users, transaction volume, or data size—by adding hardware resources vertically or horizontally without degrading response time.
    
- **Real-World Example:** E-commerce platforms like Amazon, which automatically provision additional cloud server instances during peak sales events (e.g., Prime Day) to sustain millions of simultaneous checkouts.
    

#### 4. [[Portability]]

- **Explanation:** The degree to which software can be transferred and executed across different hardware architectures, operating systems, or runtime environments with minimal or no code modification.
    
- **Real-World Example:** Enterprise applications written in [[Java]], where compiled bytecode runs identically across Windows, Linux, and macOS via the [[Java Virtual Machine]] (JVM).
    

---

## Section C: Long Answer Question ($10 \times 1 = 10$ Marks)

### Q8. Define the Spiral Model and explain why it is referred to as a "risk-driven" model. Describe the four quadrants performed during each loop/iteration of the Spiral Model. Using a suitable real-world software project example, explain how the Spiral Model can be applied through multiple iterations to identify and address risks at each stage. Finally, discuss two major advantages and two disadvantages of adopting the Spiral Model for large-scale enterprise projects. ($2 + 3 + 3 + 2 = 10$ Marks)

### 1. Definition & Why It Is "Risk-Driven" (2 Marks)

- **Definition:** Proposed by Barry Boehm, the **[[Spiral Model]]** is an evolutionary SDLC process model that combines the iterative nature of prototyping with the controlled, systematic aspects of the waterfall model. Development progresses outward in a spiral, where each loop represents a phase of the software process.
    
- **Why "Risk-Driven":** Unlike other models that focus primarily on documentation or code delivery, every iteration of the Spiral Model explicitly dedicates a full quadrant to identifying, analyzing, and mitigating technical and business uncertainties before committing major resources to full-scale implementation.
    

---

### 2. Four Quadrants of Each Iteration (3 Marks)

**Spiral Model — Four Quadrants:**

```
Quadrant I: Determine Objectives
(Requirements, constraints, alternatives)
                │
                │
────────────────┼────────────────
                │
Quadrant IV: Plan Next Iteration
(Customer review, resource and phase planning)
```

```
Quadrant II: Identify & Resolve Risks
(Risk analysis, prototyping, feasibility)
                │
                │
────────────────┼────────────────
                │
Quadrant III: Develop & Verify Product
(Design, coding, integration, testing)
```

1. **Quadrant I — Determine Objectives, Alternatives, and Constraints:** Define specific goals for the current cycle, identify performance/budget constraints, and evaluate alternative design or implementation strategies.
    
2. **Quadrant II — Identify and Resolve Risks:** Evaluate all alternatives to uncover potential risks (e.g., unproven technology, latency bottlenecks, unclear requirements) and resolve them using analytical models, simulations, or throwaway prototypes.
    
3. **Quadrant III — Develop and Verify Next-Level Product:** Based on the resolved risk strategy, execute formal design, coding, integration, and testing to produce an operational deliverable for that iteration.
    
4. **Quadrant IV — Review and Plan Next Iteration:** Present the deliverable to stakeholders for evaluation, assess remaining risks, and plan the scope and budget for the subsequent spiral loop.
    

---

### 3. Real-World Project Example Across Multiple Iterations (3 Marks)

**Project: Automated National Telemedicine & Diagnostic Platform**

#### Iteration 1 — Concept & Regulatory Feasibility

- **Objective:** Establish core architecture and comply with healthcare data privacy laws.
    
- **Risk Identified:** Risk of regulatory non-compliance and unauthorized patient record leaks.
    
- **Resolution:** Build a security prototype testing end-to-end encryption (AES-256) and role-based access control before writing clinical features.
    

#### Iteration 2 — Real-Time Video & Diagnostic Integration

- **Objective:** Enable low-latency doctor-patient video consultations over unstable rural networks.
    
- **Risk Identified:** High packet loss causing call drops and unreadable medical scans.
    
- **Resolution:** Develop an adaptive bitrate WebRTC prototype and test image compression algorithms under simulated low-bandwidth conditions.
    

#### Iteration 3 — Full Deployment & Hospital ERP Integration

- **Objective:** Integrate billing, pharmacy prescriptions, and production database scaling.
    
- **Risk Identified:** Database contention during peak morning outpatient hours.
    
- **Resolution:** Implement read-replicas, load testing, and full system verification before nationwide rollout.
    

---

### 4. Advantages and Disadvantages for Large-Scale Enterprise Projects (2 Marks)

**Two Major Advantages:**

1. **Early Risk Mitigation:** High-risk technical and architectural flaws are detected and resolved in early loops through prototyping, preventing catastrophic project failure late in development.
    
2. **Flexibility for Changing Requirements:** Frequent stakeholder reviews at the end of every spiral loop allow enterprise clients to refine business requirements incrementally without restarting the project.
    

**Two Major Disadvantages:**

1. **High Cost and Management Overhead:** Continuous risk assessment, prototype creation, and formal reviews require specialized risk-analysis expertise, making the model expensive and complex to manage.
    
2. **Indefinite Timeline Risk:** Without strict governance, spiral iterations can continue indefinitely if stakeholders keep introducing new risks or scope changes, delaying final production release.
    

---

## Quick Revision Checklist

- Program vs. Software Product
    
- Four SDLC phases
    
- Four components of a DFD and their symbols
    
- Level-0 vs. Level-1 DFD
    
- Definition and importance of Software Engineering
    
- Iterative Waterfall Model and feedback loops
    
- Reliability, Maintainability, Scalability, and Portability
    
- Spiral Model and its risk-driven nature
    
- Four quadrants of the Spiral Model
    
- Telemedicine project example
    
- Advantages and disadvantages of the Spiral Model