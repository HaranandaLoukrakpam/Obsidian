---

unit: IV  
subject: Software Engineering  
title: Software Project Management  
contact_hours: 7  
tags:

- software-engineering
    
- software-project-management
    
- project-estimation
    
- cocomo
    
- function-point-analysis
    
- project-scheduling
    
- risk-management
    
- configuration-management
    

---

# Unit IV — Software Project Management

## 1. Introduction to Software Project Management

### 1.1 What is a Software Project?

A [[Software Project]] is a planned activity undertaken to develop, maintain or improve a software system within a defined period, budget and set of requirements.

Examples:

- Developing a college management system.
    
- Building an online banking application.
    
- Creating an e-commerce website.
    
- Developing a hospital management system.
    

### 1.2 What is Software Project Management?

[[Software Project Management]] is the process of planning, organizing, monitoring and controlling the resources and activities required to complete a software project successfully.

It ensures that software is delivered:

- Within the planned time.
    
- Within the allocated budget.
    
- According to specified requirements.
    
- With acceptable quality.
    
- Using available resources efficiently.
    

### 1.3 Objectives of Software Project Management

1. **Time management:** Complete the project within the deadline.
    
2. **Cost management:** Control development and operational expenses.
    
3. **Quality management:** Ensure the software meets quality standards.
    
4. **Resource management:** Allocate people, hardware and software efficiently.
    
5. **Risk management:** Identify and minimize possible project risks.
    
6. **Scope management:** Prevent uncontrolled changes in project requirements.
    
7. **Communication management:** Maintain effective communication among stakeholders.
    

### 1.4 Four Important Constraints of Project Management

A software project is commonly controlled through the following constraints:

- [[Scope]] — What needs to be developed.
    
- [[Time]] — How long development will take.
    
- [[Cost]] — How much the project will cost.
    
- [[Quality]] — How well the final software performs.
    

These constraints are interdependent. Changing one can affect the others.

Example: Adding new features increases the project scope, which may require additional time, money and testing.

### 1.5 Role of a Software Project Manager

A [[Software Project Manager]] is responsible for coordinating the project and ensuring that objectives are achieved.

Major responsibilities:

- Defining project objectives and scope.
    
- Estimating cost and effort.
    
- Preparing project schedules.
    
- Assigning tasks to team members.
    
- Managing risks.
    
- Monitoring project progress.
    
- Communicating with stakeholders.
    
- Ensuring quality and timely delivery.
    

### 1.6 Software Project Management Activities

|Activity|Description|
|---|---|
|Project planning|Defines objectives, scope and resources|
|Project estimation|Predicts cost, effort and duration|
|Project scheduling|Assigns activities and deadlines|
|Resource allocation|Assigns people and equipment|
|Risk management|Identifies and controls risks|
|Project monitoring|Tracks actual progress|
|Configuration management|Controls software changes and versions|

### 1.7 Characteristics of Software Projects

- Software is intangible and cannot be physically measured like manufactured products.
    
- Requirements may change during development.
    
- Development involves intellectual and collaborative work.
    
- Estimation is difficult because of technical uncertainty.
    
- Software projects may involve complex dependencies.
    
- Quality problems may remain hidden until testing or deployment.
    

---

## 2. Software Project Estimation

### 2.1 Definition

[[Software Project Estimation]] is the process of predicting the effort, time, cost and resources required to develop a software system.

Estimation helps project managers determine whether a project is feasible and how it should be planned.

### 2.2 Objectives of Software Estimation

1. Predict development cost.
    
2. Estimate the number of person-months required.
    
3. Determine project duration.
    
4. Identify staffing requirements.
    
5. Prepare realistic budgets.
    
6. Support project planning and scheduling.
    

### 2.3 Important Estimation Terms

|Term|Meaning|
|---|---|
|Size|Estimated size of the software|
|Effort|Amount of human work required|
|Person-month (PM)|Work performed by one person in one month|
|Development time|Total calendar time required|
|Cost|Financial resources required|
|Productivity|Software output produced per unit of effort|

**Person-month example:**

If 5 developers work for 4 months:

$$  
Effort = 5 \times 4 = 20\ PM  
$$

### 2.4 Common Software Estimation Techniques

1. [[Expert Judgment]] — Estimation based on experience.
    
2. [[Analogous Estimation]] — Uses information from similar previous projects.
    
3. [[Parametric Estimation]] — Uses mathematical models and historical data.
    
4. [[Function Point Analysis]] — Estimates size based on user-visible functionality.
    
5. [[COCOMO Model]] — Estimates effort and development time using software size.
    

This unit focuses particularly on Function Point Analysis and COCOMO.

---

## 3. Function Point Analysis (FPA)

### 3.1 Definition

[[Function Point Analysis]] is a software estimation technique used to measure the functional size of a software system based on the functionality delivered to the user.

It measures what the software does rather than how many lines of code are written.

FPA is largely independent of programming language.

Example:

A student management system may provide:

- Student registration.
    
- Login and authentication.
    
- Examination result processing.
    
- Report generation.
    
- Student record management.
    

These functions are evaluated to calculate the software's Function Point (FP) size.

### 3.2 Objectives of FPA

- Estimate software functional size.
    
- Predict development effort and cost.
    
- Compare productivity between projects.
    
- Support project planning.
    
- Estimate software size before implementation.
    

### 3.3 Five Components of Function Point Analysis

FPA identifies five functional components.

#### 1. External Inputs (EI)

[[External Input]] refers to data entering the system from outside and being processed by the application.

Examples:

- Student registration form.
    
- Login credentials.
    
- Customer order submission.
    
- Employee information entry.
    

#### 2. External Outputs (EO)

[[External Output]] refers to processed information generated and sent outside the system.

Examples:

- Salary report.
    
- Examination result.
    
- Invoice generation.
    
- Sales summary.
    

#### 3. External Inquiries (EQ)

[[External Inquiry]] refers to requests that retrieve information without significant processing or updating of stored data.

