# Cakes by Isabelle

A web app for a small made-to-order bakery. Customers can browse the weekly cake menu, register, log in, place orders and track their own orders.

The project is built on the full MEAN stack: MongoDB Atlas, Express, Angular and Node.js. The Express app serves the Pug pages and the REST API, and the cake menu and My Orders screen are Angular components built into the same app, so everything runs from one address (port 3000 locally).

## Live site

| | URL |
|---|---|
| App | https://cakesbyisabelle.onrender.com |
| API | https://cakesbyisabelle.onrender.com/api/cakes |

> The site runs on Render's free plan, which sleeps after 15 minutes without visitors. The first load after that can take about a minute.

## Features

- **Menu and My Orders (Angular):** the home page menu (`HomeList`) and the My Orders data screen (`OrdersList`) are Angular components. Their `CakeData` service sends HTTP GET requests to `/api/cakes` and `/api/orders`, and prices are formatted by a custom `price` pipe.
- **Register and log in (Passport.js):** login uses Passport's LocalStrategy. Passwords are hashed with bcrypt, and a new account is logged in straight away.
- **Sessions:** Passport keeps users logged in through `express-session`. Sessions are stored in MongoDB Atlas (`connect-mongo`), so users stay logged in when the server restarts.
- **HTTPS:** locally the app runs on HTTPS with a self-signed certificate. On Render, HTTPS is provided by Render. The session cookie is `httpOnly`, `sameSite` and `secure` over HTTPS.
- **My Orders:** the data screen shows only the logged-in customer's orders, newest first, with a colour-coded status (pending, baking, ready, delivered, cancelled).
- **Place an order:** the **+** button on a menu card creates an order. It copies the cake's current price and sets collection for three days later.
- **REST API:** JSON endpoints with full CRUD for cakes and orders, plus validation and error messages. The Express page controllers call this API rather than the database directly. Order routes and any changes to the menu require a login.
- **Responsive design:** a mobile-first layout with a collapsing navbar, a grid that goes from 1 to 3 columns, and forms that narrow as the screen widens.

## Tech stack

| Layer | Technology |
|---|---|
| Runtime | Node.js (>= 20) |
| Web framework | Express 5 |
| Templates | Pug |
| Front-end components | Angular |
| UI | Bootstrap 5.3, Google Fonts (Fraunces and Work Sans) |
| Database | MongoDB Atlas, via Mongoose |
| Authentication | Passport.js (passport-local), bcrypt.js |
| Sessions | express-session, stored in Atlas with connect-mongo |
| API calls from Express | axios |
| Config | dotenv |
| Hosting | Render |

## Run it locally

**Requirements:**
