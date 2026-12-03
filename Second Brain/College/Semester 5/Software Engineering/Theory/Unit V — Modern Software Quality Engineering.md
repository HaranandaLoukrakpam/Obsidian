---

unit: Unit V  
subject: Software Engineering  
title: Modern Software Quality Engineering  
duration: 7 Contact Hours  
po: [1, 2, 3]  
tags:

- software-engineering
    
- software-quality
    
- software-reliability
    
- continuous-integration
    
- software-testing
    

---

# Unit V — Modern Software Quality Engineering

## 1. Introduction to Software Quality Engineering

### 1.1 Definition

**Software Quality Engineering (SQE)** is a systematic approach to ensuring that software products meet specified requirements, satisfy user expectations, and operate reliably throughout their lifecycle.

It involves applying engineering principles, processes, methods, standards, and tools to prevent defects and improve software quality.

**Software quality** refers to the degree to which software satisfies stated and implied requirements.

### 1.2 Objectives of Software Quality Engineering

1. **Defect prevention:** Identify and prevent errors before they reach users.
    
2. **Reliability:** Ensure software performs consistently under specified conditions.
    
3. **Maintainability:** Make software easier to modify, debug, and improve.
    
4. **Efficiency:** Ensure effective use of computing resources.
    
5. **Usability:** Provide a satisfactory user experience.
    
6. **Security:** Protect software and its data against threats.
    
7. **Customer satisfaction:** Deliver software that meets user expectations.
    

### 1.3 Software Quality Assurance (SQA)

[[Software Quality Assurance]] is a planned and systematic set of activities designed to provide confidence that software processes and products conform to established requirements and standards.

SQA focuses on improving the development process to prevent defects.

**Major SQA activities:**

- Establishing quality policies and standards.
    
- Reviewing software requirements and design.
    
- Conducting code reviews.
    
- Performing software testing.
    
- Monitoring development processes.
    
- Conducting quality audits.
    
- Maintaining quality documentation.
    
- Tracking and analysing defects.
    

### 1.4 Quality Assurance vs Quality Control

|Quality Assurance (QA)|Quality Control (QC)|
|---|---|
|Process-oriented|Product-oriented|
|Prevents defects|Detects defects|
|Focuses on development processes|Focuses on the software product|
|Proactive approach|Reactive approach|
|Includes process audits and standards|Includes testing and inspections|
|Concerned with how software is developed|Concerned with whether software meets requirements|

**Example:**

- QA: Establishing coding standards and mandatory code reviews.
    
- QC: Testing an application to identify incorrect outputs.
    

### 1.5 Software Quality Attributes

Common software quality attributes include:

|Attribute|Meaning|Example|
|---|---|---|
|Functionality|Performs required functions|Banking application transfers money|
|Reliability|Operates without failure|Application remains available|
|Usability|Easy to learn and use|Simple navigation|
|Efficiency|Uses resources effectively|Fast response time|
|Maintainability|Easy to modify|Modular code|
|Portability|Runs across environments|Application works on Linux and Windows|
|Security|Protects data and operations|Authentication and encryption|
|Compatibility|Works with other systems|Integrates with payment gateways|

### 1.6 Verification and Validation

**Verification:** Checks whether the software is being developed correctly according to specifications.

Question: _Are we building the product right?_

Examples:

- Code reviews.
    
- Design inspections.
    
- Requirement reviews.
    
- Static code analysis.
    

**Validation:** Checks whether the developed software satisfies actual user needs.

Question: _Are we building the right product?_

Examples:

- System testing.
    
- Acceptance testing.
    
- User testing.
    

|Verification|Validation|
|---|---|
|Checks specifications and intermediate work products|Checks the final or executable product|
|Usually involves static techniques|Usually involves dynamic techniques|
|Does not necessarily execute software|Usually executes software|
|Finds defects early|Checks fitness for intended use|

---

## 2. Classical Software Quality Models

### 2.1 Introduction

[[Software Quality Models]] provide structured frameworks for evaluating and measuring software quality.

They define quality characteristics and sub-characteristics that help developers and organisations assess software products.

The major classical models include:

1. McCall's Quality Model.
    
2. Boehm's Quality Model.
    
3. FURPS Model.
    
4. ISO/IEC 9126 Quality Model.
    

### 2.2 McCall's Quality Model

The [[McCall Quality Model]] was proposed by Jim McCall and colleagues in 1977.

It classifies software quality into three major categories and eleven quality factors.

**A. Product Operation**

Describes how well the software performs during operation.

|Factor|Meaning|
|---|---|
|Correctness|Meets specified requirements|
|Reliability|Performs consistently without failure|
|Efficiency|Uses resources effectively|
|Integrity|Protects against unauthorised access|
|Usability|Easy to learn and operate|

**B. Product Revision**

Describes how easily software can be modified.

|Factor|Meaning|
|---|---|
|Maintainability|Easy to identify and fix defects|
|Flexibility|Easy to modify for new requirements|
|Testability|Easy to test and verify|

**C. Product Transition**

Describes how easily software can adapt to new environments.

|Factor|Meaning|
|---|---|
|Portability|Can be transferred to another environment|
|Reusability|Components can be reused|
|Interoperability|Can communicate with other systems|

**Structure:**

- Product Operation: Correctness, Reliability, Efficiency, Integrity, Usability.
    
- Product Revision: Maintainability, Flexibility, Testability.
    
- Product Transition: Portability, Reusability, Interoperability.
    

**Advantages:**

- Provides a comprehensive quality classification.
    
- Easy to understand and organise.
    
- Considers operational and maintenance requirements.
    

**Limitations:**

- Some factors overlap.
    
- Difficult to measure certain quality attributes objectively.
    
- Does not fully address modern concerns such as cloud-native security and continuous delivery.
    

### 2.3 Boehm's Quality Model

The [[Boehm Quality Model]] was proposed by Barry Boehm and colleagues in 1978.

It evaluates software quality through a hierarchical structure, moving from general quality goals to intermediate characteristics and measurable properties.

**Three high-level characteristics:**

1. **As-is utility:** How useful the software is in its current environment.
    
2. **Maintainability:** How easily the software can be understood, modified, and tested.
    
3. **Portability:** How easily the software can be transferred to another environment.
    

