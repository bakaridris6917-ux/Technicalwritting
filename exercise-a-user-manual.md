Exercise A: User Manual Procedure
How to Create and Activate a Python Virtual Environment and Install a Package
By the end of this procedure you will have an isolated Python environment on your computer with the requests package installed inside it. A virtual environment keeps one project's packages separate from every other project and from your system Python, so installing or upgrading a package in one project cannot break another.
The commands below are written for Windows PowerShell. If you use macOS or Linux, the only change is Step 6, which is noted there.
Prerequisites
Before you start, make sure you have all of the following:
• A computer running Windows 10 or later, macOS, or Linux.
• Python 3.8 or later installed. During installation on Windows, the box labelled "Add Python to PATH" must have been ticked.
• An internet connection, because pip downloads packages from the Python Package Index (PyPI).
• Permission to create folders in your user directory (for example, Documents).
• Knowing how to open a terminal: PowerShell on Windows, or Terminal on macOS and Linux.
• About 10 minutes.
Procedure
1.  Open a terminal. Press the Windows key, type PowerShell, and press Enter.
    Expected result: A window opens showing a prompt that ends with >, such as PS C:\Users\YourName>.
2.  Check that Python is installed. Type python --version and press Enter.
    Expected result: The terminal prints a version number, for example Python 3.12.1. Any version from 3.8 upward is fine.
3.  Create a project folder. Type mkdir venv-demo and press Enter.
    Expected result: A short listing of the new folder appears (or nothing at all). A folder named venv-demo now exists in your current location.
4.  Move into the project folder. Type cd venv-demo and press Enter.
    Expected result: The prompt now ends with venv-demo>, for example PS C:\Users\YourName\venv-demo>.
5.  Create the virtual environment. Type python -m venv venv and press Enter.
    Expected result: The terminal pauses for a few seconds and then returns to the prompt without printing anything. A new folder named venv now exists inside venv-demo. (The first venv is the Python module; the second is the name you are giving the folder.)
6.  Activate the virtual environment. Type .\venv\Scripts\Activate.ps1 and press Enter. On macOS or Linux, type source venv/bin/activate instead.
    Expected result: The prompt now begins with (venv), for example (venv) PS C:\Users\YourName\venv-demo>. See Figure 1.
    Figure 1 (screenshot description). A full-window screenshot of the PowerShell window directly after Step 6. It should show the command .\venv\Scripts\Activate.ps1 on one line and the next prompt line starting with (venv) in front of the usual path. Draw a red box around the (venv) prefix and add the caption: "The (venv) prefix confirms the environment is active." The screenshot should also show the earlier lines for python -m venv venv and cd venv-demo so the reader can see the order of commands.
7.  Confirm that pip belongs to the environment. Type pip --version and press Enter.
    Expected result: The output includes a file path that contains venv-demo\venv, for example pip 24.0 from C:\Users\YourName\venv-demo\venv\Lib\site-packages\pip (python 3.12). This shows that pip is installing into the environment and not into your system Python.
8.  Install the package. Type pip install requests and press Enter.
    Expected result: Several lines of download progress appear. The last line begins with Successfully installed and lists requests along with a few supporting packages.
9.  List the installed packages. Type pip list and press Enter.
    Expected result: A table of package names and versions appears, and requests is one of the rows.
10.  Test that the package works. Type python -c "import requests; print(requests.__version__)" and press Enter.
     Expected result: The terminal prints the installed version number of requests (for example 2.31.0) and no error message.
11.  Deactivate the environment. Type deactivate and press Enter.
     Expected result: The (venv) prefix disappears from the prompt. The venv folder and the installed package remain on disk; you can re-activate them any time by repeating Step 6 from inside venv-demo.
