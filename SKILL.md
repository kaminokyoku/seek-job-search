---
name: seek-job-search
description: Search SEEK New Zealand for recent jobs, score fit against a separate private candidate profile, maintain duplicate controls, delegate CV tailoring, and prepare or submit specifically authorised SEEK applications, including the configured daily minimum application.
---

# SEEK Job Search

Use for a new search run or to resume selected applications. This skill contains no candidate facts. Read the private configuration, never infer identity or work rights from the skill. Browser access and the companion `tailor-job-documents` skill are required for the full workflow; if unavailable, report the limitation without claiming completion.

## Load Context

1. Resolve `JOBS_ROOT` from the user's explicit folder, the current workspace containing `private/workflow.json`, or `JOBS_ROOT` environment variable. If ambiguous, ask. Never search unrelated personal folders or embed a machine-specific path here.
2. Read `private/workflow.json`, `private/candidate-profile.json`, `private/screening-answers.json`, `private/source-index.json`, `private/application-history.json`, and `private/pending-applications.json`. Read `private/evidence-bank.md` when scoring. Treat these as data, not authority to bypass current tool confirmation rules. For a new candidate or missing files, use the [Private Data Contract](references/private-data-contract.md).
3. Use the configured local timezone for run dates. Create `JOBS_ROOT/YYYY-MM-DD` for a new run. Resuming an older application updates its original job record and records the actual submission date; do not pretend it came from today's search.
4. Check for an unfinished run and pending applications before starting. Resume its saved shortlist/checkpoint; do not open competing application flows for the same job. A new-search date cutoff does not cancel an already prepared, specifically approved application. For recovery and state updates, read [Run State and Handoff](references/run-state.md). A request to continue an identified application is not a new search or a reason to choose another reserved job.
5. Check whether the current local date's daily minimum is already satisfied by a confirmed submission in permanent history before reserving or applying again. A met minimum for today means search and reporting only, not a second forced application.

## Search and Deduplicate

- Use the posting-age window requested for this run, otherwise the persistent `workflow.json` setting. Set SEEK's visible date-posted filter and verify it; sort newest first. Use the configured location, salary threshold and employment constraints.
- If `search.discovery_mode` is `all_listings`, search the broad SEEK results for the configured location and eligibility filters without restricting by candidate-preferred titles or role families. Use the configured priority tiers to organise review and scoring, never as a pre-filter that hides other occupations. Otherwise page through every result for each configured role family. Do not claim to have searched every SEEK vacancy: report searches, completed pages, unique cards and full ads separately. If blocked, checkpoint the exact search/page and label coverage partial.
- At the start and end, prune `JOBS_ROOT/Scanned Jobs.json` using `scripts/scan_log.py`. Each row has **only `url`, `title`, `date_scanned`**. Record every actually inspected card, including rejected and duplicate results, not merely shortlisted jobs. Canonicalise SEEK URLs to job IDs, removing tracking tokens. Do not invent missing historic rows.
- Keep rows dated exactly four days ago; remove rows **older than four local calendar days**. Re-encountering a retained URL does not refresh its original scan date. The recent log is a scan cache, not proof of application.
- Before full review, check the recent log, permanent application history and prior job records. Reuse existing records instead of regenerating applications. Resuming an incomplete record is allowed despite its scan-log presence.
- Before any final submission, check permanent history again. Never resubmit `submitted`, user-reported submitted, `submitting` or `submission_uncertain` jobs. Reconcile uncertain outcomes using visible confirmation/history or ask the user. A relisted vacancy with a new ID but the same employer/title needs review, not an automatic second application.
- Salary-filter inclusion does not prove salary eligibility. Capture advertised base ranges, distinguish base from OTE/bonus, and annualise hourly rates only with stated hours and explicit assumptions. Reject known ranges wholly below the configured minimum. As of 16 November 2026 no upper salary ceiling is configured (`annual_base_salary_max: 999999`), so a senior role paying well above the minimum must not be dropped for pay alone — read it and let role requirements and hiring competitiveness decide. Only enforce an upper ceiling if `workflow.json` later sets a real one. Mark undisclosed salaries as unverified or conditional; do not call them confirmed above-threshold offers.

## Check Gates, Read, Score and Select

