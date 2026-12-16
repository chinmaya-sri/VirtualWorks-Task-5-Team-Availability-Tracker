# Team Availability Tracker

A responsive web application built using Flask, SQLite, HTML, CSS, and JavaScript to manage team members' availability. It allows users to view team members, update their availability, and save changes permanently in a database.

## Screenshots

### Desktop View
![Desktop Screenshot](./desktop-screenshot.png)

### Mobile View
![Mobile Screenshot](./mobile-screenshot.png)

## Features

- Displays 8 sample team members.
- Shows each member's name and role.
- Green cards indicate available members.
- Grey cards indicate unavailable members.
- Availability can be updated using toggle switches.
- Saves availability changes in an SQLite database.
- Displays the total number of available members.
- Updates the dashboard only after server confirmation.
- Restores the previous toggle state if a request fails.
- Responsive design for desktop and mobile devices.

## Technologies Used

- Python
- Flask
- SQLite
- HTML5
- CSS3
- JavaScript
- Fetch API

## Installation and Setup

### Requirements
- Python 3.10 or newer
- VS Code
- Web browser

### Windows (PowerShell)

1. Open the project folder in VS Code.
2. Open the terminal.
3. Navigate to the starter folder:

```powershell
cd starter
```

4. Create a virtual environment:

```powershell
python -m venv .venv
```

5. Install dependencies:

```powershell
.venv\Scripts\python -m pip install -r requirements.txt
```

6. Run the application:

```powershell
.venv\Scripts\python app.py
```

7. Open the application in your browser:

`http://127.0.0.1:5000`

## API Documentation

| Method | Endpoint | Description |
|---|---|---|
| GET | `/members` | Retrieves all team members |
| PATCH | `/members/<id>` | Updates a member's availability |

### Example PATCH Request

```json
{
  "available": true
}
```

### Response Status Codes

- 200 – Successful request
- 400 – Invalid request data
- 404 – Member not found
- 500 – Server error

## Testing

The application was tested using the provided `check_members.py` checker.

### Test Results

- GET members API – Passed
- PATCH availability API – Passed
- Database persistence – Passed
- Boolean validation – Passed
- Invalid request handling – Passed
- Unknown member handling – Passed
- Original availability restoration – Passed

**Final Result: 13 Passed, 0 Failed**

Failure handling was also tested using the `FAIL_PATCH=1` mode.

## Project Structure

```text
Team-Availability-Tracker/
│
├── starter/
│   ├── app.py
│   ├── members.json
│   ├── requirements.txt
│   └── static/
│       ├── index.html
│       ├── app.js
│       └── style.css
│
├── desktop-screenshot.png
├── mobile-screenshot.png
├── README.md
├── README.txt
├── README_template.md
├── api_contract.md
├── check_members.py
├── confirmed_update.png
├── failure_testing.md
└── mobile_checklist.md
```

## What I Learned

- Developing REST APIs using Flask.
- Connecting Flask applications with SQLite databases.
- Implementing GET and PATCH requests.
- Using JavaScript Fetch API.
- Handling asynchronous server responses.
- Validating user input and handling errors.
- Testing database persistence.
- Building responsive web applications.

## Credits

Developed as part of the VirtualWorks Full Stack Development Internship.

Sample member data and starter files were provided by VirtualWorks.