# Task Reminder

Task Reminder is a web app for organizing tasks and receiving email reminders before their deadlines. Create an account, add tasks, and search your saved tasks from a browser.

This project is suitable for learning how a small web application connects a browser, a Node.js server, a MySQL database, and an email service.

## Features

- Create an account and sign in.
- Add tasks with a title, category, type, description, and optional deadline.
- Search your tasks by title, category, type, or deadline.
- Receive email reminders one day, one hour, and ten minutes before a task deadline.
- Keep each user's tasks separate using token-based authentication.

## How the app is built

- **Server:** Node.js and Express
- **Database:** MySQL, using `mysql2`
- **Web pages:** HTML, CSS, and JavaScript
- **Authentication:** JSON Web Tokens (JWT) and bcrypt password hashing
- **Scheduled reminders:** `node-cron`
- **Email:** Nodemailer and Gmail

## Before you begin

Install or prepare the following:

- [Node.js](https://nodejs.org/) (the current LTS version is recommended; npm is included with Node.js)
- MySQL Server, running on your computer
- A Gmail account and Gmail app password if you want to send welcome and reminder emails

You can run the app without configuring email, but email notifications will not work.

## Set up the project

### 1. Download the project

Open a terminal and replace `<repository-url>` with the URL of this repository:

```bash
git clone <repository-url>
cd Task-Reminder
```

If you already have the project files, open a terminal in the project folder instead.

### 2. Install dependencies

```bash
npm install
```

### 3. Create a MySQL database

Start MySQL, connect to it using your preferred MySQL client, and run:

```sql
CREATE DATABASE task_reminder;
```

The app creates the `Users` and `Tasks` tables the first time it starts.

### 4. Configure environment variables

Create a file named `.env` in the project folder (next to `package.json`) and add your local settings:

```env
MYSQLHOST=localhost
MYSQLUSER=your_mysql_username
MYSQLPASSWORD=your_mysql_password
MYSQLDATABASE=task_reminder

ACCESS_TOKEN_SECRET=replace_with_a_long_random_secret
REFRESH_TOKEN_SECRET=replace_with_another_long_random_secret

EMAIL_USER=your_gmail_address@gmail.com
EMAIL_PASSWORD=your_gmail_app_password
```

Replace the example values with your own. The email settings are optional if you do not need email notifications. For Gmail, use an [app password](https://support.google.com/accounts/answer/185833), not your regular Gmail password.

Keep `.env` private. Do not share it or commit it to source control. For a local MySQL server using its default port, leave `MYSQLPORT` unset. The app uses that variable for both the MySQL connection and the web server port, so a custom MySQL port also changes the web server port.

### 5. Point the browser app to your local server

The browser code currently sends requests to the deployed API. To use the server running on your computer, open `frontend/script.js` and change the `API_URL` value near the top of the file to:

```js
const API_URL = 'http://localhost:3000';
```

### 6. Start the app

```bash
npm run devStart
```

When the server is running, open [http://localhost:3000](http://localhost:3000) in your browser. Keep the terminal and server running while you use the app.

To stop the server, press `Ctrl+C` in the terminal.

## Use the app

1. Select **Sign Up** and create an account.
2. Sign in with your email and password.
3. Add a task. A deadline is optional; reminders are sent only for tasks with a deadline.
4. Search your saved tasks using the search controls.
5. Leave the app's server running so it can check for upcoming reminders.

The reminder service checks tasks once a minute. It sends each reminder once when the deadline is within that reminder's time window and has not passed.

## Project files

```text
Task-Reminder/
├── app.js                    # Express server and API routes
├── database/
│   ├── pool.js               # MySQL connection
│   └── createTable.js        # Creates the database tables
├── frontend/
│   ├── index.html            # Sign-in and sign-up page
│   ├── user.html             # Task workspace
│   ├── script.js             # Browser-side behavior
│   └── *.css                 # Page styles
├── mail/
│   └── mailer.js             # Email service configuration
├── reminder/
│   └── taskreminder.js       # Scheduled reminder checks
├── package.json              # Project dependencies and commands
└── .env                      # Your local settings (create this yourself)
```

## API overview

The server provides these routes:

| Method | Route | What it does | Sign-in required |
| --- | --- | --- | --- |
| `POST` | `/sign-up` | Creates an account. | No |
| `POST` | `/sign-in` | Signs in to an account. | No |
| `POST` | `/refresh-token` | Uses a refresh token to get a new access token. | No |
| `POST` | `/add-task` | Adds a task for the signed-in user. | Yes |
| `GET` | `/search-task/:searchType/:searchValue` | Searches the signed-in user's tasks. | Yes |

For protected routes, send the access token in the `Authorization` header as `Bearer <access-token>`.

## Troubleshooting

- **The app cannot connect to MySQL:** Confirm MySQL is running and that `MYSQLHOST`, `MYSQLUSER`, `MYSQLPASSWORD`, and `MYSQLDATABASE` in `.env` match your local setup.
- **The database does not exist:** Create it by running `CREATE DATABASE task_reminder;` in MySQL.
- **The app cannot start:** Check that dependencies are installed with `npm install` and that the terminal is in the project folder.
- **Emails are not arriving:** Confirm the Gmail address and app password in `.env`. Email sending also depends on Gmail accepting the account's app-password configuration.
- **Port 3000 is already in use:** Stop the other app using that port. Note that `MYSQLPORT` also controls the web server port in the current implementation.

## Security

- Passwords are stored as bcrypt hashes.
- Access tokens expire after 15 minutes; refresh tokens expire after 7 days.
- Use long, private values for both token secrets, and never publish your `.env` file.
- This project is intended for learning and local development. Before deploying it publicly, review and strengthen its security, including HTTPS, input validation, and request rate limiting.

## License

This project is licensed under the ISC license. See the `license` field in `package.json`.