Examples:

- Searching for a student's details.
    
- Checking order status.
    
- Viewing account balance.
    

#### 4. Internal Logical Files (ILF)

[[Internal Logical File]] refers to a logically related group of data maintained within the application.

Examples:

- Student database.
    
- Employee records.
    
- Customer information.
    
- Product inventory.
    

#### 5. External Interface Files (EIF)

[[External Interface File]] refers to logically related data used by the application but maintained by another system.

Examples:

- External payment gateway data.
    
- University examination database maintained by another application.
    
- External customer verification database.
    

### 3.4 Standard Function Point Weights

Each component is classified as Simple, Average or Complex.

|Component|Simple|Average|Complex|
|---|---|---|---|
|External Input (EI)|3|4|6|
|External Output (EO)|4|5|7|
|External Inquiry (EQ)|3|4|6|
|Internal Logical File (ILF)|7|10|15|
|External Interface File (EIF)|5|7|10|

### 3.5 Steps in Function Point Analysis

**Step 1: Identify the five components**

Identify all EI, EO, EQ, ILF and EIF components.

**Step 2: Classify each component**

Determine whether each component is Simple, Average or Complex.

**Step 3: Assign weights**

Use the standard FPA weight table.

**Step 4: Calculate Unadjusted Function Points**

Calculate the total weighted count.

$$  
UFP = \sum (Count \times Weight)  
$$

Expanded form:

$$  
\begin{aligned}  
UFP ={}& (EI \times W_{EI})\  
&+(EO \times W_{EO})\  
&+(EQ \times W_{EQ})\  
&+(ILF \times W_{ILF})\  
&+(EIF \times W_{EIF})  
\end{aligned}  
$$

**Step 5: Calculate the Value Adjustment Factor**

Evaluate the 14 General System Characteristics (GSCs).

**Step 6: Calculate final Function Points**

$$  
FP = UFP \times VAF  
$$

### 3.6 Value Adjustment Factor (VAF)

The [[Value Adjustment Factor]] adjusts the unadjusted function point count based on the overall technical and operational characteristics of the system.

FPA traditionally evaluates 14 General System Characteristics.

|No.|General System Characteristic|
|---|---|
|1|Data Communications|
|2|Distributed Data Processing|
|3|Performance|
|4|Heavily Used Configuration|
|5|Transaction Rate|
|6|Online Data Entry|
|7|End-User Efficiency|
|8|Online Update|
|9|Complex Processing|
|10|Reusability|
|11|Installation Ease|
|12|Operational Ease|
|13|Multiple Sites|
|14|Facilitate Change|

Each characteristic is rated from 0 to 5:

- 0 = No influence.
    
- 1 = Incidental influence.
    
- 2 = Moderate influence.
    
- 3 = Average influence.
    
- 4 = Significant influence.
    
- 5 = Strong influence.
    

The sum of these ratings is called the Total Degree of Influence (TDI).

$$  
TDI = \sum_{i=1}^{14} F_i  
$$

Traditional VAF formula:

$$  
VAF = 0.65 + (0.01 \times TDI)  
$$

Therefore:

$$  
FP = UFP \times [0.65 + (0.01 \times TDI)]  
$$

**Note:** This is the traditional adjusted Function Point method. Some modern FPA practices use unadjusted function points without the VAF. Follow the method specified in your examination question.

### 3.7 Numerical Example of FPA

Suppose a software system has the following components:

|Component|Count|Weight|Total|
|---|---|---|---|
|EI (Average)|5|4|20|
|EO (Average)|4|5|20|
|EQ (Average)|3|4|12|
|ILF (Average)|2|10|20|
|EIF (Average)|1|7|7|
|**Total**|||**79**|

Therefore:

$$  
UFP = 20+20+12+20+7 = 79  
$$

Suppose the Total Degree of Influence is 35.

$$  
VAF = 0.65+(0.01 \times 35)  
$$

$$  
VAF = 0.65+0.35=1.00  
$$

Final Function Points:

$$  
FP = 79 \times 1.00  
$$

$$  
\boxed{FP = 79}  
$$

### 3.8 Advantages of FPA

- Independent of programming language.
    
- Can be applied during early development.
    
- Measures functionality from the user's perspective.
    
- Helps estimate effort and cost.
    
- Useful for comparing project productivity.
    

### 3.9 Limitations of FPA

- Requires trained estimators.
    
- Classification may involve subjective judgment.
    
- Counting can be time-consuming.
    
- Less suitable for certain algorithm-intensive systems.
    
- Accuracy depends on understanding system requirements.
    

---

## 4. COCOMO Model

### 4.1 Definition

[[COCOMO]] stands for **Constructive Cost Model**.

It is a software cost estimation model developed by Barry W. Boehm in 1981.

COCOMO estimates:

- Development effort.
    
- Development time.
    
- Average staffing requirements.
    

It primarily uses software size measured in KLOC (Thousand Lines of Code).

### 4.2 Objectives of COCOMO

1. Estimate software development effort.
    
2. Predict project duration.
    
3. Estimate staffing requirements.
    
4. Support budgeting and planning.
    
5. Compare project complexity.
    

### 4.3 Types of COCOMO Models

The original COCOMO model has three levels:

1. [[Basic COCOMO]]
    
2. [[Intermediate COCOMO]]
    
3. [[Detailed COCOMO]]
    

### 4.4 Basic COCOMO

Basic COCOMO estimates effort and development time using software size and project mode.

The effort formula is:

$$  
E = a(KLOC)^b  
$$

Where:

- E = Effort in Person-Months.
    
- KLOC = Thousand Lines of Code.
    
- a = Constant depending on project mode.
    
- b = Exponent depending on project mode.
    

Development time:

$$  
D = c(E)^d  
$$

Where:

- D = Development time in months.
    
- E = Estimated effort.
    
- c and d = Model constants.
    

Average team size:

$$  
P = \frac{E}{D}  
$$

Where P is the average number of people required.

