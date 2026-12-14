# Worldview Assessment

A short web survey with 32 blunt statements about work, people, relationships and life, where you rate how much you agree and can compare your answers with everyone else's.

**Live site: [worldview-assessment.vercel.app](https://worldview-assessment.vercel.app)**

## What it does

- Shows 32 statements in random order, each rated on a five-point scale from Strongly Disagree to Strongly Agree.
- You need to answer every statement, and the submit button unlocks only after 90 seconds.
- After submitting (with an optional name, otherwise "Anonymous") you see a summary of your answers.
- The Statistics page shows, for every statement, the mean, standard deviation and answer distribution over all submissions.
- The browser's `localStorage` keeps the question order, start time and, after submitting, your answers, so returning visitors see their results again.

## Tech

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Framer Motion. Answers are stored in a PostgreSQL-compatible database (CockroachDB) through `pg`.

## Run locally

1. Create a database with a table `assessment_responses` that has the columns `id`, `name`, `responses` (JSON array of the 32 answers), `cookie_id` and `submitted_at` (both `id` and `submitted_at` should get default values, the insert only sets the other three). There is no schema file in the repo.
2. Create `.env.local`:

   ```
   COCKROACH_CONNECTION_STRING=postgresql://user:password@host:26257/database
   ```

3. Install and start:

   ```bash
   npm install
   npm run dev
   ```

4. Open http://localhost:3000.

## Layout

```
app/page.tsx              the survey and the 32 statements
app/statistics/page.tsx   statistics page
app/api/submit/route.ts   POST: stores one submission
app/api/stats/route.ts    GET: per-statement statistics
components/               question card, results summary, statistics view
```
