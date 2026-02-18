# LetWork Liberia

Full-stack coding education marketplace (Next.js frontend, Node.js/Express backend, MySQL DB).

## Prerequisites
- Node.js (18+)
- MySQL server running

## Setup
1. Copy backend environment variables:

```powershell
cd "C:\Users\Mary Martha\LET WORK LIBERIA\backend"
copy .env.example .env
```

Edit `.env` with your MySQL and Stripe keys.

2. Install dependencies (if not already):

```powershell
cd "C:\Users\Mary Martha\LET WORK LIBERIA\backend"
npm install

cd "C:\Users\Mary Martha\LET WORK LIBERIA\frontend"
npm install
```

3. Run DB migrations:

```powershell
cd "C:\Users\Mary Martha\LET WORK LIBERIA\backend"
npm run migrate
```

4. Start dev servers (two terminals):

Backend (dev):

```powershell
cd "C:\Users\Mary Martha\LET WORK LIBERIA\backend"
npm run dev
```

Frontend (dev):

```powershell
cd "C:\Users\Mary Martha\LET WORK LIBERIA\frontend"
npm run dev
```

Frontend expects API at `http://localhost:5000/api`. You can set `NEXT_PUBLIC_API_URL` in the frontend `.env.local`.

## Notes
- This scaffold includes JWT auth, course/lesson/enrollment controllers, Stripe payment intent creation, and schema definitions in `backend/src/database/schema.sql`.
- Replace placeholder secrets in `.env` before deploying.
"# king84-web" 
