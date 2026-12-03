---

subject: Software Engineering  
unit: 3  
title: Object-Oriented Design, Coding and Testing  
contact_hours: 8  
tags:

- software-engineering
    
- object-oriented-design
    
- UML
    
- GUI
    
- coding-standards
    
- software-testing
    
- unit-testing
    
- TDD
    
- unit-3
    

---

# Unit III — Object-Oriented Design, Coding and Testing

# PART A — OBJECT-ORIENTED DESIGN

## 1. Introduction to Object-Oriented Design

### 1.1 Definition of Object-Oriented Design

[[Object-Oriented Design (OOD)]] is a software design approach in which a software system is organized around objects that contain data (attributes) and functions (methods) that operate on that data.

It focuses on identifying objects, defining their responsibilities and establishing relationships between them to create a modular and maintainable software system.

### 1.2 Objectives of Object-Oriented Design

1. **Modularity:** Divide software into independent objects and classes.
    
2. **Reusability:** Reuse existing classes and components.
    
3. **Maintainability:** Make software easier to modify and update.
    
4. **Extensibility:** Allow new functionality to be added easily.
    
5. **Encapsulation:** Protect internal data from unauthorized access.
    
6. **Scalability:** Support the growth of software systems.
    
7. **Flexibility:** Make software adaptable to changing requirements.
    

### 1.3 Basic Concepts of Object-Oriented Design

#### A. Class

[[Class]] is a blueprint or template that defines the attributes and methods common to a group of objects.

Example:

A Student class may contain:

- Attributes: Student_ID, Name, Department.
    
- Methods: Register(), Login(), View_Result().
    

#### B. Object

[[Object]] is an instance of a class that contains actual data and can perform operations defined by the class.

Example:

```
class Student:
    def __init__(self, name):
        self.name = name

    def display(self):
        print(self.name)

student1 = Student("Rahul")
student1.display()
```

Here, `Student` is the class and `student1` is an object.

#### C. Encapsulation

[[Encapsulation]] is the process of combining data and the methods that operate on that data into a single unit while controlling access to internal details.

**Advantages:**

- Data protection.
    
- Improved security.
    
- Better modularity.
    
- Easier maintenance.
    

#### D. Abstraction

[[Abstraction]] is the process of hiding unnecessary implementation details and exposing only essential features to the user.

Example: A user can withdraw money from an ATM without knowing the internal banking transaction process.

#### E. Inheritance

[[Inheritance]] allows a class to acquire the properties and methods of another class.

Example:

- Parent class: Person.
    
- Child class: Student.
    

The Student class can inherit common properties such as name and age from Person.

#### F. Polymorphism

[[Polymorphism]] allows the same interface or method name to exhibit different behaviours depending on the object or context.

Example: A `draw()` method can behave differently for Circle, Rectangle and Triangle objects.

### 1.4 Advantages of Object-Oriented Design

- Encourages code reuse.
    
- Improves modularity.
    
- Reduces code duplication.
    
- Simplifies debugging.
    
- Improves maintainability.
    
- Supports large-scale application development.
    

### 1.5 Disadvantages

- Requires careful design and planning.
    
- Can introduce additional complexity.
    
- May consume more memory due to object management.
    
- Can be excessive for very small programs.
    
- Requires understanding of object-oriented concepts.
    

---

## 2. User Interface Design

### 2.1 Definition

[[User Interface (UI) Design]] is the process of designing the visual and interactive elements through which users communicate with a software system.

It determines how users interact with software through screens, menus, buttons, forms, icons and other controls.

### 2.2 Objectives of UI Design

1. **Usability:** Make the application easy to use.
    
2. **Consistency:** Maintain uniform layouts and interactions.
    
3. **Accessibility:** Make the interface usable by people with different abilities.
    
4. **Efficiency:** Minimize the effort required to complete tasks.
    
5. **Feedback:** Inform users about the results of their actions.
    
6. **Error Prevention:** Reduce the possibility of incorrect user actions.
    
7. **Simplicity:** Avoid unnecessary visual complexity.
    

### 2.3 Principles of Good UI Design

#### A. Simplicity

The interface should contain only necessary elements and avoid unnecessary complexity.

#### B. Consistency

Similar elements should behave and appear consistently throughout the application.

#### C. Visibility

Important functions and system status should be easily visible.

#### D. Feedback

The system should provide immediate feedback after user actions.

Example: Displaying "Payment Successful" after a transaction.

#### E. Error Prevention

The interface should prevent common user mistakes through validation and confirmation.

#### F. User Control

Users should be able to cancel operations, undo actions and navigate freely.

#### G. Accessibility

The interface should support users with different physical and cognitive abilities.

### 2.4 User Interface Design Process

1. User Analysis – Understand the target users.
    
2. Requirement Analysis – Identify interface requirements.
    
3. Interface Design – Create layouts and interaction structures.
    
4. Prototyping – Develop preliminary interface models.
    
5. Evaluation – Collect user feedback.
    
6. Implementation – Develop the actual interface.
    
7. Testing – Verify usability and functionality.
    

### 2.5 Types of User Interfaces

**1. Command-Line Interface (CLI)**

[[Command-Line Interface (CLI)]] allows users to interact with software by entering text commands.

Example: Linux Terminal.

Advantages:

- Efficient for experienced users.
    
- Requires fewer system resources.
    
- Supports automation through scripts.
    

Disadvantages:

- Requires command knowledge.
    
- Less intuitive for beginners.
    

**2. Graphical User Interface (GUI)**

[[Graphical User Interface (GUI)]] allows users to interact with software through graphical elements such as windows, icons, buttons and menus.

Example: Windows desktop, KDE Plasma.

Advantages:

- User-friendly.
    
- Easy to learn.
    
- Provides visual feedback.
    
- Suitable for general users.
    

Disadvantages:

- Requires more system resources.
    
- Can be more complex to develop.
    
- May be less efficient for repetitive advanced operations.
    

**3. Menu-Driven Interface**

[[Menu-Driven Interface]] allows users to select operations from predefined menus.

Example: ATM interface.

**4. Form-Based Interface**

[[Form-Based Interface]] allows users to enter information through fields, checkboxes, dropdowns and other form controls.

Example: Student registration form.

**5. Touch-Based Interface**

[[Touch-Based Interface]] allows users to interact with software through gestures such as tapping, swiping and pinching.

Example: Smartphone applications.

---

## 3. GUI Design Primitives

### 3.1 Definition

[[GUI Design Primitives]] are the basic visual and interactive building blocks used to construct a Graphical User Interface.

They allow users to interact with software through graphical controls instead of text commands.

### 3.2 Common GUI Design Primitives

#### A. Windows

