# Verification interview coach

A Copilot CLI custom agent for verification-engineering interview research, practice, and progress tracking. It emphasizes UVM scoreboards and checkers while maintaining strong assertion and constraint practice.

## Start

1. Clone this repository and start Copilot CLI **from its root**:

   ```sh
   gh repo clone Deepansh1992/verification-interview-prep
   cd verification-interview-prep
   copilot --agent verification-coach
   ```

   In an existing Copilot session, use `/agent verification-coach` instead. On another machine, clone or pull the repository first.
2. Tell the agent the company, exact role, job description, interview timeframe and timezone, available study time, and where to find your resume locally. Give it your existing diary alias when resuming. It will ask about missing details and can start with partial information.
3. Ask for research and a plan, or start a quiz, coding exercise, scoreboard review, or mock interview. The bank contains starter exercises; the agent can generate and save more.

Example: “Resume company-a. I have an interview in two weeks and 45 minutes each weekday. Research the role, update my plan, and give me a scoreboard coding problem.”

## Privacy and sync

**This repository is public.** Do not commit resumes, job descriptions, contact details, interview dates, real company-to-user associations, private interview reports, proprietary code, credentials, or identifying information. `diary.md` uses one anonymous section per company and records only generic study progress. Remember each alias yourself; if needed, save a mapping in `.local/`, which Git ignores. Local notes and resumes do **not** sync between machines; provide them again when needed. Public history is persistent even if a file is later removed.

The agent is instructed to automatically commit and push sanitized diary and question-bank changes after a study session, only when it can do so without including unrelated work. It should use your GitHub noreply email for commit metadata rather than publishing a personal email. Review permission prompts and check `git status` if sync is blocked. Pull changes before starting work on a second machine to avoid conflicts. Automatic sync requires network access, Git credentials, permission to run Git, and an appropriate branch; it cannot work when those are unavailable.

Research depends on available web tools and site access. The agent cannot guarantee coverage or access login/paywall-restricted sources and must label unverified reports, cite sources, and distinguish generated practice from reported questions. This repository does not include credentials, a browser automation service, or a simulator.

## Layout

- `.github/agents/verification-coach.agent.md`: agent instructions.
- `diary.md`: separate anonymous company sections and session history.
- `questions/`: five categorized, plain-text Markdown question banks.
- `.local/`: ignored optional local-only notes (create it yourself).

Keep the tracked repository compact: append to the existing category files and diary instead of creating a file for every session or question.