### 4.5 Three Project Modes in COCOMO

#### 1. Organic Mode

[[Organic Mode]] is used for relatively small and simple software projects developed by experienced teams in familiar environments.

Characteristics:

- Small project size.
    
- Experienced development team.
    
- Familiar technology.
    
- Relatively stable requirements.
    

Examples:

- Small payroll system.
    
- Simple inventory application.
    

#### 2. Semi-Detached Mode

[[Semi-Detached Mode]] is used for projects with medium complexity.

Characteristics:

- Medium project size.
    
- Mixed team experience.
    
- Moderate technical complexity.
    
- Some unfamiliar requirements.
    

Examples:

- Database management application.
    
- Medium-sized business software.
    

#### 3. Embedded Mode

[[Embedded Mode]] is used for complex software systems with strict hardware, software, operational or regulatory constraints.

Characteristics:

- High complexity.
    
- Strict performance requirements.
    
- Limited resources.
    
- Strong hardware-software interaction.
    

Examples:

- Aircraft control software.
    
- Medical equipment software.
    
- Real-time industrial control systems.
    

### 4.6 Basic COCOMO Constants

|Project Mode|a|b|c|d|
|---|---|---|---|---|
|Organic|2.4|1.05|2.5|0.38|
|Semi-Detached|3.0|1.12|2.5|0.35|
|Embedded|3.6|1.20|2.5|0.32|

### 4.7 Numerical Example of Basic COCOMO

**Question:** Estimate effort, development time and average team size for a 10 KLOC organic software project.

Given:

- KLOC = 10
    
- a = 2.4
    
- b = 1.05
    
- c = 2.5
    
- d = 0.38
    

**Step 1: Calculate Effort**

$$  
E = a(KLOC)^b  
$$

$$  
E = 2.4(10)^{1.05}  
$$

$$  
E \approx 26.91\ PM  
$$

**Step 2: Calculate Development Time**

$$  
D = 2.5(E)^{0.38}  
$$

$$  
D = 2.5(26.91)^{0.38}  
$$

$$  
D \approx 8.74\ months  
$$

**Step 3: Calculate Average Team Size**

$$  
P = \frac{E}{D}  
$$

$$  
P = \frac{26.91}{8.74}  
$$

$$  
P \approx 3.08  
$$

**Final Answer:**

- Effort = 26.91 Person-Months.
    
- Development Time = 8.74 months.
    
- Average Team Size = Approximately 3 people.
    

### 4.8 Intermediate COCOMO

[[Intermediate COCOMO]] improves Basic COCOMO by considering additional project characteristics called cost drivers.

Formula:

$$  
E = a(KLOC)^b \times EAF  
$$

Where:

- E = Effort in Person-Months.
    
- KLOC = Software size.
    
- EAF = Effort Adjustment Factor.
    
- a and b = Constants based on project mode.
    

The EAF is calculated using the combined effect of cost drivers.

$$  
EAF = \prod_{i=1}^{n} EM_i  
$$

Where EM represents an effort multiplier for a cost driver.

Intermediate COCOMO considers 15 traditional cost drivers grouped into four categories.

|Category|Cost Drivers|
|---|---|
|Product attributes|Required reliability, database size, product complexity|
|Hardware attributes|Execution-time constraint, storage constraint, computer turnaround time, platform volatility|
|Personnel attributes|Analyst capability, application experience, programmer capability, platform experience, programming language experience|
|Project attributes|Modern programming practices, software tools, required development schedule|

Development time is calculated using the corresponding COCOMO schedule equation.

### 4.9 Detailed COCOMO

[[Detailed COCOMO]] extends Intermediate COCOMO by considering the effect of cost drivers across individual development phases.

It distributes estimated effort among phases such as:

- Requirements analysis.
    
- System design.
    
- Detailed design.
    
- Coding and unit testing.
    
- Integration and testing.
    

Features:

- Provides phase-wise effort estimation.
    
- Considers different cost drivers at different phases.
    
- Supports detailed project planning.
    
- Useful for large and complex projects.
    

### 4.10 Comparison of COCOMO Models

|Feature|Basic|Intermediate|Detailed|
|---|---|---|---|
|Main input|KLOC|KLOC and cost drivers|KLOC, cost drivers and phases|
|Complexity|Low|Medium|High|
|Effort estimation|General|More accurate|Phase-wise|
|Cost drivers|Not included|Included|Included in phase estimation|
|Usage|Early estimation|Improved estimation|Detailed planning|

### 4.11 Advantages of COCOMO

- Provides a systematic estimation method.
    
- Uses mathematical formulas.
    
- Estimates effort and development time.
    
- Supports budgeting and staffing.
    
- Can be applied to different project modes.
    

### 4.12 Limitations of COCOMO

- Requires a reliable software-size estimate.
    
- Original model relies on historical development environments.
    
- Early KLOC estimation can be difficult.
    
- Results depend on correct project classification.
    
- May require calibration using organizational data.
    

---

## 5. Project Scheduling

### 5.1 Definition

[[Project Scheduling]] is the process of identifying project activities, determining their order, estimating their duration and assigning start and completion dates.

It converts the project plan into a time-based schedule.

### 5.2 Objectives of Project Scheduling

- Organize project activities.
    
- Establish task dependencies.
    
- Allocate resources.
    
- Identify deadlines.
    
- Monitor project progress.
    
- Avoid unnecessary delays.
    
- Identify the critical activities that control project completion.
    

### 5.3 Steps in Project Scheduling

1. **Identify activities:** Break the project into smaller tasks.
    
2. **Determine dependencies:** Identify which tasks depend on others.
    
3. **Estimate duration:** Predict the time required for each activity.
    
4. **Allocate resources:** Assign developers, tools and equipment.
    
5. **Develop the schedule:** Prepare a timeline.
    
6. **Identify critical activities:** Determine tasks that cannot be delayed.
    
7. **Monitor and update:** Compare actual progress with the schedule.
    

