---

subject: Software Engineering  
unit: 2  
title: Software Requirements, Analysis and Specification  
contact_hours: 7  
tags:

- software-engineering
    
- requirements-engineering
    
- SRS
    
- requirement-analysis
    
- unit-2
    

---

# Unit II — Software Requirements, Analysis and Specification

## 1. Introduction to Software Requirements

### 1.1 Definition of Software Requirements

[[Software Requirements]] are descriptions of the services, functions, features, constraints and conditions that a software system must satisfy to meet the needs of its users and stakeholders.

They define what a software system should do and the conditions under which it must operate.

**Example: Online Banking System**

- Users should be able to log in securely.
    
- Users should be able to transfer money.
    
- The system should display account balances.
    
- Transactions should be recorded accurately.
    
- The system should protect sensitive financial information.
    

### 1.2 Importance of Software Requirements

1. **Clear Development Direction:** Provides developers with a clear understanding of what needs to be developed.
    
2. **Customer Satisfaction:** Ensures that the final product meets user expectations.
    
3. **Cost Estimation:** Helps estimate project cost, resources and development time.
    
4. **Risk Reduction:** Identifies misunderstandings and missing requirements early.
    
5. **Testing Support:** Provides a foundation for developing test cases.
    
6. **Project Management:** Helps control project scope and development activities.
    
7. **Maintenance:** Makes future modifications easier.
    

### 1.3 Characteristics of Good Software Requirements

A good requirement should be:

1. **Correct:** Accurately represents the actual stakeholder need.
    
2. **Complete:** Contains all necessary information.
    
3. **Consistent:** Does not conflict with other requirements.
    
4. **Unambiguous:** Has only one clear interpretation.
    
5. **Verifiable:** Can be tested or objectively evaluated.
    
6. **Feasible:** Can be implemented within available resources and constraints.
    
7. **Necessary:** Represents an essential system requirement.
    
8. **Traceable:** Can be tracked throughout the software lifecycle.
    
9. **Prioritized:** Has an assigned level of importance.
    
10. **Modifiable:** Can be changed without creating unnecessary confusion or inconsistency.
    

**Important exam point:** Correctness, completeness, consistency, unambiguity and verifiability are among the most important characteristics of a good requirement.

---

## 2. Types of Software Requirements

Software requirements are generally classified into functional and non-functional requirements.

### 2.1 Functional Requirements

[[Functional Requirements]] describe the specific services, operations and behaviours that a software system must provide.

They define **what the system should do**.

**Examples:**

- The system shall allow users to register.
    
- The system shall authenticate users using their credentials.
    
- The system shall generate monthly reports.
    
- The system shall allow administrators to delete user accounts.
    
- The system shall calculate the total cost of an order.
    

**Characteristics:**

- Describe system functionality.
    
- Define inputs and expected outputs.
    
- Specify system operations.
    
- Can be expressed through use cases and functional specifications.
    
- Form the basis of functional testing.
    

### 2.2 Non-Functional Requirements

[[Non-Functional Requirements]] describe the quality attributes, performance standards, constraints and conditions under which a software system must operate.

They define **how well the system should perform**.

**Examples:**

- The system should respond to user requests within two seconds under specified load conditions.
    
- The application should support 10,000 concurrent users.
    
- Passwords must be stored securely.
    
- The application should maintain 99.9% availability.
    
- The system should be compatible with major web browsers.
    

**Major Categories:**

1. **Performance:** Defines response time, throughput and resource utilization.
    
2. **Reliability:** Defines the ability to operate without failure.
    
3. **Security:** Protects the system against unauthorized access and attacks.
    
4. **Usability:** Determines how easily users can operate the system.
    
5. **Scalability:** Defines the ability to handle increasing workloads.
    
6. **Maintainability:** Measures how easily the software can be modified.
    
7. **Portability:** Defines the ability to operate across different platforms.
    
8. **Availability:** Specifies the proportion of time the system should remain operational.
    
9. **Compatibility:** Ensures the software works with other systems and technologies.
    

### 2.3 Functional vs Non-Functional Requirements

|Functional Requirements|Non-Functional Requirements|
|---|---|
|Describe what the system does|Describe how well the system performs|
|Define system behaviour|Define quality attributes and constraints|
|Related to features and operations|Related to performance and quality|
|Often tested using functional test cases|Often tested using performance, security and usability tests|
|Example: User login|Example: Login response within two seconds|

**Example: University Management System**

- Functional: The system shall allow students to register for courses.
    
- Non-functional: The system shall support 5,000 concurrent students.
    

---

## 3. Software Requirements Specification (SRS)

### 3.1 Definition

[[Software Requirements Specification (SRS)]] is a formal document that describes the complete functional and non-functional requirements, interfaces, constraints and expected behaviour of a software system.