Important intermediate characteristics include:

|Characteristic|Meaning|
|---|---|
|Reliability|Performs consistently|
|Efficiency|Uses resources effectively|
|Human engineering|Easy for people to interact with|
|Testability|Easy to test|
|Understandability|Easy to understand|
|Modifiability|Easy to change|
|Portability|Easy to transfer|

**Advantages:**

- Uses a hierarchical approach.
    
- Connects high-level quality goals with technical characteristics.
    
- Emphasises maintainability and portability.
    

**Limitations:**

- Complex hierarchical structure.
    
- Some characteristics are difficult to measure.
    
- Developed before many modern software engineering practices.
    

### 2.4 FURPS Quality Model

The [[FURPS Model]] was developed by Hewlett-Packard and classifies software requirements into five categories.

|Letter|Category|Meaning|
|---|---|---|
|F|Functionality|Features, capabilities and security|
|U|Usability|User interface and ease of use|
|R|Reliability|Availability, accuracy and failure handling|
|P|Performance|Speed, response time and resource usage|
|S|Supportability|Maintainability, configurability and testability|

**Example: Online shopping application**

- Functionality: Users can search and purchase products.
    
- Usability: Simple checkout interface.
    
- Reliability: Orders are not lost during failures.
    
- Performance: Pages load quickly.
    
- Supportability: Developers can update payment modules easily.
    

**Advantages:**

- Simple and easy to remember.
    
- Useful for classifying functional and non-functional requirements.
    
- Helps define measurable quality expectations.
    

**Limitations:**

- Broad categories may need further decomposition.
    
- Does not provide a detailed measurement procedure.
    

### 2.5 ISO/IEC 9126 Quality Model

[[ISO IEC 9126]] was an international software product quality standard that defined six major quality characteristics.

|Characteristic|Meaning|
|---|---|
|Functionality|Provides required functions|
|Reliability|Maintains performance under specified conditions|
|Usability|Easy to understand and operate|
|Efficiency|Uses resources effectively|
|Maintainability|Easy to analyse and modify|
|Portability|Can operate in different environments|

Each characteristic is further divided into sub-characteristics.

**Example:**

Reliability includes:

- Maturity.
    
- Fault tolerance.
    
- Recoverability.
    

Maintainability includes:

- Analysability.
    
- Changeability.
    
- Stability.
    
- Testability.
    

**Advantages:**

- Provides a standardised quality vocabulary.
    
- Supports systematic quality evaluation.
    
- Helps compare software products.
    

**Limitations:**

- Some characteristics are difficult to quantify.
    
- It is an older standard and has been superseded by the ISO/IEC 25010 product quality model.
    

### 2.6 Comparison of Classical Quality Models

|Model|Main Focus|Important Feature|
|---|---|---|
|McCall|Product operation, revision and transition|11 quality factors|
|Boehm|Hierarchical quality evaluation|High-level goals and sub-characteristics|
|FURPS|Functional and non-functional requirements|Five quality categories|
|ISO 9126|Standardised product quality|Six quality characteristics|

**Exam point:** McCall's model is divided into three categories, Boehm's model uses a hierarchical structure, FURPS contains five categories, and ISO 9126 defines six quality characteristics.

---

## 3. Continuous Integration (CI)

### 3.1 Definition

[[Continuous Integration]] is a software development practice in which developers frequently merge their code changes into a shared repository.

Each integration triggers an automated process that builds the software and runs tests to detect errors early.

CI reduces integration problems and helps maintain a stable codebase.

### 3.2 Objectives of Continuous Integration

1. Detect integration errors early.
    
2. Reduce conflicts between developers.
    
3. Automate software building and testing.
    
4. Improve code quality.
    
5. Provide rapid feedback.
    
6. Maintain a working software version.
    

### 3.3 CI Workflow

The typical CI workflow is:

1. Developer writes or modifies code.
    
2. Developer commits changes to a version control system.
    
3. Code is pushed to a shared repository.
    
4. CI server detects the changes.
    
5. Automated build process starts.
    
6. Automated tests are executed.
    
7. Static analysis and quality checks are performed.
    
8. Results are reported to developers.
    
9. If successful, the changes can be merged or prepared for deployment.
    

### 3.4 CI Architecture

A typical CI system contains:

- **Version Control System:** Stores source code, e.g. Git.
    
- **CI Server:** Coordinates automated workflows.
    
- **Build Tool:** Compiles or packages the application.
    
- **Testing Framework:** Runs automated tests.
    
- **Code Quality Tool:** Analyses code quality.
    
- **Artifact Repository:** Stores generated build outputs.
    
- **Notification System:** Reports success or failure.
    

### 3.5 CI Pipeline

A [[CI Pipeline]] is an automated sequence of stages executed whenever new code changes are submitted.

Example:

```
Developer
    |
    v
Git Repository
    |
    v
CI Trigger
    |
    v
Build Application
    |
    v
Run Unit Tests
    |
    v
Run Integration Tests
    |
    v
Static Code Analysis
    |
    v
Generate Report
    |
    v
Build Status: Pass / Fail
```

### 3.6 Popular CI Tools

|Tool|Description|
|---|---|
|Jenkins|Open-source automation server|
|GitHub Actions|Workflow automation integrated with GitHub|
|GitLab CI/CD|Built-in CI/CD platform|
|CircleCI|Cloud-based CI/CD service|
|Travis CI|CI service for automated builds and tests|
|Azure Pipelines|Microsoft's CI/CD service|

### 3.7 Example: CI Using GitHub Actions

A Python project can automatically run tests whenever code is pushed to GitHub.

Example workflow file:

`.github/workflows/python-tests.yml`

```
name: Python CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          pip install pytest

      - name: Run tests
        run: pytest
```

Whenever a developer pushes changes to the main branch or creates a pull request, GitHub Actions automatically runs the tests.

### 3.8 Benefits of CI

- Early detection of bugs.
    
- Faster development feedback.
    
- Reduced integration problems.
    
- Consistent builds.
    
- Improved collaboration.
    
- Reduced manual testing effort.
    
- Better software stability.
    

### 3.9 Challenges of CI

- Initial configuration can be complex.
    
- Requires automated test coverage.
    
- Build infrastructure may be expensive.
    