### 5.4 Work Breakdown Structure (WBS)

[[Work Breakdown Structure]] is a hierarchical decomposition of a project into smaller, manageable tasks.

Example: Developing a college management system.

- College Management System
    
    - Requirement Analysis
        
        - Gather user requirements
            
        - Prepare requirement specification
            
    - System Design
        
        - Database design
            
        - UI design
            
    - Development
        
        - Frontend development
            
        - Backend development
            
    - Testing
        
        - Unit testing
            
        - Integration testing
            
    - Deployment
        
        - Installation
            
        - User training
            

**Advantages of WBS:**

- Simplifies large projects.
    
- Clarifies responsibilities.
    
- Helps estimate time and cost.
    
- Improves task tracking.
    

### 5.5 Gantt Chart

[[Gantt Chart]] is a project scheduling tool that displays activities against time using horizontal bars.

It shows:

- Project activities.
    
- Start dates.
    
- End dates.
    
- Task duration.
    
- Overlapping activities.
    
- Project progress.
    

Example:

|Activity|Week 1|Week 2|Week 3|Week 4|
|---|---|---|---|---|
|Requirements|█||||
|Design||█|||
|Coding||█|█||
|Testing||||█|

**Advantages:**

- Easy to understand.
    
- Displays task duration.
    
- Helps monitor progress.
    
- Shows overlapping activities.
    

**Limitations:**

- Large projects can make charts complicated.
    
- Dependencies may be difficult to understand in simple charts.
    
- Frequent changes require schedule updates.
    

### 5.6 PERT (Program Evaluation and Review Technique)

[[PERT]] is a project scheduling technique used when activity durations are uncertain.

It uses three time estimates:

1. Optimistic Time (O): Minimum expected time.
    
2. Most Likely Time (M): Normal expected time.
    
3. Pessimistic Time (P): Maximum expected time.
    

Expected activity time:

$$  
T_E = \frac{O+4M+P}{6}  
$$

Variance:

$$  
\sigma^2 = \left(\frac{P-O}{6}\right)^2  
$$

**Numerical Example:**

Given:

- Optimistic time = 2 days.
    
- Most likely time = 4 days.
    
- Pessimistic time = 8 days.
    

Expected time:

$$  
T_E = \frac{2+4(4)+8}{6}  
$$

$$  
T_E = \frac{26}{6}  
$$

$$  
\boxed{T_E = 4.33\ days}  
$$

Variance:

$$  
\sigma^2 = \left(\frac{8-2}{6}\right)^2  
$$

$$  
\boxed{\sigma^2 = 1}  
$$

### 5.7 CPM (Critical Path Method)

[[Critical Path Method]] is a scheduling technique used to identify the longest path of dependent activities in a project network.

The longest path determines the minimum possible project completion time.

Important terms:

- **Critical Path:** Longest sequence of dependent activities.
    
- **Critical Activity:** An activity on the critical path.
    
- **Slack/Float:** Amount of time an activity can be delayed without delaying project completion.
    
- **Earliest Start (ES):** Earliest time an activity can begin.
    
- **Earliest Finish (EF):** Earliest time an activity can finish.
    
- **Latest Start (LS):** Latest time an activity can begin without delaying the project.
    
- **Latest Finish (LF):** Latest time an activity can finish without delaying the project.
    

Formulas:

$$  
EF = ES + Duration  
$$

$$  
LS = LF - Duration  
$$

$$  
Slack = LS - ES  
$$

Or:

$$  
Slack = LF - EF  
$$

Activities with zero slack are critical activities.

### 5.8 PERT vs CPM

|PERT|CPM|
|---|---|
|Uses three time estimates|Usually uses one time estimate|
|Suitable for uncertain durations|Suitable for relatively predictable durations|
|Probabilistic approach|Deterministic approach|
|Focuses on time uncertainty|Focuses on critical activities and scheduling|
|Common in research and uncertain projects|Common in construction and planned projects|

### 5.9 Project Milestones

[[Milestone]] is a significant event or checkpoint in a project schedule.

Examples:

- Requirements approved.
    
- System design completed.
    
- First working prototype delivered.
    
- Testing completed.
    
- Final product deployed.
    

A milestone normally represents a point in time rather than a task with its own duration.

---

## 6. Risk Management

### 6.1 Definition

[[Risk Management]] is the systematic process of identifying, analysing, prioritizing and controlling potential events that may negatively affect a software project.

A risk is an uncertain event that may affect project cost, time, scope or quality.

Examples:

- Loss of a key developer.
    
- Unexpected increase in project cost.
    
- Hardware failure.
    
- Security vulnerabilities.
    
- Changing customer requirements.
    

### 6.2 Objectives of Risk Management

1. Identify possible threats.
    
2. Reduce the probability of project failure.
    
3. Minimize financial losses.
    
4. Protect project deadlines.
    
5. Improve decision-making.
    
6. Prepare contingency plans.
    

### 6.3 Types of Software Project Risks

#### 1. Project Risks

Risks that affect project planning, resources, budget or schedule.

Examples:

- Budget overrun.
    
- Staff shortage.
    
- Unrealistic deadlines.
    
- Poor project management.
    

#### 2. Technical Risks

Risks related to technology, design, implementation and performance.

Examples:

- Technology incompatibility.
    
- Software defects.
    
- Performance problems.
    
- Integration failure.
    
- Security vulnerabilities.
    

#### 3. Business Risks

Risks that affect the business value or commercial success of the software.

Examples:

- Market changes.
    
- Loss of funding.
    
- Customer dissatisfaction.
    
- Competitor products.
    
- Cancellation of the project.
    

### 6.4 Risk Management Process

**Step 1: Risk Identification**

Identify potential risks that may affect the project.

Methods:

- Brainstorming.
    
- Interviews.
    
- Historical project analysis.
    
- Checklists.
    
- Expert judgment.
    

**Step 2: Risk Analysis**

Evaluate each risk based on its probability and impact.

**Step 3: Risk Prioritization**

