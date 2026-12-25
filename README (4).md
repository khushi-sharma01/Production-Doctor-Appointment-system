# Doctor Appointment System

A doctor appointment backend on Express and MongoDB, with a separate route tree for each role: a patient books and tracks appointments, a doctor manages their profile and appointment status, an admin approves doctor applications and manages accounts.

## What it does

- Register and log in as a patient, a doctor or an admin. Passwords are hashed with bcrypt and requests carry a JWT.
- A patient applies to become a doctor; an admin reviews the application and changes the account status.
- A patient lists doctors, checks availability for a date and time, books an appointment and reads their own appointments.
- A doctor updates their profile, lists their appointments and updates each one's status.
- Users, doctors and appointments are Mongoose models; notifications are held on the user record.

## API

Everything sits under `/api/v1`. Every route except register and login goes through `authMiddleware`.

| Method | Route | Who |
|---|---|---|
| POST | `/user/register`, `/user/login` | public |
| POST | `/user/getUserData`, `/user/apply-doctor` | patient |
| GET | `/user/getAllDoctors`, `/user/user-appointments` | patient |
| POST | `/user/book-appointment` | patient |
| POST | `/doctor/getDoctorInfo`, `/doctor/updateProfile`, `/doctor/getDoctorById` | doctor |
| GET | `/doctor/doctor-appointments` | doctor |
| POST | `/doctor/update-status` | doctor |
| GET | `/admin/getAllUsers`, `/admin/getAllDoctors` | admin |

## Running it

You need Node 18 or newer and a MongoDB database, local or Atlas.

```bash
npm install
```

Create a `.env` in the project root:

```
PORT=8080
NODE_MODE=development
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=a_long_random_string
```

Then:

```bash
npm run server
```

The API starts on the port you set.

## About the client

The repo includes `client/build`, a compiled React front end (Ant Design, Redux Toolkit, axios), and `server.js` serves it as static files with a catch-all route, so opening the server in a browser gives you the built UI. The client's source is not in this repo, so the front end can be used but not changed from here.

## Layout

- `server.js` - Express app, route mounting, static client
- `config/db.js` - Mongo connection
- `models/` - user, doctor and appointment schemas
- `controllers/` - user, doctor and admin logic
- `routes/` - one router per role
- `middlewares/authMiddleware.js` - JWT check
