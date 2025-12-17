# MongoDB Test Backend

Simple Node/Express server with MongoDB (Mongoose) for quick testing.

## Setup
1. Install dependencies: `npm install`
2. Copy env: `cp .env.example .env` (or copy manually on Windows) and set `MONGO_URI`.
3. Start dev server: `npm run dev` (watches with nodemon) or `npm start`.

## Routes
- `GET /` health message
- `GET /health` connection status
- `GET /items` list items
- `POST /items` create item (`{ "name": "example" }`)
- `DELETE /items/:id` delete item

Connect your MongoDB before hitting the routes.