Rank risks according to their severity so that important risks receive attention first.

**Step 4: Risk Response Planning**

Prepare strategies to handle identified risks.

**Step 5: Risk Monitoring**

Continuously observe risks and update the risk management plan.

### 6.5 Risk Probability and Impact

Risk probability measures the likelihood of a risk occurring.

Risk impact measures the amount of damage caused if the risk occurs.

A common qualitative risk matrix is:

|Probability / Impact|Low Impact|Medium Impact|High Impact|
|---|---|---|---|
|High Probability|Medium|High|Critical|
|Medium Probability|Low|Medium|High|
|Low Probability|Low|Low|Medium|

### 6.6 Risk Exposure (RE)

[[Risk Exposure]] is a quantitative measure of the potential loss associated with a risk.

Formula:

$$  
RE = P \times L  
$$

Where:

- RE = Risk Exposure.
    
- P = Probability of risk occurring.
    
- L = Potential loss if the risk occurs.
    

**Numerical Example:**

Suppose a project has a 30% probability of server failure, and the estimated loss is ₹1,00,000.

$$  
P = 0.30  
$$

$$  
L = 100000  
$$

$$  
RE = 0.30 \times 100000  
$$

$$  
\boxed{RE = ₹30,000}  
$$

This means the expected monetary exposure is ₹30,000.

### 6.7 Risk Response Strategies

|Strategy|Meaning|Example|
|---|---|---|
|Avoid|Eliminate the risk source|Avoid using an unstable technology|
|Mitigate|Reduce probability or impact|Conduct regular backups|
|Transfer|Shift financial responsibility|Purchase insurance or outsource a risk|
|Accept|Acknowledge and prepare for the risk|Maintain a contingency budget|

### 6.8 Risk Register

[[Risk Register]] is a document used to record and track project risks.

A typical risk register contains:

|Risk ID|Risk|Probability|Impact|Response|
|---|---|---|---|---|
|R1|Developer resignation|Medium|High|Cross-train team members|
|R2|Data loss|Low|High|Maintain backups|
|R3|Requirement changes|High|Medium|Use change control|
|R4|Schedule delay|Medium|High|Add schedule buffer|

### 6.9 Risk Mitigation, Monitoring and Management (RMMM)

[[RMMM]] stands for Risk Mitigation, Monitoring and Management.

- **Mitigation:** Actions taken to reduce the probability or impact of a risk.
    
- **Monitoring:** Tracking identified risks and detecting new risks.
    
- **Management:** Executing contingency plans when risks occur.
    

### 6.10 Advantages of Risk Management

- Reduces uncertainty.
    
- Improves project reliability.
    
- Helps prevent schedule delays.
    
- Controls unexpected expenses.
    
- Supports better decisions.
    
- Improves the chances of project success.
    

---

## 7. Configuration Management

### 7.1 Definition

[[Software Configuration Management]] (SCM) is the process of identifying, organizing, controlling and tracking changes to software components throughout the software development life cycle.

It ensures that changes are properly recorded and that the correct versions of software are maintained.

Examples:

- Tracking changes to source code.
    
- Maintaining different software versions.
    
- Managing configuration files.
    
- Controlling updates to project documents.
    
- Recording approved changes.
    

### 7.2 Objectives of Configuration Management

1. Control software changes.
    
2. Maintain version history.
    
3. Prevent unauthorized modifications.
    
4. Ensure consistency among software components.
    
5. Support team collaboration.
    
6. Maintain software integrity.
    
7. Enable rollback to earlier versions.
    

### 7.3 Software Configuration Items (SCIs)

[[Software Configuration Item]] refers to any software-related component that must be controlled and tracked.

Examples:

- Source code.
    
- Requirement documents.
    
- Design documents.
    
- Test cases.
    
- Database schemas.
    
- Configuration files.
    
- User manuals.
    

### 7.4 Main Activities of Software Configuration Management

#### 1. Configuration Identification

Identifies and names the configuration items that need to be controlled.

Example: Assigning version numbers to source code and requirement documents.

#### 2. Version Control

[[Version Control]] manages different versions of software files and records changes over time.

Examples:

- Git.
    
- Apache Subversion (SVN).
    
- Mercurial.
    

Important Git operations:

- `git init` — Initialize a repository.
    
- `git add` — Stage changes.
    
- `git commit` — Save a snapshot of changes.
    
- `git push` — Upload commits to a remote repository.
    
- `git pull` — Fetch and integrate remote changes.
    
- `git branch` — Manage branches.
    
- `git merge` — Combine branches.
    

#### 3. Change Control

[[Change Control]] ensures that modifications to software are reviewed, approved and implemented systematically.

Typical process:

1. Submit a change request.
    
2. Evaluate the impact of the change.
    
3. Approve or reject the request.
    
4. Implement the approved change.
    
5. Test the modification.
    
6. Update documentation and version records.
    

#### 4. Configuration Status Accounting

Records and reports the status of configuration items and approved changes.

It answers questions such as:

- Which version is currently being used?
    
- Which changes have been approved?
    
- Who modified a particular file?
    
- What changes are pending?
    

#### 5. Configuration Auditing

[[Configuration Audit]] checks whether software configuration items are correct, complete and consistent with approved requirements.

Two important types:

- **Functional Configuration Audit (FCA):** Verifies that the software performs according to its specified functional requirements.
    
- **Physical Configuration Audit (PCA):** Verifies that the actual software product and its documentation match the approved configuration.
    

### 7.5 Version Control Systems

A [[Version Control System]] (VCS) records modifications to files so that previous versions can be recovered.

Types:

**1. Local Version Control**

Maintains version history on a single local computer.

**2. Centralized Version Control**

Uses a central server to store files and version history.

Example: SVN.

**3. Distributed Version Control**

Every developer maintains a local copy of the repository and its history.

Example: Git.

### 7.6 Git Branching

[[Git Branching]] allows developers to work on separate features without directly modifying the main codebase.

Example:

