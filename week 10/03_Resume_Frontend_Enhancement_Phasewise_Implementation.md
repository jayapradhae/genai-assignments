# Resume RAG Application — Frontend Enhancement
## Complete Phase-wise Implementation Guide

> **Prerequisite:** The existing React + TypeScript + Vite frontend and backend ingestion/retrieval APIs are available.
>
> **Codebase rule:** Enhance the existing frontend project. Do not create a second frontend or replace working ingestion, search, result, or candidate-detail features.
>
> **Backend rule:** This is a frontend enhancement guide. Consume the existing backend pipeline; do not change backend business logic as part of these phases.
>
> **Phase gate:** Complete and verify one phase at a time. Do not start the next phase until the current phase has been reviewed and approved.

---

# 1. Purpose

Enhance the existing Resume RAG frontend so recruiters can understand and use the backend's complete search pipeline:

1. Retrieve matching resumes.
2. Remove duplicate candidates.
3. Re-rank candidates by relevance.
4. Optionally summarize candidate fit.
5. Display the final results and available pipeline information.

The existing resume upload, upload progress, processing, success, search, results, and candidate-detail features must continue to work.

## What this guide does not do

- Replace or redesign the backend search pipeline.
- Run a second client-side re-ranker or summarizer.
- Display counts, progress, scores, or summaries that the backend did not return.
- Remove existing ingestion or candidate-detail screens.

---

# 2. Enhancement Overview

The frontend is responsible for collecting search input, calling the appropriate existing API, and presenting the response clearly. The backend remains responsible for retrieval, deduplication, re-ranking, and summarization.

```text
Existing resume upload
        ↓
Existing ingestion API and MongoDB storage

Recruiter query + supported options
        ↓
Frontend validation and search state
        ↓
Existing backend search pipeline
  Retrieval → Deduplication → Re-ranking → Optional summaries
        ↓
Typed response mapping
        ↓
Final results + available pipeline information
        ↓
Existing candidate-detail view
```

---

# 3. Enhanced Frontend Flow

1. The recruiter enters a query and chooses only options supported by the backend.
2. The frontend trims and validates the query.
3. The frontend sends one request to the end-to-end search endpoint for the normal enhanced search flow.
4. The backend runs its configured retrieval and ranking pipeline.
5. The frontend maps the returned results and metadata into its UI types.
6. Results are displayed in backend-returned order.
7. Summaries, warnings, timings, counts, and scores are shown only when returned.
8. Selecting a result opens the existing candidate-detail view using its `resumeId`.

The normal search flow must not call individual retrieval, re-ranking, deduplication, and summarization endpoints in sequence if the existing end-to-end endpoint already performs those stages.

---

# 4. Updated Folder Structure

Merge the following responsibilities into the existing frontend structure. Create only folders or components that do not already exist; reuse and extend existing files where practical.

```text
src/
├── components/
│   ├── features/
│   │   ├── search/
│   │   │   ├── SearchForm
│   │   │   ├── SearchOptions
│   │   │   ├── PipelineStatus
│   │   │   └── SearchFeedback
│   │   ├── results/
│   │   │   ├── ResultsList
│   │   │   ├── ResultCard
│   │   │   ├── ResultSummary
│   │   │   ├── PipelineDetails
│   │   │   └── EmptyResults
│   │   └── candidate/
│   │       └── Existing candidate-detail components
│   └── layout/
│       └── Existing application shell and navigation
├── config/
│   └── branding
├── hooks/
│   ├── use-search
│   └── use-branding
├── lib/
│   ├── api/
│   │   ├── client
│   │   ├── search.api
│   │   └── candidate.api
│   └── stores/
│       ├── search.store
│       ├── chat.store
│       └── ui.store
└── types/
    ├── search.types
    └── candidate.types
```

This is a target organization, not a requirement to create every listed file. Keep existing component locations if they already follow a consistent pattern.

---

# 5. Updated UI Screen Planning

| Screen or area | Enhancement |
|---|---|
| Resume upload | Preserve existing upload, progress, processing, success, and error behavior. |
| Search controls | Keep the current query input and search mode; add only backend-supported options. |
| Search status | Show an overall searching state. Show individual stages only if the backend reports stage progress. |
| Search results | Display the final backend order, available candidate information, and summaries. |
| Pipeline details | Optionally display backend-returned timings, warnings, counts, and degraded status. |
| Candidate details | Preserve the existing detail view and use `resumeId` to identify a result. |
| Responsive layout | Ensure search controls, results, and details remain usable on small screens. |

---

# 6. New and Updated Component Planning

| Component | Responsibility |
|---|---|
| `SearchForm` | Collect and submit the query; prevent empty submissions. |
| `SearchOptions` | Present supported search options, such as a result limit or summary preference. |
| `PipelineStatus` | Show the overall request state without implying unreported progress. |
| `SearchFeedback` | Present validation, request errors, and degraded-search notices. |
| `ResultsList` | Render the returned result order and the empty-results state. |
| `ResultCard` | Show returned candidate fields and open candidate details. |
| `ResultSummary` | Display a candidate summary when one is present in the response. |
| `PipelineDetails` | Show optional backend-reported timings, warnings, and pipeline metadata. |