It serves as an agreement between customers, stakeholders, developers and testers regarding what the software must deliver.

### 3.2 Objectives of SRS

1. Clearly define software requirements.
    
2. Establish agreement between stakeholders and developers.
    
3. Provide a foundation for software design.
    
4. Support software testing and validation.
    
5. Reduce misunderstandings.
    
6. Control requirement changes.
    
7. Provide documentation for maintenance.
    

### 3.3 Structure of an SRS Document

A typical SRS document contains the following sections.

#### 1. Introduction

- Purpose of the document.
    
- Scope of the software.
    
- Definitions and abbreviations.
    
- References.
    
- Document overview.
    

#### 2. Overall Description

- Product perspective.
    
- Product functions.
    
- User characteristics.
    
- Operating environment.
    
- Design constraints.
    
- Assumptions and dependencies.
    

#### 3. Specific Requirements

- Functional requirements.
    
- Non-functional requirements.
    
- External interface requirements.
    
- Performance requirements.
    
- Security requirements.
    
- Database requirements.
    

#### 4. System Constraints

- Hardware constraints.
    
- Software constraints.
    
- Legal and regulatory constraints.
    
- Technology limitations.
    

#### 5. Appendices and References

- Supporting information.
    
- Glossary.
    
- Additional technical documentation.
    

### 3.4 Characteristics of a Good SRS

A good SRS should be:

- Correct.
    
- Complete.
    
- Consistent.
    
- Unambiguous.
    
- Verifiable.
    
- Modifiable.
    
- Traceable.
    
- Prioritized.
    

### 3.5 Advantages of SRS

1. Improves communication between stakeholders.
    
2. Reduces development misunderstandings.
    
3. Provides a foundation for design and implementation.
    
4. Helps estimate project cost and time.
    
5. Simplifies testing and validation.
    
6. Supports future maintenance.
    
7. Helps manage requirement changes.
    

### 3.6 Limitations of SRS

- Preparing a detailed SRS can be time-consuming.
    
- Frequent requirement changes may require document updates.
    
- Poorly written specifications can create ambiguity.
    
- It may become outdated if not maintained.
    

---

## 4. Informal and Formal Specification

### 4.1 Software Specification

[[Software Specification]] is the process of describing the expected behaviour, functions, constraints and characteristics of a software system in a structured manner.

Specifications communicate the requirements that the software must satisfy.

There are two major approaches covered in this unit:

1. Informal Specification.
    
2. Formal Specification.
    

### 4.2 Informal Specification

[[Informal Specification]] describes software requirements using natural language, ordinary statements, diagrams or simple descriptions without strict mathematical notation.

It is easy for customers, users and developers to understand.

**Example:**

"The system should allow students to log in using their registration number and password."

**Characteristics:**

- Uses natural language.
    
- Easy to understand.
    
- Requires little technical knowledge.
    
- Flexible and easy to modify.
    
- May contain ambiguity.
    
- Interpretation can vary between readers.
    

**Advantages:**

1. Easy to prepare.
    
2. Understandable by non-technical stakeholders.
    
3. Supports communication.
    
4. Suitable for early requirement gathering.
    
5. Requires no specialized mathematical knowledge.
    

**Disadvantages:**

1. Can be ambiguous.
    
2. May contain incomplete information.
    
3. Different readers may interpret statements differently.
    
4. Difficult to verify precisely.
    
5. May lead to misunderstandings during implementation.
    

### 4.3 Formal Specification

[[Formal Specification]] is a mathematical and logically precise method of describing software system requirements using formal languages, mathematical notation and logical expressions.

It defines system behaviour in a way that reduces ambiguity and supports rigorous verification.

**Example:**

Consider a login system.

Let:

- U = Set of registered users.
    
- u = User attempting login.
    
- p = Password entered.
    

A successful login condition can be expressed as:

$$  
Login(u,p) \iff (u \in U) \land (Password(u)=p)  
$$

This means login is successful only when the user is registered and the entered password matches the stored password verification result.

**Characteristics:**

- Uses mathematical notation.
    
- Provides precise definitions.
    
- Reduces ambiguity.
    
- Supports formal verification.
    
- Requires specialized technical knowledge.
    

**Common Formal Specification Techniques:**

#### A. Set Theory

[[Set Theory]] is used to represent collections of elements and relationships between them.

Example:

$$  
U = {u_1,u_2,u_3,\ldots,u_n}  
$$

Where U represents the set of registered users.

#### B. Predicate Logic

[[Predicate Logic]] is used to express conditions and relationships using logical operators and predicates.

Important operators:

|Symbol|Meaning|
|---|---|
|∧|AND|
|∨|OR|
|¬|NOT|
|→|Implies|
|↔|If and only if|
|∀|For all|
|∃|There exists|

