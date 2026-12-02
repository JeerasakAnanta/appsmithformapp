# appsmithformapp

A leave request management application built with [Appsmith](https://github.com/appsmithorg/appsmith) and stored in this repository through Appsmith Git sync. Employees sign in, submit leave requests (optionally with an attachment) and review their history, while approvers review and approve or reject requests from a dashboard.

## Features

- **Login** page with email and password validation; the session is kept in the Appsmith client store.
- **Dashboard** showing the signed-in user's five most recent leave requests, guarded by an authentication check.
- **Leave form** with leave type, start and end dates, reason and attachment upload. It validates input, calculates the total number of days and submits the request.
- **Leave history** page with queries to list, insert and update leave requests.
- **Approver dashboard** listing all requests, with approve and reject actions (including a rejection reason) and a document viewer for attachments.

## Tech stack

- Appsmith (pages, widgets, queries and JS objects exported as JSON/JS files)
- MySQL datasource (`datasources/Mysql.json`)
- S3-compatible object storage datasource used for attachment upload (`UploadToMinIO`)
- JavaScript for page logic (`Auth`, `AuthMiddleware`, `JSObject1`)

## Project structure

```
.
├── application.json        # Appsmith application definition
├── metadata.json           # Export format versions
├── theme.json              # Application theme
├── datasources/            # Datasource definitions (Mysql, UploadToMinIO)
└── pages/
    ├── Login/
    ├── Dashboard/
    ├── Leaveform/
    ├── LeaveHistory/
    └── ApproverDashboard/  # each page: widgets/, queries/, jsobjects/
```

## Installation

1. Run an Appsmith instance (cloud or self-hosted, see the [Appsmith docs](https://docs.appsmith.com/)).
2. Create a new application and choose **Import from Git repository**, pointing to this repository.
3. Configure the datasources in Appsmith. Connection details and credentials are not stored in this repository:
   - `Mysql`: a MySQL database containing a `leave_requests` table (queries reference columns such as `employee_name`, `leave_type`, `start_date`, `total_days`, `status` and `created_at`).
   - `UploadToMinIO`: an S3-compatible bucket for attachments.
4. Point the `LoginAPI` query on the Login page at your own authentication API.

## Usage

Open the application in Appsmith and sign in. Use the Leave form to submit a request, the history page to see your requests, and the approver dashboard to approve or reject them.

TODO: the database schema and the authentication backend contract are not part of this repository and are not documented here.
