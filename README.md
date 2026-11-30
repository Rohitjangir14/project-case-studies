# Project case studies

Project write-ups on reviewable AI workflows, media editing, data quality, and retail automation.

## Job Search Research Assistant

An application workflow for finding relevant openings and preparing materials for review. Its main design constraint is that a possible match, a prepared application, and a verified submission each need their own status.

- A Python research pipeline collects public postings, retains the employer's application link, and uses SQLite to track records and reduce duplicate work.
- A role-specific résumé workflow uses Python and pypdf to check extracted PDF text against the posting. Keyword coverage helps choose which version to review.
- A Playwright form checkpoint collects unanswered fields and leaves the application ready for a person to check before submission.
- Outreach drafts can reference evidence from the posting and the candidate's verified project experience.

The [public source release](https://github.com/Rohitjangir14/job-search-research-assistant) includes synthetic inputs. Personal application records remain private.

## Thinking Assistant

A design for turning natural-language notes into actions a user can review. The architecture separates intent parsing, confirmation, and execution tracking.

- The AI proposes an action in a structured schema. Invalid or ambiguous output returns to review.
- A preview shows the proposed action and offers Confirm, Edit, or Cancel. Edits return to the preview for another check.
- The execution layer accepts confirmed actions. Progress uses recorded outcomes so users can trace what was completed.

This project is documented as a design prototype. The design covers the intent schema, confirmation states, and tracking rules.

## Neptune Edit Studio

A local video editor with a revision-checked timeline, caption timing, and background rendering. [Engineering case study](neptune-edit-studio.md) · [Editor preview and synthetic sample](https://github.com/Rohitjangir14/neptune-edit-studio#editor-preview).

## More work

- [GST batch reconciliation](gst-batch-reconciliation.md) explains period coverage, mixed-format parsing, and source lineage.
- [Retail catalog assistant](retail-catalog-assistant.md) describes Gemini and Supabase integration for a Next.js storefront.
- [Thinking Assistant design specification](https://github.com/Rohitjangir14/thinking-assistant-design) contains the full product and confirmation design.
- [Storyboard and video pipeline](https://github.com/Rohitjangir14/storyboard-video-pipeline#reproduce-the-offline-demo) includes a 26-second captioned video and the command to reproduce it offline.