Keep API requests and response mapping out of individual result cards. Prefer existing components when they already cover these responsibilities.

---

# 7. Updated State Management Planning

Search state should track:

- The current query and supported options.
- Whether a request is in progress.
- The latest response and the query that produced it.
- Request errors and backend-reported degraded status.
- Candidate selection for the existing details view.

Use a clear lifecycle:

```text
idle → loading → success
                 ↘ degraded success
                 ↘ error
```

A degraded response containing usable results is not a request failure. Keep search state separate from ingestion state so clearing a conversation does not affect uploaded resumes.

---

# 8. Enhanced Search and Pipeline Flow

## Normal end-to-end search

1. Validate and normalize the query.
2. Submit one request to the backend end-to-end search endpoint.
3. Let the backend perform retrieval, deduplication, re-ranking, and optional summarization.
4. Map the response to frontend types in the API layer.
5. Render results in the order returned by the backend.
6. Display only the metadata present in the response.
7. Open candidate details by `resumeId`.

## Deduplication

- Treat `resumeId` as the stable candidate identity.
- The backend is the source of truth for pipeline deduplication.
- Do not silently deduplicate and reorder the final results in the browser.
- Show duplicate counts or before/after details only if the API provides them.

## Re-ranking

- Preserve the order returned by the backend.
- Use a returned rank or relevance value when available.
- Do not infer a relevance score from unrelated similarity scores.
- If the backend does not expose a before-and-after ranking, show the final ranked list only.

## Summarization

- Display candidate summaries when returned for individual results.
- Display a search-level summary only if the backend response provides one.
- If summaries are missing or unavailable, keep the candidate results usable.

---

# 9. Updated API Integration Planning

Keep endpoint paths, request construction, response parsing, and error translation inside the API layer.

## Existing endpoint roles

| Endpoint | Frontend use |
|---|---|
| `POST /v1/search` | Normal end-to-end search, including backend pipeline behavior supported by the current service. |
| `POST /v1/search/vector` | Standalone vector-search testing or a vector-only mode when required. |
| `POST /v1/search/bm25` | Standalone BM25 testing or a BM25-only mode when required. |
| `POST /v1/search/rerank` | Optional standalone testing; not a second re-ranking call in the normal end-to-end flow. |
| `POST /v1/search/summarize` | Optional standalone testing; not a second summarization call when the end-to-end flow already summarizes. |

Before implementation, compare this guide with the running backend and its existing request/response types. Do not assume a field exists just because a UI would be able to display it.

The end-to-end response may provide fields such as query, results, degraded status, warnings, and timings. Candidate results may include a `resumeId`, profile fields, source information, rank or score, and an optional summary. Treat optional fields as optional and map only fields confirmed by the backend.

---

# 10. Organization Branding and UI Polish Plan

Centralize organization-specific settings so branding can change without editing each component:

- Organization name and logo.
- Primary, accent, background, surface, and text colors.
- Brand-specific wording for titles and feedback.
- Optional organization-specific links or labels.

Apply the same visual system to upload, search, results, details, and notifications. Maintain readable color contrast, visible keyboard focus, consistent spacing, and responsive layouts. Provide useful alternative text for logos.

---

# 11. Validation Handling

Validate input before submitting:

- Query is present and not only whitespace.
- Query length is within the backend's limit.
- Result limits and other options are within supported bounds.
- Filters match the types expected by the backend.

Show validation feedback next to the relevant control. The backend remains authoritative; translate its validation errors into clear user-facing messages.

---

# 12. Error Handling

| Situation | UI behavior |
|---|---|
| Invalid input | Explain what needs correction and do not submit. |
| Request failure | Show a clear error and retry option; retain the query. |
| No results | Show an empty state, not an error. |
| Degraded success | Keep usable results visible and show a brief notice if the backend reports fallback or warnings. |
| Summary unavailable | Keep results visible and omit the missing summary. |

Do not expose stack traces, secrets, or raw internal errors in the UI.

---

# 13. Loading States

For a synchronous end-to-end request:

- Show an overall searching state.
- Disable duplicate submissions while the request is active.
- Preserve the query if the request fails.
- Display pipeline timings after completion if returned by the backend.

Show separate live stages such as retrieving, deduplicating, re-ranking, and summarizing only if the backend provides streaming or stage-level progress. Otherwise, do not imply that the frontend knows which stage is currently running.

---

# 14. End-to-End Testing Plan

Test mocked flows first, then verify against the running backend and an already-ingested resume.

## Functional checks

- Existing upload validation, progress, completion, and error flows still work.
- Empty and invalid search input is blocked.
- Loading state prevents duplicate submissions.
- Results appear in backend-returned order.
- Candidate details open for the selected `resumeId`.
- Optional summaries and pipeline details appear when supplied and are omitted when absent.
- Degraded responses keep usable results visible.
- Search mode and supported options reach the expected endpoint.

## Integration checks

- End-to-end search returns results for the test query.
- Returned candidate IDs are valid and do not contain duplicates when the backend contract guarantees deduplication.
- Re-ranking order is reflected in the UI.
- Summaries are shown only when returned.
- Backend warnings and timings are rendered safely.

