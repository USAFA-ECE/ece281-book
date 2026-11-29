# ECE 281: Digital Design and Computer Architecture

2027 Spring Syllabus

## Schedule

| Lesson | Topic                                    | Reading                  | Assigned     | Due                |
|--------|------------------------------------------|--------------------------|--------------|--------------------|
| 1      | Version Control                          |                          | HW 1         |                    |
| 2      | Logic Gates and Combinational Circuits   | 1.2, 1.5, 2.1            | HW 2         |                    |
| 3      | Boolean Equations and Algebra            | 2.2-2.3, ICE1            | HW 3         |                    |
| 4      | ICE1 - Breadboard Half Adder             |                          | HW 4         |                    |
| 5      | Multilevel Logic                         | 2.4-2.6, ICE2,           | HW 5         | ICE1               |
| 6      | Fundamentals of VHDL                     |[Fundamentals of VHDL](./appendix/fundamentals_of_vhdl.md)| HW6           |                    |
| 7      | ICE2 - VHDL Half Adder                   |                          | [HW 7](./HW/HW7.md) |             |
| 8      | Numbering Systems and Arithmetic         | 1.4                      | HW 8         | ICE2               |
| 9      | K-Maps                                   | 2.7, Lab 1               | Lab 1 Prelab |                    |
| 10     | Mux, Decoders, Combinational Timing      | 2.8-2.9                  | HW 10        |                    |
| 11     | Lab 1 - 31 Day Month                     |                          |              | Lab 1 Prelab       |
| 12     | Lab 1 - 31 Day Month                     |                          |              |                    |
| 13     | Arithmetic in Combinational Logic        | 5.1-5.2.3, 5.2.6-5.2.7, ICE3   | {ref}`ripple-adder-hw` |          |
| 14     | ICE3 - Ripple Adder                      |                          |              | Lab 1              |
| 15     | The Mighty ALU!                          | 5.2.4-5.2.5, Lab 2       | Lab 2 Prelab | ICE3               |
| 16     | GR #1                                    |                          |              |                    |
| 17     | Synchronous Circuits                     | 3.1-3.3                  | HW 17        |                    |
| 18     | Lab 2 - 7 Segment Display                |                          |              | Lab 2 Prelab       |
| 19     | Finite State Machine Intro               | 3.4.1-3.4.3              | HW 19        |                    |
| 20     | FSM Practice                             | 3.4.4-3.4.6, ICE4        | HW 20        |                    |
| 21     | ICE4 - Stoplight                         |                          | Lab 3 Prelab | Lab 2               |
| 22     | Memory Arrays                            | 5.4-5.5, Lab 3           | HW 22        | ICE4               |
| 23     | Lab 3 - T-bird Turn Signal               |                          |              | Lab 3 Prelab       |
| 24     | Lab 3 - T-bird Turn Signal               | ICE5                     |              |                    |
| 25     | ICE5 - Basic Elevator Controller         | ICE6                     | Lab 4 Prelab | Lab 3              |
| 26     | ICE6 - Time Division Multiplexing        | Lab 4                    |              | ICE5               |
| 27     | Lab 4 - Moore Elevator Controller        |                          |              | ICE6, Lab 4 Prelab |
| 28     | Lab 4 - Moore Elevator Controller        |                          |              |                    |
| 29     | GR #2                                    |                          |              |                    |
| 30     | RV32I Introduction                       | 6.1-6.2, 6.3.8           |              | Lab 4              |
| 31     | RV32I Machine Language (R-, I-Type) and Microarchitecture Preview | 6.4-6.4.2, 6.4.7       | HW 31        |                    |
| 32     | RV32I Memory and Code Compiling          | 6.4.8, 6.5-6.6.2         |              |                    |
| 33     | RV32I Branches, Arrays, and U-, S-, B-Type Instructions | 6.3.3-6.3.5, 6.4.3-6.4.5 |              |                    |
| 34     | RV32I Function Calls                     | 6.3.7-6.3.8              |              |                    |
| 35     | RV32I Single-Cycle Microarchitecture 1   | 7.1, 7.3-7.3.2           | Lab 5 Prelab |                    |
| 36     | RV32I Single-Cycle Microarchitecture 2   | 7.3.3-7.3.5, Lab 5       |              |                    |
| 37     | Lab 5 Prelab - CPU                       |                          |              |                    |
| 38     | Lab 5 - CPU                              |                          |              | Lab 5 Prelab       |
| 39     | Lab 5 - CPU                              |                          |              |                    |
| 40     | ICE7 - RV32I                             |                          |              |                    |
| 41     | Review                                   |                          |              | Lab 5              |

