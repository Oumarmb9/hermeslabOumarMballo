# Hermes Lab — Oumar Mballo

**INF601 – Advanced Programming in Python · Hermes Lab**

My persistent Hermes agent runs in a container on the course server. I talk to it over
Telegram and manage it over SSH. This repo documents the work I had the agent automate,
the reusable skill I taught it, and how this harness compares to Claude Code.

## Task 1 — Agent online

I SSH'd into my container, created my own Telegram bot with @BotFather, got my user ID
from @userinfobot, and put `TELEGRAM_BOT_TOKEN` + `TELEGRAM_ALLOWED_USERS` into
`/opt/data/.env`. The gateway auto-started and my bot answered in Telegram; I also ran
`/sethome` to set the home channel. Evidence: `runs/task1_online.md`.

## Task 3 — Reusable skill: `log-summary`

I taught the agent a reusable skill, **`log-summary`**, that summarizes a log file into a
short report: total lines, counts by level (ERROR/WARNING/INFO), and the most frequent
source IP addresses. It lives on the server at `/opt/data/skills/log-summary/SKILL.md`
and is copied here under `skill/`. I invoked it on a sample auth log and it produced a
clean report. Evidence: `runs/task3_skill_build.md` (build + corrections) and
`runs/task2a_log_summary.md` (the run).

## Task 2 — Three automation tasks

Each is a distinct, multi-step task the agent completed end to end. Transcripts and output
files are in `runs/`.

1. **Log triage (uses the `log-summary` skill).** The agent counted total lines, counted
   each log level, extracted the top source IPs, and wrote a Markdown report
   (`sample_auth.log.summary.md`). `runs/task2a_log_summary.md`
2. **Organize a messy folder.** The agent created ~10 mixed-type files in
   `/opt/data/messy`, made `txt/csv/log/md` subfolders, moved each file into the folder
   matching its extension, and verified with `ls -R`. `runs/task2b_organize.md`
3. **Gather → process → save (student scores).** The agent generated
   `/opt/data/scores.csv` (10 students, three test columns), computed each student's
   average and the class average with Python, and wrote `scores_report.md`.
   `runs/task2c_scores.md`

## Task 4 — Write-up

### How I directed the agent
I worked by giving the agent a goal, watching the commands it ran, and correcting it when
the result was wrong — not by hunting for one perfect prompt. The clearest example is the
`log-summary` skill, which took **four correction loops** before it was right:

1. **Malformed frontmatter.** The agent's first `SKILL.md` was missing the `name` field in
   the YAML frontmatter (exactly the failure the setup notes warned about). It caught this
   itself and rewrote the file with a proper `---` / `name:` / `description:` / `---` block.
2. **Unexpanded commands written into the file.** The first run saved a report containing
   literal `$(wc -l ...)` text instead of the computed numbers. I told it to *run* the
   commands first and write the real values; it did.
3. **Regex matching timestamps as IPs.** The top-IP list kept including timestamp fragments
   like `2026:12:20` because the backslash before the dot in `\.` kept getting dropped, so
   `.` matched the `:` in timestamps. I had it switch to `[.]` (a literal dot inside a
   character class, which needs no backslash); that finally produced only the three real IPs.
4. **Wrong averages.** In the scores task, the first report had numeric "names," averages
   above 100, and the header row processed as data. I directed it to rebuild the CSV with
   `Student1`–`Student10` and compute `(test1+test2+test3)/3` with Python; the corrected
   report had every average in range and a correct class average.

Each fix was me reviewing the agent's output, identifying the specific defect, and giving a
targeted instruction — the review loop, not a lucky one-shot.

### Hermes vs. Claude Code
Both are harnesses around a model running the same agent loop: the model proposes tool
calls, the harness runs them against the real system, and results come back for the next
step.

**What felt similar:**
- The loop itself — give a goal, the agent calls tools (shell, file read/write) and reports.
- Tool use over raw chat — both actually run commands and edit files rather than just
  describing them.
- The need to review and correct — in both, a confident-sounding answer can still be wrong,
  so I verified by having it show real command output.

**What differed:**
- **Persistent memory.** Hermes remembers across conversations in its container, so the
  skill and files I created stayed available later. Claude Code sessions don't carry that
  state on their own.
- **Interface.** I drive Hermes from Telegram (phone), away from a terminal — Claude Code
  lives in the terminal/IDE.
- **Who controls the environment.** Hermes runs on a server I don't control, on a shared
  GPU, so responses sometimes queue. Claude Code runs on my own machine with my resources.
- **Model capability.** The smaller shared Hermes model needed more correction (the regex
  and averages bugs) than Claude Code typically does — which made the "direct and correct"
  skill more visible.

### Final-project agentic choice (confirmed)
In my Week-13 outline I planned **both** an MCP server and an Agent Skill for my capstone
(VulnWatch), which the graduate rubric requires. This lab **confirms** that plan and
sharpens *why* each one fits:

- An **Agent Skill** is portable, reusable know-how — a `SKILL.md` of "when + how" that an
  agent loads and follows consistently. Building `log-summary` in Hermes and a skill in
  Claude Code showed the same skill concept works across two different harnesses, so a
  skill is the right form for a repeatable procedure I want applied the same way every time
  (e.g., my planned `secure-django-review` skill).
- An **MCP server** is the right form for exposing my app's live data and actions as
  callable tools, which a skill alone can't do — that's what my MP7 Practice Hub server did,
  and what VulnWatch's server will do for its CVE/watchlist data.

So the two are complementary, not redundant: the skill packages a procedure; the MCP server
exposes the application. That's the reasoning I'm locking in for the final-project build.

## AI Usage

This whole assignment is AI use — the point is directing an agent. Honestly:
- **I decided** the skill's purpose (`log-summary`) and all three automation tasks, wrote
  the goals, and judged whether each result was correct.
- **The Hermes agent did** the execution: it wrote the `SKILL.md`, created the sample data,
  ran the shell and Python commands, and wrote the output files.
- **I corrected it** across the four loops above (frontmatter, `$()` placeholders, IP regex,
  averages), each time by reviewing its output and giving a specific fix.
- I can explain every command the agent ran and why, for the Week 16 review.