## Regression checks

- Resume upload remains available.
- Search mode controls still work.
- Existing result cards and candidate details still work.
- Keyboard navigation and responsive layouts remain usable.
- No uncaught UI errors occur during normal and failed requests.

---

# 15. Phase-wise Enhancement Implementation

Complete each phase's work and checkpoint before moving on. Record progress in the checkboxes below.

## Phase 1 — Baseline and API Contract Alignment

**Goal:** Confirm existing behavior and the actual backend request/response contract.

- [ ] Run the existing frontend and record the working upload, search, results, and candidate-detail flows.
- [ ] Confirm actual search endpoints, accepted options, response fields, and error formats.
- [ ] Identify which deduplication, re-ranking, and summary details are returned by the backend.
- [ ] Keep unsupported fields out of the frontend contract.

**Checkpoint:** Existing features still work, and the API contract is documented from the running backend rather than assumed.

**Approval gate:** Do not start Phase 2 until this checkpoint is verified and approved.

## Phase 2 — Typed API Mapping

**Goal:** Make the frontend understand the confirmed end-to-end response.

- [ ] Update or add frontend search types for confirmed response fields.
- [ ] Keep endpoint calls and response mapping in the API layer.
- [ ] Handle optional fields without inventing default pipeline data.
- [ ] Add focused API mapping tests.

**Checkpoint:** Tests cover successful responses, empty results, optional fields, and backend-reported degraded responses.

**Approval gate:** Do not start Phase 3 until this checkpoint is verified and approved.

## Phase 3 — Search Options and State

**Goal:** Connect supported search options to request state.

- [ ] Add only options accepted by the backend.
- [ ] Track query, loading, result, error, and degraded states.
- [ ] Prevent duplicate submissions.
- [ ] Keep ingestion and search state independent.

**Checkpoint:** State transitions are correct for success, empty results, degraded success, and request failure.

**Approval gate:** Do not start Phase 4 until this checkpoint is verified and approved.

## Phase 4 — Results and Candidate Details

**Goal:** Present final backend results while preserving the existing candidate-detail experience.

- [ ] Render results in the order returned by the backend.
- [ ] Identify candidates using `resumeId`.
- [ ] Show returned rank, score, source, and profile fields only when available.
- [ ] Preserve the existing candidate-detail interaction.

**Checkpoint:** Results render correctly and selecting a result opens its details.

**Approval gate:** Do not start Phase 5 until this checkpoint is verified and approved.

## Phase 5 — Deduplication and Re-ranking Details

**Goal:** Make backend deduplication and re-ranking understandable in the UI.

- [ ] Preserve the backend's deduplicated final list.
- [ ] Display deduplication counts or before/after data only if returned.
- [ ] Display backend-provided rank or relevance data.
- [ ] Do not perform a second browser-side re-ranking pass.

**Checkpoint:** The UI accurately reflects the backend response without fabricated counts or scores.

**Approval gate:** Do not start Phase 6 until this checkpoint is verified and approved.

## Phase 6 — Summarization

**Goal:** Display available candidate-fit summaries.

- [ ] Connect the supported summary option to the end-to-end request.
- [ ] Show a candidate summary when returned for that candidate.
- [ ] Show an overall search summary only if the backend provides it.
- [ ] Keep results visible when summaries are absent or unavailable.

**Checkpoint:** Summary display and summary-unavailable behavior are verified.

**Approval gate:** Do not start Phase 7 until this checkpoint is verified and approved.

## Phase 7 — Branding and Responsive Polish

**Goal:** Apply organization branding consistently without breaking existing screens.

- [ ] Centralize organization name, logo, and theme values.
- [ ] Apply consistent styles to upload, search, results, details, and feedback.
- [ ] Check contrast, keyboard focus, and small-screen layouts.

**Checkpoint:** Existing and enhanced screens remain responsive and accessible.

**Approval gate:** Do not start Phase 8 until this checkpoint is verified and approved.

## Phase 8 — End-to-End and Regression Verification

**Goal:** Verify the enhanced experience against mocked responses and the actual backend.

- [ ] Run focused component and API tests.
- [ ] Run the full frontend test, build, lint, and formatting checks.
- [ ] Test an end-to-end search using an already-ingested resume.
- [ ] Recheck upload, search, candidate details, loading, empty, degraded, and error states.

**Checkpoint:** Enhanced pipeline output is displayed correctly and all baseline features continue working.

**Approval gate:** Mark the enhancement complete only after this checkpoint is reviewed and approved.

---

# 16. Final End-to-End Enhanced Flow

```text
Upload resume
     ↓
Existing ingestion flow completes
     ↓
Enter a search query and supported options
     ↓
Frontend validates and submits the query
     ↓
Backend retrieves, deduplicates, re-ranks,
and optionally summarizes candidates
     ↓
Frontend displays final results and available
pipeline information
     ↓
Select a result to view candidate details
```

The frontend's role is to make the existing backend pipeline clear and usable while preserving the working upload, search, results, and candidate-detail experience.