- Poorly maintained tests can produce false failures.
    
- Frequent changes can increase pipeline execution costs.
    

### 3.10 Continuous Integration vs Continuous Delivery vs Continuous Deployment

|CI|Continuous Delivery|Continuous Deployment|
|---|---|---|
|Frequently integrates code|Keeps software ready for release|Automatically releases changes|
|Automates builds and tests|Automates release preparation|Automates production deployment|
|Focuses on integration quality|Focuses on release readiness|Focuses on automatic delivery to users|
|Deployment to production is not required|Production release generally requires approval|Successful changes are automatically deployed|

**Remember:** CI checks whether code changes integrate successfully. Continuous Delivery ensures the software is always ready for release. Continuous Deployment automatically releases qualifying changes to production.

---

## 4. Software Automation

### 4.1 Definition

[[Software Automation]] is the use of software tools, scripts, and automated processes to perform repetitive development, testing, deployment, and maintenance activities with minimal human intervention.

Automation improves speed, consistency, accuracy, and productivity.

### 4.2 Objectives

1. Reduce repetitive manual work.
    
2. Minimise human errors.
    
3. Improve testing efficiency.
    
4. Increase software development speed.
    
5. Ensure consistent execution.
    
6. Reduce operational costs.
    

### 4.3 Types of Software Automation

**1. Test Automation**

Automatically executes test cases and compares actual results with expected results.

Examples:

- Selenium.
    
- Playwright.
    
- Cypress.
    
- pytest.
    
- JUnit.
    

**2. Build Automation**

Automatically compiles source code and generates executable files or packages.

Examples:

- Maven.
    
- Gradle.
    
- Make.
    

**3. Deployment Automation**

Automatically deploys software to development, testing, staging, or production environments.

Examples:

- Ansible.
    
- Docker-based deployment.
    
- Kubernetes deployment pipelines.
    

**4. Code Quality Automation**

Automatically checks source code for defects, coding standard violations, and security issues.

Examples:

- SonarQube.
    
- ESLint.
    
- Pylint.
    
- Checkstyle.
    

**5. Infrastructure Automation**

Automatically provisions and manages computing infrastructure.

Examples:

- Terraform.
    
- Ansible.
    
- Kubernetes.
    

### 4.4 Test Automation Process

1. Identify test cases suitable for automation.
    
2. Select an automation tool.
    
3. Design automated test scripts.
    
4. Configure the test environment.
    
5. Execute test scripts.
    
6. Compare actual and expected results.
    
7. Generate test reports.
    
8. Maintain and update test scripts.
    

### 4.5 Example of Automated Testing Using Python

```
def add(a, b):
    return a + b

def test_add():
    assert add(2, 3) == 5
    assert add(-1, 1) == 0
    assert add(0, 0) == 0
```

The test can be executed automatically using:

```
pytest
```

The testing framework executes the test cases and reports whether they pass or fail.

### 4.6 Manual Testing vs Automated Testing

|Manual Testing|Automated Testing|
|---|---|
|Performed by human testers|Performed using tools and scripts|
|Slower for repetitive tasks|Faster for repetitive tasks|
|More prone to human error|More consistent execution|
|Suitable for exploratory testing|Suitable for regression testing|
|Less initial setup|Requires initial investment|
|Difficult to repeat at large scale|Easy to repeat at large scale|

### 4.7 Advantages of Software Automation

- Saves time.
    
- Improves consistency.
    
- Reduces human errors.
    
- Supports continuous testing.
    
- Enables frequent software releases.
    
- Improves test coverage.
    

### 4.8 Limitations of Software Automation

- Initial development cost.
    
- Requires technical expertise.
    
- Automated scripts need maintenance.
    
- Cannot completely replace human judgment.
    
- Poorly designed automation can create unreliable results.
    

**Important:** Automation is most effective for repetitive, predictable, and frequently executed tasks. Exploratory testing and usability evaluation still benefit greatly from human involvement.

---

## 5. AI-Based Quality Analytics

### 5.1 Definition

[[AI Based Quality Analytics]] refers to the application of Artificial Intelligence (AI), Machine Learning (ML), and data analytics techniques to analyse software quality data, identify defects, predict failures, and support quality improvement decisions.

Traditional quality analysis often depends on predefined rules and manual inspection. AI-based analytics can discover patterns in historical software data and predict potential quality problems.

### 5.2 Objectives

1. Predict software defects before release.
    
2. Identify high-risk modules.
    
3. Detect unusual software behaviour.
    
4. Improve test-case prioritisation.
    
5. Analyse software reliability.
    
6. Support automated quality monitoring.
    
7. Reduce maintenance costs.
    

### 5.3 Data Used in AI-Based Quality Analytics

AI systems can analyse:

- Source code metrics.
    
- Historical defect reports.
    
- Test execution results.
    
- Code complexity.
    
- Code change frequency.
    
- Developer activity.
    
- Application logs.
    
- System performance metrics.
    
- Crash reports.
    
- User feedback.
    

### 5.4 Major Applications

**1. Defect Prediction**

Machine learning models analyse historical defect data to predict which software modules are likely to contain defects.

Example:

A module with high code complexity, frequent changes, and a history of bugs may receive a high defect-risk score.

**2. Anomaly Detection**

AI identifies unusual patterns in logs, performance measurements, and system behaviour.

Example:

An application normally processes 100 requests per second. A sudden increase in response time may indicate an anomaly.

**3. Test Case Prioritisation**

AI predicts which test cases should be executed first based on their probability of detecting defects and their relevance to recent code changes.

**4. Predictive Maintenance**

AI analyses historical failures and system behaviour to predict when software components may require maintenance.

**5. Root Cause Analysis**

AI can analyse logs, error messages, and execution traces to help identify the likely cause of software failures.

### 5.5 Machine Learning Techniques Used

|Technique|Application|
|---|---|
|Classification|Predict whether a module is defective|
|Regression|Predict defect counts or failure rates|
|Clustering|Group similar defects or modules|
|Anomaly Detection|Identify unusual behaviour|
|Natural Language Processing (NLP)|Analyse bug reports and user feedback|
|Deep Learning|Analyse complex patterns in large datasets|

### 5.6 AI-Based Defect Prediction Workflow