[[Window]] is a rectangular screen area that displays an application, document or interface.

Functions:

- Display application content.
    
- Allow multiple applications to run.
    
- Support resizing and movement.
    
- Provide a workspace for interaction.
    

#### B. Icons

[[Icon]] is a small graphical symbol representing an application, file, command or action.

Example: Folder icon, settings icon and recycle bin icon.

#### C. Menus

[[Menu]] is a list of available commands or options presented to users.

Types:

- Menu Bar.
    
- Drop-Down Menu.
    
- Context Menu.
    
- Pop-Up Menu.
    

#### D. Buttons

[[Button]] is an interactive GUI control that performs a specific action when selected.

Example: Submit, Save, Cancel and Login.

#### E. Text Boxes

[[Text Box]] is an input control that allows users to enter or edit text.

#### F. Checkboxes

[[Checkbox]] allows users to select or deselect one or more independent options.

Example: Selecting multiple interests in a registration form.

#### G. Radio Buttons

[[Radio Button]] allows users to select only one option from a group of mutually exclusive choices.

#### H. Dropdown Lists

[[Dropdown List]] displays a list of options from which the user can select an item.

#### I. Scrollbars

[[Scrollbar]] allows users to move through content that exceeds the visible area.

#### J. Dialog Boxes

[[Dialog Box]] is a small window that displays information or requests input from the user.

Types:

- Modal Dialog Box.
    
- Modeless Dialog Box.
    

#### K. Toolbars

[[Toolbar]] contains commonly used commands represented through icons or buttons.

### 3.3 WIMP Interface

[[WIMP Interface]] stands for:

- Windows.
    
- Icons.
    
- Menus.
    
- Pointer.
    

It is a common graphical interaction model in desktop operating systems.

**Advantages:**

- Easy to learn.
    
- Provides visual interaction.
    
- Supports multitasking.
    
- Reduces the need to memorize commands.
    

---

## 4. Window Management System

### 4.1 Definition

[[Window Management System]] is a software component responsible for controlling and managing application windows displayed on a graphical desktop.

It determines how windows are created, positioned, resized, moved, minimized, maximized and closed.

### 4.2 Functions of Window Management System

1. Window Creation – Creates new application windows.
    
2. Window Positioning – Controls the location of windows.
    
3. Window Resizing – Allows users to change window dimensions.
    
4. Window Stacking – Determines which window appears in front.
    
5. Window Focus – Determines which window receives keyboard input.
    
6. Window Minimization – Hides a window while keeping the application running.
    
7. Window Maximization – Expands a window to occupy available screen space.
    
8. Window Closing – Closes a window.
    
9. Event Handling – Manages window-related input events.
    

### 4.3 Types of Window Management

#### A. Tiling Window Manager

[[Tiling Window Manager]] automatically arranges windows into non-overlapping sections of the screen.

Characteristics:

- Windows are arranged systematically.
    
- Minimal overlapping.
    
- Useful for keyboard-driven workflows.
    
- Efficient screen utilization.
    

Examples: i3, Sway.

#### B. Stacking Window Manager

[[Stacking Window Manager]] allows windows to overlap one another, similar to physical sheets of paper.

Characteristics:

- Windows can overlap.
    
- Users can move and resize windows freely.
    
- Supports foreground and background windows.
    

Examples: KWin in KDE Plasma and Mutter in GNOME.

#### C. Dynamic Window Manager

[[Dynamic Window Manager]] supports multiple window arrangements, allowing users to switch between tiling, stacking and other layouts.

### 4.4 Window Management System Architecture

A simplified architecture:

```
       User Input
           |
           v
    Window Manager
           |
           v
  Display Server / Compositor
           |
           v
      Graphics System
           |
           v
         Display
```

**Important distinction:** A window manager controls window placement and behaviour, while a display server handles communication between graphical applications and the display environment.

### 4.5 Advantages

- Supports multitasking.
    
- Improves workspace organization.
    
- Allows multiple applications to be displayed.
    
- Simplifies application switching.
    
- Improves user productivity.
    

---

## 5. X Window System

### 5.1 Definition

[[X Window System]] (commonly called X11 or X) is a network-transparent windowing system that provides the basic framework for graphical user interfaces in Unix-like operating systems.

It allows graphical applications to display windows, receive user input and communicate with display hardware through a client-server architecture.

### 5.2 Main Components of X Window System

#### A. X Server

[[X Server]] manages the display, keyboard, mouse and other input/output devices.

Responsibilities:

- Manages display output.
    
- Receives keyboard and mouse input.
    
- Creates and manages graphical resources.
    
- Communicates with X clients.
    

#### B. X Client

[[X Client]] is an application that requests graphical services from the X Server.

Examples:

- Terminal emulator.
    
- Text editor.
    
- Web browser.
    

#### C. Window Manager

[[Window Manager]] controls the appearance and arrangement of application windows.

It manages:

- Window movement.
    
- Window resizing.
    
- Window focus.
    
- Window decoration.
    
- Window stacking.
    

#### D. Xlib

[[Xlib]] is a low-level C language library that provides functions for communicating with the X Server.

#### E. X Protocol

[[X Protocol]] defines the communication rules between X clients and the X Server.

### 5.3 Architecture of X Window System

```
       X Client Applications
        /       |       \
       v        v        v
   Browser   Terminal   Editor
        \       |       /
         \      |      /
          v     v     v
          X Protocol
               |
               v
            X Server
               |
       +-------+-------+
       |               |
       v               v
  Display Device   Input Devices
                    Keyboard
                      Mouse
```

The window manager is a separate X client that controls window placement and decoration.

### 5.4 Working of X Window System

1. A user launches a graphical application.
    
2. The application acts as an X client.
    
3. The client communicates with the X Server through the X protocol.
    
4. The X Server manages the display and input devices.
    
5. The window manager controls window positioning and appearance.
    
6. User input is received by the X Server.
    
7. Relevant input events are delivered to the appropriate client.
    

### 5.5 Features of X Window System

- Client-server architecture.
    
- Network transparency.
    
- Hardware independence through abstraction.
    
- Support for multiple graphical applications.
    
- Window management flexibility.
    
- Multi-user and remote graphical application support.
    

### 5.6 Advantages

- Allows remote graphical application execution.
    
- Separates applications from display hardware.
    
- Supports multiple clients.
    
- Provides a flexible graphical environment.
    
- Widely supported in Unix-like systems.
    

### 5.7 Limitations

- Traditional X11 architecture can be complex.
    
- Network communication may introduce overhead.
    
- Configuration can be difficult.
    
- Security and input isolation require additional mechanisms.
    

### 5.8 X11 vs Wayland

