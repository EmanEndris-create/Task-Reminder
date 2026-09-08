# Task Reminder

**Task Reminder** is a simple, secure task-management web app built to help users capture what needs to be done and receive email reminders before deadlines arrive. Create an account, add tasks with the context that matters, search your task list, and let the app keep watch in the background.

It is especially useful for students and busy individuals who want a lightweight way to organize assignments, projects, meetings, and personal to-dos without losing track of time-sensitive work.

## What it does

- Creates and authenticates user accounts with hashed passwords.
- Stores tasks with a title, category, type, description, and optional reminder date and time.
- Keeps each user’s tasks private behind JWT-based authentication.
- Searches a user’s tasks by task name, category, task type, or reminder time.
- Sends a welcome email when an account is created.
- Checks upcoming tasks every minute and sends each reminder once:
  - 1 day before the deadline
  - 1 hour before the deadline
  - 10 minutes before the deadline

## Built with

- **Backend:** Node.js and Express
- **Database:** MySQL with `mysql2`
- **Authentication:** JSON Web Tokens and bcrypt
- **Scheduling:** node-cron
- **Email:** Nodemailer with Gmail
- **Frontend:** HTML, CSS, and vanilla JavaScript

## Getting started

### Prerequisites

Have the following ready before starting:

- Node.js (current LTS recommended)
- MySQL Server
- A Gmail account with an app password for sending emails

### Installation

1. Clone this repository and open the project folder.

   ```bash
   git clone <your-repository-url>
   cd task-reminder
   ```

2. Install the project dependencies.

   ```bash
   npm install
   ```

3. Create a MySQL database. For example:

   ```sql
   CREATE DATABASE task_reminder;
   ```

4. Create a `.env` file in the project root and add your local credentials and secrets:

   ```env
   DB_HOST=localhost
   DB_USER=your_mysql_user
   DB_PASSWORD=your_mysql_password
   DB_NAME=task_reminder

   ACCESS_TOKEN_SECRET=replace_with_a_long_random_secret
   REFRESH_TOKEN_SECRET=replace_with_another_long_random_secret

   EMAIL_USER=your_gmail_address@gmail.com
   EMAIL_PASSWORD=your_gmail_app_password
   ```

   Do not commit this file or expose its values. For Gmail, use an app password rather than your regular account password.

5. Start the development server.

   ```bash
   npm run devStart
   ```

6. Open [http://localhost:8080](http://localhost:8080) in your browser.

The app creates its `Users` and `Tasks` tables automatically when the server starts.

## How to use it

1. Choose **Sign Up** and create an account. A welcome email is sent when email delivery is configured.
2. Sign in to access your private workspace.
3. Add a task, including an optional execution schedule.
4. Search your saved tasks by name, category, type, or scheduled time.
5. Keep the server running. The reminder worker checks scheduled tasks every minute and emails you as their deadlines approach.

## Project structure

```text
task-reminder/
├── app.js                    # Express server and API routes
├── database/
│   ├── pool.js               # MySQL connection pool
│   └── createTable.js        # Database schema setup
├── frontend/
│   ├── index.html            # Landing, sign-in, and sign-up page
│   ├── user.html             # Authenticated task workspace
│   └── *.css                 # Page styles
├── mail/
│   └── mailer.js             # Nodemailer configuration
├── reminder/
│   └── taskreminder.js       # Scheduled email reminder worker
├── script.js                 # Browser-side app behavior
└── package.json
```

## API overview

| Method | Route | Purpose | Authentication |
| --- | --- | --- | --- |
| `POST` | `/sign-up` | Creates an account and returns access and refresh tokens. | No |
| `POST` | `/sign-in` | Signs in an existing user and returns tokens. | No |
| `POST` | `/refresh-token` | Exchanges a refresh token for a new access token. | No |
| `POST` | `/add-task` | Creates a task for the signed-in user. | Bearer token |
| `GET` | `/search-task/:searchType/:searchValue` | Finds matching tasks belonging to the signed-in user. | Bearer token |

## Security notes

- Passwords are stored as bcrypt hashes, never as plain text.
- The app uses short-lived access tokens (15 minutes) and refresh tokens (7 days).
- Keep `.env` private. It contains database credentials, token secrets, and email credentials.
- Before deploying publicly, use HTTPS, validate and restrict search fields server-side, and add rate limiting and stronger error handling.

## Future ideas

- Edit, complete, and delete tasks
- In-app notifications and reminder preferences
- Recurring tasks
- Calendar integration
- Improved filtering, sorting, and task status views

## License

This project currently uses the ISC license. See `package.json` for the declared license information.
