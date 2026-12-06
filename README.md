# FinTrack - Personal Finance & Expense Management System

A full stack MERN application (MongoDB, Express, React, Node.js) to track income and expenses, set monthly budgets, manage savings goals and view analytics and reports. Built as a BCA Full Stack Development Capstone Project.

## Features

| Area | What you can do |
|------|-----------------|
| Authentication | Register, log in, log out, JWT sessions, bcrypt password hashing, protected routes, profile and password update |
| Dashboard | Total income, total expenses, balance, monthly savings, monthly budget progress, recent transactions, income vs expense bar chart, category pie chart, 6-month trend line chart |
| Transactions | Add, edit, delete, search, filter by type / category / date range, pagination, totals for the current filter |
| Budgets | Monthly budgets per category (or "Overall"), progress bars, warning at 80%, exceeded alert, edit and delete |
| Savings goals | Create goals with a target and deadline, add savings, track progress, edit and delete |
| Reports | Monthly and yearly income / expense tables, category-wise analysis, savings summary, **CSV download** |
| Extras | Dark / light mode, financial tips, budget alerts on the dashboard, demo data seeder |

Every number on every page is calculated by the backend from MongoDB. There is no fake data in the application.

## Tech stack

- **Frontend:** React 18, Vite, React Router DOM, Axios, Tailwind CSS, Recharts, Lucide React
- **Backend:** Node.js, Express, JWT, bcryptjs, express-validator, helmet, cors, express-rate-limit, dotenv, nodemon
- **Database:** MongoDB Atlas with Mongoose

## Project structure

```
fintrack/
  package.json            root scripts (run both servers)
  render.yaml             Render blueprint for the backend
  server/
    server.js             app entry, middleware, routes, /api/health
    config/db.js          MongoDB connection
    models/               User, Transaction, Budget, SavingsGoal
    controllers/          auth, transaction, budget, goal, dashboard, report
    routes/               REST routes with validation rules
    middleware/           auth (JWT), validate, error handler
    utils/                helpers, constants, budget calculation, seed.js
    .env.example
  client/
    vite.config.js        dev proxy: /api -> http://localhost:5000
    vercel.json           SPA rewrite for Vercel
    src/
      components/         Sidebar, Navbar, StatCard, TransactionTable, Charts, Modal, Notification, ...
      pages/              12 pages (Landing, Login, Register, Dashboard, ...)
      layouts/            AppLayout (sidebar + navbar)
      context/            Auth, Theme, Notification
      services/           Axios instance and API functions
      hooks/ utils/
```

## Run it on your laptop (Windows 11, PowerShell)

**Requirements:** Node.js 18 or newer (check with `node -v`) and a free MongoDB Atlas account.

### 1. Install dependencies