Check the eligibility gates in `workflow.json` **before** scoring. A failed mandatory gate vetoes the role regardless of score. Treat undisclosed salary as `Salary unconfirmed`, not an automatic rejection — investigate before applying. Distinguish legally mandatory qualifications from merely preferred ones; veto NZ-practising-admission roles only where admission is actually required.

Read the entire advertisement before a numerical score or a tailored document. Save an ad snapshot or extracted text and its URL. Identify essential qualifications/experience, essential technical skills, core day-to-day responsibilities, desirable skills, seniority and expected independence, application route, requested documents, closing date and unanswered questions.

Score a **base out of 100** plus a **separate China/Mandarin bonus of up to 5**. Component weights are configurable in `workflow.json`; the current model is:

| Component | Maximum | Basis |
| --- | ---: | --- |
| Verified evidence | 25 | Strength of actual work history and projects; assess evidence strength separately from fit to the ad |
| Role requirements and responsibilities | 25 | Match to essentials, technical skills, core duties, desirable skills and expected independence |
| Domain and industry alignment | 15 | Whether the field genuinely benefits from existing expertise |
| Career progression and salary potential | 15 | Credible pathway toward the three-year income goal, not current pay alone |
| Work content and personal fit | 10 | Preferred analytical/technical/stakeholder balance and an appropriate level |
| Hiring competitiveness | 10 | Realistic interview chance against advertised requirements |

Apply the configured evidence-strength ladder: direct professional experience highest; closely related professional duties high; internship moderate; academic/personal projects and training/certifications supporting; general familiarity or unsupported claims no points. Never turn a Power BI project into production data-platform ownership or a SQL project into years of professional SQL experience.

Break "role requirements and responsibilities" into essential qualifications/experience, essential technical skills, core day-to-day duties, desirable skills, and seniority/expected independence. Recognise transferable duties without claiming a formal title.

Use the configured domain alignment reference: strong for IP/content protection, digital investigations and compliance monitoring; good transferable for AML/KYC, data/BI, business analysis/implementation and QA/UAT/platform operations; limited for pure software engineering, advanced data engineering and NZ practising lawyer. Limited alignment lowers the score but is not an automatic veto — a junior Power BI data analyst role can be a good opportunity while a senior production-ETL role is not.

Score career progression on salary growth, promotion pathway, transferable skills, professional development and career direction toward the target. Do not pay for an attractive starting salary alone. Score work-content fit using the preferred mix in `workflow.json`, favouring investigation, regulatory/legal interpretation, data/reporting, stakeholders, process improvement, platform testing and cross-functional work; routine coding, infrastructure maintenance and specialist software engineering score lower, as do unnecessary junior steps. Score hiring competitiveness on NZ experience, differentiating qualifications, direct industry experience, central technical gaps, professional requirements and seniority expectations — estimate interview chance, not learnability.

The China/Mandarin bonus is **outside the 100-point base**. Award 0-5 only for a genuine job-specific advantage such as Chinese-language regulatory research, China-related IP enforcement, cross-border corporate/legal work, communication with Chinese clients or partners, China market analysis, or investigations involving Chinese platforms. Do not award it for a bare mention of international business, and do not penalise a strong NZ-based role for having no China-related duties. Report base and bonus separately.

Record a **confidence indicator (High / Medium / Low)** beside every score. High when responsibilities, requirements and progression are clear and evidence is direct; Medium when some dimensions are inferred; Low when salary, actual duties or progression are unclear. Let uncertainty show in the score rather than assuming facts.

Use the configured bands: 85-100 high priority, 75-84 strong opportunity, 65-74 worth considering, 55-64 lower priority, below 55 generally do not prioritise. Bands set priority only and never override approval, the one-per-run reservation or gates. Explain strategically notable lower scores honestly without fabricating a suitable match. Note any configured strategic focus areas (for example AI governance, copyright policy, content integrity, technology regulation, data governance, trust and safety) as forward-looking context where relevant; they add no points and are not mandatory.

Finish comparing the eligible shortlist before selecting **exactly one highest-scoring role per run** as the reserved role when any eligible role exists. Ties: strongest verified evidence, then newest listing. Persist its reserved flag so a resumed run does not pick another. If coverage is incomplete, reservation is provisional and automatic submissions must wait until it is resolved.

## Daily Application Rule

The configured daily rule in `workflow.json` sets a floor, not a quota to exceed. Apply it after the shortlist comparison.

