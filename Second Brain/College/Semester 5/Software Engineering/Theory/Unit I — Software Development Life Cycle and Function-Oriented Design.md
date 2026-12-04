---

subject: Software Engineering  
unit: 1  
title: Software Development Life Cycle and Function-Oriented Design  
contact_hours: 7  
tags:

- software-engineering
    
- SDLC
    
- structured-design
    
- software-process
    
- unit-1
    

---
k n
# Unit I — Software Development Life Cycle and Function-Oriented Design

## 1. Introduction to Software Engineering

### 1.1 Definition of Software Engineering

[[Software Engineering]] is the systematic, disciplined and measurable approach to the development, operation, maintenance and evolution of software.

It applies engineering principles, methods and tools to produce reliable, efficient, maintainable and cost-effective software systems.

**According to IEEE:** Software Engineering is the application of a systematic, disciplined and quantifiable approach to the development, operation and maintenance of software.

### 1.2 Objectives of Software Engineering

1. **Reliability:** Develop software that performs consistently without failure.
    
2. **Efficiency:** Ensure optimal utilization of CPU, memory and other resources.
    
3. **Maintainability:** Make software easy to modify, update and improve.
    
4. **Scalability:** Allow software to handle increasing workloads.
    
5. **Reusability:** Enable components to be reused in different applications.
    
6. **Cost-effectiveness:** Minimize development and maintenance expenses.
    
7. **Quality:** Deliver software that meets specified requirements.
    

### 1.3 Characteristics of Good Software

- Correctness – Meets specified requirements.
    
- Reliability – Performs consistently under expected conditions.
    
- Usability – Easy to learn and operate.
    
- Efficiency – Uses system resources effectively.
    
- Maintainability – Easy to modify and debug.
    
- Portability – Can operate across different platforms.
    
- Security – Protects data and prevents unauthorized access.
    
- Scalability – Supports increasing users and workloads.
    

### 1.4 Software Engineering vs Traditional Programming

|Software Engineering|Traditional Programming|
|---|---|
|Systematic engineering approach|Primarily focuses on writing code|
|Uses defined development processes|May follow an informal approach|
|Includes planning and documentation|Documentation may be limited|
|Emphasizes testing and quality assurance|Testing may be less structured|
|Suitable for large-scale projects|Often suitable for smaller programs|
|Includes maintenance and evolution|Often focuses on initial implementation|

**Important exam point:** Software engineering is not merely programming; it covers the entire software development lifecycle.

---

## 2. Software Development Life Cycle (SDLC)

### 2.1 Definition

[[Software Development Life Cycle (SDLC)]] is a structured process that defines the stages involved in developing software, from initial planning to deployment and maintenance.

It provides a systematic framework for developing high-quality software within the specified time and budget.

### 2.2 Objectives of SDLC

1. Establish a structured development process.
    
2. Improve software quality and reliability.
    
3. Reduce development risks and errors.
    
4. Control project cost and schedule.
    
5. Ensure customer requirements are satisfied.
    
6. Simplify testing, maintenance and future modifications.
    

### 2.3 Phases of SDLC

#### Phase 1: Planning and Feasibility Study

Determines the purpose, scope, resources, estimated cost and feasibility of the proposed software project.

**Activities:**

- Identify the problem.
    
- Define project objectives.
    
- Determine project scope.
    
- Estimate cost and resources.
    
- Identify possible risks.
    
- Conduct feasibility analysis.
    

**Types of Feasibility Study:**

1. **Technical Feasibility:** Determines whether the required technology, hardware, software and technical expertise are available.
    
2. **Economic Feasibility:** Evaluates whether the expected benefits justify the development cost.
    
3. **Operational Feasibility:** Determines whether the system can operate effectively within the organization.
    
4. **Legal Feasibility:** Checks compliance with laws, regulations and licensing requirements.
    
5. **Schedule Feasibility:** Determines whether the project can be completed within the available time.
    

#### Phase 2: Requirement Analysis

[[Requirement Analysis]] involves collecting, studying and documenting the needs of users and stakeholders.

**Activities:**

- Requirement elicitation.
    
- Requirement analysis.
    
- Requirement prioritization.
    
- Requirement validation.
    
- Preparation of [[Software Requirements Specification (SRS)]].
    

**Output:** Software Requirements Specification (SRS) document.

#### Phase 3: System Design

[[Software Design]] converts the requirements into a technical blueprint for implementation.

**Types of Design:**

- **High-Level Design (HLD):** Defines the overall architecture, major modules, components and their interactions.
    
- **Low-Level Design (LLD):** Describes the internal logic, algorithms, data structures and detailed module specifications.
    

**Design activities:**

- System architecture design.
    
- Database design.
    
- Interface design.
    
- Module design.
    
- Data structure selection.
    

**Output:** Software Design Document (SDD).

#### Phase 4: Implementation or Coding

The design is converted into executable programs using programming languages.

**Activities:**

- Write source code.
    
- Follow coding standards.
    
- Develop individual modules.
    
- Perform code reviews.
    
- Use version control systems.
    

**Output:** Executable software components.

#### Phase 5: Testing

[[Software Testing]] verifies and validates whether the developed software meets the specified requirements.

**Major testing levels:**

1. **Unit Testing:** Tests individual functions or modules.
    
2. **Integration Testing:** Tests interactions between integrated modules.
    
3. **System Testing:** Tests the complete software system.
    
4. **Acceptance Testing:** Determines whether the software satisfies user requirements.
    

**Output:** Tested and verified software.

#### Phase 6: Deployment

The completed software is released and installed in the target environment.

**Activities:**

- Software installation.
    
- Environment configuration.
    
- Data migration.
    
- User training.
    
- Release management.
    