Example:

$$  
\forall u \in U,\ Registered(u)  
$$

Meaning: Every element in U is a registered user.

#### C. Precondition and Postcondition

[[Hoare Logic]] is a formal method used to describe program correctness through preconditions, commands and postconditions.

A Hoare triple is represented as:

$$  
{P}\ C\ {Q}  
$$

Where:

- P = Precondition.
    
- C = Program command.
    
- Q = Postcondition.
    

**Example:**

Consider adding two numbers.

$$  
{a \in \mathbb{Z} \land b \in \mathbb{Z}}  
$$

$$  
c := a+b  
$$

$$  
{c=a+b}  
$$

This means if a and b are integers before execution, after executing the command, c contains their sum.

#### D. Z Notation

[[Z Notation]] is a formal specification language based on mathematical set theory and predicate logic.

It is used to describe the state and behaviour of complex software systems precisely.

A Z schema commonly contains:

- Declarations of variables.
    
- Invariants.
    
- Preconditions.
    
- Postconditions.
    

### 4.4 Informal vs Formal Specification

|Informal Specification|Formal Specification|
|---|---|
|Uses natural language|Uses mathematical notation|
|Easy to understand|Requires technical expertise|
|May be ambiguous|More precise and unambiguous|
|Less mathematically rigorous|Mathematically rigorous|
|Easy to prepare|Requires specialized knowledge|
|Suitable for general requirements|Suitable for critical and complex systems|
|Verification is less precise|Supports formal verification|

**Important exam point:** Informal specification is easier for communication, whereas formal specification provides mathematical precision and supports rigorous verification.

---

## 5. Requirement Engineering

### 5.1 Definition

[[Requirements Engineering]] is the systematic process of identifying, collecting, analyzing, documenting, validating and managing the requirements of a software system.

It ensures that the developed software meets the actual needs of stakeholders.

### 5.2 Objectives of Requirements Engineering

1. Understand stakeholder needs.
    
2. Identify system functionality.
    
3. Define system constraints.
    
4. Remove ambiguity and inconsistencies.
    
5. Establish clear documentation.
    
6. Validate requirements.
    
7. Manage requirement changes.
    

### 5.3 Stakeholders in Requirements Engineering

[[Stakeholders]] are individuals, groups or organizations that influence or are affected by the software system.

Examples:

- Customers.
    
- End users.
    
- Project managers.
    
- Software developers.
    
- Test engineers.
    
- System administrators.
    
- Business owners.
    
- Regulatory authorities.
    

---

## 6. Requirement Engineering Lifecycle

The [[Requirement Engineering Lifecycle]] consists of a series of activities through which software requirements are identified, analyzed, prioritized, validated and managed.

According to the syllabus, the four major stages are:

1. Requirement Elicitation.
    
2. Requirement Analysis.
    
3. Requirement Prioritization.
    
4. Requirement Validation.
    

### 6.1 Requirement Elicitation

[[Requirement Elicitation]] is the process of collecting software requirements from stakeholders and other relevant sources.

It aims to understand what users expect from the proposed system.

#### Objectives

- Identify stakeholder needs.
    
- Understand the existing system.
    
- Discover functional requirements.
    
- Identify non-functional requirements.
    
- Understand constraints and expectations.
    

#### Techniques of Requirement Elicitation

**1. Interviews**

[[Interview]] is a technique in which analysts communicate directly with stakeholders to collect information about their needs and expectations.

Types:

- Structured Interview: Uses predetermined questions.
    
- Unstructured Interview: Uses open-ended discussions.
    
- Semi-Structured Interview: Combines predefined questions with flexible discussions.
    

Advantages:

- Provides detailed information.
    
- Allows clarification.
    
- Encourages direct communication.
    

Disadvantages:

- Time-consuming.
    
- Depends on stakeholder availability.
    
- Responses may be subjective.
    

**2. Questionnaires and Surveys**

[[Questionnaire]] is a data collection technique that uses a predefined set of questions to gather information from multiple stakeholders.

Advantages:

- Collects information from many people.
    
- Cost-effective.
    
- Easy to analyze when structured.
    

Disadvantages:

- Limited opportunity for clarification.
    
- Responses may be incomplete.
    
- Poorly designed questions may produce misleading results.
    

**3. Observation**

[[Observation]] involves watching users perform their actual tasks to understand their workflows and identify hidden requirements.

Advantages:

- Reveals actual working practices.
    
- Identifies problems users may not mention.
    
- Helps discover implicit requirements.
    

Disadvantages:

- Time-consuming.
    
- Users may change their behaviour when observed.
    
- Not suitable for every activity.
    

**4. Brainstorming**

