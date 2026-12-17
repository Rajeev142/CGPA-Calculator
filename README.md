# CGPA & SGPA Calculator

A Python-based CGPA and SGPA Calculator built using Streamlit that helps students calculate their Semester Grade Point Average (SGPA) and Cumulative Grade Point Average (CGPA) based on subject grades and credit points.

The application also generates a downloadable PDF marksheet containing student information, subject details, total credits, and calculated SGPA.

## Features

### SGPA Calculator
- Enter student details, including name, branch, and semester.
- Select the result publication date.
- Add up to 20 subjects.
- Enter subject code, subject name, and credits.
- Select grades and practical/theory type.
- Automatically calculate SGPA based on grade points and credits.
- Display a detailed marksheet summary.
- Download the SGPA marksheet in PDF format.

### CGPA Calculator
- Calculate CGPA across multiple semesters.
- Enter individual semester SGPA.
- Enter total credits for each semester.
- Calculate credit-weighted cumulative CGPA.
- Supports up to 12 semesters.

## Grading System

| Grade | Grade Point |
|---|---:|
| O | 10 |
| E | 9 |
| A | 8 |
| B | 7 |
| C | 6 |
| D | 5 |
| F | 0 |

## Calculation Formula

**SGPA Formula**

SGPA = Total (Credit × Grade Point) / Total Credits

**CGPA Formula**

CGPA = Total (Semester SGPA × Semester Credits) / Total Semester Credits

## Technology Stack

- Python
- Streamlit
- ReportLab
- Datetime
- Tempfile

## Project Structure

```text
CGPA-SGPA-Calculator/
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/your-username/CGPA-SGPA-Calculator.git
```

**2. Navigate to the project directory**

```bash
cd CGPA-SGPA-Calculator
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Run the application**

```bash
streamlit run app.py
```

The application will open in your default web browser.

## Dependencies

Create a `requirements.txt` file:

```text
streamlit
reportlab
```

## Application Interface

The application provides two separate sections:

- SGPA Calculator – For calculating semester-wise performance.
- CGPA Calculator – For calculating cumulative academic performance.

## Purpose

This project aims to simplify academic grade calculations by providing students with an easy-to-use interface for calculating SGPA and CGPA without manual calculations.

It also makes it easier to maintain and download semester-wise academic result summaries.

## Author

**Rajeev Kumar**

B.Tech – Computer Science and Engineering

GIFT Autonomous, Bhubaneswar
