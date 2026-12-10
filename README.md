# Assignment 1: Object-Oriented Student Management System

**Student:** Ayana Torebekkyzy  
**Group:** BDA 2603

## Project Overview

This Java console application stores student records and summarizes course and class data. It demonstrates classes and objects, constructors, private fields, validation through setters, arrays of objects, loops, conditionals, static methods, and composition: a Course keeps references to its enrolled Student objects.

## Class Descriptions

### Student

Student stores a student's name, ID, major, GPA, and earned credits as private fields. Its constructor accepts name, ID, and major, and initializes GPA and credits to zero. Getters and setters provide controlled access. GPA is restricted to 0.0-4.0; text fields cannot be blank; credits cannot be negative. addCredits increases earned credits, updateGPA changes GPA, isHonors checks for a GPA of at least 3.5, and toString formats the record.

### Course

Course stores its name, instructor, and a fixed-size Student[]. This is a composition-style relationship: the course groups student objects for course calculations. addStudent checks the index and student value. courseAverageGPA ignores empty positions, and highestCreditStudent returns the enrolled student with the most credits (or null if no students are enrolled). The getters and setters protect the course's text fields; getStudents returns a copy of the array.

### Main

The driver creates five students, assigns GPAs and credits, prints each record, adds the students to a course, and displays the course average and highest-credit student. Three separate static methods analyze the array: getTopStudent, countHonors, and totalCredits.

## Compile and Run

From the repository root:

```bash
cd src
javac *.java
java Main
```

Use JDK 8 or newer. The program is console-based and needs no external libraries.

## Sample Output

```text
=== Student Management System ===
Student{name='Aruzhan Sadyk', id='S001', major='Computer Science', gpa=3.80, credits=54, honors=true}
Student{name='Dias Nur', id='S002', major='Information Systems', gpa=3.20, credits=48, honors=false}
Student{name='Mira Askar', id='S003', major='Computer Science', gpa=3.60, credits=60, honors=true}
Student{name='Arman Bek', id='S004', major='Data Science', gpa=2.90, credits=36, honors=false}
Student{name='Dana Omar', id='S005', major='Information Systems', gpa=3.95, credits=42, honors=true}

=== Course Summary ===
Course{name='Object-Oriented Programming', instructor='Instructor Name', enrolled=5/5, averageGPA=3.49}
Highest-credit student: Mira Askar
Course average GPA: 3.49

=== Student Array Analysis ===
Top GPA student: Dana Omar
Honors students: 3
Total credits: 240
```

## Program Output Screenshot

The screenshot below shows output from compiling and running the project.

![Console output showing the five student records and course and array summaries](docs/screenshots/program-output.png)

## Reflection

Write 1-2 paragraphs in your own words before submitting. Describe what you learned while building the classes and array calculations, one challenge you personally encountered, and how encapsulation or object-oriented design helped. Replace this note with your own reflection so the report accurately represents your experience.

## Repository Structure

```text
assignment1-student-management/
├── src/
│   ├── Student.java
│   ├── Course.java
│   └── Main.java
├── docs/
│   └── screenshots/
├── README.md
└── .gitignore
```

## Git Workflow

The repository uses focused commits for the project setup, Student and Course implementations, driver and array analysis, and documentation. Keep each commit focused and use descriptive messages, for example `feat(student): implement Student class`.
