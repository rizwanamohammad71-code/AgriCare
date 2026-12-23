# AgriCare – Tech Stack and Project Structure

## Tech Stack
- Frontend: HTML, CSS, JavaScript
- Backend: Python, Flask
- Database: SQLite (for development), MySQL (for production)
- Authentication: Session-based login, Password hashing
- File Upload: Crop photo upload to uploads folder
- Version Control: Git and GitHub
- Deployment: Render / Railway

## Why This Stack?
- HTML, CSS, JavaScript: Simple and responsive UI for farmers
- Flask: Lightweight and easy Python backend
- SQLite/MySQL: Structured data for users, reports and recommendations
- GitHub: Code storage and version control

## Project Structure
AgriCare/
├── app.py
├── requirements.txt
├── README.md
├── Requirement-Document.md
├── Use-Cases.md
├── Wireframes.md
├── Database-Schema.md
├── Tech-Stack.md
├── database.db
├── static/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   └── uploads/
└── templates/
    ├── index.html
    ├── register.html
    ├── login.html
    ├── forgot_password.html
    ├── farmer_dashboard.html
    ├── create_report.html
    ├── my_reports.html
    ├── report_details.html
    ├── expert_dashboard.html
    ├── expert_report.html
    └── admin_dashboard.html