[[Brainstorming]] is a group creativity technique used to generate ideas, identify potential requirements and explore possible solutions.

Advantages:

- Encourages creativity.
    
- Generates multiple ideas.
    
- Promotes team collaboration.
    

Disadvantages:

- Dominant participants may influence discussions.
    
- Ideas may be unrealistic.
    
- Requires proper facilitation.
    

**5. Document Analysis**

[[Document Analysis]] involves examining existing documents, reports, manuals and system records to identify requirements.

Examples:

- Existing software documentation.
    
- Business process documents.
    
- User manuals.
    
- Regulatory guidelines.
    

**6. Prototyping**

[[Prototyping]] involves creating an early model of the proposed software to obtain user feedback and clarify requirements.

Advantages:

- Makes requirements easier to understand.
    
- Encourages user participation.
    
- Identifies missing requirements.
    

**7. Focus Groups**

[[Focus Group]] is a structured discussion involving a selected group of stakeholders to collect opinions and expectations about a proposed system.

### 6.2 Requirement Analysis

[[Requirement Analysis]] is the process of examining collected requirements to identify conflicts, inconsistencies, dependencies, feasibility issues and missing information.

It converts raw stakeholder needs into organized and clearly defined requirements.

#### Activities of Requirement Analysis

1. Classify requirements.
    
2. Identify functional requirements.
    
3. Identify non-functional requirements.
    
4. Detect conflicting requirements.
    
5. Check feasibility.
    
6. Identify dependencies.
    
7. Resolve ambiguities.
    
8. Prepare requirement models.
    

#### Requirement Analysis Techniques

**A. Classification**

Requirements are categorized into different groups, such as functional, non-functional, business and technical requirements.

**B. Feasibility Analysis**

Determines whether requirements can be implemented within available resources and constraints.

**C. Conflict Resolution**

Identifies and resolves contradictory requirements provided by different stakeholders.

**D. Requirement Modeling**

Represents requirements through diagrams and models.

Examples:

- Use Case Diagrams.
    
- Data Flow Diagrams.
    
- Entity Relationship Diagrams.
    
- Activity Diagrams.
    

**E. Dependency Analysis**

Identifies relationships between requirements and determines whether one requirement depends on another.

#### Example

For a university management system:

- Requirement 1: Students can register for courses.
    
- Requirement 2: Students can view registered courses.
    
- Requirement 3: Only authenticated students can access registration.
    

Analysis identifies that Requirement 3 is a prerequisite for Requirement 1.

### 6.3 Requirement Prioritization

[[Requirement Prioritization]] is the process of ranking software requirements according to their importance, business value, urgency, cost and implementation dependencies.

It helps development teams decide which requirements should be implemented first.

#### Objectives

1. Identify essential requirements.
    
2. Manage limited resources.
    
3. Resolve stakeholder conflicts.
    
4. Reduce project risks.
    
5. Support development planning.
    
6. Ensure important functionality is delivered early.
    

#### Requirement Prioritization Techniques

**A. MoSCoW Method**

[[MoSCoW Method]] is a requirement prioritization technique that classifies requirements into four categories.

|Category|Meaning|Description|
|---|---|---|
|Must Have|Essential|Critical requirements|
|Should Have|Important|High-value requirements that are not immediately critical|
|Could Have|Desirable|Useful but less important requirements|
|Won't Have|Excluded for now|Requirements not included in the current release|

**Example: University Management System**

- Must Have: Student login.
    
- Should Have: Online fee payment.
    
- Could Have: Dark mode.
    
- Won't Have: AI-based campus navigation in the current release.
    

**B. Kano Model**

[[Kano Model]] classifies requirements according to their influence on customer satisfaction.

Major categories:

1. **Basic Needs:** Expected features whose absence causes dissatisfaction.
    
2. **Performance Needs:** Features where better performance increases satisfaction.
    
3. **Excitement Needs:** Unexpected features that create additional satisfaction.
    

**C. Pairwise Comparison**

[[Pairwise Comparison]] is a prioritization technique in which requirements are compared two at a time to determine their relative importance.

**D. Numerical Assignment**

Requirements are assigned numerical priority scores based on importance or business value.

Example:

|Requirement|Priority Score|
|---|---|
|Secure Login|10|
|Course Registration|9|
|Fee Payment|8|
|Dark Mode|3|

Higher scores indicate greater priority.

### 6.4 Requirement Validation

[[Requirement Validation]] is the process of checking whether documented requirements accurately represent stakeholder needs and are suitable for software development.

It ensures that the specified requirements describe the correct system.

**Important question:** Are we building the right product?

#### Objectives

- Confirm correctness.
    
- Identify missing requirements.
    
- Detect inconsistencies.
    
- Eliminate ambiguity.
    
- Verify feasibility.
    