Open the project folder in VS Code, open a terminal (Ctrl + `) and run:

```powershell
npm install
npm run install-all
```

If PowerShell says *"npm.ps1 cannot be loaded because running scripts is disabled"*, run this once and try again:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### 2. Set up MongoDB Atlas (free)

1. Go to https://www.mongodb.com/cloud/atlas and create a free account.
2. Create a **free M0 cluster** (any region, for example Mumbai).
3. **Database Access** -> *Add New Database User* -> choose a username and password. Use letters and numbers only in the password, so you do not need to encode special characters. Give it *Read and write to any database*.
4. **Network Access** -> *Add IP Address* -> *Allow access from anywhere* (`0.0.0.0/0`). This is fine for a student project.
5. **Database** -> *Connect* -> *Drivers* -> copy the connection string. It looks like:
   `mongodb+srv://USERNAME:PASSWORD@cluster0.abcde.mongodb.net/?retryWrites=true&w=majority`
6. Replace `USERNAME` and `PASSWORD`, and add the database name `fintrack` before the `?`:
   `mongodb+srv://USERNAME:PASSWORD@cluster0.abcde.mongodb.net/fintrack?retryWrites=true&w=majority`

### 3. Create the server environment file

```powershell
Copy-Item server\.env.example server\.env
```

Open `server/.env` and fill it in:

```
PORT=5000
NODE_ENV=development
MONGO_URI=<your connection string from step 2>
JWT_SECRET=<a long random string>
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
```

Generate a strong `JWT_SECRET` with:

```powershell
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Never commit `server/.env` to GitHub. It is already listed in `.gitignore`.

### 4. Start the app

```powershell
npm run dev
```

- Frontend: http://localhost:5173
- Backend: http://localhost:5000
- Health check: http://localhost:5000/api/health (should show `"database": "connected"`)

### 5. Optional: load demo data

```powershell
npm run seed
```

This creates the account **demo@fintrack.com / Demo@123** with six months of transactions, budgets and savings goals, so the charts are not empty during your demo. You can also just register your own account.

## REST API

All routes except register, login and health need the header `Authorization: Bearer <token>`.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/health | Server and database status |
| POST | /api/auth/register | Create account |
| POST | /api/auth/login | Log in |
| GET | /api/auth/me | Current user |
| PUT | /api/auth/profile | Update name and email |
| PUT | /api/auth/password | Change password |
| GET | /api/transactions | List with `search`, `type`, `category`, `startDate`, `endDate`, `page`, `limit` |
| POST | /api/transactions | Create |
| GET / PUT / DELETE | /api/transactions/:id | Read, update, delete |
| GET | /api/budgets?month=&year= | Budgets with spent amount, percent and status |
| POST | /api/budgets | Create |
| PUT / DELETE | /api/budgets/:id | Update amount, delete |
| GET / POST | /api/goals | List, create |
| PUT / DELETE | /api/goals/:id | Update, delete |
| GET | /api/dashboard?month=&year= | All dashboard data |
| GET | /api/reports?month=&year= | Monthly and yearly report data |
| GET | /api/reports/csv?year=&month= | CSV download (omit `month` for the full year) |

## Security

- Passwords are hashed with bcrypt (12 rounds) and never returned by the API.
- JWT authentication middleware on every private route; the secret lives only in `.env`.
- Every database query includes the logged-in user's id, so users can never read or change another user's records. Requests for someone else's record return 404.
- Input validation on the server (express-validator and Mongoose schemas) and on the client.
- `helmet` security headers, CORS restricted to `CLIENT_URL`, rate limiting (stricter on login and register), request body size limit.
- CSV export neutralises spreadsheet formula injection.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `MongoDB connection failed` | Check `MONGO_URI`, the database user's password, and that Network Access allows your IP |
| `Missing environment variables` | You have not created `server/.env` (step 3) |
| Frontend shows "Cannot reach the server" | The backend is not running, or port 5000 is in use. Change `PORT` in `.env` and the proxy target in `client/vite.config.js` |
| Port 5173 already in use | Close the old terminal that is still running Vite |
| Login works but pages show errors after a restart | Your `JWT_SECRET` changed. Log out and log in again |

## Testing status (please read)

This project was written and statically checked (JavaScript syntax check of every backend file, and an import / export / bracket check of every frontend file). **It has not been executed end to end**: the environment used to generate it had no internet access, so `npm install`, a MongoDB connection, the Vite build and a browser run could not be performed. Run through the checklist below on your laptop and fix anything that fails.

### Manual test checklist

1. `GET /api/health` shows `database: connected`.
2. Register a new user. Registering the same email again shows an error.
3. Log out, log in with wrong then correct password.
4. Add an income and an expense. Edit one. Delete one (confirm dialog appears).
5. Search, filter by type / category / dates on the Transactions page.
6. Create budgets (Overall and Food & Dining). Add expenses until the bar passes 80% and 100%. Check the warnings on Budgets and Dashboard.
7. Create a savings goal, add savings, edit and delete it.
8. Open Analytics, change month and year, download both CSV files.
9. Toggle dark mode. Resize the browser to mobile width and open the sidebar menu.
10. Register a second user and confirm the first user's data is not visible.

## Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for pushing to GitHub and deploying the backend to Render and the frontend to Vercel.

## License

Educational project.
