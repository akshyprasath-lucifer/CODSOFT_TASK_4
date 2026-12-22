# File Backup and Recovery Management System

## About the Project

The File Backup and Recovery Management System is a Python-based web application developed for CODSOFT's Cloud Computing Internship – Task 4.

The main objective of this project is to provide a simple and efficient way to protect important files by creating compressed backups and restoring them whenever required. The application offers a web-based interface where users can manage backup operations and view previously created backup records.

## Key Functionalities

- **File Backup:** Creates backup copies of files stored in the source directory.
- **ZIP Compression:** Compresses files to reduce storage requirements.
- **Scheduled Backup:** Supports automatic backup operations at predefined intervals.
- **File Recovery:** Allows users to retrieve files from earlier backup archives.
- **Backup Tracking:** Maintains a record of backup activities using SQLite.
- **Cloud Synchronization:** Supports OneDrive synchronization for backup archives.

## Tools and Technologies

- Python – Application development
- Flask – Web framework
- SQLite – Backup record management
- APScheduler – Scheduling backup operations
- ZIP Module – File compression
- HTML and CSS – User interface
- Microsoft OneDrive – Cloud synchronization

## Directory Layout

```text
CODSOFT_TASK4/
│
├── app.py
├── requirements.txt
├── local_files/
├── restored_files/
└── backups/
```

## Setup Instructions

**Step 1:** Clone or download the project repository.

**Step 2:** Install the dependencies.

```bash
pip install -r requirements.txt
```

**Step 3:** Start the application.

```bash
python app.py
```

**Step 4:** Open the following address in your browser.

```text
http://127.0.0.1:5000
```

## Application Workflow

1. Place the required documents inside the source folder.
2. Open the web application.
3. Select the Create Backup option.
4. The application generates a compressed ZIP archive.
5. Backup information is recorded in the SQLite database.
6. Choose an available backup to restore the files.
7. Restored documents are saved in the recovery folder.

## Learning Outcomes

This project provides practical knowledge of Python web development, file handling, data compression, database operations, task scheduling, and cloud file synchronization.

## Internship Information

- Organization: CODSOFT
- Internship Domain: Cloud Computing
- Assigned Project: Task 4
- Project Title: Cloud Backup & Restore System

## Final Note

The project demonstrates how a simple backup management application can help organize file protection and recovery processes. It also provides hands-on experience in combining multiple Python technologies to develop a useful application.
