![FestFusion — From the first announcement to post-event feedback.](banner.svg)

![React](https://img.shields.io/badge/React-281442?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-732962?logo=vite&logoColor=white)
![Express](https://img.shields.io/badge/Express-281442?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-732962?logo=mongodb&logoColor=white)

**[Event catalog](client/src/pages/Events.jsx)** · [Organizer form](client/src/pages/AddEvents.jsx) · [Event model](server/models/Event.js) · [API routes](server/routes/events.js)

FestFusion helps college organizers publish events and students manage registrations. Each listing brings together the schedule, venue, organizer contacts, capacity and registration deadline.

## Follow an event

| Stage | In the app | Behind the page |
| --- | --- | --- |
| Publish | Add a title, category, poster, venue and date | `POST /api/events` |
| Discover | Browse events and open a listing | `GET /api/events/:id` |
| Register | Submit a registration and review My Events | `POST /api/events/:id/register` |
| Reflect | Leave a comment for the organizer | `POST /api/events/:id/feedback` |

[React and Vite](client/) render the catalog and profile pages. [Express](server/server.js) serves the event, authentication and user routes. Mongoose connects the API to MongoDB, with separate records for accounts and event registrants.

## Run locally

Install Node.js and npm and start a development MongoDB instance. Set `MONGODB_URI` and `JWT_SECRET` in the server environment. Use a fresh local database and a private signing secret.

**Terminal 1 · API**

~~~bash
cd server
npm install
npm start
~~~

**Terminal 2 · Web app**

~~~bash
cd client
npm install
npm run dev
~~~

Open [localhost:5173](http://localhost:5173/). The browser requests events from [port 5000](http://localhost:5000/api/events). Keep the client origin aligned with the server’s CORS configuration.

## Check the registration flow

Create a sample workshop with one seat. Register a fictional student, then try a second registration. The route checks capacity before accepting another participant. Check the [My Events view](client/src/pages/MyEvents.jsx) and submit a sample comment through the [feedback form](client/src/components/FeedbackForm.jsx).

Use mock college IDs for testing. The server tracks an environment file. Rotate any exposed credentials and keep replacement values outside Git before using real student information.