- Ensure requirements are testable.
    

#### Requirement Validation Techniques

**1. Requirement Reviews**

[[Requirement Review]] involves examining requirement documents with stakeholders, developers and analysts to identify defects.

**2. Prototyping**

Users evaluate an early software model to confirm whether the requirements match their expectations.

**3. Test Case Generation**

Test cases are prepared from requirements to determine whether each requirement can be verified.

**4. Inspections**

A formal examination of requirement documents to identify errors, omissions and inconsistencies.

**5. Automated Validation**

Tools are used to identify duplicate, incomplete, inconsistent or poorly structured requirements.

#### Characteristics Checked During Validation

1. Validity.
    
2. Completeness.
    
3. Consistency.
    
4. Feasibility.
    
5. Verifiability.
    
6. Traceability.
    

### 6.5 Requirement Engineering Lifecycle Diagram

```
      Stakeholder Needs
             |
             v
    Requirement Elicitation
             |
             v
      Requirement Analysis
             |
             v
    Requirement Prioritization
             |
             v
     Requirement Validation
             |
             v
     Approved Requirements
             |
             v
       SRS Documentation
             |
             v
  Traceability and Change Management
```

**Important:** Requirements engineering is iterative. Feedback and changes can send requirements back to earlier stages for refinement.

---

## 7. Requirement Traceability

### 7.1 Definition

[[Requirement Traceability]] is the ability to track and establish relationships between software requirements and other development artifacts throughout the software development lifecycle.

It helps ensure that every requirement is properly implemented and tested.

### 7.2 Objectives of Requirement Traceability

1. Track the implementation of requirements.
    
2. Ensure complete test coverage.
    
3. Identify the impact of requirement changes.
    
4. Prevent missing functionality.
    
5. Improve project control.
    
6. Support auditing and compliance.
    
7. Maintain consistency between documents.
    

### 7.3 Types of Requirement Traceability

**1. Forward Traceability**

[[Forward Traceability]] tracks requirements from their original source to design, implementation and testing.

It ensures that every requirement is implemented and tested.

Example:

```
Requirement
     |
     v
   Design
     |
     v
    Code
     |
     v
    Test
```

**2. Backward Traceability**

[[Backward Traceability]] tracks development artifacts back to their original requirements.

It ensures that every design element, code component and test case is justified by an approved requirement.

Example:

```
   Test Case
       |
       v
      Code
       |
       v
     Design
       |
       v
   Requirement
```

**3. Bidirectional Traceability**

[[Bidirectional Traceability]] combines forward and backward traceability, allowing requirements to be tracked in both directions.

It ensures that all requirements are implemented and that no unnecessary features are developed without a corresponding requirement.

### 7.4 Advantages of Traceability

- Ensures requirement coverage.
    
- Improves testing accuracy.
    
- Supports change impact analysis.
    
- Reduces development risks.
    
- Helps identify missing requirements.
    
- Improves project documentation.
    
- Supports regulatory compliance.
    

---

## 8. Requirement Traceability Matrix (RTM)

### 8.1 Definition

[[Requirement Traceability Matrix (RTM)]] is a document or table that maps each software requirement to corresponding design components, implementation modules and test cases.

It is used to verify that all requirements are addressed throughout the development process.

### 8.2 Objectives of RTM

1. Map requirements to test cases.
    
2. Ensure complete test coverage.
    
3. Identify unimplemented requirements.
    
4. Track requirement changes.
    
5. Support verification and validation.
    
6. Simplify project auditing.
    
7. Prevent missing functionality.
    

### 8.3 Structure of RTM

A typical RTM contains:

- Requirement ID.
    
- Requirement Description.
    
- Requirement Priority.
    
- Design Reference.
    
- Development Module.
    
- Test Case ID.
    
- Verification Status.
    

### 8.4 Example of Requirement Traceability Matrix

Consider a University Management System.

|Requirement ID|Requirement|Design Module|Test Case|Status|
|---|---|---|---|---|
|REQ-01|Student Login|Authentication|TC-01|Passed|
|REQ-02|Course Registration|Registration|TC-02|Passed|
|REQ-03|View Results|Result Module|TC-03|Pending|
|REQ-04|Fee Payment|Payment Module|TC-04|Passed|
|REQ-05|Generate Reports|Reporting Module|TC-05|Pending|

### 8.5 Types of RTM

**1. Forward Traceability Matrix**

Maps requirements to subsequent development artifacts.

**2. Backward Traceability Matrix**

Maps development artifacts back to their original requirements.

**3. Bidirectional Traceability Matrix**

Maps requirements and development artifacts in both directions.

### 8.6 Advantages of RTM

- Provides complete requirement coverage.
    
- Simplifies test management.
    
