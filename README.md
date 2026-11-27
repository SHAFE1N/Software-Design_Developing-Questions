# Software Design – Question Paper (OBE-based)

**Student Name:** Shahrier Mokammel 

**Student ID:** IT24050

**Course:** Software Engineering
**Topic:** Software Design (source: lecture slides 4-SoftEng-Design)
**Full Marks:** 40 | **Time:** 1 Hour
**Level:** Bachelor (BNQF Level 6)
**Cognitive domain (Bloom's Taxonomy):** C1 – Knowledge, C2 – Understanding

---

## 1. Topic Coverage and Mark Allocation

Questions are drawn from the main body of the lectures (slides 1–108). Marks follow each topic's share of the main body, as in the demo paper.

| Topic | Slides | Marks | Share |
|---|---|---|---|
| GoF design patterns (Composite, Adapter, Facade) | 40–80 | 14 | 35% |
| Enterprise Application Architecture patterns | 81–108 | 10 | 25% |
| Design quality and CK metrics | 15–29 | 6 | 15% |
| Design fundamentals | 2–14 | 5 | 12.5% |
| Architectural styles | 30–39 | 5 | 12.5% |

Not used: the "More topics" extension material (slides 109–146) and the user interface design chapter (slides 147–155).

---

## 2. Course Outcomes (CO)

| CO | Course Outcome | Bloom Level |
|---|---|---|
| CO1 | Recall and explain the fundamental concepts of software design: modularity, coupling and cohesion. | C1, C2 |
| CO2 | Explain how design quality is assessed using OO metrics (CBO, WMC, LCOM). | C1, C2 |
| CO3 | Describe architectural styles such as layered, event-based and MVC. | C1, C2 |
| CO4 | Explain GoF design patterns (Composite, Adapter, Facade) in terms of intent, structure, benefits and liabilities. | C1, C2 |
| CO5 | Describe enterprise application patterns for mapping the domain model to a database (ORM, Data Mapper, inheritance mapping). | C1, C2 |

---

## 3. Question Paper

**Instructions:** Answer all questions. Marks are shown beside each question.

### Question 1 — Short Questions (C1: Knowledge) [10 marks]

| No | Question | Marks | Bloom | CO |
|---|---|---|---|---|
| 1(a) | Define coupling. | 2 | C1 | CO1 |
| 1(b) | What does the WMC metric measure? | 2 | C1 | CO2 |
| 1(c) | Name the three components of the MVC architectural style. | 2 | C1 | CO3 |
| 1(d) | State the intent of the Composite pattern. | 2 | C1 | CO4 |
| 1(e) | What is the Domain Model pattern? | 2 | C1 | CO5 |

### Question 2 [3 marks] — C2 (Understanding), CO1
Explain modularity in software design. Why is it good practice to decompose a system into components with well-defined interfaces?

### Question 3 [4 marks] — C2 (Understanding), CO2
Explain what the CBO metric tells us about a class, and what a high CBO value indicates. Write the formula for LCOM2 and explain what the values 0 and 1 mean.

### Question 4 [3 marks] — C2 (Understanding), CO3
Explain the layered and the event-based architectural styles. Give one difference between them.

### Question 5 [7 marks] — C2 (Understanding), CO4
Explain the Facade pattern. Describe its intent, its participants, two benefits and one liability.

### Question 6 [5 marks] — C2 (Understanding), CO4
Differentiate between the Adapter pattern and the Composite pattern in terms of their intent and the way their participants are structured.

### Question 7 [8 marks] — C2 (Understanding), CO5
(a) Explain Object-Relational Mapping (ORM). Describe how a class and its objects are represented in the database. [4 marks]
(b) Explain how Single Table Inheritance and Class Table Inheritance store an inheritance hierarchy. Give one disadvantage of each. [4 marks]

---

## 4. Mapping of Questions to Course Outcomes

| Question | CO1 | CO2 | CO3 | CO4 | CO5 | Marks | Bloom |
|---|---|---|---|---|---|---|---|
| 1(a) | ✔ | | | | | 2 | C1 |
| 1(b) | | ✔ | | | | 2 | C1 |
| 1(c) | | | ✔ | | | 2 | C1 |
| 1(d) | | | | ✔ | | 2 | C1 |
| 1(e) | | | | | ✔ | 2 | C1 |
| 2 | ✔ | | | | | 3 | C2 |
| 3 | | ✔ | | | | 4 | C2 |
| 4 | | | ✔ | | | 3 | C2 |
| 5 | | | | ✔ | | 7 | C2 |
| 6 | | | | ✔ | | 5 | C2 |
| 7(a) | | | | | ✔ | 4 | C2 |
| 7(b) | | | | | ✔ | 4 | C2 |
| **Total per CO** | **5** | **6** | **5** | **14** | **10** | **40** | |

---

## 5. Bloom's Taxonomy Distribution

| Level | Marks | Percentage |
|---|---|---|
| C1 – Knowledge | 10 | 25% |
| C2 – Understanding | 30 | 75% |
| **Total** | **40** | **100%** |

---

## 6. Suggested Time Allocation

| Question | Marks | Time (min) |
|---|---|---|
| Q1 | 10 | 8 |
| Q2 | 3 | 4 |
| Q3 | 4 | 6 |
| Q4 | 3 | 5 |
| Q5 | 7 | 11 |
| Q6 | 5 | 8 |
| Q7 | 8 | 13 |
| Revision | – | 5 |
| **Total** | **40** | **60** |

---

## 7. Answer Hints (Marking Guide)

Slide numbers refer to the lecture file 4-SoftEng-Design. Where no slide is cited, the hint is standard textbook content for the topic.

**Q1**
- (a) Coupling is a measure of the interdependence among components. (slide 12)
- (b) WMC (Weighted Methods per Class) is the sum of the complexities of a class's methods, measured by lines of code or McCabe complexity (conditions + 1). (slide 27)
- (c) Model, View, Controller. (slide 37)
- (d) Compose objects into structures to represent part-whole hierarchies; clients treat individual objects and compositions uniformly. (slide 64)
- (e) An object model of the domain that incorporates both behavior and data. (slide 84)

**Q2 (3)**
- Modularity: decomposing software into smaller, named components, each with its own responsibility (1). (slide 10)
- Well-defined interfaces hide internal details, so components can be understood, developed and changed independently (1).
- Different functionalities go in different components, giving low coupling and high cohesion, which makes the system easier to maintain and reuse (1).

**Q3 (4)**
- CBO: the number of classes used by a class (1). (slide 17)
- A high CBO means the class depends on many others, so it is highly coupled and harder to change, test and reuse (1).
- LCOM2 = 1 − Σ(m_a_i)/(m·a), where m = number of methods and a = number of attributes (1). (slide 23)
- 0 means every method uses every attribute (highest cohesion); 1 means no method uses any attribute (lowest cohesion) (1). (slide 23)

**Q4 (3)**
- Layered: the system is organized into layers, where each layer provides services to the layer above and uses services of the layer below (1). (slides 35–36)
- Event-based: components communicate by announcing events, and interested components react to them, without calling each other directly (1). (slides 35–36)
- Difference, e.g. layered has a fixed hierarchical call structure, while event-based components are loosely coupled and have no direct knowledge of each other (1).

**Q5 (7)**
- Intent: provide a unified interface to a set of interfaces in a subsystem; Facade defines a higher-level interface that makes the subsystem easier to use (2). (slide 71)
- Participants: Facade (knows which subsystem classes handle a request and delegates to them) and the Subsystem classes (do the actual work, with no knowledge of the Facade); the Client talks to the Facade instead of the subsystem classes (2).
- Benefits, any two: shields clients from subsystem components, so there are fewer objects to deal with; promotes weak coupling between the subsystem and its clients; makes the subsystem easier to use (2).
- Liability, any one: the Facade can become a bloated class coupled to all subsystem classes; adds an extra layer of indirection; may limit flexibility if clients need finer control (1).

**Q6 (5)**
- Adapter intent: convert the interface of a class into another interface that clients expect, so classes with incompatible interfaces can work together (1). (slide 58)
- Composite intent: compose objects into part-whole hierarchies so clients treat individual objects and compositions uniformly (1). (slide 64)
- Adapter structure: Client uses the Target interface; the Adapter implements Target and wraps the Adaptee, translating requests (1). (slide 60)
- Composite structure: Component interface, Leaf (primitive) and Composite that holds child Components, forming a tree (1). (slide 68)
- Key difference: Adapter changes an existing interface to make incompatible classes compatible, while Composite builds a recursive tree structure so that parts and wholes are treated alike (1).

**Q7(a) (4)**
- ORM: mapping objects to database relations and vice versa (2). (slide 88)
- One table per class in the domain layer (1). (slide 88)
- Each object is stored as a row in the table of its class (1). (slide 88)

**Q7(b) (4)**
- Single Table Inheritance: the whole hierarchy is stored in one table with columns for all fields of all classes (1). (slides 97–98) Disadvantage, any one: wasted space because many columns are null for some rows; the table can grow large and hard to understand (1).
- Class Table Inheritance: one table for each class, linked by foreign keys (1). (slides 99–100) Disadvantage, any one: retrieving an object needs multiple joins; moving fields up or down the hierarchy changes the database (1).
