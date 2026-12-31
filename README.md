# LevelUp 2027 — 120-Day Engineering Journey

A personal learning and accountability tracker for January 1–April 30, 2027. It follows a Software Engineering primary track with Applied AI skills alongside it.

## Features
- 120-day day-by-day roadmap with DSA, software development and AI/ML tasks
- Four monthly milestones and progress summaries
- Daily task completion tracking and dashboard metrics
- Learning journal, confusion/blocker tracker and weekly reviews
- Internship/application pipeline
- Browser-local persistence using localStorage

## Run locally
No build step is required. Open `index.html` in a modern browser, or run:

```bash
python -m http.server 5173
```

Then visit `http://localhost:5173`.

## Deploy to Vercel
1. Push the files in this folder to a new GitHub repository.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Choose **Other** as the framework preset. Leave build command and output directory empty.
4. Deploy.

## Data limitations
This first version stores data in the current browser only. It has no login, cloud database or cross-device sync. Clearing browser data can erase your records. Add Supabase/PostgreSQL authentication, row-level security and backups before treating it as a public multi-user product.

## Portfolio integrity
Task checkmarks are self-reported. Back up claims of consistency with real journal entries, GitHub commits, project demos and the ability to explain your work.