- Identifies missing test cases.
    
- Helps evaluate change impact.
    
- Improves transparency.
    
- Supports project monitoring.
    

### 8.7 Requirement Coverage

Requirement coverage measures the proportion of requirements that have been addressed by corresponding test cases.

$$  
\text{Requirement Coverage} =  
\frac{\text{Requirements Covered by Test Cases}}  
{\text{Total Requirements}} \times 100  
$$

**Example:**

If a project has 100 requirements and 90 requirements are mapped to test cases:

$$  
\text{Coverage} = \frac{90}{100}\times100  
$$


$$  
\boxed{\text{Coverage}=90%}  
$$

**Important exam point:** RTM is one of the most important tools for maintaining requirement traceability and ensuring complete test coverage.

---

## 9. Requirement Change Management

### 9.1 Definition

[[Requirement Change Management]] is the systematic process of identifying, evaluating, approving, documenting and implementing changes to software requirements throughout the development lifecycle.

It ensures that requirement changes are controlled and do not negatively affect project scope, budget, schedule or quality.

### 9.2 Need for Requirement Change Management

Requirements may change because of:

1. Changing customer needs.
    
2. New business objectives.
    
3. Technological developments.
    
4. Legal and regulatory changes.
    
5. Errors in original requirements.
    
6. Market competition.
    
7. Feedback from users.
    
8. Security and performance requirements.
    

### 9.3 Requirement Change Management Process

**Step 1: Change Request Submission**

A stakeholder submits a formal request describing the proposed requirement change.

**Step 2: Change Request Recording**

The change is recorded with a unique identification number and description.

**Step 3: Impact Analysis**

The development team evaluates the effect of the change on:

- Cost.
    
- Time.
    
- Project scope.
    
- Design.
    
- Source code.
    
- Testing.
    
- Resources.
    
- Risk.
    

**Step 4: Change Evaluation**

The proposed change is evaluated based on its necessity, benefits, risks and feasibility.

**Step 5: Change Approval or Rejection**

Authorized stakeholders or the Change Control Board decide whether to approve or reject the request.

**Step 6: Change Implementation**

Approved changes are incorporated into the requirement documents, design and implementation.

**Step 7: Verification and Validation**

The modified system is tested to ensure the change works correctly and has not introduced defects.

**Step 8: Documentation and Traceability Update**

The SRS, RTM and other relevant documents are updated.

### 9.4 Change Control Board (CCB)

[[Change Control Board (CCB)]] is a group of authorized individuals responsible for reviewing, evaluating, approving or rejecting proposed changes to a software project.

**Responsibilities:**

- Review change requests.
    
- Evaluate impact and risks.
    
- Approve or reject changes.
    
- Prioritize changes.
    
- Ensure proper documentation.
    
- Monitor change implementation.
    

### 9.5 Impact Analysis

[[Change Impact Analysis]] is the process of identifying how a proposed requirement change will affect existing requirements, software components, project resources and development activities.

**Example:**

Suppose a university management system introduces an online payment feature.

The impact may include:

- New payment module.
    
- Database modifications.
    
- Payment gateway integration.
    
- Security enhancements.
    
- Additional test cases.
    
- Updated SRS and RTM.
    
- Increased development cost.
    

### 9.6 Advantages of Requirement Change Management

1. Controls uncontrolled requirement changes.
    
2. Prevents scope creep.
    
3. Improves project planning.
    
4. Maintains documentation consistency.
    
5. Reduces development risks.
    
6. Improves communication.
    
7. Supports effective change tracking.
    

### 9.7 Scope Creep

[[Scope Creep]] refers to the uncontrolled expansion of project requirements or features without corresponding adjustments to time, budget and resources.

**Causes:**

- Uncontrolled change requests.
    
- Poor initial requirement definition.
    
- Continuous addition of features.
    
- Lack of stakeholder agreement.
    
- Weak change management.
    

**Prevention:**

- Clearly define project scope.
    
- Establish a formal change control process.
    
- Evaluate the impact of changes.
    
- Maintain an updated RTM.
    
- Obtain stakeholder approval.
    

---

## 10. Relationship Between Requirements Engineering, RTM and Change Management

These concepts work together throughout the software development lifecycle.

1. Requirements Engineering identifies and documents stakeholder needs.
    
2. SRS records approved requirements.
    
3. Requirement Traceability connects requirements to design, code and tests.
    
4. RTM maintains these relationships in a structured format.
    
5. Change Management controls modifications to requirements.
    
6. Impact Analysis identifies affected system components.
    
7. Updated requirements and traceability records ensure consistency.
    

### Integrated Workflow

