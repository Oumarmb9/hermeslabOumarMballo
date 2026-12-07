# Task 2a — Log triage (uses the log-summary skill)

Created a sample auth log, then invoked the log-summary skill on it.

**Me:** Create /opt/data/sample_auth.log with ~20 fake auth entries mixing INFO/WARNING/
ERROR and repeated IPs (192.168.1.10, 10.0.0.5, 203.0.113.9).
**Hermes:** Created. First lines e.g.:
`INFO [10/Dec/2026:12:00:00] Authentication success for user admin from 192.168.1.10`

**Me:** Use the log-summary skill to summarize /opt/data/sample_auth.log and show the report.
**Hermes:** (after corrections for $() and the IP regex) produced the clean report:

Total Lines: 21
Error Count: 7
Warning Count: 7
Info Count: 7
Top IPs: 203.0.113.9 (7), 192.168.1.10 (7), 10.0.0.5 (7)

Saved report: sample_auth.log.summary.md (copied into this folder).