Unless stated otherwise, assignments are submitted on [Gradescope](https://www.gradescope.com/). Check Gradescope for the due date/time.

## Course Information

### Instructors

#### [Lt Col Jason Wyche](https://www.usafa.edu/facultyprofile/?smid=80068)

- Course Director
- Office: 2F10

#### [Col Tor Langehaug](https://www.usafa.edu/facultyprofile/?smid=102953)

- Office: 

#### [Dr. Dennis Bouvier](https://www.usafa.edu/facultyprofile/?smid=35476)

- Office: 

#### [Dr. Delbert Christman](https://www.usafa.edu/facultyprofile/?smid=35476)

- Office: 

### Course Goals

The goal of this course is for all cadets enrolled in the course to develop the ability to understand and design combinational and sequential circuits and construct, test, and debug these circuits using schematic diagrams and hardware description languages.  Cadets shall demonstrate an understanding of basic computer architecture and how a computer executes simple programs.

### Course Objectives

Cadets shall be able to:

- Demonstrate ability to design, analyze, and implement combinational and sequential circuits using schematic diagrams.
- Demonstrate ability to design, analyze, and implement combinational and sequential circuits using a hardware description language.
- Use contemporary software tools to debug a digital system design and verify that a digital system meets defined requirements.
- Demonstrate the ability to understand and analyze a microarchitecture (datapath and control unit) to implement a simple computer architecture.
- Demonstrate the ability to properly record and report laboratory work.

### Course Texts

*Digital Design and Computer Architecture: **RISC-V Edition*** by Sarah L. Harris and David Harris.

You **must** purchase an electronic or physical copy of this book. It will be one of the best textbooks of your career,
and you will continue to reference it in other courses.
**Sharing a digital copy is illegal and a violation of the honor code.**

- [Publisher link](https://shop.elsevier.com/books/digital-design-and-computer-architecture-risc-v-edition/harris/978-0-12-820064-3)
- [Textbook Companion Resources](https://pages.hmc.edu/harris/ddca/ddcarv.html)

Readings should be completed *prior* to class.

This course uses *VHSIC Hardware Description Language (VHDL)* to implement the digital designs covered in this course. The course includes lectures, readings, and templates to help students learn the fundamentals of VHDL, but it is **HIGHLY ENCOURAGED** that students also reference the following **FREE** textbook: [Free Range VHDL](./appendix/FreeRangeVHDL.pdf).

### Policies

All course policies are in accordance with and subject to USAFA policies.

#### Collaboration & AI Policy

- For all assignments in this course, unless otherwise noted on the assignment, you may work with anyone. We expect all graded work, to include code, lab notebooks, and written reports, to be your own work. Copying another person’s work, with or without documentation, will result in NO academic credit.  Furthermore, copying without attribution is dishonorable and will be dealt with as an honor code violation.
- AI usage is limited to Level 3. Level 3 is defined as “Use of GenAI as a feedback tool on student-generated work. Cadets create their own work independently, then may use GenAI as a tool to get feedback about their draft, such as suggestions for improvement, clarification, alignment with the assignment instructions, or editing tips. Cadets are expected to make their own revisions based on this feedback; the submitted work should not include GenAI-generated text. This use of GenAI should be clearly communicated in their documentation statements.” This means you must write your own code but can ask an AI model for clarification, conceptual questions, and debugging help. You should not have the AI model write the solution for you and should put language in your prompt that asks the AI to not write the code for you. You must provide your instructor with a transcript of your conversation

#### Extra Instruction (EI)

Schedule EI with an instructor if you are having difficulty with the course material.  You must have read the assignment and attempted the homework before requesting EI.  You are responsible for material if you miss class. After you’ve read the assignment, attempted the homework, and checked with your classmates, you may then schedule EI if you have difficulty with the material. EI is not a remedial lecture.

#### Missing Class

 You must notify your instructor **via email** of any class absence as early as possible. The email should contain the following:  

- **SCA**
  - SCA number
  - Descriptive reason for the absence
  - Include date and lesson number  
  - Check your SCA to see if instructor “notification” or “permission” is required, and whether you are allowed to miss graded events.
- **Bed Rest**
  - Cc Squadron Commander on email

Whether excused or unexcused, you are still responsible for keeping up with all assignments.

## Grading

### Grade Weighting

```{mermaid}
pie title Prog Grade Weighting
    "GR 1" : 50
    "ICE/Labs" : 30
    "Lab Reports" : 10
    "HW/Pre-Labs" : 10
```

```{mermaid}
pie title Final Grade Weighting
    "GR 1" : 15
    "GR 2" : 15
    "ICE/Labs" : 25
    "Lab Reports" : 10
    "HW/Pre-Labs" : 10
    "Final": 25
```

Electrical and Computer Engineering courses are contract graded using the following 100 point scale.

|     Grade       |     Grade      |     Grade       |     Grade     |  
|:---------------:|:--------------:|:---------------:|:-------------:|
| 93 <= A <= 100  | 87 <= B+ < 90  | 77 <= C+ < 80   | 60 <= D < 70  |  
| 90 <= A- < 93   | 83 <= B < 87   | 73 <= C < 77    | 0 <= F < 60   |  
|                 | 80 <= B- < 83  | 70 <= C- < 73   |               |

You must complete all minimum functionalities on labs and in-class exercises in order to complete the course. Even if an assignment is so late that no credit will be received, the assignment must be completed to the satisfaction of the instructor to prevent a grade of “Incomplete.”

### Graded Assignments

**Homeworks** are designed both as a preview and review of content.

**In-Class Exercises (ICE)** require you to develop a technical solution in VHDL, RISC-V, or on a breadboard. They are designed to be completed during the 53-minute class period, but can be finished after class if more time is needed.

**Pre-Labs** are designed to help you complete the lab exercise, so must be submitted *before* the lab starts.

**Labs** include the code and demonstration for a lab exercise. The lab report is submitted/graded separately, see below.

**Lab Reports** must follow the format outlined in the ECE 281 [lab report template](https://usafa0.sharepoint.com/:w:/r/sites/ECE281/Class%20Materials/Labs/Lab_Report_Template.docx?d=w1447ae1840da41c28f178ea60a4d5c6f&csf=1&web=1&e=2OAWeO). A [lab report rubric](https://usafa0.sharepoint.com/:w:/r/sites/ECE281/Class%20Materials/Labs/Lab_Report_Rubric.docx?d=w5ea09c98a7904bccbc9b5e673b0c2514&csf=1&web=1&e=EH1haf) and [example lab report](https://usafa0.sharepoint.com/:w:/r/sites/ECE281/Class%20Materials/Labs/Lab_Report_Example_4-to-1Mux.docx?d=w0bbec883435044508ecd8b5d0a5fd287&csf=1&web=1&e=EJJEM9) can be found on the course Teams page.

#### Late Assignments

- Homework and pre-lab assignments **WILL NOT** be accepted late.

- 10% of available points will be deducted for each calendar day the graded assignment is late. A calendar day is considered anywhere from one second to 24 hours after the due date, or any additional days thereafter.

- All assignments have a hard deadline of **5 calendar days** past the original due date. Late submissions will not be accepted after the hard deadline.

- You are given **5 grace days (self-granted extensions)** which you can use to give yourself extra time for Lab/ICE assignments without penalty. No more than **2 grace days** (calendar days) can used for each assignment.

- Late assignments will not be accepted after the solution to the assignment has been published.

- Late assignments will not be accepted after T41. **ALL WORK MUST BE SUBMITTED BY 2359 ON T41**

- Your instructor may waive all or part of the late penalty for extenuating circumstances, *provided you coordinate with your instructor **prior** to the day the assignment is due (if possible).* It is your responsibility to plan ahead and communicate clearly.

### Exams

Graded Reviews and Final Exam are closed textbook, closed notes. A reference sheet will be provided - *also available in Teams*.
Testable material includes any concepts from the labs, lectures, exercises, homework, and assigned readings.
**Not all testable concepts will necessarily be covered in lectures.**

#### Missed Exams

- **Scheduled Absence:** If you know that you will be unable to take the GR during the scheduled GR period, you are required to inform your instructor as soon as possible before the GR and to schedule a make-up exam. The default make-up date/time will be the first DF Time period following the original exam date.
- **Unscheduled Absence:** If you miss the GR for reasons beyond your control (e.g. hospitalization, emergency leave, delayed field trip return, etc.), you must contact your instructor within two working days to schedule a makeup. The default make-up date/time will be the first DF Time period following the original exam date.
- **Unexcused Absence (or Late):** As per *USAFA FOI 36-173, Academic Practices and Procedures*:
  - Cadets missing an examination due to an unexcused absence will receive a mandatory academic penalty of 25%.
  - Cadets arriving more than 15 minutes late (1 hour for final exams) are considered absent and will be scheduled to take the GR/Final Exam during the designated make-up date/time. They will receive a 25% academic penalty.
  - Cadets arriving less than 15 minutes late (1 hour for final exams) will immediately begin the exam and finish with the rest of the class. No academic penalty will be incurred.

## Course Website Table of Contents

Course website: [https://usafa-ece.github.io/ece281-book](https://usafa-ece.github.io/ece281-book).

Students are encouraged to submit pull requests to [the github repository](https://github.com/usafa-ece/ece281-book)
for error corrections! **IP points will be awarded for pull requests fixing errors/issues/typos/etc.**

```{tableofcontents}
```

> **Disclaimer:** The contents of this website are for educational use only
> and do not necessarily reflect the official policy or position of the United States Air Force Academy,
> the Air Force, or the U.S. Government.

Department of Electrical and Computer Engineering, USAF Academy, CO 80840
