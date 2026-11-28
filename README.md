# Software Design – OBE-Based Question Development

## Assignment Information

| Item | Details |
|---|---|
| University | Mawlana Bhashani Science and Technology University |
| Department | Information and Communication Technology (ICT) |
| Course | Software Engineering and Project Management |
| Course Code | ICT-3107 |
| Examination | 3rd Year 1st Semester B.Sc. (Engg.) Final Examination – 2026 |
| Total Marks | 40 |
| Duration | 1 Hour |
| Assessment Domain | Cognitive |
| Framework | Revised Bloom's Taxonomy and BNQF-oriented OBE principles |

## Assignment Overview

This repository presents an OBE-oriented Software Design question paper. The complete questions are displayed below so that they can be read directly on this GitHub page without downloading the PDF.

**PDF versions:**
- [Download Question Paper PDF](Question-Paper/Software_Design_Question_Paper.pdf)
- [Download OBE Blueprint and CO Mapping PDF](OBE-Mapping/OBE_Blueprint_and_CO_Mapping.pdf)

---

# Question Paper

**Mawlana Bhashani Science and Technology University**  
**Department of Information and Communication Technology (ICT)**  
**3rd Year 1st Semester B.Sc. (Engg.) Final Examination – 2026**

**Course Title:** Software Engineering and Project Management  
**Course Code:** ICT-3107  
**Time:** 1 Hour  
**Marks:** 40

### N.B.
1. Answer all five questions.
2. The sequence should be maintained in answering each of the questions.
3. Figures in the right margin indicate full marks.

## 1. Software Design Fundamentals

**a)** Define modular decomposition and information hiding. List the six levels of component coupling from lowest (best) to highest (worst) coupling. **[2]**

**b)** Distinguish between Architectural Design and Detailed Design, and explain why recording the rationale behind non-trivial design decisions enhances long-term software maintainability. **[3]**

**c)** A legacy module named *PayrollUtility* groups three unrelated routines—`printCompanyHeader()`, `calculateEmployeeTax()`, and `backupDatabaseLogs()`—and directly modifies a global configuration flag shared across five other modules. Identify the cohesion and coupling problems and propose a concrete refactoring plan to achieve functional cohesion and data coupling. **[3]**

## 2. Software Design Metrics

**a)** State the meaning of Coupling Between Object classes (CBO), Lack of Cohesion of Methods 2 (LCOM2), and Weighted Methods per Class (WMC). **[2]**

**b)** Explain why an LCOM2 value greater than 1 may indicate poor class cohesion, and discuss how Depth of Inheritance Tree (DIT) relates to reuse and design complexity. **[2]**

**c)** Analyze the following Java class and calculate CBO, McCabe WMC, RFC (excluding standard Java library calls), and LCOM2. State your counting assumptions and show intermediate steps. **[4]**

```java
public class OrderProcessor {
    private PaymentGateway gateway;
    private Logger logger;
    private double taxRate;

    public OrderProcessor(PaymentGateway g, Logger l, double rate) {
        gateway = g;
        logger = l;
        taxRate = rate;
    }

    public boolean processOrder(double amount) {
        if (amount > 0) {
            double total = amount + (amount * taxRate);
            gateway.charge(total);
            logger.log("Charged");
            return true;
        }
        return false;
    }

    public void resetRate() {
        taxRate = 0.0;
    }
}
```

## 3. Software Architecture

**a)** Define software architecture and list five architectural styles covered in the course. **[2]**

**b)** Compare and contrast the Event-Based architectural style and the Blackboard/Repository architectural style with respect to component communication and shared-state management. **[3]**

**c)** An automated server log-analysis engine must ingest continuous text streams, filter malformed entries, mask sensitive IP addresses, and sort records by timestamp. Evaluate which architectural style is best suited for this system. Justify your choice over a Layered architecture, and identify one scenario where Model-View-Controller (MVC) would be more appropriate. **[3]**

## 4. Gang of Four (GoF) Design Patterns

**a)** Name the three classifications of Gang of Four (GoF) design patterns and list two patterns belonging to each category. **[2]**

**b)** Explain how the Decorator pattern acts as a flexible alternative to static subclassing, and differentiate the intent of the Adapter pattern from that of the Facade pattern. **[3]**