#### Phase 7: Maintenance

[[Software Maintenance]] involves modifying software after deployment to correct defects, improve performance or adapt to changing requirements.

**Types of Software Maintenance:**

1. **Corrective Maintenance:** Fixes errors and defects discovered after deployment.
    
2. **Adaptive Maintenance:** Modifies software to work with changes in the environment, such as new operating systems or hardware.
    
3. **Perfective Maintenance:** Improves performance, usability and functionality.
    
4. **Preventive Maintenance:** Modifies software to prevent potential future problems and improve maintainability.
    

### 2.4 SDLC Flow Diagram

```
Planning and Feasibility
          |
          v
  Requirement Analysis
          |
          v
     System Design
          |
          v
    Implementation
          |
          v
       Testing
          |
          v
      Deployment
          |
          v
      Maintenance
          |
          v
     Software Evolution
```

### 2.5 Advantages of SDLC

- Provides a systematic development approach.
    
- Improves project planning and control.
    
- Reduces development risks.
    
- Improves software quality.
    
- Ensures proper documentation.
    
- Makes maintenance easier.
    

### 2.6 Limitations of SDLC

- Some models require extensive documentation.
    
- Changes may be expensive in rigid processes.
    
- Development can become time-consuming.
    
- Incorrect initial requirements may affect the entire project.
    
- Certain models offer limited flexibility.
    

---

## 3. Software Life Cycle Models

### 3.1 Definition

[[Software Life Cycle Model]] is a representation of the stages, activities and processes followed during software development.

It defines how development activities are organized, executed and managed throughout the software lifecycle.

### 3.2 Waterfall Model

[[Waterfall Model]] is a traditional sequential software development model in which each development phase must be completed before the next phase begins.

**Phases:**

1. Requirement Analysis
    
2. System Design
    
3. Implementation
    
4. Testing
    
5. Deployment
    
6. Maintenance
    

**Diagram:**

```
Requirements
     |
     v
   Design
     |
     v
Implementation
     |
     v
   Testing
     |
     v
 Deployment
     |
     v
 Maintenance
```

**Advantages:**

- Simple and easy to understand.
    
- Clearly defined development stages.
    
- Easy project management.
    
- Suitable for projects with stable requirements.
    
- Documentation is well organized.
    

**Disadvantages:**

- Difficult to accommodate changing requirements.
    
- Working software appears relatively late.
    
- Testing occurs after implementation.
    
- High risk when requirements are unclear.
    

**Applications:** Small projects with clearly defined and stable requirements.

### 3.3 Prototyping Model

[[Prototyping Model]] is a software development approach in which an initial working model or prototype is developed to understand and validate user requirements.

**Phases:**

1. Initial Requirement Gathering.
    
2. Quick Design.
    
3. Prototype Development.
    
4. User Evaluation.
    
5. Prototype Refinement.
    
6. Final System Development.
    
7. Testing and Deployment.
    

**Types of Prototyping:**

- **Throwaway Prototyping:** The prototype is created to understand requirements and is discarded before actual development.
    
- **Evolutionary Prototyping:** The prototype is continuously improved until it becomes the final software system.
    

**Advantages:**

- Helps clarify unclear requirements.
    
- Encourages user involvement.
    
- Identifies problems early.
    
- Improves user satisfaction.
    

**Disadvantages:**

- Frequent changes may increase cost.
    
- Users may confuse the prototype with the final system.
    
- Poorly managed prototypes may result in weak architecture.
    
- Scope may continuously expand.
    

**Applications:** Projects with unclear or frequently changing requirements.

### 3.4 Incremental Model

[[Incremental Model]] is a software development approach in which the system is developed and delivered in multiple smaller functional releases called increments.

Each increment adds new functionality to the existing system.

**Process:**

1. Requirement Analysis.
    
2. Overall System Design.
    
3. Divide the system into increments.
    
4. Develop the first increment.
    
5. Test and release it.
    
6. Develop subsequent increments.
    
7. Integrate and maintain the complete system.
    

**Advantages:**

- Early delivery of usable software.
    
- Easier testing and debugging.
    
- Supports changing requirements.
    
- Reduces initial development risk.
    
- Allows customer feedback after each release.
    

**Disadvantages:**

- Requires good architectural planning.
    
- Integration may become complex.
    
- Total cost may increase if increments are poorly managed.
    
- Requires careful identification of functional priorities.
    

**Applications:** Large systems that can be divided into independent functional modules.

### 3.5 Spiral Model

[[Spiral Model]] is a risk-driven software development model that combines iterative development with systematic risk analysis.

Development proceeds through repeated cycles called spirals.

**Four major activities in each spiral:**

1. **Objective Setting:** Define objectives, alternatives and constraints.
    
2. **Risk Analysis:** Identify and evaluate risks; develop prototypes where necessary.
    
3. **Development and Validation:** Develop and test the next version of the software.
    
4. **Planning:** Review progress and plan the next iteration.
    

**Advantages:**

- Strong emphasis on risk management.
    
- Supports changing requirements.
    
- Suitable for large and complex systems.
    
- Allows continuous customer feedback.
    

**Disadvantages:**

- Expensive and time-consuming.
    
- Requires expertise in risk assessment.
    
- Complex project management.
    
- Not suitable for small projects.
    

**Applications:** Large, complex and high-risk software projects.

### 3.6 V-Model

[[V-Model]] or Verification and Validation Model is an extension of the Waterfall Model in which each development phase has a corresponding testing phase.

**Verification:** Are we building the product right?

**Validation:** Are we building the right product?

|Development Phase|Corresponding Testing Phase|
|---|---|
|Requirement Analysis|Acceptance Testing|
|System Design|System Testing|
|High-Level Design|Integration Testing|
|Low-Level Design|Unit Testing|
|Coding|Implementation|

