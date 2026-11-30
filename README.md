# Project case studies

Two projects on making AI-assisted workflows reviewable. The first is a working Python workflow. The second is a system design.

## Job Search Research Assistant

An application workflow for finding relevant openings and preparing materials for review. Its main design constraint is that a possible match, a prepared application, and a verified submission each need their own status.

- A Python research pipeline collects public postings, retains the employer's application link, and uses SQLite to track records and reduce duplicate work.
- A role-specific résumé workflow uses Python and pypdf to check extracted PDF text against the posting. Keyword coverage helps choose which version to review.
- A Playwright form checkpoint collects unanswered fields and leaves the application ready for a person to check before submission.
- Outreach drafts can reference evidence from the posting and the candidate's verified project experience.

The case study summarizes the architecture. The working repository and personal application records remain private.

## Thinking Assistant

A design for turning natural-language notes into actions a user can review. The architecture separates intent parsing, confirmation, and execution tracking.

- The AI proposes an action in a structured schema. Invalid or ambiguous output returns to review.
- A preview shows the proposed action and offers Confirm, Edit, or Cancel. Edits return to the preview for another check.
- The execution layer accepts confirmed actions. Progress uses recorded outcomes so users can trace what was completed.

This project is documented as a design prototype. The design covers the intent schema, confirmation states, and tracking rules.
