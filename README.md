# CGPA & SGPA Calculator

A Python-based **CGPA & SGPA Calculator** developed using Streamlit to help students calculate their Semester Grade Point Average (SGPA) and Cumulative Grade Point Average (CGPA) easily and accurately.

The application provides separate calculators for semester-wise and cumulative academic performance. Students can enter their academic details, add subject information, select grades, specify credit points, and automatically calculate their SGPA.

It also generates a downloadable **PDF marksheet** containing student details, subject-wise information, total credits, and the calculated SGPA. The CGPA calculator allows students to calculate their cumulative performance by entering semester-wise SGPA and corresponding total credits.

The main objective of this project is to simplify academic grade calculations and provide students with a convenient way to maintain and review their academic performance.

## Features

### 1. SGPA Calculator

The SGPA Calculator helps students calculate their semester-wise academic performance based on subject credits and grade points.

**Student Information**
- Enter the student's full name.
- Select the academic branch or department.
- Specify the semester.
- Select the result publication date.

**Subject Information**
- Add up to 20 subjects for a semester.
- Enter the subject code.
- Enter the subject name.
- Specify the credit points assigned to each subject.
- Select the appropriate grade.
- Specify whether the subject is Theory or Practical.

**Automatic SGPA Calculation**
- Automatically retrieves grade points based on the selected grade.
- Calculates the credit-weighted grade points for every subject.
- Calculates the total semester credits.
- Computes the final SGPA using the standard credit-weighted formula.
- Displays the calculated result in a structured marksheet summary.

**PDF Marksheet Generation**
- Generate a downloadable PDF marksheet.
- Include student information such as name, branch, and semester.
- Display subject codes, subject names, credits, and grades.
- Show total credits and calculated SGPA.
- Maintain a structured academic result format for future reference.

### 2. CGPA Calculator

The CGPA Calculator helps students calculate their cumulative academic performance across multiple semesters.

**Semester Information**
- Enter individual semester SGPA values.
- Enter the corresponding total credits for each semester.
- Add semester-wise academic records.
- Supports calculations for up to 12 semesters.

**Automatic CGPA Calculation**
- Uses semester-wise SGPA and total credits.
- Calculates the weighted grade points for each semester.
- Adds the total credits across all semesters.
- Calculates the final CGPA using the credit-weighted formula.

This approach ensures that semesters with different credit totals are considered according to their respective academic weight.

### 3. User-Friendly Interface

- Built with Streamlit for an interactive web-based experience.
- Provides separate sections for SGPA and CGPA calculations.
- Allows students to enter academic information through simple input fields.
- Displays calculated results in an organized format.
- Makes academic grade calculations easier without requiring manual calculations.

## Grading System

The application uses the following grade-point mapping:

| Grade | Grade Point |
|---|---:|
| O | 10 |
| E | 9 |
| A | 8 |
| B | 7 |
| C | 6 |
| D | 5 |
| F | 0 |

Each selected grade is converted into its corresponding grade point, which is then used in the SGPA calculation.

## Calculation Formulas

### SGPA Formula

SGPA represents the weighted average of grade points earned in a particular semester.

**Formula:**

SGPA = Σ (Credit × Grade Point) / Σ Total Credits

Where:
- Credit represents the credit assigned to a subject.
- Grade Point represents the point corresponding to the obtained grade.
- Total Credits represents the sum of credits for all subjects.

**Example:**

Consider the following semester result:

| Subject | Credits | Grade | Grade Point | Credit × Grade Point |
|---|---:|---|---:|---:|
| Mathematics | 4 | O | 10 | 40 |
| Programming | 3 | A | 8 | 24 |
| Database | 3 | B | 7 | 21 |
| English | 2 | E | 9 | 18 |
| **Total** | **12** | | | **103** |

SGPA = 103 / 12

**SGPA = 8.58**

### CGPA Formula

CGPA represents the cumulative weighted average of SGPA across multiple semesters.

**Formula:**

CGPA = Σ (Semester SGPA × Semester Credits) / Σ Total Semester Credits

Where:
- Semester SGPA represents the SGPA obtained in a particular semester.
- Semester Credits represents the total credits for that semester.
- Total Semester Credits represents the sum of credits across all included semesters.

**Example:**

| Semester | SGPA | Total Credits | SGPA × Credits |
|---|---:|---:|---:|
| Semester 1 | 8.50 | 20 | 170 |
| Semester 2 | 9.00 | 22 | 198 |
| Semester 3 | 8.75 | 24 | 210 |
| **Total** | | **66** | **578** |