[[Wayland]] is a modern display protocol designed as an alternative to the traditional X Window System.

|X11|Wayland|
|---|---|
|Older windowing system|Modern display protocol|
|Uses X Server|Uses Wayland compositor|
|Client-server architecture|Compositor-centric architecture|
|Supports network-transparent graphical applications|Remote display requires additional mechanisms|
|More complex legacy architecture|Generally simpler architecture|
|Uses X protocol|Uses Wayland protocol|

**Important:** X11 is a windowing system, while Wayland is a display protocol. In a Wayland environment, the compositor performs responsibilities that were traditionally split across the X Server and window manager.

---

## 6. Unified Modeling Language (UML)

### 6.1 Definition

[[Unified Modeling Language (UML)]] is a standardized visual modeling language used to specify, visualize, construct and document the structure and behaviour of software systems.

It helps developers understand complex software architecture through diagrams.

### 6.2 Objectives of UML

1. Visualize software architecture.
    
2. Represent system requirements and behaviour.
    
3. Improve communication among developers.
    
4. Document software systems.
    
5. Support object-oriented analysis and design.
    
6. Reduce design complexity.
    
7. Assist implementation and maintenance.
    

### 6.3 Categories of UML Diagrams

UML 2.x defines 14 diagram types, divided into two major categories.

**A. Structural Diagrams**

Represent the static structure of a software system.

1. Class Diagram.
    
2. Object Diagram.
    
3. Component Diagram.
    
4. Deployment Diagram.
    
5. Package Diagram.
    
6. Composite Structure Diagram.
    
7. Profile Diagram.
    

**B. Behavioural Diagrams**

Represent the dynamic behaviour of a software system.

1. Use Case Diagram.
    
2. Activity Diagram.
    
3. State Machine Diagram.
    
4. Sequence Diagram.
    
5. Communication Diagram.
    
6. Interaction Overview Diagram.
    
7. Timing Diagram.
    

### 6.4 Important UML Diagrams

#### A. Use Case Diagram

[[Use Case Diagram]] represents the interactions between external actors and the functionalities provided by a software system.

**Main Components:**

- Actor – An external user or system interacting with the application.
    
- Use Case – A function or service provided by the system.
    
- System Boundary – Defines the scope of the system.
    
- Association – Represents interaction between actors and use cases.
    
- Include Relationship – Represents mandatory reuse of another use case.
    
- Extend Relationship – Represents optional or conditional additional behaviour.
    

**Example: Online Shopping System**

Actors:

- Customer.
    
- Administrator.
    
- Payment Gateway.
    

Use Cases:

- Login.
    
- Search Products.
    
- Add to Cart.
    
- Place Order.
    
- Make Payment.
    
- Manage Products.
    

**Common Relationships:**

1. `<<include>>` – One use case always includes another use case.
    
2. `<<extend>>` – One use case conditionally extends another use case.
    
3. Generalization – Represents inheritance between actors or use cases.
    

#### B. Class Diagram

[[Class Diagram]] represents the static structure of a system by showing classes, their attributes, methods and relationships.

**Main Components:**

- Class Name.
    
- Attributes.
    
- Methods.
    
- Relationships.
    

**Example:**

```
+----------------------+
|       Student        |
+----------------------+
| - studentId: int     |
| - name: String       |
| - email: String      |
+----------------------+
| + login(): boolean   |
| + register(): void   |
| + viewResult(): void |
+----------------------+
```

**Visibility Symbols:**

|Symbol|Meaning|
|---|---|
|+|Public|
|-|Private|
|#|Protected|
|~|Package|

**Relationships:**

1. Association – General relationship between classes.
    
2. Aggregation – Weak whole-part relationship.
    
3. Composition – Strong whole-part relationship.
    
4. Inheritance/Generalization – One class inherits from another.
    
5. Dependency – One class temporarily depends on another.
    

#### C. Sequence Diagram

[[Sequence Diagram]] represents the interaction between objects over time by showing the sequence of messages exchanged between them.

**Main Components:**

- Actor.
    
- Object.
    
- Lifeline.
    
- Activation Bar.
    
- Message.
    
- Return Message.
    

**Example: User Login**

```
User       Login UI       Auth Service       Database
 |             |                |                |
 |--Login----->|                |                |
 |             |--Authenticate->|                |
 |             |                |--Verify------->|
 |             |                |<--Result-------|
 |             |<--Response-----|                |
 |<--Dashboard-|                |                |
```

#### D. Activity Diagram

[[Activity Diagram]] represents the workflow or sequence of activities performed in a system.

**Main Components:**

- Initial Node.
    
- Activity.
    
- Decision Node.
    
- Merge Node.
    
- Fork Node.
    
- Join Node.
    
- Final Node.
    

**Example: Login Process**

```
       Start
         |
         v
   Enter Credentials
         |
         v
   Validate Credentials
         |
         v
    Are Credentials Valid?
        /       \
      Yes        No
       |          |
       v          v
   Show Home   Show Error
       |          |
       v          |
      End <-------+
```

#### E. State Machine Diagram

[[State Machine Diagram]] represents the different states of an object and the transitions between those states in response to events.

**Example: Order Processing**

```
      Created
         |
         v
       Paid
         |
         v
     Processing
         |
         v
      Shipped
         |
         v
     Delivered
```

#### F. Component Diagram

[[Component Diagram]] represents the organization and dependencies of software components within a system.

Example components:

- Authentication Service.
    
- Payment Service.
    
- Database.
    
- Notification Service.
    

#### G. Deployment Diagram

[[Deployment Diagram]] represents the physical deployment of software components across hardware nodes and execution environments.

Example:

- Client Device.
    
- Application Server.
    
- Database Server.
    

### 6.5 Importance of UML Diagrams

|Diagram|Main Purpose|
|---|---|
|Use Case|Functional interactions|
|Class|Static structure|
|Sequence|Object interactions over time|
|Activity|Workflow|
|State Machine|Object states and transitions|
|Component|Software component organization|
|Deployment|Physical system deployment|
|Object|Instance-level structure|

### 6.6 Manual UML Diagram Generation

Manual UML generation involves creating diagrams using conventional diagramming methods or dedicated modeling tools.

**Steps:**

1. Understand the problem statement.
    
2. Identify actors and system boundaries.
    
3. Identify classes, objects or activities.
    
4. Determine relationships and dependencies.
    
5. Select the appropriate UML diagram.
    
6. Draw the diagram using standard UML notation.
    
7. Review the diagram for correctness and completeness.
    

**Common Tools:**

- Draw.io (diagrams.net).
    
- StarUML.
    
- Visual Paradigm.
    
- PlantUML.
    
- Lucidchart.
    

### 6.7 AI-Assisted UML Diagram Generation