Troubleshooting
Problem: Step 6 fails with the message "running scripts is disabled on this system" (Windows only).
This is the most common error beginners meet. By default, Windows PowerShell blocks scripts, and the activation file is a script.
Fix:
1.  Type Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned and press Enter.
2.  When asked to confirm, type Y and press Enter.
3.  Repeat Step 6.
The change applies only to your own user account and still blocks unsigned scripts downloaded from the internet. If you cannot change the policy (for example, on a school computer), open Command Prompt instead of PowerShell and activate with venv\Scripts\activate.bat.
Exercise B: API Reference Entry
Create a Task
POST /v1/projects/{project_id}/tasks
Creates a new task inside a project and returns the saved task. The task starts with the status todo. The caller must be signed in and must be a member of the project with permission to create tasks.
Base URL: https://api.taskflow.example
Description
Use this endpoint when a user adds a new piece of work to a project. Each task has a title, an optional description, one assignee, a due date, and a priority of low, medium, or high. The assignee must already be a member of the same project. By default, the assignee receives an email notification; you can turn this off with the notify query parameter.
Request Headers
Header
Required
Value
Description
Authorization
Yes
Bearer <access_token>
The OAuth 2.0 access token of the user creating the task. Tokens expire after 60 minutes.
Content-Type
Yes
application/json
Tells the server the request body is JSON.
Accept
No
application/json
The response is always JSON. You may omit this header.
Path Parameters
Name
Type
Required
Description
project_id
string
Yes
The unique ID of the project that will contain the task, for example prj_8f3a2c.
Query Parameters
Name
Type
Required
Description
notify
boolean
No
If true, the assignee is emailed when the task is created. Defaults to true. Set to false when creating tasks in bulk.
Request Body Parameters
The body must be a single JSON object with the fields below. Unknown fields are ignored.
Name
Type
Required
Description
title
string
Yes
A short name for the task. Must be 1 to 200 characters after leading and trailing spaces are removed.
description
string
No
Longer details about the task. Up to 5,000 characters. Plain text only. Defaults to an empty string.
assignee_id
string
Yes
The ID of the user who is responsible for the task, for example usr_41b7d9. The user must be a member of the project.
due_date
string (date)
Yes
The date the task is due, in YYYY-MM-DD format (ISO 8601). Must be today or a future date, in UTC.
priority
string (enum)
Yes
One of low, medium, or high. Values are case-sensitive and must be lowercase.
Example Request
curl -X POST "https://api.taskflow.example/v1/projects/prj_8f3a2c/tasks?notify=true" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "Content-Type: application/json" \
  -d @task.json
Request body (task.json):
{
  "title": "Prepare sprint review slides",
  "description": "Summarise completed stories and open risks for the Friday sprint review.",
  "assignee_id": "usr_41b7d9",
  "due_date": "2026-12-04",
  "priority": "high"
}
Response Codes
Code
Name
When it occurs
201
Created
The task was created. The response body contains the new task, and the Location header holds its URL.
400
Bad Request
The request body is not valid JSON, is empty, or is not a JSON object. Fix the syntax and try again.
401
Unauthorized
The Authorization header is missing, malformed, or contains an expired or revoked token. Sign in again to get a new token.
403
Forbidden
The token is valid, but the user is not a member of this project or does not have permission to create tasks in it.
404
Not Found
No project exists with the given project_id, or the user is not allowed to know that it exists.
415
Unsupported Media Type
The Content-Type header is missing or is not application/json.
422
Unprocessable Entity
The JSON is well formed, but a field is invalid. Examples: title is empty or too long, priority is not low, medium or high, due_date is in the past or not in YYYY-MM-DD format, or assignee_id does not belong to a member of the project. The response lists each problem.
429
Too Many Requests
The user has exceeded 100 requests per minute. Wait the number of seconds given in the Retry-After header, then retry.
500
Internal Server Error
An unexpected error occurred on the server. The task was not created. Retry after a short delay, and contact support with the request_id if the error continues.
503
Service Unavailable
The service is temporarily down for maintenance or overloaded. Retry after a short delay.
Example Successful Response
Status: 201 Created
Headers:
Content-Type: application/json
Location: https://api.taskflow.example/v1/projects/prj_8f3a2c/tasks/tsk_5d92e1
Body:
{
  "id": "tsk_5d92e1",
  "project_id": "prj_8f3a2c",
  "title": "Prepare sprint review slides",
  "description": "Summarise completed stories and open risks for the Friday sprint review.",
  "status": "todo",
  "priority": "high",
  "due_date": "2026-12-04",
  "assignee": {
    "id": "usr_41b7d9",
    "name": "Amina Hassan"
  },
  "created_by": "usr_09c3f2",
  "created_at": "2026-11-30T15:24:08Z",
  "updated_at": "2026-11-30T15:24:08Z"
}
Field
Type
Description
id
string
Unique ID of the new task.
project_id
string
ID of the project that contains the task.
title, description
string
The values you sent (the title is trimmed of extra spaces).
status
string
Always todo for a new task.
priority
string
low, medium, or high.
due_date
string (date)
The due date, in YYYY-MM-DD format.
assignee
object
The assignee's id and display name.
created_by
string
ID of the user who made the request.
created_at, updated_at
string (datetime)
UTC timestamps in ISO 8601 format. They are equal when the task is first created.
Example Error Response
Status: 422 Unprocessable Entity, returned when priority is urgent and due_date is in the past.
{
  "error": {
    "code": "validation_failed",
    "message": "One or more fields are invalid.",
    "details": [
      {
        "field": "priority",
        "message": "Must be one of: low, medium, high."
      },
      {
        "field": "due_date",
        "message": "Must be today or a future date."
      }
    ],
    "request_id": "req_7a1c44d0"
  }
}