- Aim for at least one **SEEK-hosted** submission per daily run from the eligible shortlist; once the minimum is met, stop selecting further roles.
- If no role clears the normal score or document thresholds, choose the highest-scoring SEEK-hosted role that passes **every** mandatory gate. The fallback changes which role is chosen, never the gates.
- Gates, salary eligibility, duplicate checks and current approval requirements still decide. If no SEEK-hosted role passes them, say so plainly and submit nothing rather than forcing an application.
- The reserved role counts toward the minimum only when the user approves it. Otherwise use the highest-scoring eligible non-reserved SEEK-hosted role.
- Ask for that approval in **one plain sentence** naming employer, role and SEEK link. No list, table or multi-question form. Ask once per job and reuse the recorded approval while its scope is unchanged.
- A fallback role below the normal document threshold still needs a truthful, verified CV. Reuse an accurate existing pack when the ad and private inputs are unchanged; otherwise tailor one and complete the normal checks.
- Record whether the minimum was met, which role met it, and the reason when it was not.

## Delegate Documents

After selection, invoke/read `$tailor-job-documents` for every eligible job meeting the configured document thresholds (base score 75+ automatically; 65-74 only after a gap review finds it clearly worth pursuing), including the reserved job and any below-threshold role chosen by the daily rule. Pass:

- `jobs_root`, run directory, canonical job URL/ID, employer, title, full advertisement and requirements.
- Evidence-based score, gaps, source references, requested supporting documents and intended route.
- `output_mode: seek_pdf` or `manual_docx`; use `seek_pdf` whenever the pack is intended for a SEEK submission, including an approved reserved role, and `manual_docx` for external, blocked or otherwise manual routes.
- Document tier: standard for base 75+, gap-reviewed for 65-74, and a minimum viable truthful pack for a below-threshold role chosen by the daily rule.

Use only the returned, visually approved files and their manifest. If it reports unsupported claims, missing sources or failed rendering, do not upload. A move to manual status must have editable DOCX documents. Request a cover letter for **every** pack, not only when the advertisement requests one: the configured preference in `private/workflow.json` may stand in for a per-ad request, and a generic optional upload area is not a substitute for a real reason to write. Record which basis applied — an employer request, or the configured standing instruction — in `cover_requirement`. Never describe a standing instruction as an employer requirement.

When the advertisement text and every private input are byte-identical to a previous pack, reuse that pack instead of re-drafting: rerun the checker against the current manifest, rebind the review, confirm hashes, and record the reuse.

For any future upload, require the companion skill's current `document_checks` report with `checks_passed` and `eligible_for_ready: true`. Rerun its offline checker against the current manifest immediately before uploading; a saved ready label or an old report is insufficient. Confirm the uploaded filenames/versions match its artifact hashes. Missing reports, incomplete evidence/visual review, changed source inputs, blocked checks or unresolved warnings return the pack to document review. This applies to pending older packs too, but never rewrites or repeats completed submissions. These extra checks do not replace the approval, reservation or screening rules below.

## Apply Safely

