Integrated Python-Based Productivity Management System

An end-to-end, single-file Python Command-Line Interface (CLI) and data analytics suite designed to solve fragmented task tracking and improve personal workload visibility. The application integrates full CRUD task lifecycle management, atomic JSON persistence, Pandas-driven completion analytics, and automated Matplotlib dashboard generation.

Key Features

Full CRUD Task Lifecycle: Create, view, update, search/filter, and delete tasks through an interactive, validated 8-option menu loop.

Automated Overdue Risk Detection: Dynamically flags pending or in-progress tasks whose due dates precede the current system date (OVERDUE).

Atomic JSON Persistence: Stores task data in a structured UTF-8 repository (tasks_data.json) using os.replace() to prevent data corruption during interrupted writes. Auto-bootstraps with sample records on first launch.

Pandas Trend & Workload Analytics: Converts task records into a Pandas DataFrame to calculate completion velocity, effort realization rates, overdue counts, category workload distributions, and daily deep-work throughput.

Multi-Panel Visual Reporting: Generates a high-resolution (150 DPI) three-panel Matplotlib summary dashboard (productivity_insights.png) comparing daily completed hours, category effort distribution, and overall task status breakdown.

Defensive Input Validation: Enforces strict type, range, enum, and date-logic boundaries using custom ValueError and KeyError gates so invalid inputs never crash the session.

Technology Stack

Language: Python 3.10+

Standard Library: json, os, uuid, datetime

Data Analytics & Visualization: pandas, matplotlib

Project Structure

├── taskflow_analytics.py      # Main integrated CLI & analytics application
├── tasks_data.json            # Auto-generated JSON database (8 sample tasks on init)
├── productivity_insights.png  # Exported 3-panel Matplotlib analytics dashboard
└── README.md                  # Project documentation and setup guide


Installation & Setup

Clone the repository:

git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name


Install required dependencies:
Ensure you have Python 3.10 or higher installed, then install pandas and matplotlib:

pip install pandas matplotlib


Usage Guide

Run the application from your terminal:

python taskflow_analytics.py


Interactive Menu Options

Once launched, select from the following 8 operational modes:

Display All Tasks: View formatted task tables with priority weights and real-time overdue flags.

Add New Task: Create a validated task entry (auto-assigns a unique 6-character hex ID like TSK-A1B2).

Update Task Status/Fields: Modify task progress (Pending, In Progress, Completed) with automatic completion date stamping.

Delete Task: Remove a task record by its unique Task ID.

Search / Filter Tasks: Query tasks by category, priority, or status.

Run Pandas Productivity Summary: Output statistical completion rates, effort realization metrics, and category breakdowns to the console.

Generate Visual Insights Chart: Export the multi-panel visual dashboard to productivity_insights.png.

Exit Application: Safely close the session.

Task Data Schema

Every task record is stored as a strongly typed JSON object containing nine standardized attributes:

Field Name

Data Type

Validation Rules & Allowed Values

task_id

str

Auto-generated uppercase hex ID (e.g., TSK-101A)

title

str

Non-empty string between 3 and 80 characters

category

str

Work, Study, Personal, Health, Finance

priority

str

High (weight 3), Medium (weight 2), Low (weight 1)

status

str

Pending, In Progress, Completed

est_hours

float

Positive float between 0.25 and 40.0

created_date

str

ISO-8601 date string (YYYY-MM-DD)

due_date

str

ISO-8601 date string (YYYY-MM-DD $\ge$ created_date)

completed_date

str | None

ISO-8601 date string when Completed, otherwise null# Python_Capstone
