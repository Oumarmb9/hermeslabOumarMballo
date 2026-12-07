---
title: log-summary
slug: log-summary
author: Hermes Agent
version: 1.0
created: 2026-12-07
updated: 2026-12-07
category: research
name: log-summary
description: Summarize a log file into total lines, counts by level (ERROR/WARNING/INFO), and the top source IP addresses.
---

## Description
Summarize a log file into total lines, counts by level (ERROR/WARNING/INFO), and the top source IP addresses.

## Instructions
Given a log file path, perform the following steps:

1. Count total lines with `wc -l`.
2. Count each log level with `grep -c ERROR`, `grep -c WARNING`, `grep -c INFO`.
3. List the top 5 IP addresses with `grep -oE '[0-9]{1,3}[.][0-9]{1,3}[.][0-9]{1,3}[.][0-9]{1,3}' <file> | sort | uniq -c | sort -rn | head -5`.
4. Write a short Markdown report and save it next to the log as `<file>.summary.md`.