[[AI-Assisted UML Generation]] involves using Artificial Intelligence tools to create or assist in creating UML diagrams from natural-language descriptions, requirements or source code.

**Workflow:**

1. Provide a natural-language description.
    
2. AI identifies entities, actors and operations.
    
3. AI determines relationships and interactions.
    
4. AI generates UML diagram code or a visual representation.
    
5. Developer reviews the diagram.
    
6. Corrections are made where necessary.
    

**Example Prompt:**

"Create a UML class diagram for a university management system containing Student, Teacher, Course and Department classes. Include attributes, methods and relationships."

**Advantages:**

- Faster diagram generation.
    
- Reduces manual drawing effort.
    
- Helps beginners understand UML.
    
- Supports rapid prototyping.
    
- Can generate diagrams from textual requirements.
    

**Limitations:**

- May generate incorrect relationships.
    
- May misunderstand complex requirements.
    
- Can omit important classes.
    
- Requires human verification.
    
- Generated diagrams may not follow all modeling conventions.
    

**Important exam point:** AI-generated UML diagrams should always be reviewed and validated by developers before being used as formal design documentation.

---

## 7. Software Design Principles

### 7.1 Definition

[[Software Design Principles]] are fundamental guidelines used to develop software systems that are modular, maintainable, reusable, understandable and reliable.

They help reduce design complexity and improve software quality.

### 7.2 Modularity

[[Modularity]] is the process of dividing a large software system into smaller, manageable and relatively independent components called modules.

**Advantages:**

- Reduces complexity.
    
- Simplifies testing.
    
- Supports parallel development.
    
- Improves maintainability.
    
- Encourages reuse.
    

**Example:**

An online shopping system can be divided into:

- User Management Module.
    
- Product Management Module.
    
- Shopping Cart Module.
    
- Payment Module.
    
- Order Management Module.
    

### 7.3 Cohesion

[[Cohesion]] measures how strongly the elements within a module are related to one another.

High cohesion means that all components of a module contribute to a single, well-defined responsibility.

**Types of Cohesion (lowest to highest):**

1. Coincidental Cohesion.
    
2. Logical Cohesion.
    
3. Temporal Cohesion.
    
4. Procedural Cohesion.
    
5. Communicational Cohesion.
    
6. Sequential Cohesion.
    
7. Functional Cohesion.
    

**Explanation:**

- Coincidental: Unrelated functions are grouped together.
    
- Logical: Similar categories of operations are grouped.
    
- Temporal: Activities performed at the same time are grouped.
    
- Procedural: Activities are grouped because they follow a particular sequence.
    
- Communicational: Activities operate on the same data.
    
- Sequential: Output of one activity becomes input to another.
    
- Functional: All activities perform one specific task.
    

**Most desirable:** Functional Cohesion.

### 7.4 Coupling

[[Coupling]] measures the degree of dependency between different software modules.

Low coupling means modules are relatively independent and communicate through well-defined interfaces.

**Types of Coupling (highest to lowest):**

1. Content Coupling.
    
2. Common Coupling.
    
3. External Coupling.
    
4. Control Coupling.
    
5. Stamp Coupling.
    
6. Data Coupling.
    

**Explanation:**

- Content: One module directly accesses another module's internal implementation.
    
- Common: Multiple modules share global data.
    
- External: Modules depend on shared external formats or protocols.
    
- Control: One module controls another through control information.
    
- Stamp: Modules share a composite data structure but use only parts of it.
    
- Data: Modules communicate using only the necessary data parameters.
    

**Most desirable:** Data Coupling.

### 7.5 Functional Independence

[[Functional Independence]] is the property in which each module performs a specific responsibility with minimal dependency on other modules.

It is achieved through:

- High Cohesion.
    
- Low Coupling.
    

**Benefits:**

- Easier maintenance.
    
- Improved testing.
    
- Reduced complexity.
    
- Better reusability.
    
- Fewer side effects when modifying modules.
    

### 7.6 SOLID Design Principles

[[SOLID Principles]] are five object-oriented design principles that improve software maintainability, flexibility and extensibility.

**S – Single Responsibility Principle (SRP)**

A class should have one primary responsibility and one reason to change.

Example: A class handling user authentication should not also handle report generation.

**O – Open/Closed Principle (OCP)**

Software entities should be open for extension but closed for modification.

New functionality should ideally be added without changing stable existing code.

**L – Liskov Substitution Principle (LSP)**

Objects of a superclass should be replaceable with objects of its subclasses without breaking expected program behaviour.

**I – Interface Segregation Principle (ISP)**

Clients should not be forced to depend on interfaces they do not use.

**D – Dependency Inversion Principle (DIP)**

High-level modules should depend on abstractions rather than concrete low-level implementations.

### 7.7 Advantages of Software Design Principles

- Improves software architecture.
    
- Reduces code duplication.
    
- Improves maintainability.
    
- Increases reusability.
    
- Reduces inter-module dependencies.
    
- Simplifies testing and debugging.
    

---

# PART B — CODING AND TESTING

## 8. Introduction to Coding

### 8.1 Definition

[[Software Coding]] is the process of translating software designs and algorithms into executable instructions using a programming language.

It converts the design specification into an actual software implementation.

### 8.2 Objectives of Coding

1. Implement software functionality.
    
2. Translate design into executable programs.
    
3. Ensure correctness.
    
4. Follow coding standards.
    
5. Improve readability.
    
6. Support testing and debugging.
    
7. Create maintainable software.
    

### 8.3 Characteristics of Good Code

- Correctness.
    
- Readability.
    
- Simplicity.
    
- Efficiency.
    
- Reusability.
    
- Maintainability.
    
- Reliability.
    
- Security.
    

---

## 9. Coding Standards

### 9.1 Definition

[[Coding Standards]] are a set of predefined rules and guidelines that developers follow while writing source code to ensure consistency, readability, maintainability and quality.

They establish a uniform coding style across a software project.

### 9.2 Objectives of Coding Standards

1. Improve code readability.
    
2. Maintain consistency.
    
3. Reduce programming errors.
    
4. Simplify debugging.
    
5. Improve collaboration.
    
6. Support code reviews.
    
7. Improve maintainability.
    
8. Encourage secure coding practices.
    

### 9.3 Important Coding Standards

#### A. Naming Conventions

Use meaningful names for variables, functions, classes and constants.

Example:

```
student_name = "Rahul"
total_marks = 450
```

Avoid unclear names such as:

```
x = "Rahul"
y = 450
```

#### B. Indentation

Maintain consistent indentation to improve code readability and structure.

#### C. Comments and Documentation

Use comments to explain complex logic and document important functions.

Example:

```
# Calculate the average marks
average = total_marks / number_of_subjects
```

#### D. Code Formatting

Follow consistent formatting rules for spacing, line length and bracket placement.

#### E. Error Handling

Handle errors using appropriate exception handling techniques.

Example:

```
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
```

#### F. Code Reusability

Avoid unnecessary duplication by creating reusable functions and modules.

#### G. Security Practices

- Validate user input.
    
- Avoid hardcoded passwords.
    
- Use secure authentication.
    
- Handle sensitive data carefully.
    
- Avoid unsafe functions.
    

#### H. Documentation

Maintain appropriate technical documentation for classes, functions and modules.

### 9.4 Advantages of Coding Standards

- Consistent source code.
    
- Easier collaboration.
    
- Improved readability.
    
- Reduced defects.
    
- Faster debugging.
    
- Easier maintenance.
    
- Better code reviews.
    

### 9.5 Examples of Coding Standards

|Language|Common Standard / Guide|
|---|---|
|Python|PEP 8|
|Java|Google Java Style Guide|
|JavaScript|Airbnb JavaScript Style Guide|
|C|CERT C Coding Standard|
|C++|C++ Core Guidelines|

---

## 10. Static Analysis Concepts

### 10.1 Definition

[[Static Code Analysis]] is the process of examining source code without executing the program to identify potential errors, security vulnerabilities, coding standard violations and maintainability problems.

It helps detect defects early in the development process.

### 10.2 Objectives

1. Detect coding errors.
    
2. Identify security vulnerabilities.
    
3. Enforce coding standards.
    
4. Identify unused variables and unreachable code.
    
5. Improve code quality.
    
6. Reduce debugging effort.
    
7. Detect potential defects before execution.
    

### 10.3 Types of Static Analysis

**1. Syntax Analysis**

Checks whether the source code follows the grammar and syntax rules of a programming language.

**2. Semantic Analysis**

Checks whether the code has meaningful and valid operations according to the language rules.

**3. Data Flow Analysis**

[[Data Flow Analysis]] examines how values are assigned, used and modified throughout a program.

**4. Control Flow Analysis**

[[Control Flow Analysis]] examines the possible execution paths and relationships between statements in a program.

**5. Security Analysis**

Identifies potential security weaknesses such as insecure input handling, hardcoded credentials and unsafe operations.

**6. Complexity Analysis**

Measures code complexity to identify difficult-to-maintain functions or modules.

### 10.4 Static Analysis Tools

|Tool|Purpose|
|---|---|
|Pylint|Python code analysis|
|Flake8|Python style and error checking|
|Ruff|Fast Python linting|
|SonarQube|Code quality and security analysis|
|ESLint|JavaScript and TypeScript linting|
|Checkstyle|Java coding standard enforcement|
|Semgrep|Pattern-based code analysis|

### 10.5 Static Analysis vs Dynamic Analysis

|Static Analysis|Dynamic Analysis|
|---|---|
|Examines code without execution|Examines software during execution|
|Detects potential errors|Detects runtime defects|
|Can be performed early|Requires executable software|
|Checks coding rules and code patterns|Checks actual runtime behaviour|
|Examples: Pylint, SonarQube|Examples: Debuggers, runtime profilers|

### 10.6 Advantages of Static Analysis

- Detects errors early.
    
- Improves code quality.
    
- Helps identify security vulnerabilities.
    
- Enforces coding standards.
    
- Reduces maintenance costs.
    
- Can be automated in development pipelines.
    

### 10.7 Limitations

- May produce false positives.
    
- Cannot identify every runtime error.
    
- Some complex defects require execution.
    
- Requires configuration and interpretation.
    
- May not understand all application-specific business logic.
    

---

## 11. Software Testing

### 11.1 Definition

[[Software Testing]] is the process of evaluating software to identify defects and verify whether it satisfies specified requirements.

It helps ensure that software operates correctly, reliably and securely.

### 11.2 Objectives of Software Testing

1. Detect software defects.
    
2. Verify functionality.
    
3. Validate requirements.
    
4. Improve software quality.
    
5. Reduce failure risks.
    
6. Verify performance and reliability.
    
7. Increase user confidence.
    

### 11.3 Important Testing Terminology

**Error:** A human mistake made during software development.

**Defect / Bug:** A flaw in the software caused by an error.

**Failure:** The inability of software to perform an expected function during execution.

**Test Case:** A set of inputs, execution conditions and expected results used to verify a particular requirement.

**Test Suite:** A collection of test cases.

**Test Data:** Input data used during software testing.

**Test Oracle:** A mechanism or source used to determine the expected result of a test.

### 11.4 Software Testing Levels

#### A. Unit Testing

[[Unit Testing]] tests individual software components, functions or modules independently to verify their correctness.

Example: Testing a function that calculates the total price of an order.

#### B. Integration Testing

[[Integration Testing]] tests interactions and communication between multiple integrated software modules.

Example: Testing communication between an online shopping application and its payment service.

#### C. System Testing

[[System Testing]] evaluates the complete integrated software system to verify whether it meets specified requirements.

Example: Testing an entire university management system.

#### D. Acceptance Testing

[[Acceptance Testing]] determines whether the software meets user and business requirements and is ready for delivery.

Types:

- User Acceptance Testing (UAT).
    
- Alpha Testing.
    
- Beta Testing.
    

### 11.5 Testing Techniques

**A. Black-Box Testing**

[[Black-Box Testing]] evaluates software functionality without examining its internal source code or implementation details.

Focus:

- Inputs.
    
- Outputs.
    
- Functional behaviour.
    
- Requirement compliance.
    

**B. White-Box Testing**

[[White-Box Testing]] examines the internal structure, logic, control flow and execution paths of source code.

Focus:

- Statements.
    
- Branches.
    
- Conditions.
    
- Execution paths.
    

**C. Grey-Box Testing**

[[Grey-Box Testing]] combines aspects of black-box and white-box testing, where the tester has partial knowledge of the internal system structure.

### 11.6 Advantages of Software Testing

- Improves software quality.
    
- Identifies defects.
    
- Reduces failure risks.
    
- Improves reliability.
    
- Verifies requirement compliance.
    
- Increases customer satisfaction.
    

---

## 12. Unit Testing in Detail

### 12.1 Definition

[[Unit Testing]] is a software testing technique in which individual units of source code are tested independently to ensure they perform their intended functions correctly.

A unit may be:

- Function.
    
- Method.
    
- Class.
    
- Module.
    

### 12.2 Objectives of Unit Testing

1. Verify individual components.
    
2. Identify defects early.
    
3. Simplify debugging.
    
4. Improve code reliability.
    
5. Support refactoring.
    
