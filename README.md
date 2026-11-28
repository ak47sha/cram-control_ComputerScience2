# 📊 C.R.A.M. Control
**Classwork Resource & Assessment Mapping Dashboard**  
*Computer Science 2 Project | [Insert group name‼️] — 8 - Ilang-Ilang*

---

## 📖 Overview
High school students balance 8 to 13 academic subjects simultaneously, each with different grading weights, difficulty levels, and deadlines. Standard to-do lists show *when* assignments are due, but they treat every task equally—causing students to prioritize easy, low-stakes homework over high-impact assessments until the last minute.

**C.R.A.M. Control** is a Python-based student task tracker and study priority dashboard powered by a custom `data/tasks.json` dataset. It calculates a dynamic **Priority Score** for each active task based on deadline urgency, assessment weight, and estimated study hours, turning chaotic homework lists into an actionable, ranked daily study agenda.

---

## ✨ Key Features
1. **Sorted Daily Study Agenda:** Automatically ranks pending assignments (`Not Started` and `In Progress`) from highest priority score to lowest so you always know what to tackle first.
2. **Automated Priority Score Engine:** Evaluates each task using three weighted factors:
   * **Urgency:** Days remaining until `due_date`
   * **Assessment Impact:** Weight multiplier based on `assessment_type` (e.g., *Periodic Test*, *Alternative Assessment*, *Major Project*, *Lab Report*, *Homework*)
   * **Workload:** Estimated completion time in hours (`estimated_hours`)
3. **Full Task Management (CRUD):** Add new assignments, edit existing task details or completion status, view/filter tasks by subject or status, and delete records—saving every change directly to `data/tasks.json`.
4. **Workload & Study Time Budgeter:** Sums total remaining study hours across all pending tasks, breaks down hours per subject, and highlights heavy deadline clusters to prevent burnout.

---

## 📂 Repository Structure
```text
├── data/
│   └── tasks.json              # JSON dataset storing student coursework records
├── docs/
│   └── Proposal.md    # Project proposal, data schema, pseudocode, and flowchart
├── main.py                     # Main Python dashboard application‼️‼️
└── README.md                   # Project documentation
```

---

## 🗂️ Dataset Schema (`data/tasks.json`)
Each task record in `data/tasks.json` follows this structure:
```json
{
  "id": 1,
  "title": "CS2 Project Proposal",
  "subject": "Computer Science 2",
  "assessment_type": "Major Project",
  "due_date": "2026-12-04",
  "estimated_hours": 3.0,
  "status": "In Progress"
}
```

---

## 🚀 How to Run
1. **Clone the repository:**
   ```bash
   git clone https://github.com<your-repo-name>.git
   cd <your-repo-name>   ‼️‼️‼️change "your-repo-name"
   ```
2. **Run the application (Python 3.8+):**
   ```bash
   python main.py
   ```