```
Stakeholder Needs
       |
       v
Requirements Engineering
       |
       v
      SRS
       |
       v
Requirement Traceability
       |
       v
      RTM
       |
       v
Change Request
       |
       v
Impact Analysis
       |
       v
Change Approval
       |
       v
Implementation and Testing
       |
       v
Updated SRS and RTM
```

---

## 11. Important Mathematical Formulas

Unit II is primarily theoretical. However, the following quantitative concepts are useful for understanding requirement prioritization and coverage.

### 11.1 Requirement Coverage

$$  
RC = \frac{R_c}{R_t}\times100  
$$

Where:

- RC = Requirement Coverage (%).
    
- R_c = Number of requirements covered by test cases.
    
- R_t = Total number of requirements.
    

### 11.2 Requirement Implementation Coverage

$$  
IC = \frac{R_i}{R_t}\times100  
$$

Where:

- IC = Implementation Coverage (%).
    
- R_i = Number of requirements implemented.
    
- R_t = Total number of approved requirements.
    

### 11.3 Weighted Requirement Priority

A simple prioritization scoring approach can be represented as:

$$  
P = \sum_{i=1}^{n} w_i s_i  
$$

Where:

- P = Total priority score.
    
- w_i = Weight assigned to a criterion.
    
- s_i = Score assigned to the requirement for that criterion.
    
- n = Number of evaluation criteria.
    

For normalized weights:

$$  
\sum_{i=1}^{n}w_i=1  
$$

**Example:**

A requirement is evaluated using three criteria:

|Criterion|Weight|Score|
|---|---|---|
|Business Value|0.5|9|
|Urgency|0.3|8|
|Technical Feasibility|0.2|7|

$$  
P=(0.5\times9)+(0.3\times8)+(0.2\times7)  
$$

$$  
P=8.3  
$$

The resulting score is 8.3 out of 10.

**Note:** Weighted scoring is a general prioritization technique, not a mandatory formula specified by the syllabus.

---

## 12. Important Differences for Examinations

### 12.1 Functional vs Non-Functional Requirements

| Functional                    | Non-Functional                             |
| ----------------------------- | ------------------------------------------ |
| Defines system functionality  | Defines system quality                     |
| Describes system operations   | Describes performance and constraints      |
| Example: User registration    | Example: 99.9% availability                |
| Tested using functional tests | Tested using performance and quality tests |

### 12.2 Informal vs Formal Specification

|Informal|Formal|
|---|---|
|Natural language|Mathematical language|
|Easy to understand|Requires specialized knowledge|
|Can be ambiguous|More precise|
|Flexible|Strictly defined|
|Less rigorous verification|Supports formal verification|

### 12.3 Elicitation vs Analysis vs Validation

|Elicitation|Analysis|Validation|
|---|---|---|
|Collects requirements|Examines requirements|Checks requirements|
|Focuses on stakeholder needs|Focuses on consistency and feasibility|Focuses on correctness and suitability|
|Interviews and surveys|Classification and modeling|Reviews and test-case generation|
|What do users need?|Are requirements clear and feasible?|Are these the right requirements?|

### 12.4 Forward vs Backward vs Bidirectional Traceability

|Forward|Backward|Bidirectional|
|---|---|---|
|Requirement to implementation and testing|Implementation and testing to requirements|Both directions|
|Checks whether requirements are addressed|Checks whether artifacts are justified|Ensures complete relationships|
|Prevents missing implementation|Prevents unnecessary features|Provides comprehensive traceability|

### 12.5 Requirement Validation vs Verification

|Verification|Validation|
|---|---|
|Checks whether requirements or artifacts conform to specified rules|Checks whether requirements represent actual stakeholder needs|
|Are we building the product right?|Are we building the right product?|
|Reviews, inspections and consistency checks|Stakeholder reviews, prototyping and acceptance-oriented evaluation|

**Important distinction:** Requirement validation and requirement verification are related but not identical.

---

## 13. Important Terminology — Quick Revision

|Term|Meaning|
|---|---|
|SRS|Software Requirements Specification|
|RE|Requirements Engineering|
|FR|Functional Requirement|
|NFR|Non-Functional Requirement|
|RTM|Requirement Traceability Matrix|
|CCB|Change Control Board|
|DFD|Data Flow Diagram|
|ERD|Entity Relationship Diagram|
|UML|Unified Modeling Language|
|NLP|Natural Language Processing|
|MoSCoW|Must, Should, Could, Won't|
|QFD|Quality Function Deployment|
|IEEE|Institute of Electrical and Electronics Engineers|
|UI|User Interface|
|GUI|Graphical User Interface|
|RC|Requirement Coverage|
|COCOMO|Constructive Cost Model|
|Scope Creep|Uncontrolled expansion of project scope|

---

## 14. Important Examination Questions

### 2-Mark Questions

1. Define software requirements.
    
2. What are functional requirements?
    