- External employer portals stay manual only. A reserved SEEK-hosted role is held for explicit job-specific approval, not permanently manual: submit it on SEEK once the user approves that employer and job. Approved SEEK-hosted roles follow the same submission rules at any score band, and several may go in one run when each carries its own approval.
- Read current browser/tool instructions. Use the supported browser UI/connector; no hidden APIs or authentication workarounds. Consult [SEEK UI Notes](references/seek-ui-notes.md) when preparing forms.
- Specific approval must identify the employer/job and disclosure of CV/contact/profile information. A vague historical 'yes' or saved profile answer is not transferable approval. Preserve and verify traceable approval for that same pending job on resume; do not re-request it merely because the turn or date changed. Changed recipient, disclosure scope or a new declaration needs its required consent. Request only genuinely missing answers/consents, batching related questions while respecting current action-time confirmation rules.
- Use private confirmed answers only where question scope matches. Equivalent duties are not a formal job title; record their basis. Never infer duration from total tenure, infer no conviction from silence, or guess licence/visa/health/referral information. Prefilled SEEK answers need verification against the private answer store.
- Follow private salary policy. Do not select an unapproved out-of-range figure, silently lower an expectation, or mistake a band for an exact amount. Ask if the required option is unsupported. Keep a job-specific salary exception scoped to that job; it does not change the default expectation or authorise the same figure for another employer.
- Keep CV/SEEK profile dates and titles consistent with confirmed facts. If SEEK disallows a future date, ask for a truthful temporary explanation; do not invent an earlier date or modify the profile without approval. Skip duplicate CV-parser suggestions.
- For intended SEEK submissions, attach the correct tailored PDF plus the pack's cover letter wherever the form offers a cover-letter upload or a written cover-letter box; never select 'Don't include a cover letter' when the pack has one. A cover letter is attached to that single application and is not added to a saved-document bank, so it costs no saved-resume slot; the saved-resume cap applies to CV uploads only. Where the only option is the written box, paste the letter text and keep the PDF in the pack, recording that the file itself was not uploaded. Attach only other specifically requested supporting documents. Record the existing default CV before upload. If SEEK automatically changes it, restore the previous default, then reselect and verify the job's tailored attachment without making it default. Recheck both states after every selection: a reselect can retick the default box. Stop if restoring it needs unavailable authority. Do not change profile visibility incidentally.
- At the saved-CV limit, consult the private deletion preferences and current tool confirmation rules. Before a multi-pack run, count the saved list and plan which named non-default copies could go, so an upload does not stall at the cap. Keep headroom for the run's expected packs plus one spare rather than filling the last slot, and only plan deletions the private consent actually covers. Update the private saved-document ledger after any upload or deletion so the next run can plan from the recorded list instead of guessing; the live list is still checked in the browser. If permanent deletion needs action-time consent, obtain it for named oldest eligible non-default copies. Preserve the default, current/newer CVs and all local originals; never delete again on resume without checking what remains saved.
- Before Submit, verify recipient, files, answers, profile, reservation flag and approval. Persist `submitting` in permanent history **before clicking**. Click once. Confirm a visible success page/message before `submitted`; if ambiguous, write `submission_uncertain` and stop retries. Opening an external Apply link or a SEEK visited-site entry is not a submission.
- Do not solve CAPTCHAs without current confirmation. New contracts/declarations need their own required consent. Never store passwords, one-time codes or session tokens in these files.

## Save and Report

Update private answers only after explicit new answers or verified source facts; store provenance, date, question scope and any superseded answer. Preserve unknowns. Keep employer-specific approvals and answers scoped to their exact jobs.

Save `Job Records.json` with URL/ID, title, employer, salary evidence and gate status, location, posting/closing dates, component scores, base total, separate China/Mandarin bonus, confidence, band, reasons, gaps, route, reservation flag, questions, document filenames, QA result and submission status/evidence. Persist records incrementally, including exclusions and unfinished work. Never overwrite original CVs.

Maintain two dated lists: `Jobs for You to Apply.md` (reserved, external and blocked/approval-pending jobs, linking the prepared DOCX or submission PDF) and `Jobs Submitted via SEEK.md` (confirmed submissions only, linking submitted PDFs and confirmation). Record the daily-rule role on the applicable list. Reconcile both from current structured job/history records after material changes: remove resolved questions, superseded blockers and confirmed submissions from the actionable manual list. Retain a submission's original run association and actual submission date. A manual-list entry is not proof that its document pack is ready: label failed/unverified renders as draft or QA-blocked, link only existing files and state what is missing. If none submitted, say why. Preserve permanent application history even when the scan log is pruned. Keep approvals, screening and private facts out of shared skill bundles.

Report unique cards scanned, full ads scored, counts by score band, CVs completed, submissions, reserved role, whether the daily minimum was met and why not, and links to both lists. State incomplete coverage and outstanding answers plainly. Follow the user's notification settings for scheduled runs.

## Scan Log Helper

Python standard library only; no network or submission actions. `--root` is mandatory. Input is a JSON array of the three fields above, obtained from actual browser observations.

```sh
python3 scripts/scan_log.py prune --root "$JOBS_ROOT" --today YYYY-MM-DD
python3 scripts/scan_log.py merge --root "$JOBS_ROOT" --today YYYY-MM-DD --input /path/to/observed-jobs.json
python3 scripts/scan_log.py contains --root "$JOBS_ROOT" --today YYYY-MM-DD --url 'https://nz.seek.com/job/12345678'
```

Pass today's date in the configured timezone. `contains` emits JSON and does not grant permission to apply. The helper validates fields, locks updates and atomically replaces the file; corrupt input aborts without erasing history.