CGPA = 578 / 66

**CGPA = 8.76**

*Note: These are illustrative examples to explain the calculation process.*

## Technology Stack

The project uses the following technologies and Python libraries:

| Technology | Purpose |
|---|---|
| Python | Core programming language and calculation logic |
| Streamlit | Building the interactive web application |
| ReportLab | Generating downloadable PDF marksheets |
| Datetime | Handling result publication dates |
| Tempfile | Managing temporary files for PDF generation |

## Project Structure

```text
CGPA-SGPA-Calculator/
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

### File Description

- `app.py` – Contains the main Streamlit application, student input forms, SGPA and CGPA calculation logic, and PDF generation functionality.
- `requirements.txt` – Contains the Python dependencies required to run the application.
- `README.md` – Provides project documentation, features, formulas, and setup instructions.
- `.gitignore` – Specifies files and directories that should not be tracked by Git.

## Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure the following software is installed on your system:

- Python 3.9 or later
- pip (Python package manager)
- Git

### 1. Clone the Repository

Open your terminal or command prompt and execute:

```bash
git clone https://github.com/your-username/CGPA-SGPA-Calculator.git
```

### 2. Navigate to the Project Directory

```bash
cd CGPA-SGPA-Calculator
```

### 3. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate the virtual environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

Install all required Python packages:

```bash
pip install -r requirements.txt
```

### 5. Run the Application

Start the Streamlit application:

```bash
streamlit run app.py
```

After executing the command, Streamlit will provide a local URL. Open that URL in your web browser to access the application.

## Dependencies

The project requires the following Python libraries.

Create a `requirements.txt` file with:

```text
streamlit
reportlab
```

The `datetime` and `tempfile` modules are included in Python's standard library, so they do not require separate installation.

## Application Workflow

### SGPA Calculation Workflow

1. Open the SGPA Calculator section.
2. Enter student details, including name, branch, and semester.
3. Select the result publication date.
4. Add subject information.
5. Enter subject codes, names, and credit points.
6. Select the grade and subject type.
7. Calculate the SGPA.
8. Review the semester marksheet summary.
9. Download the generated PDF marksheet.

### CGPA Calculation Workflow

1. Open the CGPA Calculator section.
2. Enter the SGPA obtained in each semester.
3. Enter the corresponding semester credit points.
4. Add the required semester records.
5. Calculate the cumulative CGPA.
6. Review the final CGPA result.

## Application Interface

The application is organized into two main calculation sections:

**SGPA Calculator**
- Student academic information.
- Subject-wise grade and credit entry.
- Automatic SGPA calculation.
- Detailed marksheet summary.
- Downloadable PDF marksheet.

**CGPA Calculator**
- Semester-wise SGPA input.
- Semester credit input.
- Credit-weighted CGPA calculation.
- Cumulative academic performance summary.

## Learning Outcomes

Through this project, I explored and implemented several concepts:

- Python programming and application development.
- Building interactive web applications using Streamlit.
- Implementing mathematical calculations using Python.
- Working with lists, variables, functions, and conditional logic.
- Handling user inputs and academic data.
- Generating PDF documents using ReportLab.
- Working with dates and temporary files.
- Organizing and documenting a Python project.

## Future Enhancements

Some possible improvements for future versions include:

- Add student login and personalized academic records.
- Store semester-wise results in a database.
- Allow students to save and retrieve previous calculations.
- Add support for multiple grading systems.
- Provide semester-wise performance charts.
- Add CGPA-to-percentage conversion based on institution-specific rules.
- Improve PDF marksheet formatting and customization.
- Add validation for invalid grades, credits, and SGPA values.

## Purpose

The purpose of this project is to make academic grade calculations simple, accessible, and efficient for students.

Instead of calculating grade points and semester averages manually, students can enter their subject details and receive their SGPA and CGPA automatically.

The downloadable PDF marksheet also provides a convenient way to save and maintain semester-wise academic result summaries.

## Author

**Rajeev Kumar**

B.Tech – Computer Science and Engineering  
GIFT Autonomous, Bhubaneswar

GitHub: https://github.com/Rajeev142/  
LinkedIn: https://www.linkedin.com/in/rajeev-kumar-246539337/

---

If you find this project useful, feel free to explore the repository and share your feedback.
