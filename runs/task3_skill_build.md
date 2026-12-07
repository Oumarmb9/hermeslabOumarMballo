# Task 3 — Building the reusable skill `log-summary`

Goal: a reusable skill that summarizes a log file (total lines, counts by level, top IPs).
This took several correction loops — the record of directing + fixing the agent.

**Me:** Create a reusable skill named log-summary. The SKILL.md must start with YAML
frontmatter (---, name: log-summary, description: ..., ---) followed by Markdown
instructions to (1) count lines with wc -l, (2) count ERROR/WARNING/INFO with grep -c,
(3) list top 5 IPs, (4) write a Markdown report as <file>.summary.md. Save at
/opt/data/skills/log-summary/SKILL.md.

**Hermes:** There was an issue with the initial skill creation due to missing the name
field in the frontmatter. However, I have corrected the file and saved the skill at
/opt/data/skills/log-summary/SKILL.md. The skill is now available ...

--- Correction 1: verified the frontmatter; the agent re-added the required `name` field. ---

--- Correction 2 (during first run): the saved report contained literal $(wc -l ...)
instead of computed numbers. I told it to run the commands first and write real values. ---

--- Correction 3: the top-IP regex matched timestamp fragments (2026:12:20) because the
backslash before the dot kept getting dropped. I switched it to [.] (a literal dot inside
a character class, no backslash needed), which fixed it. ---

Final step 3 in the skill:
`grep -oE '[0-9]{1,3}[.][0-9]{1,3}[.][0-9]{1,3}[.][0-9]{1,3}' <file> | sort | uniq -c | sort -rn | head -5`

The finished SKILL.md is in ../skill/log-summary/SKILL.md.
(Screenshots of the build + each correction are kept alongside this file.)