- `main` — Stable production code.
    
- `development` — Ongoing development.
    
- `feature-login` — Login functionality.
    
- `bugfix-payment` — Payment bug correction.
    

Advantages:

- Parallel development.
    
- Safer experimentation.
    
- Easier collaboration.
    
- Better code organization.
    

### 7.7 Advantages of Configuration Management

- Prevents uncontrolled changes.
    
- Maintains version history.
    
- Supports collaboration.
    
- Helps identify defects introduced by changes.
    
- Allows rollback.
    
- Improves software consistency and reliability.
    

### 7.8 Difference Between Version Control and Configuration Management

|Version Control|Configuration Management|
|---|---|
|Manages file versions and history|Manages the complete software configuration|
|Focuses mainly on changes to files|Includes identification, versioning, change control, status accounting and audits|
|Example: Git|Example: Overall SCM process using Git and change-control procedures|
|One part of SCM|Broader management discipline|

---

## 8. AI-Based Software Estimation

### 8.1 Definition

[[AI-Based Software Estimation]] uses Artificial Intelligence and Machine Learning techniques to predict software project size, development effort, cost and duration using historical project data and project characteristics.

Traditional estimation often depends on predefined mathematical models or expert judgment, whereas AI-based estimation can learn patterns from previous projects.

### 8.2 Objectives

- Improve estimation accuracy.
    
- Reduce manual estimation effort.
    
- Identify complex relationships among project variables.
    
- Support faster planning.
    
- Learn from historical project data.
    
- Reduce estimation uncertainty.
    

### 8.3 Data Used for AI-Based Estimation

An AI model may use the following project features:

|Feature|Description|
|---|---|
|Project size|KLOC or Function Points|
|Team size|Number of developers|
|Developer experience|Experience level of team members|
|Complexity|Technical complexity of the project|
|Requirement volatility|Frequency of requirement changes|
|Technology|Programming language and tools|
|Historical effort|Actual effort from earlier projects|
|Project duration|Actual time taken by earlier projects|

### 8.4 AI Techniques Used

#### 1. Linear Regression

[[Linear Regression]] predicts a numerical value using the relationship between input variables and a continuous output.

Example: Predicting development effort based on Function Points and team experience.

Simple formula:

$$  
y = mx+c  
$$

Where:

- y = Predicted value.
    
- x = Input variable.
    
- m = Slope.
    
- c = Intercept.
    

#### 2. Decision Tree Regression

[[Decision Tree]] divides data into branches based on feature conditions and predicts a numerical output.

Example:

- If project size is large and complexity is high, predicted effort may increase.
    
- If team experience is high, estimated effort may decrease.
    

#### 3. Random Forest Regression

[[Random Forest]] combines predictions from multiple decision trees to improve predictive performance and reduce overfitting.

#### 4. Neural Networks

[[Artificial Neural Network]] learns complex nonlinear relationships between project characteristics and estimated effort.

It can be useful when sufficient historical data is available.

### 8.5 Workflow of AI-Based Estimation

1. Collect historical software project data.
    
2. Clean and preprocess the dataset.
    
3. Select relevant features.
    
4. Divide data into training and testing sets.
    
5. Train a suitable ML model.
    
6. Evaluate prediction performance.
    
7. Enter details of a new project.
    
8. Generate predicted effort, duration or cost.
    
9. Compare the prediction with expert judgment.
    
10. Update the model when actual project results become available.
    

### 8.6 Example

Suppose historical project data contains:

|Project|Function Points|Team Experience|Actual Effort (PM)|
|---|---|---|---|
|A|80|High|12|
|B|120|Medium|24|
|C|200|Low|55|
|D|150|High|25|

An ML model learns the relationship between project size, team experience and effort.

For a new project with 130 Function Points and a medium-experience team, the model predicts the expected development effort.

The prediction is based on learned patterns, not simply on one fixed formula.

### 8.7 Advantages of AI-Based Estimation

- Can learn from historical project data.
    
- May capture complex relationships.
    
- Can automate repetitive estimation.
    
- Can improve as more data becomes available.
    
- Supports data-driven planning.
    

### 8.8 Limitations of AI-Based Estimation

- Requires sufficient historical data.
    
- Poor-quality data produces unreliable predictions.
    
- Predictions may be biased by historical project conditions.
    
- Complex models may be difficult to explain.
    
- New technologies may differ from the training data.
    
- Human validation remains important.
    

---

## 9. AI-Based Project Scheduling

### 9.1 Definition

[[AI-Based Project Scheduling]] uses AI and optimization techniques to plan, organize and adjust project activities, deadlines and resources.

It can analyse task dependencies, resource availability, project progress and possible delays to recommend improved schedules.

### 9.2 Objectives

- Automate schedule preparation.
    
- Optimize resource allocation.
    
- Predict project delays.
    
- Identify scheduling conflicts.
    
- Improve task prioritization.
    
- Adapt schedules when project conditions change.
    

### 9.3 AI Techniques Used in Project Scheduling

#### 1. Machine Learning

[[Machine Learning]] analyses historical project data to predict task duration, delay probability and resource requirements.

Example: Predicting that testing will take longer based on previous projects with similar complexity.

#### 2. Genetic Algorithm

[[Genetic Algorithm]] is an optimization technique inspired by natural selection.

It can generate and improve possible project schedules.

Main steps:

1. Generate an initial population of schedules.
    
2. Evaluate each schedule using a fitness function.
    
3. Select better schedules.
    
4. Apply crossover to combine schedules.
    
5. Apply mutation to introduce variations.
    
6. Repeat until a suitable schedule is found.
    

#### 3. Reinforcement Learning

[[Reinforcement Learning]] learns scheduling decisions through interaction with an environment and feedback in the form of rewards or penalties.

Example: An AI agent learns to allocate developers to tasks while minimizing delays and resource conflicts.

#### 4. Predictive Analytics

[[Predictive Analytics]] uses historical and current project data to forecast possible future events.

Example:

