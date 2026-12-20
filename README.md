# Healthify

A React and Express application for tracking medication routines and involving caregivers in diabetes care.

## Follow a medication log

1. [App.jsx](src/App.jsx) sets up authentication, caregiver and medication state around the application routes.
2. [MedicationContext.jsx](src/context/MedicationContext.jsx) manages the medication data used by the interface.
3. [The Express server](backend/server.js) handles medication records, dose logs and consistency data. Look for `POST /api/medications/log` and `GET /api/consistency-map`.

## Local development

Install Node.js and npm. From the repository root, run `npm ci`. Create a local `.env` using [.env.example](.env.example) as a guide. Set `MONGODB_URI` to a development database and generate a private `JWT_SECRET`. Keep credentials out of Git.

Run `npm start` in one terminal and `npm run dev` in another. Open the Vite URL and visit `/diabetes`. The [development client](src/config.js) expects the API on port 3000.

Use fictional records for testing. Run `npm run build` to generate the production frontend.

See also the [Healthyfy repository](https://github.com/JashKumar00/Healthyfy) featured on my profile.
