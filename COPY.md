# Copy: TCS iON NQT Practice Pad

## 5-second clarity test

- **What it is:** One static practice page with 881 real TCS iON NQT questions scraped from six free prep sources.
- **Who it is for:** A fresher preparing for the TCS iON NQT exam who wants to solve questions directly instead of switching between tabs and PDFs.
- **Outcome:** Pick an answer on screen, check the worked solution right away, and keep progress saved locally in the browser.
- **Next action:** One primary button that opens the next unsolved question.

## Hero

- **Headline:** 881 TCS NQT questions
- **Subhead:** Scraped from IndiaBIX, OnlineStudy4u, TakeUForward, PlacementPapers, LogicWiz, and KnowledgeGate. Solve them here with instant answer checks and saved progress.
- **Stamp:** `X / 881 SOLVED` (switches to green when all 881 are solved)
- **Primary CTA:** Start solving

## Subject rail

- **Heading:** SUBJECTS
- **Rows:** Quant (540), Coding (190), Reasoning (88), Verbal (63)
- **Footer:** `{accuracy}% accuracy | {graded} graded | {bookmarked} saved`

## Solve workspace

- **Heading:** Practice queue
- **Lede:** Filter by subject, topic, source, or status. Keys A to D pick an option, Enter checks your answer, and Left or Right arrows move between questions.
- **Controls:** Subject pills, Topic dropdown, Source dropdown, Status dropdown (All, Unseen, Missed, Solved, Shown, Bookmarked), Search input, Shuffle, Reset filters.
- **Empty state:** No questions match this filter. Reset filters to return to the full queue.
- **Unkeyed TITA label:** Mark solved (no key)

## Sources sheet

- **Heading:** Where these questions came from
- **Lede:** Every question on this page came from a real free source listed below. Login-gated tests and handwritten-only answer keys are marked clearly.
- **Reset button:** Clear saved progress

## Boundaries and receipts

- 575 MCQ, 134 TITA, 172 coding problems (145 coding solutions checked with Python `ast.parse`).
- 9 diagram images saved locally under `assets/practice/`.
- Blocked or skipped: KnowledgeGate Reasoning and Verbal PDFs (HTTP 401), Testbook and TCS iON official practice test (login required).
- Progress stays in `localStorage` under `tcs-nqt-practice-v1`. Nothing leaves the browser.
