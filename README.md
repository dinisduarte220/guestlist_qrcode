# Event QR GuestList

A full-stack events platform with guest-list management and QR-code entry validation — my university final project.

It covers the whole flow of a night out: producers create events and build promoter teams, promoters bring guests in with promo codes, clients join guest lists or buy tickets into an in-app wallet, and door staff scan QR codes to validate entry.

> This is a university project, not a production product: wallet money is fictitious and no real payments are processed.

## Roles & features

| Role | What they can do |
|---|---|
| **Client** | Browse featured events, join guest lists, buy tickets, top up and spend from an in-app wallet (including venue products such as bar items), view their QR tickets |
| **Promoter** | Dashboard with real-time metrics for their events and guest-list performance |
| **Producer** | Create events (with optional seating and in-event payments), manage teams and promoters, create guest lists, ban users, view producer stats |
| **Staff** | QR-code scanner page for door validation |
| **Manager** | Admin panel with platform-wide counts and user-role management |

Under the hood:

- **Auth:** registration/login with bcrypt-hashed passwords and JWT sessions, role-based route protection
- **Tickets:** guest-list joins and purchases generate QR codes (`qrcode`) validated at the door; wallet charges and ticket creation run in a database transaction
- **Database:** PostgreSQL schema for users, producers, teams, events, promoters, guest lists, tickets, venue products and purchases (`seed.js`)

## Tech stack

- **Backend:** Node.js + Express 5
- **Database:** PostgreSQL (`pg`)
- **Auth:** `jsonwebtoken` + `bcryptjs`
- **Frontend:** Vanilla HTML/CSS/JavaScript, role-specific views in `views/`

## Run it locally

Requirements: Node.js and a PostgreSQL database you can safely reset.

```bash
git clone https://github.com/dinisduarte220/guestlist_qrcode.git
cd guestlist_qrcode
npm install
```

Create a `.env` file:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/guestlist
JWT_SECRET=change-me
```

Create the schema and demo data, then start the server:

```bash
node seed.js   # WARNING: drops and recreates all tables — local/demo databases only
npm start      # http://localhost:3000
```

<!-- TODO (Dinis): add screenshots of the landing page, promoter dashboard and scanner here -->

## Project structure

```
server.js    Express API: auth, events, tickets, wallet, promoter/producer/manager endpoints
auth.js      Password hashing + JWT/role middleware
db.js        PostgreSQL pool
seed.js      Schema creation + demo data (destructive — see warning above)
public/      Landing page, login and registration
views/       Role dashboards: client, promoter, producer, manager, scanner
```

## Author

Built by [Dinis Duarte](https://github.com/dinisduarte220) as a university final project.