6. Reduce integration problems.
    
7. Improve maintainability.
    

### 12.3 Characteristics of Good Unit Tests

A good unit test should be:

- Independent.
    
- Repeatable.
    
- Fast.
    
- Reliable.
    
- Easy to understand.
    
- Focused on one behaviour.
    
- Automated where practical.
    

### 12.4 Components of a Unit Test

A common structure is the AAA pattern:

**1. Arrange:** Prepare input data and required objects.

**2. Act:** Execute the function or method being tested.

**3. Assert:** Compare the actual result with the expected result.

Example:

```
def add(a, b):
    return a + b

def test_add():
    # Arrange
    a = 10
    b = 20

    # Act
    result = add(a, b)

    # Assert
    assert result == 30
```

### 12.5 Unit Testing Frameworks

|Language|Testing Framework|
|---|---|
|Python|pytest, unittest|
|Java|JUnit|
|JavaScript|Jest, Vitest|
|C++|GoogleTest|
|C#|NUnit, xUnit|

### 12.6 Test Doubles

[[Test Doubles]] are simplified replacement objects used during testing to isolate the unit being tested from external dependencies.

Types:

1. **Dummy:** An object passed to a function but not actually used.
    
2. **Stub:** Provides predefined responses.
    
3. **Mock:** Verifies interactions and expected calls.
    
4. **Fake:** Provides a simplified working implementation.
    
5. **Spy:** Records information about method calls for later verification.
    

### 12.7 Stubs and Drivers

**Stub:** A temporary component that simulates a lower-level module called by the module under test.

**Driver:** A temporary component that calls and controls a higher-level module during testing.

They are particularly useful when testing individual modules before the complete system is integrated.

### 12.8 Advantages of Unit Testing

- Detects defects early.
    
- Makes debugging easier.
    
- Supports code refactoring.
    
- Reduces integration risks.
    
- Improves software reliability.
    
- Provides executable documentation.
    

### 12.9 Limitations

- Cannot guarantee the correctness of the entire system.
    
- Requires test maintenance.
    
- May miss integration defects.
    
- Poorly designed tests can create false confidence.
    
- Writing extensive tests requires time.
    

---

## 13. Test-Driven Development (TDD) Fundamentals

### 13.1 Definition

[[Test-Driven Development (TDD)]] is a software development methodology in which developers write automated tests before implementing the actual functionality.

The development process is guided by continuously writing and executing tests.

### 13.2 TDD Cycle

TDD follows the three-step cycle known as:

**Red → Green → Refactor**

#### Step 1: Red

Write a test for the required functionality before implementing it.

The test initially fails because the required functionality does not yet exist.

#### Step 2: Green

Write the minimum amount of code required to make the test pass.

#### Step 3: Refactor

Improve the code structure, readability and maintainability without changing its external behaviour.

The test suite is executed again to ensure that the functionality still works.

### 13.3 TDD Diagram

```
       Write Test
           |
           v
     RED (Test Fails)
           |
           v
    Write Minimum Code
           |
           v
    GREEN (Test Passes)
           |
           v
        Refactor
           |
           v
      Run Tests Again
           |
           v
       Next Feature
```

### 13.4 Example of TDD

Suppose we want to develop a function that checks whether a number is even.

**Step 1: Write the Test (Red)**

```
def test_is_even():
    assert is_even(4) == True
    assert is_even(5) == False
```

The test fails because `is_even()` has not been implemented.

**Step 2: Write the Minimum Code (Green)**

```
def is_even(number):
    return number % 2 == 0
```

The test now passes.

**Step 3: Refactor**

The code is already simple, but it can be reviewed for naming, readability and edge cases.

Run the tests again to verify that behaviour remains correct.

### 13.5 Advantages of TDD

1. Detects defects early.
    
2. Encourages modular design.
    
3. Improves code quality.
    
4. Provides automated regression tests.
    
5. Reduces unnecessary code.
    
6. Improves confidence during refactoring.
    
7. Keeps development focused on requirements.
    

### 13.6 Disadvantages of TDD

- Requires additional initial effort.
    
- Developers need testing knowledge.
    
- Difficult to apply to some legacy systems.
    
- Poorly written tests may restrict necessary design changes.
    
- Does not eliminate the need for integration and system testing.
    

### 13.7 TDD vs Traditional Development

|TDD|Traditional Development|
|---|---|
|Tests are written before implementation|Code is generally written before tests|
|Follows Red-Green-Refactor|Follows implementation followed by testing|
|Encourages testable design|Design may be developed independently of tests|
|Continuous automated testing|Testing may happen later|
|Supports frequent regression testing|Regression testing depends on the testing process|

---

## 14. AI-Supported Unit Test Generation

### 14.1 Definition

[[AI-Supported Unit Test Generation]] refers to using Artificial Intelligence tools to automatically generate unit test cases based on source code, function descriptions, requirements or existing tests.

AI tools can analyze program logic and suggest test inputs, expected outputs and edge cases.

### 14.2 Objectives

1. Reduce manual test-writing effort.
    
2. Improve test coverage.
    
3. Identify edge cases.
    
4. Generate test data.
    
5. Support developers during testing.
    
6. Accelerate software development.
    
7. Assist in regression testing.
    

### 14.3 Working of AI-Supported Test Generation

**Step 1: Source Code Input**

The developer provides source code or a function description to the AI tool.

**Step 2: Code Analysis**

The AI analyzes:

- Function parameters.
    
- Return values.
    
- Conditions.
    
- Branches.
    
- Dependencies.
    
- Potential edge cases.
    

**Step 3: Test Case Generation**

The AI generates possible test cases and corresponding expected results.

**Step 4: Test Execution**

The generated tests are executed using a testing framework.

**Step 5: Result Evaluation**

The developer examines passing and failing test cases.

**Step 6: Refinement**

Incorrect, redundant or incomplete tests are modified or regenerated.

### 14.4 Example

Consider a function that calculates the factorial of a number.

```
def factorial(n):
    if n < 0:
        raise ValueError("Negative number")

    if n == 0:
        return 1

    result = 1
    for i in range(1, n + 1):
        result *= i

    return result
```

An AI tool could suggest the following test cases:

|Input|Expected Output|
|---|---|
|0|1|
|1|1|
|5|120|
|3|6|
|-2|ValueError|

Generated pytest tests:

```
import pytest

def test_factorial_zero():
    assert factorial(0) == 1

def test_factorial_one():
    assert factorial(1) == 1

def test_factorial_five():
    assert factorial(5) == 120

def test_factorial_negative():
    with pytest.raises(ValueError):
        factorial(-2)
```

### 14.5 AI Tools for Unit Test Generation

**1. GitHub Copilot**