```
Collect Software Data
        |
        v
Data Preprocessing
        |
        v
Feature Extraction
        |
        v
Train ML Model
        |
        v
Model Evaluation
        |
        v
Predict Defect Risk
        |
        v
Prioritise Testing
        |
        v
Monitor and Improve
```

### 5.7 Example

Suppose a company has three software modules:

|Module|Code Complexity|Previous Defects|
|---|---|---|
|A|20|2|
|B|85|15|
|C|45|5|

An ML model trained on historical data may identify Module B as having the highest defect risk.

The testing team can prioritise Module B for additional code review and testing.

**Note:** The table is illustrative. A reliable prediction requires a sufficiently large and representative dataset, appropriate features, and model validation.

### 5.8 Benefits

- Early defect prediction.
    
- Improved testing efficiency.
    
- Faster identification of anomalies.
    
- Better resource allocation.
    
- Data-driven quality decisions.
    
- Reduced debugging effort.
    

### 5.9 Challenges and Limitations

- Requires sufficient historical data.
    
- Biased data can produce biased predictions.
    
- Model predictions may be inaccurate.
    
- Requires monitoring and retraining.
    
- AI-generated recommendations need human verification.
    
- Sensitive source code and logs raise privacy and security concerns.
    

### 5.10 Traditional Quality Analytics vs AI-Based Quality Analytics

|Traditional Analytics|AI-Based Analytics|
|---|---|
|Often uses predefined rules|Learns patterns from data|
|Depends heavily on manual analysis|Can automate pattern detection|
|Limited predictive capability|Supports predictive analysis|
|Easier to interpret in simple cases|Some models may be difficult to interpret|
|Uses fixed thresholds and reports|Can adapt through model retraining|

---

## 6. Software Reliability Engineering

### 6.1 Definition

[[Software Reliability Engineering (SRE)]] is a systematic engineering discipline concerned with measuring, predicting, and improving the reliability of software systems.

**Software reliability** is the probability that software will operate without failure for a specified period under specified conditions.

Reliability is concerned with failure-free operation, not merely whether software has been tested.

### 6.2 Objectives of Software Reliability Engineering

1. Reduce software failures.
    
2. Measure software reliability quantitatively.
    
3. Predict future failure behaviour.
    
4. Improve system availability.
    
5. Identify reliability problems.
    
6. Support reliability-based design decisions.
    
7. Improve customer confidence.
    

### 6.3 Fault, Error and Failure

These three terms are related but have different meanings.

|Term|Meaning|Example|
|---|---|---|
|Fault|Defect in software code or design|Incorrect calculation in a function|
|Error|Incorrect internal system state caused by a fault|Wrong value stored in memory|
|Failure|Observable deviation from expected behaviour|Application displays an incorrect bill|

**Relationship:**

```
Fault
  |
  v
Error
  |
  v
Failure
```

A fault may remain dormant until particular conditions activate it. Therefore, not every fault immediately produces a failure.

### 6.4 Reliability vs Availability

**Reliability:** Probability that software operates without failure for a specified time.

**Availability:** Probability that the system is operational and accessible at a particular time.

|Reliability|Availability|
|---|---|
|Focuses on failure-free operation|Focuses on operational readiness|
|Related to time between failures|Related to uptime and downtime|
|Can be measured using MTTF and failure probability|Often measured using MTTF and MTTR|
|Important for systems requiring continuous correct operation|Important for services that must remain accessible|

A system can have relatively frequent failures but high availability if it recovers quickly.

---

## 6.1 Reliability Metrics

Reliability metrics are quantitative measurements used to evaluate software reliability.

### A. Mean Time to Failure (MTTF)

[[Mean Time To Failure]] is the average operating time before a system experiences a failure.

[  
MTTF = \frac{\text{Total Operating Time}}{\text{Number of Failures}}  
]

Example:

A system operates for 1,000 hours and experiences 5 failures.

[  
MTTF = \frac{1000}{5}  
]

[  
\boxed{MTTF = 200\text{ hours}}  
]

This means the average operating time before failure is 200 hours.

### B. Mean Time to Repair (MTTR)

[[Mean Time To Repair]] is the average time required to repair a failed system and restore it to operation.

[  
MTTR = \frac{\text{Total Repair Time}}{\text{Number of Repairs}}  
]

Example:

If 5 failures require a total of 20 hours to repair:

[  
MTTR = \frac{20}{5}  
]

[  
\boxed{MTTR = 4\text{ hours}}  
]

### C. Mean Time Between Failures (MTBF)

[[Mean Time Between Failures]] is the average time between consecutive system failures for a repairable system.

Under the common steady-state approximation:

[  
MTBF = MTTF + MTTR  
]

Example:

If MTTF = 200 hours and MTTR = 4 hours:

[  
MTBF = 200 + 4 = 204\text{ hours}  
]

**Important distinction:**

- MTTF measures operating time before failure.
    
- MTTR measures repair time.
    
- MTBF includes operating and repair time under the usual repairable-system convention.
    

### D. Failure Rate

Failure rate represents the number of failures per unit of operating time.

[  
\lambda = \frac{\text{Number of Failures}}{\text{Total Operating Time}}  
]

For a constant failure rate:

[  
\lambda \approx \frac{1}{MTTF}  
]

Example:

If MTTF = 200 hours:

[  
\lambda = \frac{1}{200} = 0.005  
]

Failure rate = 0.005 failures per operating hour.

### E. Reliability Function

Reliability function (R(t)) represents the probability that software operates without failure for a time interval (t).

For a constant failure rate and an exponential failure-time model:

[  
R(t)=e^{-\lambda t}  
]

Where:

- (R(t)) = Reliability at time (t).
    
- (\lambda) = Constant failure rate.
    
- (t) = Operating time.
    
- (e) = Mathematical constant.
    

Example:

If failure rate is 0.005 per hour and operating time is 100 hours:

[  
R(100)=e^{-0.005 \times 100}  
]

[  
R(100)=e^{-0.5}  
]

[  
\boxed{R(100)\approx 0.6065}  
]

The probability of failure-free operation for 100 hours is approximately 60.65% under this model.

### F. Availability

Availability measures the proportion of time a system is operational.

[  
Availability = \frac{MTTF}{MTTF+MTTR}  
]

