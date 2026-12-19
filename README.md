# Appifyra — Full-Stack IT Services & Internship Platform

A production full-stack web application for **Appifyra**, providing IT services, university-aligned industrial internship management, role-based dashboards, and instant online certificate verification.

## Tech Stack

- **Frontend:** React 18, Vite 5, React Router 6, Bootstrap + custom responsive CSS (hosted on **Vercel**)
- **Backend:** Node.js `24.x` LTS, Express 4, MongoDB / Mongoose 8, Zod, Nodemailer (hosted on **Render**)
- **Authentication & Security:** Firebase Auth, role-based protected routes (`Student` / `Admin`), Helmet, CORS allowlisting, `express-rate-limit`, `express-mongo-sanitize`
- **Email:** EmailJS (frontend inquiries) & Nodemailer (backend notifications)

## Key Features

- **Certificate Verification Portal (`/verify`)** — Instant credential lookup by Certificate ID, displaying student name, domain, duration (`45 Days` / `6 Months`), issue date, and grade with a printable view and responsive mobile layout.
- **Role-Based Dashboards**
  - **Student Dashboard (`/dashboard`):** View enrollments, application status, and verified certificates.
  - **Admin Panel (`/admin`):** Manage applications, inquiries, messages, and certificate records.
- **Mobile-First Navigation** — Floating glassmorphic bottom navigation bar (`MobileBottomNav`) for mobile viewports with an expandable upward drawer for secondary routes.
- **Service & Program Pages** — Dedicated pages for Home, About Us, Services, Internship programs, Contact, and legal policies (`/privacy-policy`, `/terms-of-service`, `/cookie-policy`).

## Project Structure

```text
appifyra/
├── public/              # Static assets (CSS, images, SVG logos)
├── server/              # Express + MongoDB backend API
│   ├── config/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── server.js
│   └── package.json
├── src/
│   ├── components/      # Layout, sections, and shared UI components
│   ├── context/         # Auth context (Firebase)
│   ├── data/            # Static fallback data (certificates.json)
│   ├── pages/           # Route-level page components
│   ├── services/        # Frontend API/database service helpers
│   ├── App.jsx
│   └── main.jsx
├── .nvmrc               # Pinned to Node.js 24 LTS
├── package.json
└── vite.config.js
```

## Getting Started

### Prerequisites
- **Node.js `24.x` LTS** (see `.nvmrc`)
- **npm**
- Environment variables configured from `.env.example`

### 1. Frontend Setup
```bash
npm install
npm run dev
```
The Vite dev server starts at `http://localhost:3000/`.

### 2. Backend Setup
```bash
cd server
npm install
npm run dev
```

### 3. Production Build
```bash
npm run build
```

## License

Private / Proprietary — © Appifyra.