**Advantages:**

- Testing is planned early.
    
- Clear relationship between development and testing.
    
- Easy to manage.
    
- Suitable for projects with stable requirements.
    

**Disadvantages:**

- Difficult to accommodate changing requirements.
    
- Limited flexibility.
    
- Working software is delivered late.
    

**Applications:** Safety-critical, regulated and well-defined systems.

### 3.7 Agile Model

[[Agile Software Development]] is an iterative and incremental development approach that emphasizes customer collaboration, continuous delivery and adaptability to changing requirements.

**Core principles:**

- Customer collaboration.
    
- Working software.
    
- Continuous feedback.
    
- Adaptability.
    
- Frequent delivery.
    
- Team collaboration.
    

**Agile Development Process:**

1. Requirement gathering.
    
2. Sprint planning.
    
3. Design and development.
    
4. Testing.
    
5. Review.
    
6. Retrospective.
    
7. Next iteration.
    

**Important Agile Frameworks:**

- [[Scrum]] – Uses sprints, product backlog, sprint backlog and defined team responsibilities.
    
- [[Kanban]] – Uses a visual workflow board to manage tasks and limit work in progress.
    
- [[Extreme Programming (XP)]] – Emphasizes pair programming, continuous integration, simple design and test-driven development.
    

**Advantages:**

- Highly flexible.
    
- Continuous customer feedback.
    
- Early and frequent delivery.
    
- Faster response to changing requirements.
    
- Continuous improvement.
    

**Disadvantages:**

- Requires continuous customer involvement.
    
- Difficult to predict total cost and schedule.
    
- Requires experienced and collaborative teams.
    
- Documentation may receive less emphasis if poorly managed.
    

**Applications:** Web applications, mobile applications and products with evolving requirements.

### 3.8 Comparison of Software Life Cycle Models

|Model|Main Characteristic|Best Suited For|
|---|---|---|
|Waterfall|Sequential development|Stable requirements|
|Prototyping|Early working model|Unclear requirements|
|Incremental|Multiple functional releases|Modular systems|
|Spiral|Risk-driven iterations|Large, high-risk projects|
|V-Model|Development and testing correspondence|Critical systems|
|Agile|Iterative and adaptive development|Changing requirements|

**Important examination question:** Compare Waterfall, Spiral and Agile models with their advantages and disadvantages.

---

## 4. Function-Oriented Software Design

### 4.1 Definition

[[Function-Oriented Design]] is a software design approach in which a system is divided into smaller functions or procedures, each responsible for performing a specific task.

It focuses on the functions and processes that transform input data into output data.

**Main concept:** Divide a complex system into smaller, manageable functions.

### 4.2 Characteristics

1. Function-based decomposition.
    
2. Top-down design approach.
    
3. Emphasis on algorithms and processes.
    
4. Uses structured programming principles.
    
5. Data flows between functions.
    
6. Encourages modularity and functional independence.
    

### 4.3 Advantages

- Easy to understand and implement.
    
- Supports modular development.
    
- Simplifies debugging and testing.
    
- Suitable for procedural programming languages.
    
- Encourages systematic problem decomposition.
    

### 4.4 Disadvantages

- Data and functions are generally separated.
    
- Changes in shared data structures may affect multiple functions.
    
- Reusability may be limited compared with well-designed object-oriented systems.
    
- Large systems can become difficult to maintain.
    

---

## 5. Structured Analysis

### 5.1 Definition

[[Structured Analysis]] is a systematic method of analyzing software requirements by breaking a complex system into smaller processes and representing the flow of data through diagrams.

It focuses on **what the system should do**, rather than how it will be implemented.

### 5.2 Objectives

- Understand user requirements.
    
- Identify system processes.
    
- Identify inputs and outputs.
    
- Represent data movement.
    
- Define system boundaries.
    
- Divide complex systems into smaller processes.
    

### 5.3 Tools and Techniques of Structured Analysis

#### A. Data Flow Diagram (DFD)

[[Data Flow Diagram (DFD)]] is a graphical representation that shows how data enters, moves through, is processed by and leaves a system.

**Four main components:**

1. **External Entity:** An outside source or destination of data.
    
2. **Process:** Transforms input data into output data.
    
3. **Data Flow:** Represents the movement of data.
    
4. **Data Store:** Represents stored information.
    

**Common DFD notation:**

|Component|Meaning|Common Symbol|
|---|---|---|
|External Entity|Source or destination|Rectangle|
|Process|Data transformation|Circle or rounded rectangle|
|Data Flow|Movement of data|Arrow|
|Data Store|Stored data|Parallel lines or open rectangle|

**Example: Online Banking System**

- Customer: External Entity.
    
- Login Validation: Process.
    
- Account Database: Data Store.
    
- Login Details: Data Flow.
    

**Levels of DFD:**

1. **Context Diagram (Level 0):** Represents the entire system as one process and shows interactions with external entities.
    
2. **Level 1 DFD:** Breaks the main system into major subprocesses.
    
3. **Level 2 DFD:** Further decomposes individual Level 1 processes into detailed subprocesses.
    

**Important DFD rules:**

- Every process should have at least one input and one output.
    
- Data should not flow directly between two external entities.
    
- Data should not flow directly between two data stores.
    
- Data should not flow directly between an external entity and a data store without a process.
    
- Processes should have meaningful names.
    

#### B. Data Dictionary

[[Data Dictionary]] is a centralized collection of information about data elements, data structures, data flows and data stores used in a system.

**It contains:**

- Data element names.
    
- Data types.
    
- Data sizes.
    
- Data descriptions.
    
- Data structures.
    
