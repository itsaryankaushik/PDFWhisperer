# PDFWhisperer

PDFWhisperer is a small demo project that lets you upload PDF files, index their content into a vector database (Qdrant) using OpenAI embeddings, and then ask natural-language questions that retrieve relevant PDF chunks and produce chat-style answers.

This repository contains a Next.js frontend (`client/`) and a Node.js backend (`server/`) plus a worker that processes uploaded PDFs.

## High-level architecture

- Client (Next.js): UI for uploading PDFs and chatting with the indexed content.
- Server (Express): Accepts uploads, enqueues processing jobs, and exposes a chat endpoint that retrieves relevant documents from Qdrant.
- Worker (BullMQ): Consumes jobs, extracts text from PDFs, creates embeddings with OpenAI, and stores vectors in Qdrant.
- Qdrant: Vector database for storing embeddings (Docker service)
- Redis (valkey image used here): BullMQ backend (Docker service)

## Repo layout

- `client/` — Next 15 app (React) with upload and chat components.
- `server/` — Express server (`index.js`) and worker (`worker.js`) that process PDFs and call embedding APIs.
- `docker-compose.yml` — Brings up Qdrant and a Redis-compatible service.
- `uploads/` — (server) where uploaded PDF files are stored locally.

## Prerequisites

- Node.js 18+ (or compatible version for Next 15)
- npm
- Docker & Docker Compose (to run Qdrant and valkey Redis-compatible image)
- An OpenAI API key if you want real embeddings and chat responses

## Important environment variables

The repository contains placeholders for API keys in `server/index.js` and `server/worker.js`. Fill these in before using the system in a real context.

- OPENAI_API_KEY (used by OpenAI client & LangChain OpenAIEmbeddings)

Tip: You can set this in your shell or use a `.env` file and a small wrapper to load it before starting the server/worker.

## Run locally (recommended quick flow)

1. Start Docker services (Qdrant and valkey/Redis):

   docker-compose up -d

2. Start the server and worker in separate terminals

   # from /server
   npm install
   npm run dev        # runs `node --watch index.js`
   npm run dev:worker # runs `node --watch worker.js` (in a separate terminal)

   Note: The server listens on port 8000 by default.

3. Start the client

   # from /client
   npm install
   npm run dev

4. Open the client in your browser: http://localhost:3000 and use the upload button to submit a PDF. The worker will process and index it. Then use the chat UI to ask questions.

## Scripts

- Server (in `server/package.json`):
  - `dev` — node --watch index.js
  - `dev:worker` — node --watch worker.js

- Client (in `client/package.json`):
  - `dev` — next dev --turbopack
  - `build` — next build
  - `start` — next start
  - `lint` — next lint

## Notes & troubleshooting

- Qdrant: The app expects Qdrant on `http://localhost:6333` and a collection named `langchainjs-testing` (the code uses this collection name). If you want a different name, update both `index.js` and `worker.js`.
- Redis/valkey: The BullMQ queue connects to Redis at `localhost:6379`. The docker-compose maps that port from the `valkey/valkey` image.
- OpenAI keys: The code currently sets empty strings for API keys. Populate them before running. Consider using environment variables rather than committing keys to source.
- If uploads hang or fail, ensure `server/uploads/` exists and is writable.

## Next steps / Improvements

- Add secure environment variable management (dotenv or a secrets manager).
- Add authentication/authorization for uploads and chat.
- Add tests for worker job handling and the chat endpoint.
- Add automated collection creation and health checks for Qdrant.

## License

This project is provided as-is for demo/learning purposes.
