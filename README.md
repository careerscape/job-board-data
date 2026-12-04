# Monthly data from Careerscape’s job board

Careerscape, a US staffing and recruiting agency, publishes monthly figures from its job board in CSV and JSON. The files cover open jobs and median posted pay by group, applications by field and state over the last 12 months, and site totals for applications and visitors. The series begins in December 2026. Careerscape updates the current month’s figures throughout the month. Once the month ends, its figures stay fixed.

Home of this dataset: https://data.cs-recruiters.com/dataset/
Publisher: Careerscape, https://cs-recruiters.com/
Months covered: 2026-12 to 2026-12. Last built 2026-12-04T07:58:29Z.
Licence: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)

## Files

- `open-jobs-by-group.csv`: Open jobs by field, state, workplace type and job type, one row per group per month.
- `applications-by-field.csv`: Job applications over the last 12 months by job field, one row per field per month.
- `applications-by-state.csv`: Job applications over the last 12 months by the state of the job, one row per state per month.
- `site-totals.csv`: Site totals for open jobs, applications and visitors, one row per figure per month.
- `careerscape-job-board.json`: Everything above in one JSON file.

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

## Privacy

The dataset contains only group figures and site totals, with no names, applicant details or information about any one person.
