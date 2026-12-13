# 9. Setup and Installation

## Prerequisites
Install Node.js 20+, MongoDB 6+, Redis 7+, and Git. Postman is recommended.

## Steps
1. Open a terminal in the `backend` directory.
2. Copy `.env.example` to `.env`.
3. Generate two different random secrets of at least 32 characters for `API_KEY_PEPPER` and `ADMIN_TOKEN`.
4. Confirm MongoDB and Redis are running. Alternatively, from the repository root run `docker compose up -d`.
5. Install packages with `npm install`.
6. Start development mode with `npm run dev`.
7. Visit `http://localhost:5000/health`.
8. Import the Postman collection and set its variables.

## Environment variables
- `PORT`: Express port.
- `MONGO_URI`: MongoDB connection URI.
- `REDIS_URL`: Redis connection URI.
- `API_KEY_PEPPER`: HMAC secret used to digest API keys.
- `ADMIN_TOKEN`: local bootstrap admin token.
- `RATE_LIMIT_POINTS`: allowed request points per window.
- `RATE_LIMIT_DURATION`: window length in seconds.

Never commit `.env`.
