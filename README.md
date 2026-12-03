# URL Shortener with Click Analytics

A backend service that turns long URLs into short links, redirects visitors to the original URL, and records every visit so you can see how often a link is used.

## Features

- Generate a unique 8-character short ID for any URL
- Redirect a short link to the original URL
- Log a timestamp for every visit
- Get analytics for each link: total clicks and full visit history
- Return clear errors for a missing URL or an unknown short link

## Tech Stack

- Node.js
- Express
- MongoDB with Mongoose
- nanoid (short ID generation)

## Project Structure

```
ShortURL/
├── controllers/url.js   # request handling logic
├── models/url.js        # MongoDB schema
├── routes/url.js        # API routes
├── connect.js           # MongoDB connection
└── index.js             # app entry point
```

## Getting Started

**Prerequisites:** Node.js, and MongoDB running locally on the default port (27017).

```bash
git clone https://github.com/Ankiii03/url-shortener.git
cd url-shortener
npm install
node index.js
```

The server starts at `http://localhost:8001`.

## API Endpoints

### 1. Create a short link

`POST /url`

Request body:

```json
{ "url": "https://www.example.com/a-very-long-link" }
```

Response:

```json
{ "id": "aB3dE5gH" }
```

### 2. Open a short link

`GET /:shortId`

Redirects to the original URL and records the visit. If the short ID does not exist, it returns `404 Short link not found`.

### 3. Get analytics

`GET /url/analytics/:shortId`

Response:

```json
{