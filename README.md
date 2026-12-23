# Job Search Copilot

A skill for Claude that helps you run a careful, honest job search. It prepares the work, and you approve what gets sent.

## What it does

1. **Finds** new jobs on employers' own job boards
2. **Scores** each one Strong, Good or Stretch, and names your biggest gap
3. **Tailors** your resume using only true facts
4. **Prepares** the application and leaves Submit to you
5. **Drafts** recruiter replies, referral requests and follow-ups
6. **Tracks** applications, interviews and closed jobs

## What it won't do

- Submit an application without your yes to that form
- Invent experience
- Automate LinkedIn
- Tick legal agreements for you
- Help during a live interview

## Install

**Claude Code:** copy the `job-search-copilot` folder into `~/.claude/skills/`.

**Claude app:** zip the `job-search-copilot` folder and upload it where you manage your skills, if your plan or organization allows that.

## Set up

1. Copy `job-search-copilot/references/profile-template.md` to a private folder as `my-profile.md`.
2. Fill in what you're comfortable sharing. Claude asks for the rest when it's needed.
3. Have your master resume ready.

Then try:

- "Tailor my resume for this job: <link>"
- "Find new backend jobs posted this week at these companies"
- "Draft a reply to this recruiter"

Email, calendar, browser and spreadsheet connections are helpful but optional.

## Privacy

Your profile, resumes and tracker are personal. Keep them out of this repository. The `.gitignore` covers common file names, but check before you push.

## Files

| File | Purpose |
|---|---|
| `job-search-copilot/SKILL.md` | The instructions Claude follows |
| `job-search-copilot/references/profile-template.md` | Blank profile to fill in |
| `job-search-copilot/references/job-boards.md` | How to read public job boards |
| `job-search-copilot/assets/tracker.csv` | Blank tracker |

## Note

This is an independent project, not an official Anthropic product. You are responsible for what you submit, so check every application first.

## License

MIT