- Predicting schedule slippage.
    
- Identifying tasks likely to exceed deadlines.
    
- Forecasting resource shortages.
    

### 9.4 Workflow of AI-Based Scheduling

1. Collect project activity data.
    
2. Identify tasks and dependencies.
    
3. Estimate activity durations.
    
4. Collect resource availability.
    
5. Apply AI or optimization techniques.
    
6. Generate possible schedules.
    
7. Evaluate schedules using project objectives.
    
8. Select an appropriate schedule.
    
9. Monitor real-time project progress.
    
10. Update the schedule when conditions change.
    

### 9.5 Example

Suppose a software project has four activities:

|Activity|Duration|Dependency|
|---|---|---|
|Requirement Analysis|3 days|None|
|System Design|4 days|Requirements|
|Coding|8 days|Design|
|Testing|4 days|Coding|

An AI scheduling system can analyse the dependencies, estimate activity durations and allocate developers.

If coding is delayed, it can:

- Predict the effect on the final delivery date.
    
- Identify available developers.
    
- Recommend resource reallocation.
    
- Suggest schedule adjustments.
    

The project manager reviews and approves the changes.

### 9.6 Advantages of AI-Based Scheduling

- Reduces manual scheduling work.
    
- Helps optimize resource allocation.
    
- Predicts possible delays.
    
- Supports schedule adjustments.
    
- Can evaluate multiple scheduling alternatives.
    
- Improves visibility into project progress.
    

### 9.7 Limitations of AI-Based Scheduling

- Depends on accurate project data.
    
- Cannot always account for unexpected human factors.
    
- May produce impractical recommendations.
    
- Complex optimization may require significant computation.
    
- Requires human supervision and approval.
    

---

## 10. Traditional vs AI-Based Project Management

|Traditional Approach|AI-Based Approach|
|---|---|
|Relies heavily on expert judgment and predefined models|Uses historical data and learned patterns|
|Estimation is often manual or formula-based|Estimation can be automated|
|Schedule updates may require manual work|Can recommend dynamic schedule updates|
|Limited ability to learn from new data automatically|Models can be retrained using new data|
|Easier to interpret in simple models|Some AI models may be difficult to explain|
|Depends on the project manager's analysis|Supports the project manager with predictions|

**Important:** AI does not replace project managers. It provides decision support. Final decisions require human judgment, domain knowledge and accountability.

---

## 11. Important Formula Sheet

### Function Point Analysis

**Unadjusted Function Points:**

$$  
UFP = \sum (Count \times Weight)  
$$

**Total Degree of Influence:**

$$  
TDI = \sum_{i=1}^{14}F_i  
$$

**Value Adjustment Factor:**

$$  
VAF = 0.65+(0.01 \times TDI)  
$$

**Adjusted Function Points:**

$$  
FP = UFP \times VAF  
$$

### Basic COCOMO

**Effort:**

$$  
E = a(KLOC)^b  
$$

**Development Time:**

$$  
D = c(E)^d  
$$

**Average Team Size:**

$$  
P = \frac{E}{D}  
$$

### Intermediate COCOMO

**Effort:**

$$  
E = a(KLOC)^b \times EAF  
$$

**Effort Adjustment Factor:**

$$  
EAF = \prod_{i=1}^{n}EM_i  
$$

### PERT

**Expected Time:**

$$  
T_E = \frac{O+4M+P}{6}  
$$

**Variance:**

$$  
\sigma^2 = \left(\frac{P-O}{6}\right)^2  
$$

### CPM

**Earliest Finish:**

$$  
EF = ES + Duration  
$$

**Latest Start:**

$$  
LS = LF - Duration  
$$

**Slack:**

$$  
Slack = LS - ES  
$$

### Risk Management

**Risk Exposure:**

$$  
RE = Probability \times Potential\ Loss  
$$

---

## 12. Important Differences for Examinations

### 12.1 FPA vs COCOMO

|FPA|COCOMO|
|---|---|
|Measures functional size|Estimates effort and development time|
|Based on user-visible functionality|Original model uses KLOC|
|Largely language-independent|Depends on software size and model parameters|
|Uses five functional components|Uses project modes and mathematical equations|
|Can be used to estimate project size|Can estimate effort, duration and staffing|

### 12.2 Basic vs Intermediate vs Detailed COCOMO

|Basic|Intermediate|Detailed|
|---|---|---|
|Uses KLOC|Uses KLOC and cost drivers|Uses cost drivers and development phases|
|Simple estimation|More refined estimation|Phase-wise estimation|
|Lowest complexity|Moderate complexity|Highest complexity|

### 12.3 PERT vs CPM

|PERT|CPM|
|---|---|
|Three time estimates|One time estimate|
|Handles uncertainty|Uses more predictable activity durations|
|Probabilistic|Deterministic|
|Estimates expected activity duration|Identifies critical path|

### 12.4 Risk Mitigation vs Risk Monitoring

|Risk Mitigation|Risk Monitoring|
|---|---|
|Reduces probability or impact|Tracks the status of risks|
|Focuses on preventive action|Focuses on observation and review|
|Example: Regular backups|Example: Checking backup status|

### 12.5 Version Control vs Change Control

|Version Control|Change Control|
|---|---|
|Tracks different versions of files|Manages approval and implementation of changes|
|Records file history|Evaluates and authorizes modifications|
|Example: Git commits|Example: Formal change request approval|

### 12.6 Traditional Estimation vs AI-Based Estimation

|Traditional Estimation|AI-Based Estimation|
|---|---|
|Expert judgment and mathematical models|Machine learning and historical data|
|Often uses fixed equations|Learns relationships from data|
|May require manual recalculation|Can automate predictions|
|Easier to interpret in simple methods|Interpretability depends on the model|

---

## 13. Important Terminology — Quick Revision