Example:

MTTF = 200 hours and MTTR = 4 hours.

[  
Availability = \frac{200}{200+4}  
]

[  
=0.9804  
]

[  
\boxed{Availability \approx 98.04%}  
]

### G. Failure Density

Failure density measures the number of failures relative to software size.

[  
Failure\ Density =  
\frac{\text{Number of Defects}}{\text{Software Size}}  
]

Software size may be measured in:

- KLOC (thousand lines of code).
    
- Function Points.
    
- Modules or components, where appropriate.
    

Example:

A software system has 20 defects in 10 KLOC.

[  
Failure\ Density = \frac{20}{10}  
]

[  
\boxed{2\text{ defects per KLOC}}  
]

**Note:** Defect density is a product-quality metric; it is not identical to a time-based failure rate.

---

## 6.2 Reliability Growth Modelling

### 6.2.1 Definition

[[Reliability Growth Modelling]] is the process of mathematically describing and predicting how software reliability improves as defects are discovered and corrected during testing and development.

As faults are identified and removed, the expected number of failures generally decreases.

### 6.2.2 Objectives

- Predict future software failures.
    
- Estimate remaining defects.
    
- Evaluate testing effectiveness.
    
- Determine release readiness.
    
- Estimate reliability improvement.
    
- Support project planning.
    

### 6.2.3 Reliability Growth Process

```
Initial Software
       |
       v
Testing Begins
       |
       v
Failures Detected
       |
       v
Fault Identification
       |
       v
Fault Correction
       |
       v
Retesting
       |
       v
Reduced Failure Intensity
       |
       v
Improved Reliability
```

### 6.2.4 Common Reliability Growth Models

**1. Jelinski-Moranda Model**

The [[Jelinski Moranda Model]] assumes that software contains a fixed initial number of faults and that each detected fault is removed perfectly.

Main assumptions:

- Initial number of faults is fixed.
    
- Faults are independent.
    
- Each fault has an equal probability of causing failure.
    
- Fault removal is perfect.
    
- Failure intensity decreases as faults are removed.
    

The failure intensity after (i) faults have been removed is:

[  
\lambda_i = \phi(N-i)  
]

Where:

- (N) = Initial number of faults.
    
- (i) = Number of faults removed.
    
- (\phi) = Proportionality constant.
    

**Interpretation:** As the number of remaining faults decreases, failure intensity decreases.

**2. Goel-Okumoto Model**

The [[Goel Okumoto Model]] is a non-homogeneous Poisson process (NHPP) model used to describe the cumulative number of software failures detected over time.

The expected cumulative number of failures is:

[  
m(t)=a(1-e^{-bt})  
]

Where:

- (m(t)) = Expected cumulative failures by time (t).
    
- (a) = Expected total number of detectable failures.
    
- (b) = Failure detection rate.
    
- (t) = Testing time.
    

Failure intensity is:

[  
\lambda(t)=ab e^{-bt}  
]

**Interpretation:** Cumulative detected failures increase over time but gradually approach a limit, while failure intensity decreases.

**3. Musa-Okumoto Logarithmic Model**

The [[Musa Okumoto Model]] describes reliability growth using a logarithmic relationship.

Its mean value function is:

[  
m(t)=\frac{1}{\theta}\ln(1+\lambda_0\theta t)  
]

Where:

- (m(t)) = Expected cumulative failures.
    
- (\theta) = Decay parameter.
    
- (\lambda_0) = Initial failure intensity.
    
- (t) = Execution time.
    

**Interpretation:** Failure intensity decreases as testing progresses, with the model allowing a logarithmic pattern of cumulative failures.

### 6.2.5 Comparison of Reliability Growth Models

|Model|Main Assumption or Behaviour|Main Use|
|---|---|---|
|Jelinski-Moranda|Fixed initial fault population; perfect fault removal|Models decreasing failure intensity as faults are removed|
|Goel-Okumoto|Cumulative failures follow an exponential approach to a limit|Predicts cumulative failures and failure intensity|
|Musa-Okumoto|Cumulative failures follow a logarithmic relationship|Models reliability growth with declining failure intensity|

### 6.2.6 Example of Reliability Growth

Consider the following hypothetical testing data:

|Testing Period|Failures Detected|
|---|---|
|Week 1|20|
|Week 2|14|
|Week 3|9|
|Week 4|5|
|Week 5|2|

The decreasing number of failures suggests that the software is improving during testing.

However, the data alone does not prove that the system is ready for release. Testing coverage, severity of remaining defects, operational conditions, and reliability requirements must also be considered.

---

## 6.3 Advanced Reliability Measurement

Advanced reliability measurement uses more detailed statistical and operational metrics to evaluate complex software systems.

### A. Probability of Failure on Demand (POFOD)

[[Probability of Failure on Demand]] measures the probability that a system fails when a service or operation is requested.

[  
POFOD =  
\frac{\text{Failed Service Requests}}{\text{Total Service Requests}}  
]

Example:

If 10 out of 10,000 requests fail:

[  
POFOD=\frac{10}{10000}  
]

[  
\boxed{POFOD=0.001}  
]

### B. Rate of Occurrence of Failures (ROCOF)

[[Rate of Occurrence of Failures]] measures how frequently failures occur during a specified period.

[  
ROCOF =  
\frac{\text{Number of Failures}}{\text{Operating Time}}  
]

Example:

If a server experiences 6 failures in 1,200 hours:

[  
ROCOF=\frac{6}{1200}  
]

[  
\boxed{ROCOF=0.005\text{ failures/hour}}  
]

### C. Availability Measurement

Availability is particularly important for online applications, cloud platforms, and banking systems.

[  
Availability =  
\frac{\text{Uptime}}{\text{Total Time}}  
\times 100  
]

Example:

If a service operates for 720 hours and is unavailable for 3.6 hours:

[  
Availability =  
\frac{720-3.6}{720}\times100  
]

[  
\boxed{Availability=99.5%}  
]

### D. Service Level Objectives (SLOs)

[[Service Level Objective]] defines a measurable reliability target for a service.

Example:

A web application may have an SLO of 99.9% availability over a monthly measurement period.

An SLO helps teams determine whether the service is meeting its expected reliability level.

### E. Error Budget

