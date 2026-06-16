# redis-job-queue

A minimal async job queue built with Node.js, Express, TypeScript, and Redis.

Exploring how Redis can be used beyond caching — as a coordination primitive for background job processing and horizontal scaling.

## Architecture

```
User → Express API → Redis Queue (LPUSH) → Worker Pool (BRPOP)
```

- API receives a job → pushes it to a Redis list → responds immediately
- Workers block with `BRPOP` — they wake up only when a job arrives
- Multiple workers process jobs independently with zero coordination overhead
- `BRPOP` is atomic — two workers can never pop the same job

## Project Structure

```
redis-job-queue/
├── express-server/       # API server — receives submissions, pushes to Redis
│   └── src/
│       └── index.ts
├── worker/               # Worker — pulls jobs from Redis and processes them
│   └── src/
│       └── index.ts
```

## Prerequisites

- Node.js v18+
- Redis running locally on default port `6379`

Install Redis on Mac:
```bash
brew install redis
brew services start redis
```

Install Redis on Ubuntu:
```bash
sudo apt install redis-server
sudo systemctl start redis
```

## Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/your-username/redis-job-queue.git
cd redis-job-queue
```

### 2. Start the Express server

```bash
cd express-server
npm install
npm run build
node dist/index.js
```

Server runs on `http://localhost:3000`

### 3. Start one or more workers

Open a new terminal for each worker:

```bash
cd worker
npm install
npm run build
node dist/index.js
```

Start multiple workers in separate terminals to see horizontal scaling in action.

### 4. Submit a job

```bash
curl -X POST http://localhost:3000/submit \
  -H "Content-Type: application/json" \
  -d '{"problemId": "1", "code": "console.log(1)", "language": "javascript"}'
```

Or use Postman with the same payload.

## How it Works

**Express Server** — accepts POST `/submit`, pushes the job payload to a Redis list using `LPUSH`.

**Worker** — runs an infinite loop using `BRPOP` with a timeout of `0` (blocks indefinitely until a job arrives). Once a job is popped, it processes it and immediately waits for the next one.

**Why `BRPOP` over `RPOP`?** — `BRPOP` is blocking and atomic. Workers don't busy-poll Redis, and no two workers can ever receive the same job — Redis guarantees this at the data structure level.

## Key Concepts Explored

| Concept | Redis Feature Used |
|---|---|
| Async job queue | `LPUSH` / `BRPOP` on a Redis List |
| Atomic job pickup | `BRPOP` atomicity |
| Horizontal scaling | Multiple worker processes |
| Persistence | RDB snapshots + AOF logs |

## Stack

- Node.js
- Express
- TypeScript
- Redis (`redis` npm client)

## What's Next

Exploring Redis Streams as a more robust alternative — with consumer groups, message acknowledgment, and replay support for production-grade job processing.