- Relationships between data elements.
    

**Example:**

|Field|Description|
|---|---|
|Student_ID|Unique student identifier|
|Name|Student name|
|Email|Student email address|
|Department|Academic department|

**Advantages:**

- Improves consistency.
    
- Reduces ambiguity.
    
- Helps developers understand data structures.
    
- Supports system documentation.
    

#### C. Entity Relationship Diagram (ERD)

[[Entity Relationship Diagram (ERD)]] represents entities, their attributes and relationships in a database-oriented system.

**Main components:**

- Entity – A real-world object, such as Student.
    
- Attribute – A property, such as Student_ID.
    
- Relationship – An association between entities.
    
- Cardinality – Defines relationship types such as one-to-one, one-to-many and many-to-many.
    

**Example:** A Student enrolls in a Course.

#### D. Decision Tree

[[Decision Tree]] is a graphical representation of decision-making logic using branches to show possible conditions and outcomes.

**Example:**

```
Is attendance >= 75%?
       /       \
     Yes        No
      |          |
   Eligible   Not Eligible
```

#### E. Decision Table

[[Decision Table]] is a tabular representation of conditions and their corresponding actions.

It is particularly useful when a system contains multiple combinations of conditions.

**Example:**

|Attendance|Fees Paid|Action|
|---|---|---|
|Yes|Yes|Allow Exam|
|Yes|No|Block Exam|
|No|Yes|Block Exam|
|No|No|Block Exam|

### 5.4 Advantages of Structured Analysis

- Provides clear requirement documentation.
    
- Makes complex systems easier to understand.
    
- Improves communication between users and developers.
    
- Identifies missing or unnecessary processes.
    
- Supports systematic system development.
    

---

## 6. Structured Design

### 6.1 Definition

[[Structured Design]] is a systematic design technique that converts the results of structured analysis into a modular software architecture.

It focuses on **how the system should be organized and implemented**.

### 6.2 Objectives

1. Divide the system into manageable modules.
    
2. Reduce complexity.
    
3. Improve module independence.
    
4. Minimize dependencies between modules.
    
5. Improve maintainability and testing.
    
6. Develop a clear software architecture.
    

### 6.3 Important Concepts

#### A. Modularity

[[Modularity]] refers to dividing a software system into smaller independent components called modules.

**Benefits:**

- Easier debugging.
    
- Simplified maintenance.
    
- Improved reusability.
    
- Parallel development.
    
- Reduced complexity.
    

#### B. Cohesion

[[Cohesion]] refers to the degree to which the elements within a module are related to one another.

**High cohesion is desirable** because a module should perform one well-defined responsibility.

**Types of Cohesion (lowest to highest):**

1. **Coincidental Cohesion:** Unrelated tasks are grouped into the same module.
    
2. **Logical Cohesion:** Similar types of tasks are grouped together.
    
3. **Temporal Cohesion:** Tasks executed at the same time are grouped together.
    
4. **Procedural Cohesion:** Tasks are grouped because they follow a particular sequence.
    
5. **Communicational Cohesion:** Tasks operate on the same data.
    
6. **Sequential Cohesion:** The output of one task becomes the input of another.
    
7. **Functional Cohesion:** All elements contribute to one specific function.
    

**Most desirable:** Functional Cohesion.

#### C. Coupling

[[Coupling]] refers to the degree of dependency between different software modules.

**Low coupling is desirable** because changes in one module should have minimal impact on others.

**Types of Coupling (highest to lowest):**

1. **Content Coupling:** One module directly accesses or modifies the internal data or code of another module.
    
2. **Common Coupling:** Multiple modules share global data.
    
3. **External Coupling:** Modules depend on externally imposed interfaces, formats or protocols.
    
4. **Control Coupling:** One module passes control information that determines the behavior of another module.
    
5. **Stamp Coupling:** Modules share a composite data structure but use only parts of it.
    
6. **Data Coupling:** Modules communicate through only the necessary data parameters.
    

**Most desirable:** Data Coupling.

#### D. Functional Independence

[[Functional Independence]] means that each module performs a specific task with minimal dependency on other modules.

It is achieved through:

- High cohesion.
    
- Low coupling.
    

### 6.4 Structured Design Techniques

#### A. Transform Analysis

[[Transform Analysis]] is a structured design technique used when data passes through a system in a sequence of input, transformation and output operations.

**Three major components:**

1. Afferent Flow – Input data processing.
    
2. Transform Centre – Core data transformation.
    
3. Efferent Flow – Output data processing.
    

#### B. Transaction Analysis

[[Transaction Analysis]] is used when a system receives an input that determines which of several alternative processing paths should be executed.

**Example:** An ATM system selects different operations based on the user's choice:

- Withdraw Cash.
    
- Deposit Money.
    
- Check Balance.
    

### 6.5 Structure Chart

[[Structure Chart]] is a hierarchical diagram that represents the organization of modules and their calling relationships in a software system.

**Main elements:**

- Module – Represents a functional unit.
    
- Module Call – Represents one module invoking another.
    
- Data Couple – Represents data passed between modules.
    
- Control Couple – Represents control information passed between modules.
    

### 6.6 Structured Analysis vs Structured Design

|Structured Analysis|Structured Design|
|---|---|
|Focuses on what the system does|Focuses on how the system is organized|
|Requirement-oriented|Design-oriented|
|Identifies processes and data flows|Identifies modules and their relationships|
|Uses DFDs and data dictionaries|Uses structure charts|
|Describes the problem|Provides a solution structure|
|Output is an analysis model|Output is a design model|

---

## 7. Extended SDLC Models

### 7.1 Definition

[[Extended SDLC Models]] are enhanced software development approaches that incorporate additional practices, iterations, feedback mechanisms, testing activities or specialized development techniques into traditional lifecycle processes.