[[Error Budget]] represents the permitted amount of unreliability within an SLO measurement period.

[  
Error\ Budget = 1 - SLO  
]

For an availability SLO of 99.9%:

[  
Error\ Budget = 1-0.999  
]

[  
=0.001=0.1%  
]

For a 30-day period:

[  
30\times24\times60=43200\text{ minutes}  
]

[  
43200\times0.001=43.2\text{ minutes}  
]

The service can experience approximately 43.2 minutes of unavailability within that period while still meeting the 99.9% availability target.

### F. Reliability Testing

Reliability testing evaluates whether software can operate consistently over an extended period under specified conditions.

Types include:

- **Stress Testing:** Tests behaviour beyond normal operating limits.
    
- **Soak Testing:** Runs software continuously for an extended duration.
    
- **Load Testing:** Evaluates performance under expected workloads.
    
- **Recovery Testing:** Checks the ability to recover after failures.
    
- **Fault Injection:** Deliberately introduces faults to evaluate system resilience.
    

### 6.4 Reliability Metrics Summary

|Metric|Formula / Meaning|
|---|---|
|MTTF|Total operating time / Number of failures|
|MTTR|Total repair time / Number of repairs|
|MTBF|MTTF + MTTR|
|Failure Rate|Number of failures / Operating time|
|Reliability|(R(t)=e^{-\lambda t}), under constant failure rate|
|Availability|MTTF / (MTTF + MTTR)|
|Failure Density|Defects / Software size|
|POFOD|Failed requests / Total requests|
|ROCOF|Failures / Operating time|

**Important:** These metrics measure different aspects of reliability. Select the metric according to the system and operational requirements.

---

## 7. Software Quality Standards and Frameworks

### 7.1 Definition

[[Software Quality Standards]] are documented principles, guidelines, and requirements that organisations follow to ensure consistent software development and quality management.

A quality framework provides a structured approach for improving processes, managing defects, measuring quality, and achieving organisational maturity.

### 7.2 Importance of Software Quality Standards

1. Establish consistent development processes.
    
2. Improve software product quality.
    
3. Reduce defects and rework.
    
4. Improve customer confidence.
    
5. Support process improvement.
    
6. Provide measurable quality objectives.
    
7. Improve organisational efficiency.
    

---

## 7.1 ISO 9000

### 7.1.1 Definition

[[ISO 9000]] is a family of international standards related to Quality Management Systems (QMS).

It provides principles and terminology for establishing and maintaining an effective quality management system.

ISO 9000 is not exclusively a software engineering standard. Its principles can be applied to software development organisations.

### 7.1.2 Objectives

- Improve product and service quality.
    
- Ensure customer satisfaction.
    
- Establish consistent organisational processes.
    
- Improve documentation and accountability.
    
- Encourage continuous improvement.
    

### 7.1.3 ISO 9000 Family

|Standard|Purpose|
|---|---|
|ISO 9000|Fundamentals and vocabulary of quality management|
|ISO 9001|Requirements for a Quality Management System|
|ISO 9004|Guidance for sustained organisational success|
|ISO 19011|Guidelines for auditing management systems|

**Important:** ISO 9001 is the standard in this family that specifies certifiable QMS requirements.

### 7.1.4 Quality Management Principles

The ISO quality management approach is based on seven principles:

1. **Customer Focus:** Understand and satisfy customer requirements.
    
2. **Leadership:** Establish a clear organisational direction.
    
3. **Engagement of People:** Involve employees in quality improvement.
    
4. **Process Approach:** Manage activities as interconnected processes.
    
5. **Improvement:** Continuously improve organisational performance.
    
6. **Evidence-Based Decision Making:** Use data and evidence for decisions.
    
7. **Relationship Management:** Maintain effective relationships with stakeholders and suppliers.
    

### 7.1.5 ISO 9001 in Software Development

An organisation developing software can apply ISO 9001 by:

- Defining software development procedures.
    
- Maintaining requirement documentation.
    
- Establishing testing and review processes.
    
- Managing changes systematically.
    
- Recording defects and corrective actions.
    
- Monitoring customer satisfaction.
    
- Conducting internal quality audits.
    
- Improving processes continuously.
    

### 7.1.6 Benefits

- Improved process consistency.
    
- Better documentation.
    
- Greater customer confidence.
    
- Clear responsibilities.
    
- Reduced process-related errors.
    
- Improved organisational discipline.
    

### 7.1.7 Limitations

- Certification and maintenance require effort.
    
- Documentation can become excessive if poorly managed.
    
- Certification does not guarantee defect-free software.
    
- Organisations must maintain the QMS continuously.
    

---

## 7.2 Software Engineering Institute (SEI)

### 7.2.1 Definition

The [[Software Engineering Institute (SEI)]] is a research and development organisation established at Carnegie Mellon University in the United States.

It has contributed significantly to software engineering practices, process improvement, cybersecurity, and software capability assessment.

### 7.2.2 Objectives

- Improve software engineering processes.
    
- Develop software process assessment methods.
    
- Improve organisational capability.
    
- Support software quality improvement.
    
- Promote secure and dependable software systems.
    

### 7.2.3 Major Contributions

Important contributions associated with SEI include:

1. [[Capability Maturity Model]] (CMM).
    
2. [[Capability Maturity Model Integration]] (CMMI).
    
3. Software process improvement.
    
4. Software capability assessment.
    
5. Risk and security engineering research.
    

**Important:** SEI is the institution associated with major process-improvement research; CMM is a process maturity model, not another name for SEI.

### 7.2.4 Role of SEI in Software Quality

SEI helps organisations assess their software development processes and identify areas that need improvement.

For example, an organisation may use a maturity framework to move from informal development practices to defined, measured, and continuously improved processes.

---

## 7.3 Capability Maturity Model (CMM)

### 7.3.1 Definition

[[Capability Maturity Model (CMM)]] is a framework developed to assess and improve the maturity of an organisation's software development processes.

It describes five maturity levels, ranging from an unpredictable and informal process to a continuously improving process.

### 7.3.2 Objectives

1. Evaluate software process maturity.
    
2. Improve development discipline.
    
3. Reduce project risks.
    
4. Improve product quality.
    
5. Establish repeatable processes.
    
6. Support continuous improvement.
    

