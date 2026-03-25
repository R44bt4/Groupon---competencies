# Groupon Competency — Design Spec

**Date:** 2026-03-25
**Status:** Approved

---

## Overview

A job leveling tool for Groupon's IT organization. Supports self-assessment by employees and manager assessment of direct reports. Produces weighted competency scores, level recommendations, and a side-by-side gap analysis between the two assessors. Forked from the existing `competency-framework` Flask/SQLite app.

---

## Scope

**Role levels covered:**
- IT Specialist (L1)
- IT Engineer (L2)
- IT Manager
- IT Director

**Users:**
- Employees (self-assessment via participant interface)
- Managers (manager assessment via participant interface, flagged as manager)
- Admins (dashboard, gap analysis, exports)

---

## Competency Matrix

Six competencies with weights per role level (must sum to 100% per column):

| Competency | IT Specialist | IT Engineer | IT Manager | IT Director |
|---|---|---|---|---|
| Domain Expertise | 30% | 30% | 20% | 10% |
| Problem Solving | 25% | 25% | 15% | 10% |
| Delivery | 20% | 20% | 15% | 10% |
| Communication | 10% | 10% | 20% | 25% |
| Collaboration | 10% | 10% | 15% | 15% |
| Leadership | 5% | 5% | 15% | 30% |

### Behavioral Descriptors (1–5 scale)

| Score | Label | Description |
|---|---|---|
| 1 | Emerging | Needs guidance; developing foundational understanding |
| 2 | Developing | Applies basics independently in familiar situations |
| 3 | Proficient | Consistently meets expectations; reliable performer |
| 4 | Advanced | Exceeds expectations; handles complexity and ambiguity |
| 5 | Expert | Sets the standard; multiplies impact across the team |

Each competency rating consists of:
- A numeric score (1–5)
- Selection of the matching behavioral descriptor (presented as radio options)

---

## Architecture

### Source

Fork `~/competency-framework/` into `~/Desktop/CoS/projects/groupon-competency/`.

### Stack

- **Backend:** Python Flask, SQLite
- **Frontend:** Vanilla JS, two interfaces — participant and admin
- **Auth:** bcrypt (admin), session-based
- **Exports:** PDF (ReportLab), CSV (pandas)

### Key Changes from Source

| Source feature | Action |
|---|---|
| Runtime form builder | **Removed** — rubrics are fixed |
| Generic survey schema | **Replaced** with `rubrics.json` |
| Participant interface | **Adapted** for competency assessment flow |
| Admin dashboard | **Extended** with gap analysis and level recommendation |
| PDF/CSV export | **Kept**, adapted to assessment data |

### Configuration

`rubrics.json` — single source of truth for:
- Competency definitions and behavioral descriptors
- Weight matrix per role level
- Level recommendation score bands

The weights defined in `rubrics.json` are **immutable once the first assessment is submitted**. If weights need to change, a new deployment is required and historical data must be re-computed or archived. This ensures stored `weighted_total` values always reflect current weights.

### Database Schema

Single `assessments` table replaces the original `responses` table:

```sql
CREATE TABLE assessments (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    employee_name TEXT NOT NULL,
    role_level TEXT NOT NULL,           -- 'specialist' | 'engineer' | 'manager' | 'director'
    assessor_type TEXT NOT NULL,        -- 'self' | 'manager'
    assessor_name TEXT NOT NULL,        -- employee's own name for self; manager's name for manager assessments
    self_assessment_id INTEGER,         -- NULL for self rows; FK to assessments.id for manager rows
    scores TEXT NOT NULL,               -- JSON: {competency_id: {score: int, descriptor: str}}
    weighted_total REAL NOT NULL,       -- pre-computed weighted average
    submitted_at TEXT NOT NULL,
    FOREIGN KEY (self_assessment_id) REFERENCES assessments(id),
    UNIQUE (self_assessment_id)         -- enforces one manager assessment per self-assessment
);
```

Manager rows are linked to the specific self-assessment row selected from the dropdown via `self_assessment_id`. All gap analysis queries join on this field rather than on `employee_name`, eliminating ambiguity from duplicate names or multiple self-assessment submissions. The `UNIQUE` constraint on `self_assessment_id` prevents duplicate manager assessments for the same self-assessment; the application layer returns a 409 error if a second submission is attempted with the message "A manager assessment already exists for this employee. Contact an admin to remove it before resubmitting." Replacement is handled exclusively by an admin: the admin dashboard provides a delete action on any manager assessment row, after which the manager may resubmit.

---

## Assessment Flows

### Self-Assessment (Participant)
1. Employee enters name, selects role level
2. For each of 6 competencies: selects score (1–5) and matching behavioral descriptor
3. Submits — weighted total computed server-side and stored

### Manager Assessment (Participant)
1. Manager enters their name, then selects the employee being assessed from a dropdown populated by all submitted self-assessments (display: employee name + role level). The selected row's `id` is stored as `self_assessment_id` on the submitted manager assessment, creating an unambiguous link to that specific self-assessment record.
2. Same 6-competency rubric form (role level pre-filled from the selected self-assessment)
3. Submits — stored with `assessor_type = 'manager'`

---

## Level Recommendation Logic

Weighted score (1.0–5.0) maps to a recommendation badge:

| Weighted Score | Recommendation |
|---|---|
| 1.0 – 1.9 | Below level — development plan needed |
| 2.0 – 2.9 | Approaching level — progressing with gaps |
| 3.0 – 3.9 | At level — meeting expectations |
| 4.0 – 4.9 | Above level — ready for next level consideration |
| 5.0 – 5.0 | Exceptional — significantly exceeds level |

---

## Admin Dashboard

### Assessment List
- Table of all submitted assessments (self + manager)
- Filterable by role level, assessor type, employee name
- Delete action per row (admin only) — required to allow manager reassessment after a duplicate conflict

### Gap Analysis View (per employee)
- Side-by-side: self-rating vs. manager rating for each competency
- Weighted total for each assessor (self and manager shown separately)
- Gap column: difference per competency (manager score − self score), flagged red if absolute difference ≥ 2
- Narrative summary generated by rule-based template from the gap pattern. Rules are evaluated in order; the first matching rule wins:
  1. **No gaps ≥ 2 (any direction):** "Self and manager ratings are well-aligned across all competencies." — rules 2–4 are skipped.
  2. **Employee self-rates higher (≥ 2) on one or more, manager does not:** "Employee rates themselves higher on [list]."
  3. **Manager rates higher (≥ 2) on one or more, employee does not:** "Manager rates [list] above the employee's self-assessment."
  4. **Gaps ≥ 2 in both directions:** Both sentences from rules 2 and 3 combined.
  - Summary is static text — no LLM involved.

### Exports
- **PDF:** Per-employee report with scores, descriptors, gap table, and level recommendation. When both self and manager assessments exist, the PDF shows both weighted totals and both level recommendations separately. The manager's recommendation is labelled "Manager Assessment" and the employee's is labelled "Self Assessment" — neither overrides the other.
- **CSV:** All assessments in tabular form for bulk analysis

---

## Out of Scope

- Real-time collaboration or notifications
- Multi-cycle tracking (historical comparisons across review periods)
- SSO or LDAP integration
- Mobile-specific UI

---

## Success Criteria

1. Employee can complete a self-assessment and submit in under 5 minutes
2. Manager can complete an assessment for a named employee
3. Admin can view side-by-side gap analysis for any employee with both assessments
4. Weighted score and level recommendation are displayed correctly per role level
5. PDF and CSV exports function correctly