They aim to improve flexibility, quality, risk management and development efficiency.

### 7.2 Iterative Model

[[Iterative Model]] develops software through repeated cycles, where each iteration improves and refines the existing system.

**Process:**

1. Initial planning.
    
2. Initial design.
    
3. Development.
    
4. Testing.
    
5. Evaluation.
    
6. Refinement in the next iteration.
    

**Advantages:**

- Early identification of defects.
    
- Supports changing requirements.
    
- Continuous improvement.
    
- Early feedback.
    

**Disadvantages:**

- Requires careful iteration management.
    
- Repeated modifications may increase costs.
    
- Requires a strong initial architecture.
    

### 7.3 RAD Model

[[Rapid Application Development (RAD)]] is an iterative development approach that emphasizes rapid prototyping, user involvement and reusable components to reduce development time.

**Phases:**

1. Requirements Planning.
    
2. User Design.
    
3. Construction.
    
4. Cutover (testing and deployment).
    

**Advantages:**

- Faster development.
    
- Frequent user feedback.
    
- Reuse of components.
    
- Early delivery.
    

**Disadvantages:**

- Requires skilled developers.
    
- Requires active user involvement.
    
- Not suitable for every large or highly complex system.
    
- Requires modular system design.
    

### 7.4 Component-Based Development Model

[[Component-Based Software Engineering (CBSE)]] is an approach in which software is developed by integrating pre-existing reusable software components.

**Steps:**

1. Identify required components.
    
2. Search for reusable components.
    
3. Evaluate components.
    
4. Adapt components if necessary.
    
5. Integrate components.
    
6. Test the complete system.
    

**Advantages:**

- Reduces development time.
    
- Encourages reusability.
    
- Reduces development cost.
    
- Improves productivity.
    

**Disadvantages:**

- Component compatibility problems.
    
- Limited control over third-party components.
    
- Integration difficulties.
    
- Dependency on component vendors.
    

### 7.5 Concurrent Development Model

[[Concurrent Development Model]] allows multiple software development activities to progress simultaneously rather than following a strictly sequential order.

For example:

- Requirement analysis may be completed while another team works on system design.
    
- Testing activities may begin while implementation continues.
    

**Advantages:**

- Parallel development.
    
- Faster project completion.
    
- Better handling of large projects.
    

**Disadvantages:**

- Complex coordination.
    
- Requires effective communication.
    
- Dependency management can be difficult.
    

### 7.6 DevOps Model

[[DevOps]] is a software development and operations approach that promotes collaboration between development and IT operations teams through automation, continuous integration and continuous delivery.

**DevOps Lifecycle:**

1. Plan.
    
2. Code.
    
3. Build.
    
4. Test.
    
5. Release.
    
6. Deploy.
    
7. Operate.
    
8. Monitor.
    

**Important DevOps concepts:**

- [[Continuous Integration (CI)]] – Frequently merging code changes into a shared repository and automatically building and testing them.
    
- [[Continuous Delivery (CD)]] – Keeping software ready for release through automated build, test and deployment preparation.
    
- [[Continuous Deployment]] – Automatically releasing validated changes to production.
    
- [[Infrastructure as Code (IaC)]] – Managing infrastructure through machine-readable configuration.
    
- [[Monitoring]] – Continuously observing system performance and availability.
    

**Advantages:**

- Faster delivery.
    
- Improved collaboration.
    
- Automated testing and deployment.
    
- Faster feedback.
    
- Better operational reliability.
    

---

## 8. Software Process Improvement Concepts

### 8.1 Definition

[[Software Process Improvement (SPI)]] is a systematic approach to analyzing, evaluating and improving software development processes to enhance quality, productivity, efficiency and predictability.

### 8.2 Objectives of SPI

1. Improve software quality.
    
2. Reduce development costs.
    
3. Minimize defects.
    
4. Improve productivity.
    
5. Reduce project delays.
    
6. Improve customer satisfaction.
    
7. Standardize development processes.
    

### 8.3 Software Process Improvement Cycle

**PDCA Cycle:**

[[PDCA Cycle]] stands for Plan, Do, Check and Act. It is a continuous improvement methodology.

**1. Plan:**

- Identify existing problems.
    
- Analyze current processes.
    
- Set improvement objectives.
    
- Develop an improvement plan.
    

**2. Do:**

- Implement the proposed improvements.
    
- Conduct pilot projects.
    
- Train employees.
    

**3. Check:**

- Measure performance.
    
- Compare results with objectives.
    
- Identify gaps.
    

**4. Act:**

- Standardize successful improvements.
    
- Correct identified problems.
    
- Begin another improvement cycle.
    

### 8.4 Software Process Improvement Models and Frameworks

#### A. Capability Maturity Model (CMM)

[[Capability Maturity Model (CMM)]] is a framework developed by the Software Engineering Institute (SEI) to evaluate and improve the maturity of an organization's software development processes.

**Five Maturity Levels:**

|Level|Name|Description|
|---|---|---|
|1|Initial|Processes are unpredictable and informal|
|2|Repeatable|Basic project management practices are established|
|3|Defined|Processes are documented and standardized|
|4|Managed|Processes are measured and quantitatively controlled|
|5|Optimizing|Continuous process improvement is emphasized|

**Explanation:**

1. **Initial:** Development depends heavily on individual effort and experience.
    
2. **Repeatable:** Basic project management practices allow similar projects to repeat earlier successes.
    
3. **Defined:** Standard processes are documented and followed across the organization.
    
4. **Managed:** Quantitative measurements are used to control and evaluate processes.
    
5. **Optimizing:** Continuous improvement and defect prevention are emphasized.
    