### 7.3.3 Five Maturity Levels of CMM

<mark>Level 1 — Initial</mark>

Characteristics:

- Processes are informal and unpredictable.
    
- Success depends heavily on individual effort.
    
- Project planning and control are weak.
    
- Cost and schedule overruns are common.
    

Example: A small software team develops an application without documented processes or consistent testing procedures.

<mark>Level 2 — Repeatable</mark>

Characteristics:

- Basic project management practices are established.
    
- Requirements and project activities are tracked.
    
- Previous successful practices can be repeated.
    
- Basic project controls exist.
    

Example: The organisation uses documented project plans, requirement tracking, and version control.

<mark>Level 3 — Defined</mark>

Characteristics:

- Processes are documented and standardised.
    
- Organisation-wide procedures are established.
    
- Employees receive process training.
    
- Development activities follow defined standards.
    

Example: Every project follows an organisation-wide software development lifecycle.

<mark>Level 4 — Managed</mark>

Characteristics:

- Processes are measured quantitatively.
    
- Statistical techniques are used to monitor performance.
    
- Quality and productivity metrics are tracked.
    
- Process performance becomes predictable.
    

Example: The organisation measures defect density, failure rates, and project delivery performance.

<mark>Level 5 — Optimising</mark>

Characteristics:

- Continuous process improvement.
    
- Defect prevention.
    
- Process innovation.
    
- Adoption of new technologies.
    
- Feedback-driven optimisation.
    

Example: The organisation uses predictive analytics and automation to prevent recurring defects.

### 7.3.4 CMM Levels Summary

|Level|Name|Main Focus|
|---|---|---|
|1|Initial|Unpredictable processes|
|2|Repeatable|Basic project management|
|3|Defined|Standardised processes|
|4|Managed|Quantitative measurement|
|5|Optimising|Continuous improvement|

**Memory technique:**

Initial → Repeatable → Defined → Managed → Optimising

Think: **I R D M O**

### 7.3.5 Advantages of CMM

- Provides a structured improvement path.
    
- Improves project management.
    
- Encourages standardisation.
    
- Improves quality and predictability.
    
- Helps organisations identify process weaknesses.
    
- Supports continuous improvement.
    

### 7.3.6 Limitations of CMM

- Implementation can be expensive.
    
- Requires organisational commitment.
    
- Documentation may become excessive.
    
- Process maturity does not automatically guarantee product quality.
    
- Improvement may be slow in organisations with limited resources.
    

### 7.3.7 CMM vs ISO 9001

|CMM|ISO 9001|
|---|---|
|Focuses on software process maturity and improvement|Focuses on Quality Management System requirements|
|Has five maturity levels in the original staged model|Does not use the same five-level maturity structure|
|Provides a staged process improvement path|Provides requirements for a QMS|
|Associated with software process improvement|Applicable across industries|
|Evaluates process maturity|Supports QMS conformity and certification|

**Important distinction:** CMM and ISO 9001 are not interchangeable. An organisation may use both to improve its software processes and quality management system.

---

## 8. Integrated View of Modern Software Quality Engineering

Modern software quality engineering combines quality planning, automated development practices, AI-based analytics, reliability measurement, and established standards.

|Area|Main Purpose|Example|
|---|---|---|
|Software Quality Engineering|Overall quality improvement|Quality planning and reviews|
|Classical Quality Models|Define quality attributes|McCall, Boehm, FURPS|
|Continuous Integration|Detect integration issues early|GitHub Actions|
|Software Automation|Reduce repetitive manual work|Automated testing|
|AI-Based Quality Analytics|Predict and analyse quality issues|Defect prediction|
|Reliability Engineering|Measure and improve reliability|MTTF, MTTR|
|Quality Standards|Standardise organisational practices|ISO 9001, CMM|

### 8.1 How These Concepts Work Together

Consider a company developing an online banking application.

1. **Quality Model:** The company defines reliability, security, usability, and efficiency requirements.
    
2. **Quality Assurance:** Developers follow coding standards and review procedures.
    
3. **Continuous Integration:** Every code change triggers an automated build and test pipeline.
    
4. **Software Automation:** Regression tests and deployment checks run automatically.
    
5. **AI Analytics:** Historical defect data is analysed to identify high-risk modules.
    
6. **Reliability Engineering:** MTTF, MTTR, failure rate, and availability are monitored.
    
7. **Quality Standards:** ISO 9001 principles and process maturity practices guide organisational improvement.
    

Together, these practices improve the consistency, reliability, and maintainability of the software.

---

# 9. Important Formula Sheet

|Concept|Formula|
|---|---|
|MTTF|Total Operating Time / Number of Failures|
|MTTR|Total Repair Time / Number of Repairs|
|MTBF|MTTF + MTTR|
|Failure Rate|Number of Failures / Operating Time|
|Reliability|(R(t)=e^{-\lambda t})|
|Availability|(MTTF/(MTTF+MTTR))|
|Failure Density|Defects / Software Size|
|POFOD|Failed Requests / Total Requests|
|ROCOF|Failures / Operating Time|
|Goel-Okumoto Model|(m(t)=a(1-e^{-bt}))|
|Goel-Okumoto Failure Intensity|(\lambda(t)=ab e^{-bt})|
|Musa-Okumoto Model|(m(t)=\frac{1}{\theta}\ln(1+\lambda_0\theta t))|
|Jelinski-Moranda Failure Intensity|(\lambda_i=\phi(N-i))|
|Error Budget|(1-SLO)|

---

# 10. Important Differences for Examinations

### 10.1 Quality Assurance vs Quality Control

|QA|QC|
|---|---|
|Process-oriented|Product-oriented|
|Defect prevention|Defect detection|
|Proactive|Reactive|

### 10.2 Verification vs Validation

|Verification|Validation|
|---|---|
|Are we building the product right?|Are we building the right product?|
|Checks specifications|Checks user requirements|
|Reviews and inspections|Execution and testing|

### 10.3 CI vs Automation

|Continuous Integration|Software Automation|
|---|---|
|A development practice|A broader use of automated tools|
|Frequently integrates code|Automates repetitive tasks|
|Triggers builds and tests|Includes testing, builds, deployment and infrastructure|
|Automation is commonly used to implement CI|Can be used independently of CI|

