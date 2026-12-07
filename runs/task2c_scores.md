# Task 2c — Gather → process → save (student scores)

**Me:** Create /opt/data/scores.csv (header name,test1,test2,test3; 10 rows), compute each
student's average and the class average with Python, and write scores_report.md.

**Hermes (first attempt):** report was wrong — numeric names, averages above 100, header
row processed as data.

--- Correction: I directed it to rebuild the CSV with Student1-Student10 and compute
(test1+test2+test3)/3 with Python, skipping the header. ---

**Hermes (corrected):** produced scores.csv and scores_report.md with valid averages
(all 0-100) and a correct class average of 51.9. Both files are copied into this folder.
