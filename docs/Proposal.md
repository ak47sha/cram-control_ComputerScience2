# 📌 Project Proposal (Draft)

## 📝 Project Title
**C.R.A.M. Control (Classwork Resource & Assessment Mapping Control)**

## 🔍 Problem Statement
Philippine Science High School (PSHS) students manage a rigorous workload across 11 subjects alongside overlapping major projects, laboratory reports, long tests, and alternative assessments. Without a structured way to map academic performance against upcoming deadlines, students often resort to last-minute cramming and struggle to identify which subjects need immediate study hours.

This problem is worth solving because connecting grade tracking with assessment mapping helps students plan their study resources proactively rather than cramming before deadlines. Using `students.json` (which records student sections and grades across 11 subjects) and `tasks.json` (which maps assessments, due dates, estimated hours, and completion statuses), **C.R.A.M. Control** will store, update, and analyze academic standing and classwork loads in one unified system.

## 🎯 Project Objectives
* **Objective 1:** To store, manage, and update student grade records (`students.json`) and classwork/assessment records (`tasks.json`) persistently using JSON files.
* **Objective 2:** To map academic performance against assessment workloads—computing General Weighted Averages (GWA), flagging overdue tasks, calculating required study hours, and prioritizing subjects with lower grades.
* **Objective 3:** To apply Python programming concepts (functions, loops, dictionaries/lists, input validation, and JSON file handling) to build a reliable console application.

## ⚙️ Planned Features
* **Feature 1 (Student GWA & Subject Performance Analyzer):** Calculate each student's General Average across all 11 subjects, identify their strongest and weakest subjects, and compute section averages per subject using `students.json`.
* **Feature 2 (Classwork & Assessment Mapper with CRUD Operations):** Allow users to add new assessments, view all classwork, update task statuses (`Not Started`, `In Progress`, `Completed`), or delete entries in `tasks.json`.
* **Feature 3 (Overdue & Workload Hours Calculator):** Filter assessments by subject, assessment type, or status, automatically flag overdue items based on `due_date`, and sum remaining `estimated_hours`.
* **Feature 4 (Anti-Cramming Smart Priority Engine):** Cross-reference both datasets so that if a student has a lower grade (e.g., `2.25` or below) in a subject that also has an upcoming requirement, **C.R.A.M. Control** flags that task as **High Priority** and recommends early time allocation.
* **Feature 5 (Academic & Assessment Mapping Dashboard):** Generate a clean console summary report and visual charts (e.g., bar chart of average grades by section and study hours mapped by subject).

## ⌨️ Planned Inputs and Outputs

### Inputs
* Main menu and sub-menu selections (numeric choices)
* Student search queries (Student `id`, `name`, or `section` such as `7-Ampere`)
* New or updated student grade entries (Student name, section, and numeric grades from `1.00` to `5.00`)
* New or updated assessment details (`title`, `subject`, `assessment_type`, `due_date` in `YYYY-MM-DD`, `estimated_hours`, and `status`)
* Filter criteria (`subject`, `status`, or `assessment_type`)

### Outputs
* Formatted tables displaying student records, subject grades, and mapped classwork
* Individual student academic report (General Average, highest/lowest subject grades, and academic standing)
* Section-level comparison (average grade per section and subject difficulty ranking)
* Assessment workload summary (total tasks, completed vs. pending count, overdue task alerts, and total remaining study hours)
* Visual graphs (e.g., average GWA per section and estimated study hours per subject)

## 🧠 Logic Plan

### Pseudocode
```text
START
Load "data/students.json" into students_list
Load "data/tasks.json" into tasks_list

REPEAT:
    Display C.R.A.M. Control Main Menu:
        [1] Manage & View Student Grades (students.json)
        [2] Manage & View Classwork Assessments (tasks.json)
        [3] Academic & Grade Analytics
        [4] Assessment Workload & Overdue Alerts
        [5] Anti-Cramming Smart Priority Map (Combined Insights)
        [0] Exit
    Prompt user for menu choice

    IF choice is "1":
        Ask user to View All Students, Search by Name/Section, Add Student, or Update Grade
        Validate grade inputs (must be valid PSHS grade scale)
        If modified, save updated students_list to "data/students.json"

    ELSE IF choice is "2":
        Ask user to View All Assessments, Add Task, Update Task Status, or Delete Task
        Validate date format and positive estimated_hours
        If modified, save updated tasks_list to "data/tasks.json"

    ELSE IF choice is "3":
        For each student in students_list, compute average across all 11 subjects
        Compute average grade per section and per subject
        Display summary statistics and grade comparison chart

    ELSE IF choice is "4":
        Filter assessments by status, type, or subject
        Compare due_date against current date to flag overdue items
        Sum estimated_hours for incomplete tasks and display workload chart

    ELSE IF choice is "5":
        Ask user for a Student ID or Name
        Identify subjects where student grade >= 2.25
        Match those subjects with incomplete tasks in tasks_list
        Display prioritized anti-cramming study recommendations

    ELSE IF choice is "0":
        Display exit message and break loop

    ELSE:
        Display "Invalid choice. Please enter a valid option."
END REPEAT
END
```

### Flowchart
```text
[Start C.R.A.M. Control]
   │
   ▼
[Load data/students.json & data/tasks.json]
   │
   ▼
[Display Main Menu] ◄─────────────────────────────────────────┐
   │                                                          │
   ▼                                                          │
<User Choice?>                                              │
   ├── [1] Student Records ───► [View / Add / Edit Grades] ───► [Save students.json] ──┤
   ├── [2] Assessment Map ────► [View / Add / Edit / Del] ────► [Save tasks.json] ─────┤
   ├── [3] Grade Analytics ───► [Compute GWA & Section Avg] ──► [Show Summary/Chart] ──┤
   ├── [4] Workload Alerts ───► [Check Due Dates & Hours] ────► [Show Alerts/Chart] ───┤
   ├── [5] Smart Priority ────► [Map Low Grades + Tasks] ─────► [Show Study Plan] ─────┤
   └── [0] Exit ──────────────► [End Program]
```

## 📂 GitHub Repository Link
https://github.com[ak47sha]/[Cram-Control_ComputerScience2]