### 10.4 Reliability vs Availability

|Reliability|Availability|
|---|---|
|Failure-free operation over time|Operational readiness|
|Uses MTTF and failure rate|Uses MTTF and MTTR|
|Focuses on avoiding failures|Focuses on minimising downtime|

### 10.5 CMM vs CMMI

|CMM|CMMI|
|---|---|
|Original Capability Maturity Model|Capability Maturity Model Integration|
|Developed for software process improvement|Integrates and extends process improvement approaches|
|Original model has five maturity levels|Modern CMMI includes maturity and capability approaches|
|Earlier framework|Evolved framework|

---

# 11. Important Terminology

|Term|Definition|
|---|---|
|Software Quality|Degree to which software meets requirements|
|SQA|Planned activities that provide confidence in software quality|
|Quality Model|Framework for classifying software quality attributes|
|CI|Frequent code integration with automated validation|
|CI Pipeline|Automated sequence of build and testing stages|
|Test Automation|Execution of test cases using tools and scripts|
|Defect Prediction|Predicting likely software defects|
|Reliability|Probability of failure-free operation over a specified period|
|MTTF|Mean operating time before failure|
|MTTR|Mean time required to repair a failure|
|MTBF|Average time between failures|
|Failure Rate|Failures per unit of operating time|
|Reliability Growth|Improvement in reliability as faults are detected and corrected|
|POFOD|Probability of failure when a service is requested|
|ROCOF|Rate at which failures occur|
|ISO 9001|Standard specifying QMS requirements|
|SEI|Software Engineering Institute|
|CMM|Framework for assessing software process maturity|
|SLO|Measurable reliability target|
|Error Budget|Permitted unreliability under an SLO|

---

# 12. Important Examination Questions

## 2-Mark Questions

1. Define Software Quality Engineering.
    
2. What is Software Quality Assurance?
    
3. Differentiate between verification and validation.
    
4. Name the three categories of McCall's Quality Model.
    
5. What does FURPS stand for?
    
6. Define Continuous Integration.
    
7. What is a CI pipeline?
    
8. Define software automation.
    
9. What is AI-based defect prediction?
    
10. Define software reliability.
    
11. What is MTTF?
    
12. What is MTTR?
    
13. Define MTBF.
    
14. What is reliability growth modelling?
    
15. What is POFOD?
    
16. Expand SEI and CMM.
    
17. Name the five maturity levels of CMM.
    
18. What is ISO 9001?
    

## 5-Mark Questions

1. Explain the objectives and activities of Software Quality Assurance.
    
2. Explain McCall's Software Quality Model.
    
3. Describe Boehm's Software Quality Model.
    
4. Explain the FURPS Quality Model with examples.
    
5. Explain the Continuous Integration process and its benefits.
    
6. Describe the major types of software automation.
    
7. Explain AI-based quality analytics and its applications.
    
8. Differentiate between reliability and availability.
    
9. Explain MTTF, MTTR, MTBF, and failure rate.
    
10. Explain the Goel-Okumoto reliability growth model.
    
11. Discuss advanced reliability measurements such as POFOD and ROCOF.
    
12. Explain the importance of ISO 9000 in software quality management.
    
13. Describe the role of SEI in software process improvement.
    
14. Explain the five maturity levels of CMM.
    

## 10-Mark Questions

1. Explain Software Quality Engineering, its objectives, activities, and major quality attributes.
    
2. Discuss classical software quality models: McCall, Boehm, FURPS, and ISO/IEC 9126. Compare their characteristics.
    
3. Explain Continuous Integration in detail with its workflow, architecture, tools, advantages, and limitations.
    
4. Discuss software automation, its types, process, advantages, and limitations.
    
5. Explain AI-based quality analytics, including defect prediction, anomaly detection, test prioritisation, and predictive maintenance.
    
6. Explain Software Reliability Engineering and discuss its major reliability metrics with suitable numerical examples.
    
7. Discuss reliability growth modelling and explain the Jelinski-Moranda, Goel-Okumoto, and Musa-Okumoto models.
    
8. Explain advanced reliability measurement techniques, including POFOD, ROCOF, availability, SLOs, and error budgets.
    
9. Explain ISO 9000, the role of SEI, and the Capability Maturity Model in software quality management.
    
10. Explain how CI, automation, AI-based analytics, reliability engineering, and quality standards contribute to modern software quality engineering.
    

---

# 13. Revision Checklist

- Understand Software Quality Engineering and SQA.
    
- Learn QA vs QC and verification vs validation.
    
- Memorise the four classical quality models.
    
- Learn McCall's three categories and eleven factors.
    
- Understand the FURPS categories.
    
- Understand the CI workflow and pipeline.
    
- Know the difference between CI, Continuous Delivery, and Continuous Deployment.
    
- Learn the types of software automation.
    
- Understand AI-based defect prediction and anomaly detection.
    
- Memorise MTTF, MTTR, MTBF, failure rate, and availability formulas.
    
- Practise reliability and availability numericals.
    
- Understand Jelinski-Moranda, Goel-Okumoto, and Musa-Okumoto models.
    
- Learn POFOD, ROCOF, SLO, and error budget.
    
- Understand ISO 9000 and ISO 9001.
    
- Learn the role of SEI.
    
- Memorise all five CMM maturity levels.
    
- Practise the major comparison questions.
    

# 14. Recommended Study Priority

|Priority|Topics|Reason|
|---|---|---|
|Very High|Reliability metrics and numericals|Formulas and numerical questions|
|Very High|Classical Software Quality Models|Major theory and comparison topic|
|Very High|CMM five maturity levels|Frequently suitable for long answers|
|High|Continuous Integration|Workflow and practical explanation|
|High|AI-Based Quality Analytics|Important modern quality topic|
|High|ISO 9000 and SEI|Standards and framework questions|
|Medium|Software Automation|Types, advantages and limitations|
|Medium|Reliability Growth Models|Model explanations and equations|
|Medium|Advanced Reliability Measurement|POFOD, ROCOF, SLO and error budget|

**Final preparation advice:** Prioritise the four classical quality models, CI workflow, reliability formulas and numericals, the three reliability growth models, and CMM's five levels. These topics provide a strong foundation for both conceptual and application-based questions.