|Term|Meaning|
|---|---|
|Software Project Management|Planning and controlling software development|
|Estimation|Predicting effort, cost and duration|
|Function Point|Measure of functional software size|
|EI|External Input|
|EO|External Output|
|EQ|External Inquiry|
|ILF|Internal Logical File|
|EIF|External Interface File|
|UFP|Unadjusted Function Points|
|VAF|Value Adjustment Factor|
|KLOC|Thousand Lines of Code|
|COCOMO|Constructive Cost Model|
|Person-Month|Work performed by one person in one month|
|Organic Mode|Small and relatively simple project|
|Semi-Detached Mode|Medium-complexity project|
|Embedded Mode|Highly constrained project|
|WBS|Work Breakdown Structure|
|Gantt Chart|Bar chart showing project activities over time|
|PERT|Program Evaluation and Review Technique|
|CPM|Critical Path Method|
|Slack|Delay allowed without affecting project completion|
|Risk Exposure|Probability multiplied by potential loss|
|RMMM|Risk Mitigation, Monitoring and Management|
|SCM|Software Configuration Management|
|SCI|Software Configuration Item|
|VCS|Version Control System|
|Git|Distributed version control system|
|AI Estimation|AI-based prediction of effort, cost or duration|
|AI Scheduling|AI-supported planning and optimization of project activities|

---

## 14. Important Examination Questions

### 2-Mark Questions

1. Define Software Project Management.
    
2. What is software project estimation?
    
3. Define Function Point Analysis.
    
4. What are the five components of FPA?
    
5. What is KLOC?
    
6. Expand COCOMO.
    
7. Name the three project modes of COCOMO.
    
8. What is a Person-Month?
    
9. Define project scheduling.
    
10. What is a Gantt Chart?
    
11. Expand PERT and CPM.
    
12. Define Critical Path.
    
13. What is risk exposure?
    
14. What is a risk register?
    
15. Expand RMMM.
    
16. Define Software Configuration Management.
    
17. What is a Software Configuration Item?
    
18. What is version control?
    
19. Define AI-based software estimation.
    
20. What is AI-based project scheduling?
    

### 5-Mark Questions

1. Explain the objectives and activities of Software Project Management.
    
2. Explain the five components of Function Point Analysis.
    
3. Describe the steps involved in Function Point Analysis.
    
4. Explain the three project modes of COCOMO.
    
5. Differentiate Basic, Intermediate and Detailed COCOMO.
    
6. Explain the steps involved in project scheduling.
    
7. Explain Gantt Chart, PERT and CPM.
    
8. Describe the software risk management process.
    
9. Explain the different types of software project risks.
    
10. Explain the major activities of Software Configuration Management.
    
11. Differentiate version control and configuration management.
    
12. Explain AI-based software estimation and its workflow.
    
13. Explain the AI techniques used in project scheduling.
    
14. Compare traditional and AI-based estimation.
    

### 10-Mark Questions

1. Explain Function Point Analysis in detail, including its five components, weights, VAF and a numerical example.
    
2. Explain the COCOMO model in detail. Discuss Basic, Intermediate and Detailed COCOMO with formulas and numerical examples.
    
3. Discuss project scheduling techniques in detail, including WBS, Gantt Chart, PERT and CPM.
    
4. Explain the software risk management process, types of risks, risk exposure and risk response strategies.
    
5. Explain Software Configuration Management and discuss its major activities, including version control, change control, status accounting and auditing.
    
6. Explain AI-based software estimation, including its data requirements, techniques, workflow, advantages and limitations.
    
7. Discuss AI-based project scheduling and explain how Machine Learning, Genetic Algorithms and Reinforcement Learning can improve project scheduling.
    
8. Compare traditional and AI-based software project estimation and scheduling.
    

---

## 15. Last-Minute Revision Checklist

### Software Project Management

- [[Software Project Management]] definition and objectives.
    
- Project constraints: Scope, Time, Cost and Quality.
    
- Role of a project manager.
    

### Software Estimation

- [[Function Point Analysis]].
    
- Five FPA components and their weights.
    
- UFP, TDI, VAF and FP formulas.
    
- [[COCOMO]] and its three project modes.
    
- Basic COCOMO numerical problems.
    
- Intermediate and Detailed COCOMO.
    

### Project Scheduling

- [[Work Breakdown Structure]].
    
- [[Gantt Chart]].
    
- [[PERT]] expected-time and variance formulas.
    
- [[Critical Path Method]].
    
- Slack calculation.
    

### Risk Management

- Types of software risks.
    
- Risk management process.
    
- Risk Exposure calculation.
    
- Avoid, Mitigate, Transfer and Accept.
    
- [[RMMM]].
    

### Configuration Management

- [[Software Configuration Management]].
    
- Software Configuration Items.
    
- Version control.
    
- Change control.
    
- Configuration auditing.
    
- Git and branching.
    

### AI-Based Project Management

- [[AI-Based Software Estimation]].
    
- Linear Regression, Decision Trees and Random Forest.
    
- [[AI-Based Project Scheduling]].
    
- Genetic Algorithms and Reinforcement Learning.
    
- Advantages and limitations of AI.
    

---

## 16. Recommended Preparation Priority

|Priority|Topic|What to Prepare|
|---|---|---|
|Very High|Function Point Analysis|Components, weight table, formulas and numerical|
|Very High|COCOMO|Modes, formulas and numerical|
|Very High|Risk Management|Process, types, risk exposure and strategies|
|Very High|Project Scheduling|Gantt, PERT, CPM and numerical|
|High|Configuration Management|Activities and version control|
|High|AI-Based Estimation|Workflow, techniques and limitations|
|High|AI-Based Scheduling|Workflow and AI algorithms|
|Medium|Project Management Introduction|Definition, objectives and responsibilities|

**Numerical practice is essential:** Work through at least one FPA calculation, one Basic COCOMO problem, one PERT calculation and one CPM/slack problem.

**Exam-writing strategy:** For 10-mark answers, begin with the definition, explain the process or components, include a labelled diagram or table where appropriate, provide formulas and a worked example for numerical topics, and finish with advantages and limitations.