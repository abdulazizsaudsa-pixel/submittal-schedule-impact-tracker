# Engineering Submittal & Schedule Impact Tracker

A project-controls tool for a railway extension project that connects engineering submittal approvals with programme activities and milestones.

It answers one question for the planning team: **which late approvals could actually affect construction, and by how much?**

## Features

- **Dashboard** – total, approved, under review, returned, overdue and critical pending submittals; items needing attention; upcoming required approval dates; milestone status.
- **Submittal register** – add, edit, search, filter and sort submittals across Civil, Track, Signalling, Telecom, SCADA and Power Supply.
- **Approval workflow** – Draft → Submitted → Under Review → Approved (Code A) / Approved with Comments (Code B) / Revise and Resubmit (Code C), with review history and outstanding actions.
- **Schedule impact analysis** – each submittal–activity link is assessed against the activity's required approval date and total float, in working days.
- **Dependency view** – Submittal → Required approval → Activity → Milestone, with the reason each link is flagged.
- **What-if analysis** – simulate a revised approval date and see float consumption and milestone exposure.
- **Reporting** – status report with recommended actions; export as HTML, register as CSV, or copy as text.
- **Activity Gantt** – planned bars, required approval and forecast approval markers, data date line.

## Assessment logic

| Level | Meaning |
|---|---|
| Overdue document | Past its planned approval date. A document-control KPI only. |
| Watch | Forecast is before the required date, but with little margin or low float. |
| Float consumption | Forecast is after the required date, within the activity's total float. |
| Milestone exposure | Lateness exceeds total float. Reported as a *potential* exposure, not a confirmed delay. |
| Approved late | Approved after the required date. Confirm the actual start before reporting any delay. |

**Assumptions**

- Working days follow the selected calendar (Sunday–Thursday by default) and listed holidays.
- The required approval date is the latest approval that still allows the planned start, including lead time.
- Lateness beyond the required date is absorbed first by total float; any remainder is potential milestone exposure.
- Exposures on different activities are not added; the worst path governs. The P6 programme remains the authority.
- Without a planner forecast, an overdue review is assumed to close on the next working day, and a returned submittal needs the resubmission allowance plus the review period.

## Running it

It is a single self-contained file. Open `index.html` in any modern browser — no build or install.

Data is saved in the browser's local storage. **Settings → Reset sample data** restores the demo dataset, with dates set around today.

## Sample data

The project, contractors and dates are fictional and for demonstration only.

---

Built by Abdulaziz Alotaibi — Signalling & Communication Planning Engineer.