#### B. Capability Maturity Model Integration (CMMI)

[[Capability Maturity Model Integration (CMMI)]] is an improved process improvement framework that provides guidance for improving organizational performance and process capabilities.

It can be used across software development, service delivery and organizational operations.

#### C. ISO 9001

[[ISO 9001]] is an international standard that specifies requirements for a Quality Management System (QMS).

It emphasizes:

- Customer satisfaction.
    
- Process consistency.
    
- Continuous improvement.
    
- Evidence-based decision-making.
    
- Quality management.
    

### 8.5 Software Process Metrics

[[Software Metrics]] are quantitative measures used to evaluate software products, processes and projects.

Examples:

- Defect Density.
    
- Productivity.
    
- Schedule Variance.
    
- Effort Variance.
    
- Code Complexity.
    
- Customer Satisfaction.
    

**Defect Density:**

$$  
\text{Defect Density} = \frac{\text{Total Number of Defects}}{\text{Software Size}}  
$$

Software size may be measured in KLOC (thousand lines of code) or function points.

**Productivity:**

$$  
\text{Productivity} = \frac{\text{Software Output}}{\text{Effort}}  
$$

### 8.6 Benefits of Software Process Improvement

- Higher software quality.
    
- Reduced development cost.
    
- Better project predictability.
    
- Improved productivity.
    
- Reduced risks.
    
- Better customer satisfaction.
    
- Consistent development practices.
    

---

## 9. Version Control Systems

### 9.1 Definition

[[Version Control System (VCS)]] is a software tool that records and manages changes made to source code and other project files over time.

It allows developers to track modifications, collaborate, maintain different versions and restore earlier states of a project.

### 9.2 Objectives

1. Track source code changes.
    
2. Support team collaboration.
    
3. Maintain project history.
    
4. Manage different development branches.
    
5. Restore previous versions.
    
6. Prevent loss of source code.
    
7. Support parallel development.
    

### 9.3 Types of Version Control Systems

#### A. Local Version Control System

[[Local Version Control System]] stores version history on a single local computer.

**Advantages:**

- Simple implementation.
    
- No network required.
    
- Easy to use for individual projects.
    

**Disadvantages:**

- Difficult team collaboration.
    
- Risk of data loss if the local system fails.
    
- Limited sharing capabilities.
    

#### B. Centralized Version Control System (CVCS)

[[Centralized Version Control System]] stores project files and version history on a central server.

Developers access the central repository to retrieve and submit changes.

**Example:** [[Apache Subversion (SVN)]].

**Advantages:**

- Centralized management.
    
- Easier access control.
    
- Single source of project history.
    

**Disadvantages:**

- Requires server availability.
    
- Server failure can interrupt collaboration.
    
- Limited offline functionality.
    

#### C. Distributed Version Control System (DVCS)

[[Distributed Version Control System]] allows every developer to maintain a complete local copy of the repository, including its version history.

**Example:** [[Git]].

**Advantages:**

- Supports offline work.
    
- Faster local operations.
    
- Multiple branches.
    
- Better collaboration.
    
- Repository redundancy.
    

**Disadvantages:**

- More complex for beginners.
    
- Merge conflicts can occur.
    
- Requires proper branch management.
    

### 9.4 Git

[[Git]] is a distributed version control system used to track changes in files and coordinate software development among multiple developers.

**Important Git Terminology:**

1. **Repository:** A storage location containing project files and version history.
    
2. **Commit:** A recorded snapshot of changes.
    
3. **Branch:** An independent line of development.
    
4. **Merge:** Combining changes from different branches.
    
5. **Clone:** Creating a local copy of a remote repository.
    
6. **Push:** Uploading local commits to a remote repository.
    
7. **Pull:** Fetching and integrating changes from a remote repository.
    
8. **Fetch:** Downloading remote changes without automatically integrating them.
    
9. **Merge Conflict:** A situation where Git cannot automatically reconcile conflicting changes.
    
10. **Working Directory:** The current project files being modified.
    
11. **Staging Area:** The intermediate area where changes are prepared before committing.
    
12. **HEAD:** A reference indicating the currently checked-out commit or branch position.
    

### 9.5 Basic Git Workflow

```
Working Directory
       |
       | git add
       v
  Staging Area
       |
       | git commit
       v
 Local Repository
       |
       | git push
       v
 Remote Repository
```

### 9.6 Important Git Commands

|Command|Purpose|
|---|---|
|`git init`|Initializes a repository|
|`git clone`|Copies an existing repository|
|`git status`|Displays the current repository status|
|`git add`|Adds changes to the staging area|
|`git commit`|Records staged changes|
|`git log`|Displays commit history|
|`git branch`|Lists or manages branches|
|`git switch`|Switches branches|
|`git merge`|Combines branches|
|`git fetch`|Downloads remote updates|
|`git pull`|Fetches and integrates remote updates|
|`git push`|Uploads local commits|
|`git diff`|Shows differences between versions|
|`git restore`|Restores file content|
|`git reset`|Moves repository references and optionally modifies staging or working state|

### 9.7 Git vs GitHub

|Git|GitHub|
|---|---|
|Version control system|Cloud-based development platform|
|Works locally|Provides remote hosting|
|Tracks file changes|Hosts Git repositories|
|Can work offline|Requires network for remote collaboration|
|Developed by Linus Torvalds|Operated by GitHub, a Microsoft subsidiary|

**Important:** Git and GitHub are not the same. Git is the version control system; GitHub is a platform for hosting and collaborating on Git repositories.

### 9.8 Advantages of Version Control

- Maintains complete project history.
    
- Enables team collaboration.
    
- Supports parallel development.
    
- Makes rollback possible.
    
