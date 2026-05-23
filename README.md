# Week 2 Express API Assignment

## Features
- **GET /** → "My Week 2 API!"
- **POST /user** → Accepts `{name, email}`; responds "Hello, [name]!"
- **GET /user/:id** → "User [id] profile"
- JSON parsing, error handling (400 for missing data), and .env for PORT
- Serves a static HTML page at /
- Custom middleware logs all requests

## Getting Started
1. Install dependencies:
   ```bash
   npm install
   ```
2. Create a `.env` file (already included):
   ```env
   PORT=3000
   ```
3. Start the server:
   ```bash
   npm start
   ```
4. Test endpoints with curl/Postman:
   - `GET /` → returns "My Week 2 API!"
   - `POST /user` with JSON `{ "name": "Alice", "email": "alice@example.com" }` → returns `Hello, Alice!`
   - `GET /user/123` → returns `User 123 profile`

## Version Control
- Git initialized. Commit and push to your GitHub repo as needed.

## Bonus
- Custom middleware logs all incoming requests with timestamp, method, and URL.
