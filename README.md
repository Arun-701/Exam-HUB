# Exam Hub

A lightweight, single-file web app for creating, taking, and reviewing MCQ practice tests — with a built-in local Markdown-to-PDF Generator and optional Bring-Your-Own-Database (BYODB) cloud sync via [Supabase](https://supabase.com/).

**Live App:** [examhub-arun.netlify.app](https://examhub-arun.netlify.app)

---

## Features

- **Paste-to-Generate MCQ Tests:** Paste structured Markdown or JSON to turn study notes and practice questions into interactive exams in seconds.
- **Exam & Practice Modes:** Take timed exams with a live Question Palette, flagging, and keyboard shortcuts, or switch to Practice Mode for instant explanations.
- **Detailed Results & Answer Review:** View score breakdowns by category, filter questions (`All`, `Incorrect`, `Skipped`, `Correct`), copy a shareable summary, or export a high-contrast Answer Review PDF.
- **Local Markdown-to-PDF Generator:** Convert Markdown notes or project reports into clean A4 PDFs with full-screen preview and smart section page-break protection. Runs 100% locally in your browser (never uploaded to the cloud).
- **Profile & Progress Tracking:** Track total tests, scores, topic mastery bars, achievement badges, and recent attempt history.
- **Privacy-First Storage:** Starts completely empty and private in your browser (`localStorage`). Connect your own Supabase project anytime for multi-device sync, or use JSON export/import for local backups.
- **Dark & Light Themes:** Built-in theme toggle with high-contrast print CSS for crisp PDF exports in either mode.

---

## Tech Stack

- **Frontend:** Single-file HTML5, [Tailwind CSS](https://tailwindcss.com/) (CDN), Vanilla JavaScript
- **Storage:** Browser `localStorage` + optional [Supabase REST API](https://supabase.com/docs/guides/api)
- **Hosting:** Static deployment on [Netlify](https://www.netlify.com/) / GitHub Pages

---

## Quick Start

1. Open the live app at [examhub-arun.netlify.app](https://examhub-arun.netlify.app), or run it locally:
   ```bash
   git clone https://github.com/Arun-701/Exam-HUB.git
   cd Exam-HUB
   ```
2. Open `index.html` directly in any modern browser — no build step or dependencies required.
3. Click **+ Add Test** and paste your questions in the Markdown format below.

---

## Markdown Format for Tests

Use this format when pasting into **+ Add Test**:

```markdown
# SQL & Data Analytics Checkpoint

## Power BI (DAX) | Data Analytics & BI
Q: Which DAX function modifies the filter context of an expression?
A) SUMX
B) RELATED
C) CALCULATE
D) FILTER
Answer: C
Why: CALCULATE evaluates an expression in a modified filter context.

## DBMS & SQL | Core CS
Q: Which SQL clause filters grouped rows after aggregation?
A) WHERE
B) HAVING
C) ORDER BY
D) DISTINCT
Answer: B
Why: WHERE filters rows before grouping, whereas HAVING filters aggregated groups.
```

---

## Optional: Connect Your Own Cloud DB (Supabase)

Exam Hub does **not** hardcode any shared database. Your tests stay strictly in your own browser unless you connect your own [Supabase](https://supabase.com/dashboard/sign-in) project:

1. Create a free project in [Supabase](https://supabase.com/dashboard/sign-up).
2. Open the **SQL Editor** and run this one-time setup:

```sql
create table if not exists exam_hub_tests (
  id text primary key,
  title text not null,
  created_at text,
  built_in boolean default false,
  questions jsonb not null,
  updated_at timestamptz default now()
);

alter table exam_hub_tests enable row level security;

create policy "Public access exam_hub_tests"
  on exam_hub_tests for all using (true) with check (true);
```

3. Copy your **Project URL** and **Publishable / Anon Key** from **Project Settings → API Keys**.
4. In Exam Hub, open **Cloud DB** (top bar or **Settings**), paste your URL and key, and click **Connect & Sync Now**.

> **Security Tip:** Keep your Supabase URL and key only in your browser's Cloud DB settings — never commit them into `index.html`.

---

## Author

Built by [Arunkumar](https://www.google.com/search?q=https://github.com/Arun-701).
