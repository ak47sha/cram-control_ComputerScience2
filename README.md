# C.R.A.M. Control
> **Classwork Resource & Assessment Mapping Control**

**C.R.A.M. Control** is a lightweight Python-based academic performance and task prioritization system designed for high school students navigating heavy academic schedules (8–13 subjects). Rather than relying on simple chronological sorting, the software reads persistent JSON datasets (`students.json` and `tasks.json`) to evaluate **subject improvement needs**, **due dates**, **assessment grade weights**, and **estimated completion hours**—calculating a real-time **Priority Score** to keep weak subjects and urgent deadlines at the top of your daily study agenda.

---

## Key Features

* **Subject Improvement & Due Date Tracking:** Reads student subject grades (`data/students.json`) to measure needed subject improvement alongside upcoming task due dates (`data/tasks.json`).
* **Multi-Subject Task Log:** Manages assignments across complex academic tracks with 8 to 13 concurrent subjects.
* **Text-to-Weight Mapping:** Converts user-entered assessment types (e.g., *Periodic Test*, *Long Test*, *Homework*) into numerical priority weights without requiring manual scale inputs.
* **Composite Priority Scoring:** Automatically ranks pending assignments using a 4-pillar algorithm that combines **due date urgency**, **subject improvement need**, **assessment weight**, and **estimated labor hours**.
* **Real-Time Re-Sorting & Status Updates:** Removes completed tasks (`Completed`) and instantly re-sorts active requirements (`Not Started`, `In Progress`) from highest to lowest priority.
* **Workload Summary:** Calculates and displays total required study hours across all active assignments to prevent study overload and last-minute cramming.

---

## Priority Scoring Logic

The program reads **due dates** and **subject improvement needs** to rank pending coursework using a 4-pillar formula:

```math
\text{Priority Score} = \text{Urgency Score} + \text{Subject Improvement Score} + \text{Grade Weight Score} + \text{Workload Score}
```

1. **Urgency Score (Reads `due_date`, Max 100.0):**  
   Calculated as deadlines approach based on the task's due date:
   ```math
   \text{Urgency Score} = \left(\frac{1}{\text{Days Remaining}}\right) \times 40
   ```
   *(Assignments due on the current day or overdue automatically set Urgency to 100.0).*

2. **Subject Improvement Score (Reads `students.json`):**  
   Reads the student's current numeric grade in that subject (PSHS 1.00–5.00 scale, where higher numbers indicate greater improvement needed):
   ```math
   \text{Subject Improvement Score} = (\text{Subject Grade} - 1.0) \times 10
   ```
   *(Subjects needing higher improvement receive an automatic priority boost so weak subjects are addressed early).*

3. **Grade Weight Score (10.0 – 50.0):**  
   Multiplies the background weight of the assessment category by 10:
   ```math
   \text{Grade Weight Score} = \text{Assessment Weight} \times 10
   ```

4. **Workload Score:**  
   Factors in labor hours so multi-hour projects are not delayed:
   ```math
   \text{Workload Score} = \text{Estimated Hours} \times 2
   ```

---

## Assessment Hierarchy & Background Weights

The program maps user-entered `assessment_type` values to specific background weight values (`1.0` to `5.0`):

| Assessment Category | Mapped Weight | Priority Impact |
| :--- | :---: | :--- |
| Periodic Test / Quarterly Exam | **5.0** | Maximum (Term-end evaluation) |
| Alternative Assessment (AA) / Major Performance Task | **4.5** | High (Capstone output / Project) |
| Major Project / Portfolio | **4.0** | High (Multi-week assignment) |
| Long Test | **3.5** | Moderate-High (Scheduled unit test) |
| Laboratory Report / Practical Exam | **3.0** | Moderate (Technical documentation) |
| Class Presentation / Group Reporting | **2.5** | Moderate (Live performance) |
| Short Quiz / Summative Quiz | **2.0** | Moderate-Low (Lesson evaluation) |
| Seatwork / In-Class Activity | **1.5** | Low (Classroom practice) |
| Recitation / Oral Participation | **1.2** | Low (Spontaneous participation) |
| Homework / Daily Assignment | **1.0** | Baseline (Standard home study) |

---

## Dataset Structure (`/data`)

* **`data/students.json`**: Stores student profiles (`id`, `name`, `section`) and numeric grades across 11 subjects (`Math2`, `Math3`, `Biology1`, `Chem1`, `Physics1`, `Computer Science2`, `PEHM2`, `VE2`, `Social Science2`, `English2`, `Filipino2`) used to calculate each subject's improvement need.
* **`data/tasks.json`**: Stores coursework records (`id`, `title`, `subject`, `assessment_type`, `due_date`, `estimated_hours`, `status`) used to track deadlines, assessment types, and study hours.

---

## Getting Started

### Prerequisites
* Python 3.x installed on your environment.
* Standard Python runtime (`json`, `datetime` — no external `pip` dependencies required).

### Installation & Execution

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd cram-control_ComputerScience2
   ```

2. **Run the application:**
   ```bash
   python src/main.py
   ```

---

## Group CRAM-CONTROL (8 - Ilang-Ilang)
* Akisha Dane A. Gregorio
* Rhiane Andi L. Mijares
* Bella Margaux M. Peñaverde
* Jos Xian Princess G. Bueno
* Carmena Joy H. Ibañez