[[GitHub Copilot]] assists developers by suggesting code and test cases based on source code and natural-language instructions.

**2. ChatGPT**

[[ChatGPT]] can analyze source code, explain expected behaviour and generate test cases in frameworks such as pytest, JUnit and Jest.

**3. Diffblue Cover**

[[Diffblue Cover]] uses AI techniques to generate automated unit tests, particularly for Java applications.

**4. Qodo**

[[Qodo]] provides AI-assisted software development and testing capabilities, including test generation.

### 14.6 Advantages

- Saves development time.
    
- Generates multiple test scenarios.
    
- Helps identify edge cases.
    
- Reduces repetitive manual work.
    
- Supports test coverage improvement.
    
- Assists developers with unfamiliar testing frameworks.
    

### 14.7 Limitations

- Generated tests may contain incorrect assumptions.
    
- AI may misunderstand business logic.
    
- Expected outputs may be wrong.
    
- Generated tests may be redundant.
    
- Security and privacy concerns may arise when sharing source code.
    
- Human review remains necessary.
    

### 14.8 AI-Assisted Testing vs Manual Testing

|AI-Assisted Testing|Manual Testing|
|---|---|
|Uses AI to suggest or generate test cases|Test cases are created by human testers|
|Can generate tests quickly|Can be time-consuming|
|Useful for repetitive test generation|Useful for exploratory testing|
|May produce incorrect tests|Depends on tester expertise|
|Requires human validation|Requires human execution and judgment|

### 14.9 Best Practices for AI-Supported Testing

1. Provide clear function requirements.
    
2. Supply relevant source code and dependencies.
    
3. Ask for normal, boundary and invalid inputs.
    
4. Execute generated tests.
    
5. Review expected outputs independently.
    
6. Check test coverage.
    
7. Avoid exposing confidential source code to unauthorized external services.
    
8. Maintain tests as software requirements change.
    

---

## 15. Relationship Between Coding Standards, Static Analysis, Unit Testing and TDD

These concepts work together to improve software quality.

1. Coding Standards establish rules for writing consistent and maintainable code.
    
2. Static Analysis checks the source code for potential errors and violations without execution.
    
3. Unit Testing verifies individual software components through execution.
    
4. TDD uses automated tests to guide implementation.
    
5. AI-Supported Test Generation assists in creating additional test cases.
    

### Integrated Workflow

```
    Software Design
          |
          v
     Coding Standards
          |
          v
     Source Code
          |
          v
    Static Analysis
          |
          v
      Unit Testing
          |
          v
    Integration Testing
          |
          v
      System Testing
          |
          v
    Software Release
```

TDD changes the order of test creation by placing test writing before implementation, while static analysis and automated testing can be integrated throughout development.

---

## 16. Important Mathematical Formulas and Metrics

Unit III is primarily theoretical, but software quality and testing concepts can be evaluated using the following metrics.

### 16.1 Code Coverage

Code coverage measures how much of the source code is executed during testing.

$$  
\text{Code Coverage} =  
\frac{\text{Executed Lines}}  
{\text{Total Executable Lines}}  
\times 100  
$$

Example:

If 80 out of 100 executable lines are covered:

$$  
\text{Code Coverage} =  
\frac{80}{100}\times100 = 80%  
$$

### 16.2 Statement Coverage

$$  
\text{Statement Coverage} =  
\frac{\text{Executed Statements}}  
{\text{Total Statements}}  
\times100  
$$

### 16.3 Branch Coverage

$$  
\text{Branch Coverage} =  
\frac{\text{Executed Branches}}  
{\text{Total Branches}}  
\times100  
$$

### 16.4 Defect Detection Rate

$$  
\text{Defect Detection Rate} =  
\frac{\text{Defects Detected}}  
{\text{Total Defects Identified}}  
\times100  
$$

**Note:** These are general software testing metrics for conceptual understanding. They are not separately listed as numerical topics in the prescribed Unit III syllabus.

---

## 17. Important Differences for Examinations

### 17.1 UI vs GUI

|UI|GUI|
|---|---|
|User Interface is the general interaction layer between user and system|Graphical User Interface is a type of UI|
|Includes graphical and non-graphical interfaces|Uses visual elements|
|Includes CLI, GUI and voice interfaces|Uses windows, icons, menus and pointers|
|Broader concept|Subcategory of UI|

### 17.2 Window Manager vs Display Server

|Window Manager|Display Server|
|---|---|
|Controls window positioning and behaviour|Manages graphical display and input communication|
|Handles window focus and stacking|Handles display-related operations|
|Manages window decorations in many environments|Provides display services to applications|
|Example: KWin|Example: X Server|

### 17.3 Structural vs Behavioural UML Diagrams

|Structural Diagrams|Behavioural Diagrams|
|---|---|
|Represent static system structure|Represent dynamic system behaviour|
|Show classes and components|Show interactions and activities|
|Focus on architecture|Focus on system operations|
|Example: Class Diagram|Example: Sequence Diagram|

### 17.4 Cohesion vs Coupling

|Cohesion|Coupling|
|---|---|
|Relationship within a module|Dependency between modules|
|High cohesion is desirable|Low coupling is desirable|
|Improves module responsibility|Reduces inter-module dependency|
|Functional cohesion is strongest|Data coupling is generally the weakest|

### 17.5 Static vs Dynamic Analysis

|Static Analysis|Dynamic Analysis|
|---|---|
|Does not execute the program|Executes the program|
|Finds potential defects|Finds runtime defects|
|Detects coding violations|Detects actual runtime behaviour|
|Example: Pylint|Example: Runtime profiler|

### 17.6 Unit Testing vs Integration Testing

|Unit Testing|Integration Testing|
|---|---|
|Tests individual components|Tests interactions between components|
|Focuses on isolated units|Focuses on module communication|
|Usually performed early|Follows or overlaps with unit testing|
|Example: Testing login validation|Example: Testing login service with database|

### 17.7 TDD vs AI-Supported Unit Test Generation

|TDD|AI-Supported Unit Test Generation|
|---|---|
|Development methodology|AI-assisted testing technique|
|Tests are written before implementation|AI generates or suggests tests|
|Uses Red-Green-Refactor|Uses code analysis and test generation|
|Guides implementation|Supports test creation|
|Does not require AI|Uses AI tools|

---

## 18. Important Terminology — Quick Revision

