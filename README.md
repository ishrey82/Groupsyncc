# GroupSync

**Turn vague college assignment briefs into backward-scheduled tasks, proof-backed progress, and a shareable Contribution Receipt.**

GroupSync is a lightweight, anti-slacker group project tracker built for college students. Instead of bloated enterprise tools like Jira or Trello, it focuses on the two things that actually make student group projects work: clear mini-deadlines from day one and verifiable proof of who did the work.

🔗 **Live Demo:** [https://shreyanshu00.github.io/groupsync/](https://shreyanshu00.github.io/groupsync/)  
📦 **Source Repo:** [https://github.com/Shreyanshu00/groupsync](https://github.com/Shreyanshu00/groupsync)

---

## Why GroupSync?

College group projects usually break down for two reasons:
1. **No agreed mini-deadlines** until the night before submission.
2. **No clean record** of who actually completed what when it is time for grading audits.

GroupSync replaces vague group chats and spreadsheets with backward scheduling, a mandatory proof-link gate, and an instant Contribution Receipt export.

---

## Key Features

- **Magic Breakdown (AI + PDF Parsing):** Paste an assignment prompt or upload a `.pdf` / `.txt` brief (extracted in-browser via `pdf.js`), add teammates, pick a final deadline, and generate sub-tasks with assignees and backward-scheduled due dates. Includes an optional bring-your-own-key (BYOK) **Gemini API** mode and a deterministic rubric-based fallback so demos run reliably without an API key.
- **Proof-Backed 3-Column Board:** Drag-and-drop tasks across **To Do**, **In Progress**, and **Done**. Moving a task to **Done** triggers a **Mandatory Proof Gate** modal requiring a valid proof URL (GitHub PR/repo, Google Doc, Figma design, etc.).
- **Timeline & Schedule:** View all tasks laid out across backward-scheduled milestones with a live countdown timer and rubric-point progress bar.
- **Contribution Receipt:** Live accountability view showing each teammate's completion percentage, task counts, SVG stacked contribution share bar, expandable proof logs, and automatic overdue / zero-progress flags. Export directly via **CSV**, **JSON**, or **Print / Save as PDF**.
- **Pre-Seeded Demo Flow:** Ships with two switchable pre-seeded demo projects (including a DBMS Hospital Management System project with an intentional overdue/zero-progress teammate to showcase accountability flags immediately). All edits persist in `localStorage` with a one-click **Reset Demo** button.
- **Built-in Pitch & Hackathon Showcase:** Single-file landing page and workspace featuring dark/light studio themes, fullscreen workspace toggle, Problem vs. Solution breakdown, Architecture pipeline with copyable Supabase SQL / Gemini JSON / GitHub Pages snippets, and an interactive **60-Second Judge Demo Script**.

---

## Repository Structure

```text
groupsync/
├── index.html   # Complete zero-build landing page + interactive GroupSync app
└── README.md    # Project overview and deployment instructions
```

---

## Quick Start

This repository is packaged as a **zero-build, self-contained `index.html`** — no Node.js, npm install, or bundler required.

### Option 1: Run Locally
1. Clone or download this repository:
   ```bash
   git clone [https://github.com/Shreyanshu00/groupsync.git](https://github.com/Shreyanshu00/groupsync.git)
   cd groupsync
   ```
2. Double-click `index.html` (or open it in any modern browser).

### Option 2: Deploy on GitHub Pages
1. Upload `index.html` and `README.md` to the root of a **Public** GitHub repository named `groupsync`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Source**, select **Deploy from a branch**.
4. Choose branch **`main`** and folder **`/ (root)`**, then click **Save**.
5. After 1–2 minutes, your live site will be available at `https://shreyanshu00.github.io/groupsync/`.

---

## 60-Second Judge Walkthrough

1. Open the live demo and jump into the **Proof Board** workspace.
2. Switch between the pre-seeded demo projects to view the live countdown and rubric-point progress bar.
3. Drag any task into **Done** to trigger the **Mandatory Proof Gate** requiring a verifiable URL.
4. Open **Timeline & Schedule** to inspect backward-scheduled mini-deadlines.
5. Open **Contribution Receipt** to see completion percentages, the SVG share bar, and automatic overdue / zero-progress flags — then test **CSV**, **JSON**, or **Print / Save as PDF**.
6. Click **+ New Project** to test **Magic Breakdown** with a `.pdf` or `.txt` assignment brief (runs out of the box with the built-in fallback or an optional Gemini API key).
7. Click **Reset Demo** anytime to restore the original pitch state.

---

## Architecture & Tech Stack

The current hackathon submission runs completely client-side inside `index.html` for instant, reliable live judging, paired with a blueprint for the full-stack production version:

| Layer | Live Submission (`index.html`) | Target Production Stack |
| :--- | :--- | :--- |
| **Frontend** | Single-file HTML5, CSS / Tailwind CDN, Vanilla JS | Next.js (App Router), Tailwind CSS, `shadcn/ui`, `lucide-react` |
| **Data & Persistence** | Browser `localStorage` + pre-seeded demo state | Supabase (Postgres tables for `projects`, `members`, `tasks` + PDF storage) |
| **PDF Parsing** | Client-side `pdf.js` (plus `.txt` upload) | `pdf-parse` or `pdfjs-dist` |
| **AI Task Breakdown** | Optional BYOK Gemini API + deterministic fallback | Server-side Gemini API (`gemini-2.5-flash`) with structured JSON output |
| **Exports & Sharing** | Print-CSS PDF receipt, CSV, JSON | Shareable read-only grading audit links + verified PDF exports |

*(Copyable Supabase SQL schema and Gemini JSON output snippets are included directly inside the Architecture section of the live site.)*

---

## Security Note

No personal API keys are stored or hardcoded in `index.html`. If you choose to test live AI breakdown, supply your own Gemini API key in the **Magic Breakdown** modal — otherwise, the built-in fallback works with zero credentials.

---

## Roadmap

- [ ] Migrate from single-file prototype to Next.js App Router + Supabase Postgres backend
- [ ] Add server-side Gemini API route with strict JSON schema validation
- [ ] Add invite links and real-time multi-user syncing across teammates
- [ ] Generate read-only faculty/TA audit links for grading verification
- [ ] Add automated deadline nudges via email/WhatsApp/Discord

---

## Author

Built by [@Shreyanshu00](https://github.com/Shreyanshu00)

## License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).