3. Define non-functional requirements.
    
4. What is an SRS document?
    
5. State any four characteristics of a good SRS.
    
6. What is informal specification?
    
7. Define formal specification.
    
8. What is requirements engineering?
    
9. Define requirement elicitation.
    
10. What is requirement analysis?
    
11. What is requirement prioritization?
    
12. Define the MoSCoW method.
    
13. What is requirement validation?
    
14. Define requirement traceability.
    
15. What is an RTM?
    
16. What is forward traceability?
    
17. What is backward traceability?
    
18. Define change impact analysis.
    
19. What is a Change Control Board?
    
20. Define scope creep.
    
21. What is a precondition and postcondition?
    
22. What is Hoare Logic?
    

### 5-Mark Questions

1. Differentiate between functional and non-functional requirements with examples.
    
2. Explain the structure and importance of an SRS document.
    
3. Compare informal and formal specification.
    
4. Explain different techniques of requirement elicitation.
    
5. Discuss the activities involved in requirement analysis.
    
6. Explain the MoSCoW method of requirement prioritization with examples.
    
7. Describe the requirement validation process and its techniques.
    
8. Explain the different types of requirement traceability.
    
9. Describe the structure and importance of a Requirement Traceability Matrix.
    
10. Explain the requirement change management process.
    
11. Discuss the role and responsibilities of a Change Control Board.
    
12. Differentiate between verification and validation.
    
13. Explain requirement coverage with a suitable numerical example.
    
14. Explain requirement impact analysis with an example.
    

### 10-Mark Questions

1. Explain Software Requirements Engineering and discuss its importance, objectives and lifecycle.
    
2. Explain the Software Requirements Specification (SRS), its structure, characteristics and advantages.
    
3. Discuss functional and non-functional requirements with suitable examples and comparisons.
    
4. Explain informal and formal specification methods with examples, advantages and disadvantages.
    
5. Explain the Requirement Engineering Lifecycle in detail, covering elicitation, analysis, prioritization and validation.
    
6. Discuss different requirement elicitation techniques with their advantages and disadvantages.
    
7. Explain Requirement Traceability and the Requirement Traceability Matrix (RTM), including its types, structure, importance and examples.
    
8. Explain Requirement Change Management in detail, including the change control process, CCB and impact analysis.
    
9. Discuss requirement prioritization techniques, including MoSCoW, Kano Model and Pairwise Comparison.
    
10. Explain the relationship between requirements engineering, traceability and change management.
    

---

## 15. Last-Minute Revision Checklist

- Definition and importance of software requirements.
    
- Characteristics of good requirements.
    
- Functional and Non-Functional Requirements.
    
- Software Requirements Specification (SRS).
    
- Structure of an SRS document.
    
- Informal Specification.
    
- Formal Specification.
    
- Set Theory and Predicate Logic.
    
- Hoare Logic and Z Notation.
    
- Requirements Engineering.
    
- Requirement Elicitation and its techniques.
    
- Requirement Analysis and its activities.
    
- Requirement Prioritization.
    
- MoSCoW Method.
    
- Kano Model and Pairwise Comparison.
    
- Requirement Validation.
    
- Requirement Traceability.
    
- Forward, Backward and Bidirectional Traceability.
    
- Requirement Traceability Matrix (RTM).
    
- Requirement Coverage.
    
- Requirement Change Management.
    
- Change Control Board (CCB).
    
- Change Impact Analysis.
    
- Scope Creep.
    

---

## 16. Exam Writing Strategy

### For 2-Mark Answers

- Write a precise definition.
    
- Mention one or two important characteristics.
    
- Include an example if relevant.
    

### For 5-Mark Answers

- Start with the definition.
    
- Explain the major components or steps.
    
- Include a comparison table or example.
    
- Mention advantages and disadvantages where applicable.
    

### For 10-Mark Answers

1. Introduction and definition.
    
2. Objectives and importance.
    
3. Detailed explanation of the concept.
    
4. Components, classifications or lifecycle stages.
    
5. Neat and labelled diagram.
    
6. Practical example.
    
7. Advantages and limitations.
    
8. Conclusion.
    

### Highest-Priority Topics

1. **SRS:** Structure, characteristics and importance.
    
2. **Functional vs Non-Functional Requirements:** Definitions and examples.
    
3. **Informal vs Formal Specification:** Differences and formal methods.
    
4. **Requirement Engineering Lifecycle:** Elicitation, Analysis, Prioritization and Validation.
    
5. **Requirement Elicitation Techniques:** Interviews, questionnaires, observation and prototyping.
    
6. **RTM:** Structure, types and practical example.
    
7. **Requirement Change Management:** Process, CCB and impact analysis.
    

**End of Unit II — Software Engineering**