|Term|Meaning|
|---|---|
|OOD|Object-Oriented Design|
|OOP|Object-Oriented Programming|
|UI|User Interface|
|GUI|Graphical User Interface|
|CLI|Command-Line Interface|
|WIMP|Windows, Icons, Menus, Pointer|
|X11|X Window System|
|X Server|Manages display and input devices in X11|
|X Client|Application requesting X services|
|UML|Unified Modeling Language|
|SRP|Single Responsibility Principle|
|OCP|Open/Closed Principle|
|LSP|Liskov Substitution Principle|
|ISP|Interface Segregation Principle|
|DIP|Dependency Inversion Principle|
|TDD|Test-Driven Development|
|AAA|Arrange, Act, Assert|
|IDE|Integrated Development Environment|
|SAST|Static Application Security Testing|
|CI|Continuous Integration|
|API|Application Programming Interface|
|UAT|User Acceptance Testing|
|DDT|Data-Driven Testing|
|LOC|Lines of Code|

---

## 19. Important Examination Questions

### 2-Mark Questions

1. Define Object-Oriented Design.
    
2. What is a class?
    
3. Define an object.
    
4. What is encapsulation?
    
5. Define abstraction.
    
6. What is inheritance?
    
7. Define polymorphism.
    
8. What is User Interface Design?
    
9. What is a GUI?
    
10. What does WIMP stand for?
    
11. Define GUI design primitives.
    
12. What is a window management system?
    
13. Define X Window System.
    
14. What is the role of an X Server?
    
15. What is UML?
    
16. Name any four UML structural diagrams.
    
17. Name any four UML behavioural diagrams.
    
18. Define cohesion and coupling.
    
19. What is modularity?
    
20. What are SOLID principles?
    
21. Define coding standards.
    
22. What is static code analysis?
    
23. Define software testing.
    
24. What is unit testing?
    
25. What is Test-Driven Development?
    
26. What is the Red-Green-Refactor cycle?
    
27. Define AI-supported unit test generation.
    
28. What is code coverage?
    
29. What is a test case?
    
30. Differentiate between stubs and drivers.
    

### 5-Mark Questions

1. Explain the fundamental concepts of Object-Oriented Design.
    
2. Discuss the principles of good User Interface Design.
    
3. Explain different GUI design primitives with examples.
    
4. Describe the functions of a Window Management System.
    
5. Explain the architecture and working of X Window System.
    
6. Differentiate between X11 and Wayland.
    
7. Explain the classification of UML diagrams.
    
8. Explain Use Case and Class Diagrams with suitable examples.
    
9. Explain Sequence and Activity Diagrams.
    
10. Discuss cohesion and coupling and their different types.
    
11. Explain SOLID design principles.
    
12. Discuss coding standards and their importance.
    
13. Explain static code analysis and its tools.
    
14. Differentiate between static and dynamic analysis.
    
15. Explain the levels and techniques of software testing.
    
16. Explain unit testing with a suitable example.
    
17. Describe the AAA pattern in unit testing.
    
18. Explain the TDD development cycle.
    
19. Discuss AI-supported unit test generation with an example.
    
20. Explain test doubles, stubs and drivers.
    

### 10-Mark Questions

1. Explain Object-Oriented Design, its characteristics, objectives, advantages and fundamental principles.
    
2. Discuss User Interface Design principles and explain different GUI design primitives with suitable examples.
    
3. Explain the Window Management System and the architecture, components and working of the X Window System.
    
4. Explain UML and classify its diagrams into structural and behavioural categories. Describe important UML diagrams with examples.
    
5. Explain cohesion and coupling in detail, including their types and importance in software design.
    
6. Discuss SOLID principles and explain how they improve software maintainability and extensibility.
    
7. Explain coding standards, their objectives, important guidelines and advantages.
    
8. Discuss static code analysis, its techniques, tools, advantages and limitations.
    
9. Explain software testing levels and techniques, with special reference to unit testing.
    
10. Explain Unit Testing in detail, including its objectives, components, frameworks, advantages and limitations.
    
11. Explain Test-Driven Development (TDD) with the Red-Green-Refactor cycle and a suitable example.
    
12. Discuss AI-Supported Unit Test Generation, including its workflow, tools, advantages and limitations.
    
13. Explain how coding standards, static analysis, unit testing and TDD collectively improve software quality.
    

---

## 20. Last-Minute Revision Checklist

### Object-Oriented Design

- Definition and objectives of OOD.
    
- Class and Object.
    
- Encapsulation, Abstraction, Inheritance and Polymorphism.
    
- UI Design and its principles.
    
- GUI Design Primitives.
    
- WIMP Interface.
    
- Window Management System.
    
- Tiling, Stacking and Dynamic Window Managers.
    
- X Window System architecture and components.
    
- X11 vs Wayland.
    
- UML classification.
    
- Use Case Diagram.
    
- Class Diagram.
    
- Sequence Diagram.
    
- Activity Diagram.
    
- State Machine Diagram.
    
- Component and Deployment Diagrams.
    
- Manual and AI-Assisted UML Generation.
    
- Modularity, Cohesion and Coupling.
    
- SOLID Principles.
    

### Coding and Testing

- Coding Standards.
    
- Naming conventions, indentation and documentation.
    
- Static Code Analysis.
    
- Static vs Dynamic Analysis.
    
- Static Analysis Tools.
    
- Software Testing.
    
- Testing Levels.
    
- Black-Box, White-Box and Grey-Box Testing.
    
- Unit Testing.
    
- AAA Pattern.
    
- Test Doubles, Stubs and Drivers.
    
- Test-Driven Development.
    
- Red-Green-Refactor Cycle.
    
- AI-Supported Unit Test Generation.
    
- Code Coverage Metrics.
    

---

## 21. Exam Writing Strategy

### For 2-Mark Questions

- Write a precise definition.
    
- State the purpose or one important characteristic.
    
- Give a short example if necessary.
    

### For 5-Mark Questions

- Start with a definition.
    
- Explain the major components or classifications.
    
- Use diagrams, tables or examples.
    
- Include advantages and disadvantages where appropriate.
    

### For 10-Mark Questions

1. Introduction and definition.
    
2. Objectives and characteristics.
    
3. Detailed explanation of components or principles.
    
4. Classification and types.
    
5. Neat and labelled diagram.
    
6. Practical example.
    
7. Advantages and limitations.
    
8. Conclusion.
    

### Highest-Priority Topics

1. **UML Diagrams:** Classification, purpose and examples.
    
2. **Cohesion and Coupling:** Definitions, types and comparison.
    
3. **X Window System:** Architecture, components and working.
    
4. **GUI Design:** Principles and design primitives.
    
5. **Coding Standards and Static Analysis:** Concepts, tools and differences.
    
6. **Unit Testing:** Objectives, process and examples.
    
7. **TDD:** Red-Green-Refactor cycle.
    
8. **AI-Supported Unit Test Generation:** Workflow, benefits and limitations.
    

**End of Unit III — Software Engineering**