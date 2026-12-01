# 🍽️ Kelly's Kitchen — Restaurant Website

A responsive restaurant website built with **HTML, CSS, JavaScript and Node.js**. Kelly's Kitchen brings together an online restaurant menu, table reservation form, customer reviews, contact form and newsletter subscription experience.

The project combines a visual restaurant website with a server-side application for handling customer submissions and storing restaurant data.

## ✨ Features

### Restaurant website
- Homepage introducing Kelly's Kitchen.
- Restaurant information and about page.
- Menu page with food and drink categories.
- Dedicated table booking page.
- Contact page and customer review page.
- Responsive navigation and restaurant branding.
- Food photography and menu imagery.

### Customer interactions
- Submit table reservation requests.
- Select a preferred date, time, party size and seating preference.
- Submit customer reviews and star ratings.
- Send enquiries through the contact form.
- Subscribe to the restaurant newsletter.
- Receive email confirmations for supported submissions.

### Backend functionality
- Node.js and Express server.
- SQLite database initialisation and sample data.
- Storage for menu items, bookings, reviews, newsletter subscribers and contact messages.
- Email notifications using Nodemailer.
- API endpoints for menu items, featured items and approved reviews.
- Static frontend hosting through Express.

### Additional deployment work
The repository also contains Azure Static Web Apps configuration and MySQL database scripts. These represent an additional database/deployment approach and should be considered separately from the SQLite-backed Node.js server.

## 🧰 Technology stack

| Area | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js, Express.js |
| Local database | SQLite |
| Database libraries | sqlite3, mssql |
| Email | Nodemailer |
| Middleware | CORS, body-parser, dotenv |
| UI libraries | Bootstrap, Font Awesome |
| Deployment configuration | Azure Static Web Apps |

## 📁 Project structure

```text
KellysKitchenWebApp/
├── .github/
│   └── workflows/
├── images/
├── index.html
├── about.html
├── menu.html
├── book.html
├── contact.html
├── review.html
├── app.js
├── booking.js
├── contact.js
├── review.js
├── newsletter.js
├── menu-loader.js
├── style.css
├── index.css
├── review.css
├── server.js
├── db-sqlite.js
├── db-connection.js
├── data-mock.js
├── database.sql
├── init-database.sql
├── kellys_kitchen.db
├── DATABASE_SETUP.md
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
├── swa-cli.config.json
├── setup-local-db.bat
├── test-db.html
└── project documentation (PDF files)
```

## 🚀 Getting started — local Node.js application

### Prerequisites

- Node.js and npm.
- A modern web browser.
- An email account with SMTP access if you want to test email notifications.

The current Express server uses the local SQLite database module, so a separate MySQL server is not required for this local application path.

### 1. Clone the repository

```bash
git clone https://github.com/Kellyleigh/KellysKitchenWebApp.git
cd KellysKitchenWebApp
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Copy the example environment file:

**Windows Command Prompt**
```cmd
copy .env.example .env
```

**macOS/Linux**
```bash
cp .env.example .env
```

Configure the relevant values in `.env`:

| Variable | Purpose |
|---|---|
| `PORT` | Port used by the Express server. |
| `EMAIL_USER` | Email account used to send notifications. |
| `EMAIL_PASS` | Email app password or SMTP credential. |
| `DB_HOST` | Database host for the alternate SQL configuration. |
| `DB_USER` | Database username for the alternate SQL configuration. |
| `DB_PASSWORD` | Database password for the alternate SQL configuration. |
| `DB_NAME` | Database name for the alternate SQL configuration. |

The local SQLite implementation creates its database file in the project directory. The SQL environment variables are associated with the separate SQL database configuration.

**Security:** Never commit `.env` or real credentials to GitHub. Use your own credentials and rotate any secrets that may have been committed previously.

### 4. Start the application

```bash
npm start
```

The server uses port `3000` by default, unless a different `PORT` value is configured.

### 5. Open the website

Visit:

```text
http://localhost:3000
```

The Express server serves the website's static files and handles the supported form submissions and API requests.

## 🔌 Application endpoints

The Node.js server includes the following routes:

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/book-table` | Submit a table reservation. |
| `POST` | `/submit-review` | Submit a customer review. |
| `POST` | `/send-message` | Submit a contact enquiry. |
| `POST` | `/subscribe` | Subscribe to the newsletter. |
| `GET` | `/api/menu` | Retrieve menu items. |
| `GET` | `/api/featured-menu` | Retrieve featured menu items. |
| `GET` | `/api/reviews` | Retrieve approved reviews. |
| `GET` | `/health` | Check server status. |

## 🗄️ Database design

The SQLite database initialisation script creates tables for:

- `menu_categories` — restaurant menu categories.
- `menu_items` — menu item details, prices and images.
- `bookings` — customer table reservation details.
- `reviews` — customer ratings and review submissions.
- `newsletter_subscribers` — newsletter subscription records.
- `contact_messages` — customer enquiries.

Sample menu items and reviews are inserted during database initialisation.

## ☁️ Azure and SQL deployment resources

The repository includes additional files for an Azure Static Web Apps and MySQL/Data API approach:

- `swa-cli.config.json`
- `init-database.sql`
- `database.sql`
- `DATABASE_SETUP.md`
- `.github/workflows/`

These files document an alternative deployment/database integration path. The current `server.js` uses SQLite, while some frontend scripts and Azure configuration refer to `/rest` Data API endpoints. These paths should be reconciled and tested before presenting the Azure deployment as a single fully integrated production configuration.

## ⚠️ Current implementation notes

- The booking availability display uses a simulated availability calculation in the frontend. It is not a live restaurant table inventory system.
- The SQLite-backed server and Azure/MySQL integration resources use different database approaches.
- Some frontend scripts call Azure Data API routes, while the local Express server exposes its own routes.
- Email functionality depends on valid email configuration.
- The application should be tested end-to-end before production deployment.
- The repository contains a local SQLite database file; consider whether sample or runtime data should be tracked in Git.

## 🔭 Potential future improvements

- Consolidate the SQLite and Azure/MySQL database approaches.
- Connect booking availability to actual reservation records and table capacity.
- Add reservation management and cancellation workflows.
- Improve server-side validation and security.
- Add automated tests for the API and database operations.
- Add an administrator interface for managing menu items, reviews and bookings.
- Improve deployment documentation and production configuration.
- Remove committed secrets and database files containing personal or runtime data.

## 👩‍💻 Author

**Kelly-Leigh England(Fourie)**  
GitHub: [@Kellyleigh](https://github.com/Kellyleigh)

---

*Kelly's Kitchen — a restaurant web application demonstrating frontend development, backend integration, database management and customer-facing web functionality.*