- Helps identify when and why changes occurred.
    
- Reduces the risk of losing work.
    
- Improves development coordination.
    

---

## 10. AI-Assisted Software Process Selection

### 10.1 Definition

[[AI-Assisted Software Process Selection]] refers to the use of Artificial Intelligence techniques to analyze project characteristics and recommend an appropriate software development process or lifecycle model.

Traditional process selection depends mainly on human experience and judgment, whereas AI-assisted selection can use historical project data and machine learning to support decision-making.

### 10.2 Need for AI-Assisted Process Selection

Different software projects have different requirements, risks, complexity and constraints. Selecting the wrong development model may increase cost, delays and project failure.

AI can help analyze these characteristics and recommend a suitable process model.

### 10.3 Factors Affecting Process Selection

1. **Requirement Stability:** Stable requirements may favor Waterfall or V-Model, while changing requirements may favor Agile.
    
2. **Project Size:** Large projects may require structured or iterative approaches.
    
3. **Project Complexity:** Complex projects may benefit from Spiral or iterative development.
    
4. **Risk Level:** High-risk projects may benefit from the Spiral Model.
    
5. **Customer Involvement:** High customer involvement supports Agile or Prototyping.
    
6. **Budget:** Available financial resources influence model selection.
    
7. **Time Constraints:** Tight deadlines may favor incremental or RAD approaches.
    
8. **Team Experience:** Team skills and experience affect process suitability.
    

### 10.4 Role of AI in Process Selection

AI can support software process selection through:

- Machine Learning – Learns from historical project data.
    
- Predictive Analytics – Estimates project outcomes.
    
- Classification – Categorizes projects and recommends suitable models.
    
- Natural Language Processing (NLP) – Analyzes requirement documents.
    
- Decision Support Systems – Helps project managers compare alternatives.
    
- Optimization Algorithms – Supports resource and schedule planning.
    

### 10.5 AI-Assisted Process Selection Workflow

```
Project Information
        |
        v
 Data Collection
        |
        v
 Data Preprocessing
        |
        v
 AI / ML Analysis
        |
        v
 Process Model Recommendation
        |
        v
 Human Evaluation
        |
        v
 Final Process Selection
```

### 10.6 Example

Consider three software projects:

|Project|Characteristics|Recommended Model|
|---|---|---|
|Banking transaction system|High reliability and stable requirements|V-Model|
|E-commerce application|Changing requirements and frequent releases|Agile|
|Aerospace control software|High complexity and risk|Spiral|

An AI-based recommendation system could analyze project features and historical outcomes to suggest suitable development models.

### 10.7 Advantages

- Faster decision-making.
    
- Data-driven recommendations.
    
- Better analysis of project characteristics.
    
- Can learn from historical project data.
    
- Helps reduce selection errors.
    
- Supports project managers.
    

### 10.8 Limitations

- Depends on the quality of historical data.
    
- AI recommendations may be inaccurate.
    
- Complex project contexts may not be fully represented.
    
- Requires human judgment and validation.
    
- Models may inherit biases from training data.
    

**Important exam point:** AI assists the project manager; it does not completely replace human decision-making in software process selection.

---

## 11. Important Mathematical Formulas

Unit I is predominantly theoretical. There are no major numerical formula-based topics explicitly prescribed in the syllabus. However, the following basic software engineering metrics are useful to understand.

### 11.1 Software Productivity

$$  
\text{Productivity} = \frac{\text{Software Size}}{\text{Effort}}  
$$

### 11.2 Defect Density

$$  
\text{Defect Density} = \frac{\text{Number of Defects}}{\text{Software Size}}  
$$

### 11.3 Schedule Variance

Using the common Earned Value Management convention:

$$  
SV = EV - PV  
$$

Where:

- EV = Earned Value.
    
- PV = Planned Value.
    

### 11.4 Cost Variance

$$  
CV = EV - AC  
$$

Where:

- EV = Earned Value.
    
- AC = Actual Cost.
    

**Note:** FPA and COCOMO are mentioned in Unit IV, not Unit I. Do not confuse their formulas with Unit I syllabus requirements.

---

## 12. Important Differences for Examinations

### 12.1 Waterfall vs Agile

|Waterfall|Agile|
|---|---|
|Sequential approach|Iterative and incremental approach|
|Requirements generally fixed|Requirements can evolve|
|Limited customer involvement during development|Continuous customer collaboration|
|Testing usually follows implementation|Testing occurs throughout iterations|
|Changes are comparatively expensive|Changes are more easily accommodated|
|Delivery generally occurs late|Frequent delivery|

### 12.2 Iterative vs Incremental Model

|Iterative|Incremental|
|---|---|
|Improves the existing system through repeated cycles|Adds new functionality through multiple releases|
|Focuses on refinement|Focuses on adding features|
|Each iteration improves the previous version|Each increment adds a functional part|
|Feedback guides successive improvements|Prioritized functionality guides successive releases|

### 12.3 Cohesion vs Coupling

|Cohesion|Coupling|
|---|---|
|Relationship within a module|Dependency between modules|
|High cohesion is desirable|Low coupling is desirable|
|Improves module focus|Reduces inter-module dependency|
|Concerned with internal structure|Concerned with external relationships|

### 12.4 Structured Analysis vs Structured Design

|Structured Analysis|Structured Design|
|---|---|
|What the system does|How the system is structured|
|Requirement analysis|Software design|
|Uses DFD|Uses structure chart|
|Focuses on processes and data|Focuses on modules and architecture|

### 12.5 Centralized vs Distributed VCS

|Centralized VCS|Distributed VCS|
|---|---|
|Central server stores repository history|Every developer has a complete repository copy|
|Network generally required for server operations|Supports offline local operations|
|Single central repository|Multiple local repositories|
|Example: SVN|Example: Git|

