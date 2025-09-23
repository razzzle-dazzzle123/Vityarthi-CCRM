# Campus Course & Records Manager (CCRM)

## Project Overview

CCRM is a CLI based application for managing students,records ,grades , generating transcrips etc. By leveraging the immense
power and versatility of java

## How to Run

- **JDK Version:** Java SE 17+
- **Compile:**
  ```
  javac -d bin src/edu/ccrm/cli/*.java src/edu/ccrm/domain/*.java src/edu/ccrm/service/*.java src/edu/ccrm/io/*.java src/edu/ccrm/util/*.java src/edu/ccrm/config/*.java
  ```
- **Run:**
  ```
  java -cp bin edu.ccrm.cli.App
  ```

## Java Evolution Timeline

### Key Milestones

- **1995**: Java 1.0 - Initial release with applets
- **1997**: Java 1.1 - Inner classes, JDBC, RMI
- **1998**: Java 1.2 - Collections framework, Swing
- **2000**: Java 1.3 - HotSpot JVM, JNDI
- **2002**: Java 1.4 - Assertions, NIO, XML processing
- **2004**: Java 5.0 - Generics, annotations, enums, autoboxing
- **2006**: Java 6 - Scripting support, JDBC 4.0
- **2011**: Java 7 - Try-with-resources, NIO.2, diamond operator
- **2014**: Java 8 - Lambda expressions, Streams API, Date/Time API
- **2017**: Java 9 - Modules, JShell
- **2018**: Java 10 - Local variable type inference
- **2018**: Java 11 - LTS, HTTP client, var keyword
- **2021**: Java 17 - LTS, sealed classes, pattern matching
- **2023**: Java 21 - LTS, virtual threads, pattern matching for switch

## Comparisons between Java ME,SE,EE

## Java Platform Comparison

| Platform    | Purpose            | Target          | Key Features                         |
| ----------- | ------------------ | --------------- | ------------------------------------ |
| **Java SE** | Standard Edition   | Desktop/Server  | Core APIs, JVM, development tools    |
| **Java ME** | Micro Edition      | Mobile/Embedded | Limited API, small footprint         |
| **Java EE** | Enterprise Edition | Enterprise Apps | Web services, messaging, persistence |

## Java Architecture

- **JDK:** Java Development Kit (tools + JRE)
- **JRE:** Java Runtime Environment (JVM + libraries)
- **JVM:** Java Virtual Machine (executes bytecode)
- **Interaction:** Source code → JDK compiles → JVM runs via JRE

## Install & Configure Java on Windows

1. Download JDK from [Oracle](https://www.oracle.com/java/technologies/downloads/)
2. Install and set JAVA_HOME
3. Add to PATH
4. Verify:
   ```
   java -version
   ```

## Using Eclipse IDE

1. Create new Java project
2. Add source folders and packages
3. Set run configuration to `edu.ccrm.cli.App`
4. Run project
   ![Eclipse Setup Screenshot](eclipse.png)

## Menu Example & Screenshot

Below is the main menu displayed when you run the CCRM application:

```
--- Campus Course & Records Manager (CCRM) ---
1. Manage Students
2. Manage Courses
3. Enrollment & Grading
4. Import/Export Data
5. Backup & Show Backup Size
6. Reports
7. Exit
```

![CCRM Menu Screenshot](MainMenu.png)

After selecting an option, you will be guided through further sub-menus and actions (see sample workflow below).

## Syllabus Mapping Table

| Topic           | File/Class/Method                                                              |
| --------------- | ------------------------------------------------------------------------------ |
| Encapsulation   | domain/Person.java, Student.java                                               |
| Inheritance     | domain/Person.java, Instructor.java                                            |
| Abstraction     | domain/Person.java                                                             |
| Polymorphism    | service/TranscriptService.java                                                 |
| Access Levels   | All domain classes                                                             |
| Immutability    | domain/Course.java (code field)                                                |
| Nested Classes  | domain/Course.java (Builder)                                                   |
| Interfaces      | service/\*Service.java                                                         |
| Lambdas/Streams | service/CourseService.java                                                     |
| Enums           | domain/Semester.java, Grade.java                                               |
| Singleton       | config/AppConfig.java                                                          |
| Builder         | domain/Course.java                                                             |
| Exceptions      | domain/MaxCreditLimitExceededException.java, DuplicateEnrollmentException.java |
| Assertions      | domain/Person.java                                                             |
| NIO.2/Streams   | io/ImportExportService.java, BackupService.java                                |
| Date/Time API   | domain/Student.java, CourseEnrollment.java                                     |
| Recursion       | util/RecursionUtils.java                                                       |

## Enabling Assertions

- Add `-ea` to your Java run command:
  ```
  java -ea -cp bin edu.ccrm.cli.App
  ```

## Sample Of How This Thing Works

1. **Start the Application**

   ```
   java -cp bin edu.ccrm.cli.App
   ```

2. **Menu Options**
   - 1: Manage Students
   - 2: Manage Courses
   - 3: Enrollment & Grading
   - 4: Import/Export Data
   - 5: Backup & Show Backup Size
   - 6: Reports
   - 7: Exit

## Example Operations

### Add a Student

- Select "Manage Students"
- Select "Add Student"
- Enter details: ID, RegNo, Name, Email
  ![Add Student Demo](Addstudent.png)

### List Students

- Select "Manage Students"
- Choose "List Students"
  ![List Student Demo](liststudents.png)

### Add a Course

- Select "Manage Courses"
- Select "Add Course"
- Enter details: Code, Title, Credits, Instructor, Semester, Department
  ![Add Course Demo](addcourse.png)

### Enroll Student in Course

- Select "Enrollment & Grading"
- Select "Enroll Student"
- Enter Student ID and Course Code
  ![Enrolling Demo](enrolling.png)

### Record Marks & Compute GPA

- Select "Enrollment & Grading"
- Select "Record Marks"
- Enter Student ID, Course Code, Marks, Grade
  ![Adding Marks Demo](addingmarks.png)

### Print Transcript

- Select "Manage Students"
- Choose "Print Transcript" for a student
  ![Transcript Generation Demo](transscript.png)

### Import Students/Courses from CSV

- Select "Import/Export Data"
- For students: Provide file path
- For courses: Choose "Import Courses from CSV" and provide file path (e.g., /path/courses.csv). Courses will be added to the system and a success message will be shown.

### Export Data

- Select "Import/Export Data"
- Choose export option and file path

### Backup Data

- Select "Backup & Show Backup Size"
- Backup files are copied to a timestamped folder

### Reports

- Select "Reports"
- View top students, GPA distribution, etc.
  ![Report Demo](report.png)

## Sample Data Files

### students.csv

```
id,regNo,fullName,email
abcd,24BCE11151,RUDRADEEP CHAKRABORTY,rudradeep.24bce11151@vitbhopal.ac.in
efgh,24BSA10102,DOMINIC,dominic.24bsa10102@vitbhopal.ac.in
ijkh,23BAI10942,arunim,arunim.23BAI10942@vitbhopal.ac.in

```

### courses.csv

```
code,title,credits,instructor,semester,department
CSE1021,problem solving,4,Dr. Harshvardhan,Interim,SCOPE
CSE2006,Programming in JAVA,3,Dr. Mohd.Ishrat,Fall,SCOPE
CSE3001,DBMS,4,Dr. Irfan Alam,Fall,SCOPE

```

## Notes

- All file paths are relative to the project root.
- Use the menu to navigate and perform operations interactively.
