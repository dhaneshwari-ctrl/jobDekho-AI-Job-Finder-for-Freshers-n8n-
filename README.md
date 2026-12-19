 # jobDekho — AI Job Finder for Freshers (n8n)

> An AI-powered job discovery workflow built with **n8n**. A candidate fills in a short form with a job interest and skills; the workflow finds matching jobs from multiple job sources, scores each one against the candidate's skills using an LLM, emails the best matches through Gmail, shows them on a results page, and saves everything to a personal history.

**Live demo is in document**

![Workflow overview](workflow.png)

---

## The problem

Many freshers do not know where to look for jobs, and a job description rarely tells them whether they actually fit. jobDekho takes a plain-English description of what the candidate wants plus their skills, and returns a short, ranked list of jobs with a match score, the skills they already have, and the skills they are missing.

## Features

- **Simple form input:** job title or description, skills, location, experience level (Fresher, Junior, Mid, Senior).
- **AI keyword extraction:** an LLM turns broad input like "ECE fresher interested in chip design" into clean search terms (for example VLSI, embedded, hardware, verification) and a cleaned skill list, returned as structured JSON.
- **Multi-source job search:** pulls listings in parallel from Remotive, Jobicy, Arbeitnow and The Muse.
- **Cleaning and filtering:** merges sources, removes HTML from descriptions, and drops listings older than 30 days.
- **Duplicate prevention:** reads the tracker sheet so a user is not sent the same job twice.
- **AI match scoring:** each job gets a 0-100 score, the matching skills, the missing skills, a one-line reason and a short summary. Roles above the candidate's experience level are penalised.
- **Email delivery:** the best matches are sent as an HTML email through Gmail.
- **Results page:** the same results are shown on the web page right after the search.
- **User accounts and history:** users sign in with email and password; every search is saved, and a second workflow lets them sign in later and view their full search history.
- **Tracker and error log:** every job sent is logged to Google Sheets, and any failing job source is logged to an `Errors` sheet while the workflow continues with the other sources.
- **Graceful empty results:** if nothing matches, an LLM writes a helpful "no jobs found" message instead of an empty page.

## How it works

```mermaid
flowchart LR
    A[Job Search Form] --> B[Sign in / create account]
    B --> C[LLM: extract keywords and skills]
    C --> D1[Remotive]
    C --> D2[Jobicy]
    C --> D3[Arbeitnow]
    C --> D4[The Muse]
    C --> D5[Read tracker sheet]
    D1 & D2 & D3 & D4 & D5 --> E[Merge and clean jobs]
    E --> F{Jobs left?}
    F -- yes --> G[LLM: score each job]
    G --> H[Rank and build email]
    F -- no --> I[LLM: write no-jobs message]
    H & I --> J[Send Gmail]
    J --> K[Save result to data table]
    K --> L[Show results page]
    H --> M[Log to Google Sheets tracker]
    D1 & D2 & D3 & D4 -. failures .-> N[Log source errors]
```

There are two workflows:

| Workflow | File | Purpose |
|---|---|---|
| AI Job Finder and Tracker | `workflows/ai-job-finder-and-tracker.json` | The main search, scoring, email and tracking pipeline |
| jobDekho My Results | `workflows/jobdekho-my-results.json` | Sign-in page that shows a user's saved search history |

## Tech stack

- **n8n** (workflow automation, Form Trigger pages, Data Tables)
- **LLM** via n8n's OpenAI chat model nodes, with Structured Output Parsers for reliable JSON
- **Job sources:** Remotive, Jobicy, Arbeitnow, The Muse (public APIs)
- **Gmail** for delivery and **Google Sheets** for the tracker and error log

## Setup

1. **Run n8n** (cloud, or self-hosted with Docker):
   ```bash
   docker run -it --rm -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
   ```
2. **Create a Google Sheet** with two tabs named `Tracker` and `Errors`.
3. **Create two n8n Data Tables:**
   - `jobdekho_users` with columns `email`, `password_hash`, `created_at`
   - `jobdekho_results` with columns `email`, `status`, `subject`, `message_html`, `searched_at`
4. **Import both workflows** from the `workflows/` folder (Workflows → Import from file).
5. **Connect credentials:** Google Sheets, Gmail and an OpenAI-compatible model.
6. **Replace the placeholders** in the imported nodes: `YOUR_GOOGLE_SHEET_ID`, `YOUR_USERS_DATA_TABLE_ID`, `YOUR_RESULTS_DATA_TABLE_ID`.
7. **Publish** the workflows and open the Form URL (path `jobdekho`; the history page uses `jobdekho-my-results`).

No API keys are stored in this repository. Credentials live in n8n.

## Screenshots

| Search form | Results page | Email |
|---|---|---|
| `docs/screenshots/form.png` | `docs/screenshots/results.png` | `docs/screenshots/email.png` |

## Limitations and next steps

- Sources are public job APIs and feeds. Company career pages are not scraped, because they differ per site and often block automated access.
- Authentication is demo-level (a SHA-256 hash of email and password, no per-user salt). A production version should use a salted hash such as bcrypt or a proper auth provider.
- Planned improvements: more India-focused job sources, resume upload to extract skills automatically, a daily or weekly digest with a Schedule Trigger, and measured scoring accuracy on a test set.

## Project structure

```
jobdekho-ai-job-finder/
├── README.md
├── workflows/
│   ├── ai-job-finder-and-tracker.json
│   └── jobdekho-my-results.json
├── docs/
│   └── screenshots/
└── .gitignore
```

## Author

**Dhaneshwari Bhujade** — B.Tech Electronics Engineering, Yashwantrao Chavan College of Engineering, Nagpur
GitHub: `(https://github.com/dhaneshwari-ctrl/jobDekho-AI-Job-Finder-for-Freshers-n8n-.git)` &nbsp;|&nbsp;
