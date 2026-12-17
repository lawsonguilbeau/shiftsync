# ShiftSync

ShiftSync is a global scheduling application that helps users mark availability across a weekly time grid while translating normalized UTC blocks into a selected timezone.

**Live site:** [ShiftSync](https://shiftsync-zeta-azure.vercel.app/)

## Project Overview & Screenshot/GIF

The app provides a timezone-aware availability grid with reusable availability statuses, server-side demo-user creation, and PostgreSQL persistence through Prisma.

<!-- Screenshot/GIF placeholder: Add an image or GIF here in a future update. -->

## Tech Stack

- **Framework:** Next.js 16
- **Frontend:** React 19, Tailwind CSS 4
- **Database:** PostgreSQL through Neon and Prisma
- **Timezone utilities:** Luxon
- **Language:** TypeScript
- **Node.js:** 20.9+ recommended
- **TypeScript version:** 5.x

## Prerequisites

- Node.js 20.9 or newer
- npm
- A PostgreSQL database
- A `DATABASE_URL` environment variable

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/lawsonguilbeau/shiftsync.git
   cd shiftsync
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file:

   ```env
   DATABASE_URL=postgresql://user:password@host:5432/database
   ```

4. Generate the Prisma client:

   ```bash
   npx prisma generate
   ```

5. Start the development server:

   ```bash
   npm run dev
   ```

6. Open `http://localhost:3000`.