---

## 13. Important Terminology — Quick Revision

|Term|Meaning|
|---|---|
|SDLC|Software Development Life Cycle|
|SRS|Software Requirements Specification|
|HLD|High-Level Design|
|LLD|Low-Level Design|
|SDD|Software Design Document|
|DFD|Data Flow Diagram|
|ERD|Entity Relationship Diagram|
|RAD|Rapid Application Development|
|SPI|Software Process Improvement|
|CMM|Capability Maturity Model|
|CMMI|Capability Maturity Model Integration|
|SEI|Software Engineering Institute|
|ISO|International Organization for Standardization|
|VCS|Version Control System|
|CVCS|Centralized Version Control System|
|DVCS|Distributed Version Control System|
|CI|Continuous Integration|
|CD|Continuous Delivery / Continuous Deployment|
|DevOps|Development and Operations|
|AI|Artificial Intelligence|
|ML|Machine Learning|
|NLP|Natural Language Processing|
|PDCA|Plan, Do, Check, Act|
|TDD|Test-Driven Development|
|KLOC|Thousand Lines of Code|

---

## 14. Important Examination Questions

### 2-Mark Questions

1. Define Software Engineering.
    
2. What is SDLC?
    
3. Define a software life cycle model.
    
4. What is the Waterfall Model?
    
5. Define the Prototyping Model.
    
6. What is the Spiral Model?
    
7. Define Function-Oriented Design.
    
8. What is Structured Analysis?
    
9. Define Structured Design.
    
10. What is a Data Flow Diagram?
    
11. What is a Data Dictionary?
    
12. Define Cohesion and Coupling.
    
13. What is a Structure Chart?
    
14. What is Software Process Improvement?
    
15. What is CMM?
    
16. Define Version Control System.
    
17. Differentiate between Git and GitHub.
    
18. What is DevOps?
    
19. What is AI-Assisted Process Selection?
    
20. What is the PDCA cycle?
    

### 5-Mark Questions

1. Explain the different phases of SDLC.
    
2. Explain the Waterfall Model with a diagram.
    
3. Describe the Prototyping Model and its advantages and disadvantages.
    
4. Explain the Spiral Model with its four major activities.
    
5. Differentiate between Waterfall and Agile models.
    
6. Explain the concepts and tools of Structured Analysis.
    
7. Explain the components and levels of DFD.
    
8. Discuss the principles of Structured Design.
    
9. Explain the different types of Cohesion.
    
10. Explain the different types of Coupling.
    
11. Describe the PDCA cycle in Software Process Improvement.
    
12. Explain the five maturity levels of CMM.
    
13. Differentiate between centralized and distributed version control systems.
    
14. Explain the basic Git workflow and important Git commands.
    
15. Explain the role of AI in software process selection.
    

### 10-Mark Questions

1. Explain SDLC in detail with all its phases, objectives, advantages and disadvantages.
    
2. Discuss the different software life cycle models with suitable diagrams, advantages and disadvantages.
    
3. Explain Function-Oriented Software Design. Discuss Structured Analysis and Structured Design with suitable diagrams and examples.
    
4. Explain Data Flow Diagrams in detail, including their components, levels, symbols and rules.
    
5. Discuss cohesion and coupling in software design. Explain their types and importance in achieving functional independence.
    
6. Explain Extended SDLC Models, including Iterative, RAD, Component-Based, Concurrent and DevOps models.
    
7. Discuss Software Process Improvement, its objectives, PDCA cycle and CMM maturity levels.
    
8. Explain Version Control Systems, their types, advantages and the role of Git in software development.
    
9. Explain AI-Assisted Software Process Selection, its workflow, factors, advantages and limitations.
    

---

## 15. Last-Minute Revision Checklist

- Definition and objectives of Software Engineering.
    
- SDLC phases and their outputs.
    
- Waterfall Model.
    
- Prototyping Model and its types.
    
- Incremental Model.
    
- Spiral Model and its four activities.
    
- V-Model.
    
- Agile Model and frameworks.
    
- Function-Oriented Design.
    
- Structured Analysis and DFD.
    
- DFD components and levels.
    
- Data Dictionary, ERD, Decision Tree and Decision Table.
    
- Structured Design and Structure Chart.
    
- Modularity, Cohesion and Coupling.
    
- Transform Analysis and Transaction Analysis.
    
- Extended SDLC Models.
    
- PDCA Cycle and Software Process Improvement.
    
- CMM five maturity levels.
    
- Local, Centralized and Distributed VCS.
    
- Git commands and workflow.
    
- AI-Assisted Software Process Selection.
    

---

## 16. Exam Writing Strategy

For a **2-mark answer:**

- Write a precise definition.
    
- Include one key characteristic or example.
    

For a **5-mark answer:**

- Start with a definition.
    
- Explain 4–5 important points.
    
- Include a small diagram or comparison table where relevant.
    
- Mention advantages and disadvantages if applicable.
    

For a **10-mark answer:**

1. Introduction and definition.
    
2. Objectives or characteristics.
    
3. Detailed explanation of components or phases.
    
4. Neat and labelled diagram.
    
5. Suitable example.
    
6. Advantages.
    
7. Disadvantages.
    
8. Conclusion.
    

**Highest-priority topics for preparation:**

1. SDLC phases and Life Cycle Models.
    
2. Structured Analysis and DFD.
    
3. Structured Design, Cohesion and Coupling.
    
4. Extended SDLC Models.
    
5. Software Process Improvement and CMM.
    
6. Version Control Systems and Git.
    
7. AI-Assisted Software Process Selection.
    

**End of Unit I — Software Engineering**