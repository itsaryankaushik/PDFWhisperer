
# Client (Next.js) — PDF RAG Frontend

This is the Next.js frontend for PDFWhisperer — a small demo that lets you upload PDF files, index them on the backend (Qdrant + embeddings) and ask questions in a chat-style UI that retrieves relevant PDF chunks.

The client is a React/Next 15 app using Tailwind and a few simple components. It talks to the server API (default: http://localhost:8000).

## Features
- Upload PDF files (POST /upload/pdf)
- Chat UI that sends queries to the server (GET /chat?message=...)
- Minimal, focused UI meant as a demo (no production auth configured by default)

## Requirements
- Node.js 18+ (or a version supported by Next 15)
- The backend server running (see project root README) and accessible at http://localhost:8000

## Quick start

1. Install dependencies

	npm install

2. Start the dev server

	npm run dev

3. Open http://localhost:3000 in your browser (Next's default port)

Notes:
- The client expects the server to be reachable at http://localhost:8000. If your server runs elsewhere, update the fetch URLs in `app/components/file-upload.tsx` and `app/components/chat.tsx` or set up a proxy.

## Available scripts
- `npm run dev` — Starts Next.js in development mode (uses turbopack).
- `npm run build` — Builds the app for production.
- `npm run start` — Starts the built app.
- `npm run lint` — Runs Next's ESLint checks.

These are defined in `package.json`.

## Important files
- `app/components/file-upload.tsx` — Uploads a PDF to the server (POST /upload/pdf).
- `app/components/chat.tsx` — Chat UI that queries the server (GET /chat).
- `app/layout.tsx`, `app/page.tsx` — App shell and main page.

## Environment & Configuration
This repo has the client hard-coded to call `http://localhost:8000` for uploads and chat. For local development you can keep the server on that port. To change the base URL, either:

- Edit the fetch calls in `app/components/file-upload.tsx` and `app/components/chat.tsx`.
- Or add a simple runtime wrapper that uses an env var (e.g., `NEXT_PUBLIC_API_URL`) and update the components to use it.

Example (optional):
Set `NEXT_PUBLIC_API_URL=http://localhost:8000` and use `process.env.NEXT_PUBLIC_API_URL` in fetch calls.

## Troubleshooting
- If uploads fail, confirm the server is running and `uploads/` directory exists in the server folder and is writable.
- If chat returns empty results, ensure Qdrant and Redis (or valkey) are running and that the worker has processed the uploaded PDF.

## Extending
- Add authentication (Clerk is listed in deps) to protect uploads and queries.
- Replace hard-coded URLs with an environment-based config.
- Improve the UI and add rich messages, attachments, or PDF preview.

## License
MIT-style (check root project license)