**c)** A ride-hailing application must switch between Standard, Surge, and Discounted fare algorithms at runtime. Select an appropriate GoF design pattern and sketch a class outline showing the Context, Strategy interface, and concrete strategy classes. **[3]**

## 5. Enterprise Application Architecture and UI Design

**a)** List four fundamental User Interface (UI) design principles and name Martin Fowler's three inheritance-mapping strategies for Object-Relational Mapping (ORM). **[2]**

**b)** Contrast Page Controller and Front Controller web-presentation patterns based on navigational complexity, and explain why an enterprise system serving both a web UI and a REST API benefits from a Service Layer above its Domain Model. **[3]**

**c)** A monitoring dashboard uses only red and green coloured dots (without labels or icons) to show failed vs. active transactions. Identify two UI information-presentation guidelines violated and propose a compliant fix. **[3]**

---

## Assessment Structure

| Main Question | Topic | Marks |
|---|---|---:|
| Q1 | Software Design Fundamentals | 8 |
| Q2 | Software Design Metrics | 8 |
| Q3 | Software Architecture | 8 |
| Q4 | Gang of Four (GoF) Design Patterns | 8 |
| Q5 | Enterprise Application Architecture and UI Design | 8 |
| **Total** | | **40** |

## Revised Bloom's Taxonomy Distribution

| Level | Cognitive Process | Marks | Percentage |
|---|---|---:|---:|
| K1 | Remember | 10 | 25% |
| K2 | Understand | 11 | 27.5% |
| K3 | Apply | 7 | 17.5% |
| K4 | Analyze | 3 | 7.5% |
| K5 | Evaluate | 6 | 15% |
| K6 | Create | 3 | 7.5% |
| **Total** | | **40** | **100%** |

Knowledge and Understanding (K1 + K2) account for **21 marks (52.5%)**. The remaining marks assess application, analysis, evaluation and creation.

## Proposed Course Outcomes (COs)

**Important:** The following CO statements are proposed working outcomes derived from the Software Design subject areas. They are not verified institutional CO statements. Replace them with the instructor-approved five COs if they have been supplied, then update the question mapping.

1. **CO1:** Explain software design fundamentals, modular decomposition, information hiding, coupling, cohesion, and design rationale.
2. **CO2:** Explain and apply software design metrics, including CBO, LCOM2/LCOM3, WMC, RFC, and DIT.
3. **CO3:** Explain, compare, and evaluate software architecture and architectural styles, including Layered, Event-Based, Blackboard/Repository, MVC, and Pipes and Filters.
4. **CO4:** Explain and select GoF design patterns, and develop pattern-based solutions for object-oriented design problems.
5. **CO5:** Explain Enterprise Application Architecture patterns and apply fundamental user-interface design principles.

## Question-to-CO Mapping Summary

| Question | Proposed CO |
|---|---|
| Q1 | CO1 |
| Q2 | CO2 |
| Q3 | CO3 |
| Q4 | CO4 |
| Q5 | CO5 |

For the detailed sub-question-level mapping and blueprint, see [OBE Blueprint and CO Mapping](OBE-Mapping/OBE_Blueprint_and_CO_Mapping.pdf).

## BNQF / OBE Alignment

The question paper uses measurable cognitive verbs, transparent mark allocation, question-to-outcome mapping, and explicit Revised Bloom's Taxonomy levels. It assesses the Cognitive Domain and gives substantial weight to Knowledge and Understanding.

No specific BNQF qualification level is claimed because the approved programme level and institutional mapping have not been provided. Confirm the applicable level and descriptors from official programme documentation before submission.

## Repository Contents

- `README.md` — complete question paper and assignment overview, displayed on this page.
- `Question-Paper/Software_Design_Question_Paper.pdf` — formatted examination-style PDF.
- `OBE-Mapping/OBE_Blueprint_and_CO_Mapping.pdf` — question-level blueprint, Bloom distribution, CO mapping and BNQF alignment.
- `Documentation/Question_Blueprint.csv` — question-level blueprint data.
- `Documentation/Proposed_Course_Outcomes.md` — proposed CO statements and verification note.
- `Documentation/Assessment_Notes.md` — marks distribution and quality checks.

## Final Verification Before Submission

- Confirm the five official Course Outcomes with the instructor.
- Verify metric definitions and formula conventions against the lecture slides.
- Confirm the applicable BNQF programme level before naming one.
- Keep the README, question paper PDF and mapping PDF consistent.
