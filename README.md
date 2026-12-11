# Monthly data from Careerscape’s job board

Careerscape, a US staffing and recruiting agency, publishes monthly figures from its job board in CSV and JSON. The files cover open jobs and median posted pay by group, applications by field and state over the last 12 months, and site totals for applications and visitors. The series begins in December 2026. Careerscape updates the current month’s figures throughout the month. Once the month ends, its figures stay fixed.

Home of this dataset: https://data.cs-recruiters.com/dataset/
Publisher: Careerscape, https://cs-recruiters.com/
Months covered: 2026-12 to 2026-12. Last built 2026-12-11T07:48:34Z.
Licence: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)

## Files

- `open-jobs-by-group.csv`: Open jobs by field, state, workplace type and job type, one row per group per month.
- `applications-by-field.csv`: Job applications over the last 12 months by job field, one row per field per month.
- `applications-by-state.csv`: Job applications over the last 12 months by the state of the job, one row per state per month.
- `site-totals.csv`: Site totals for open jobs, applications and visitors, one row per figure per month.
- `careerscape-job-board.json`: Everything above in one JSON file.
- `candidate-survey.csv`: Candidate survey answers, one row per answer choice per month.
- `candidate-survey.json`: The candidate survey: the questions, the answer choices and the counts by month.
- `site-traffic.csv`: Site visitors, sessions and page views by month, copied from Google Analytics.
- `site-traffic.json`: The same traffic figures, with the last 28 days and the split by device.

## Columns

### open-jobs-by-group.csv

- `month`: the month the row describes (YYYY-MM).
- `as_of`: when the month's figures were last refreshed (UTC). A finished month keeps its last refresh.
- `dimension`: `all`, `field`, `state`, `workplace` or `job_type`.
- `value`: the group, for example Healthcare, NY, Remote or Full-time.
- `open_jobs`: open jobs in the group.
- `jobs_listing_pay`: how many of those jobs list pay.
- `median_hourly_pay_usd`: the middle hourly pay among jobs paid by the hour, each job counted at the midpoint of its posted range. Empty when fewer than 3 such jobs.
- `median_yearly_pay_usd`: the same for jobs paid by the year.

### applications-by-field.csv and applications-by-state.csv

- `month`, `period_through`: the month of the row and the last day the 12-month count runs to.
- `field` or `state`: the job field, or the state of the job.
- `applications_last_12_months`: applications received in the 12 months to `period_through`.
- `share_percent`: that group's share of all applications in the same period.

### site-totals.csv

- `month`, `as_of`, `metric`, `value`: one figure per row, such as `open_jobs`, `applications_last_12_months` or `visitors_last_30_days`.

### site-traffic.csv and site-traffic.json

Copied from Google Analytics once a day through the Google Analytics Data API. To check any figure, open the live report hosted by Google: https://datastudio.google.com/reporting/0d143180-c07b-40b2-a09a-63f560861a66

- `month`: the month the row describes (YYYY-MM). The current month is not finished.
- `visitors`, `sessions`, `page_views`: the totals Google Analytics reports for cs-recruiters.com in that month.
- `source`, `check_against`: where the figures come from and the address of the live report.
- The JSON file also has the last 28 days and the split by device.

### candidate-survey.csv and candidate-survey.json

Answers that candidates chose to give in a survey in the Careerscape candidate portal after applying for a job. Counts only.

Collection opened on 2026-12-09, so 2026-12 is a partial month. A month is added when it starts. Answers for a month, and for all months together, are listed once at least 5 surveys have been completed in it; before that only the number of completed surveys is given.

- `month`: the month the surveys were completed in (YYYY-MM), or `all` for every month together.
- `completed_surveys`: surveys completed in that month. Every question is required, so each one has an answer to every question.
- `question_id`, `question`, `answer`: the question and one of its answer choices. For the salary question the answer starts with the career level, because the ranges differ by level.
- `responses`: how many people chose that answer. `share_percent`: that number as a share of completed surveys.

## How to cite

Careerscape. (2026). Careerscape Job Board Data [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25028765

DOI: https://doi.org/10.5281/zenodo.25028765 (always points to the newest version). A fixed copy of each finished month is kept at https://data.cs-recruiters.com/dataset/YYYY-MM/.

## Privacy

The dataset contains only group figures and site totals, with no names, applicant details or information about any one person.
