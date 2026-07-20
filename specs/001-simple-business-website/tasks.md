---
description: "Task list for Simple Business Website implementation"
---

# Tasks: Simple Business Website

**Input**: Design documents from `specs/001-simple-business-website/`  
**Prerequisites**: plan.md ✅, spec.md ✅, research.md ✅, data-model.md ✅, contracts/ ✅

**Organization**: Tasks are grouped by user story to enable independent implementation and testing. Both user stories (US1 and US2) are P1 priority and equally critical for MVP.

## Format: `- [ ] [ID] [P?] [Story?] Description with file path`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1, US2)
- **File paths**: Static website files in `/docs/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and GitHub Pages structure

- [x] T001 Create `/docs/` directory structure at repository root
- [x] T002 [P] Create GitHub Pages configuration file `_config.yml` (disable Jekyll)
- [x] T003 [P] Create `.gitignore` for standard ignore patterns

**Checkpoint**: GitHub Pages repository structure ready

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core styling framework and semantic HTML foundation required by both user stories

**⚠️ CRITICAL**: These tasks MUST complete before US1 and US2 implementation can begin

- [x] T004 Create base HTML5 structure in `docs/index.html` with semantic landmarks (`<header>`, `<main>`, `<footer>`, `<section>`)
- [x] T005 [P] Create 1980s console aesthetic CSS foundation in `docs/styles.css` (black #000000 background, green #00FF00 text, monospace font)
- [x] T006 [P] Implement responsive CSS media queries for mobile (320px+), tablet (768px+), desktop (1024px+) in `docs/styles.css`
- [x] T007 [P] Define CSS color scheme variables and contrast validation (WCAG AA: luminance ratio ≥ 4.5:1) in `docs/styles.css`
- [x] T008 Create keyboard focus indicators and accessibility styling for all interactive elements in `docs/styles.css`
- [x] T009 Setup semantic HTML heading hierarchy (single `<h1>` for business name, `<h2>` for sections) in `docs/index.html`

**Checkpoint**: Foundation ready - both user story tasks can now proceed in parallel

---

## Phase 3: User Story 1 - View Business Presence Online (Priority: P1) 🎯 MVP

**Goal**: Visitors immediately see business name, tagline, and service description with readable 1980s console aesthetic  
**Independent Test**: Visit `http://localhost:8000/docs/` and verify business name is prominently displayed, description is readable, and content adapts to all device sizes

### Implementation for User Story 1

- [x] T010 [P] [US1] Create `<header>` section with `<h1>` business name ("Help You Excel") in `docs/index.html`
- [x] T011 [P] [US1] Create tagline `<p>` with secondary styling ("Practical Technology Help for Small Businesses") in `docs/index.html`
- [x] T012 [P] [US1] Create "About" section with full business description paragraph in `docs/index.html`
- [x] T013 [US1] Style header with prominent text size, border styling, and console aesthetic in `docs/styles.css` (depends on T010)
- [x] T014 [P] [US1] Create "Services Include" section with `<ul>` of 6 services (Microsoft Excel, Access, video production, tech support, workflows, problem-solving) in `docs/index.html`
- [x] T015 [US1] Implement service list styling with ASCII-style indicators (e.g., "> ") in `docs/styles.css` (depends on T014)
- [x] T016 [P] [US1] Create "A Practical Approach" section with explanation paragraph in `docs/index.html`
- [x] T017 [US1] Validate heading hierarchy: no skipped levels, single `<h1>`, all sections use `<h2>` in `docs/index.html` (depends on T010–T016)
- [x] T018 [US1] Test content readability on mobile (320px) viewport; adjust padding/margins if text overlaps or requires horizontal scroll in `docs/styles.css` (depends on T006)

**Checkpoint**: User Story 1 complete—business presence visible and readable on all devices

---

## Phase 4: User Story 2 - Find Contact Information (Priority: P1)

**Goal**: Visitors easily locate email contact and can click to open email client without scrolling through excessive content  
**Independent Test**: Visit page, verify email link is visible above the fold, click email to open mail client, test on mobile (email and contact formatted correctly)

### Implementation for User Story 2

- [x] T019 [P] [US2] Create `<footer>` section with `role="contentinfo"` semantic landmark in `docs/index.html`
- [x] T020 [P] [US2] Create "Get in Touch" section with introductory paragraph in `docs/index.html`
- [x] T021 [P] [US2] Create email link as `<a href="mailto:Paul@HuExcel.com">Paul@HuExcel.com</a>` in `docs/index.html`
- [x] T022 [P] [US2] Add domain reference `<p>Website: <strong>HUExcel.com</strong></p>` in `docs/index.html`
- [x] T023 [US2] Style footer with border, padding, and centered text in `docs/styles.css` (depends on T019)
- [x] T024 [US2] Style email link with console aesthetic (green text, visible underline, hover color #00AA00) in `docs/styles.css` (depends on T021)
- [x] T025 [P] [US2] Verify email link is clickable and keyboard-accessible (Tab key navigable, Enter activates) in `docs/index.html`
- [x] T026 [US2] Test contact info displays without horizontal scrolling on mobile (320px) and touch targets are ≥ 44px in `docs/styles.css` (depends on T006)
- [x] T027 [US2] Verify contact info is visible above viewport fold on all devices in `docs/index.html` (depends on layout decisions)

**Checkpoint**: User Story 2 complete—contact information easily accessible and formatted for all devices

---

## Phase 5: Polish & Cross-Cutting Concerns

**Purpose**: Accessibility validation, performance testing, and deployment readiness

- [x] T028 [P] Run axe DevTools accessibility audit on `docs/index.html` and resolve any Level AA violations
- [x] T029 [P] Verify WCAG 2.1 Level AA compliance: heading hierarchy, color contrast (≥4.5:1), keyboard navigation, semantic HTML
- [ ] T030 [P] Test page with screen reader (NVDA on Windows, VoiceOver on Mac/iOS) to ensure all content is announced correctly
- [ ] T031 Run Lighthouse audit in Chrome DevTools for `docs/index.html`:
  - Performance score ≥ 90
  - Accessibility score ≥ 95
  - Best Practices ≥ 80
  - Complete Lighthouse report saved to `docs/lighthouse-report.html`
- [ ] T032 [P] Verify page load time < 2 seconds on 4G throttling (Chrome DevTools Network tab)
- [ ] T033 [P] Cross-browser testing on Chrome, Firefox, Safari (latest versions) to ensure console aesthetic renders consistently
- [ ] T034 [P] Mobile device testing on iPhone 12/SE (iOS Safari) and Android device (Chrome) to verify responsive layout and touch interactions
- [ ] T035 [P] Test edge cases: page with JavaScript disabled, CSS fails to load, image loading delay
- [x] T036 Create `docs/README.md` with deployment instructions, local testing steps, and maintenance guide (reference quickstart.md)
- [x] T037 Create sample business data as JSON comments in `docs/index.html` for easy future editing (business name, email, services list, aesthetic colors)
- [x] T038 [P] Verify all files are committed to git and ready for GitHub Pages deployment
- [x] T039 Perform final visual review: console aesthetic is consistent, text is readable, no visual bugs on all tested devices
- [x] T040 Document deployment checklist completion and confirm owner (Paul) can edit HTML in Visual Studio without breaking page

**Checkpoint**: Website fully tested, accessible, performant, and ready for production deployment

---

## Phase 6: Deployment

**Purpose**: Deploy website to GitHub Pages and configure custom domain

- [x] T041 Push all files to GitHub repository: `/docs/`, `_config.yml`, `.gitignore`, `README.md`
- [ ] T042 Enable GitHub Pages in repository Settings:
  - Source: `master` branch, `/docs/` folder
  - Wait for "Your site is published at..." message
- [ ] T043 [P] Configure GitHub Pages custom domain in Settings → Pages:
  - Enter custom domain: `HUExcel.com`
  - Save (creates `CNAME` file automatically)
- [ ] T044 [P] Update DNS records at domain registrar (GoDaddy/NameCheap):
  - Add A records pointing to GitHub's IPs: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
  - OR add CNAME for `www` subdomain to `HUExcel.github.io`
- [ ] T045 Wait for DNS propagation (5–15 minutes) and verify website is accessible at `https://HUExcel.com`
- [ ] T046 Perform final acceptance test on live domain:
  - Business name visible and readable
  - Contact email link works
  - Page responsive on mobile (iPhone and Android)
  - No console errors (F12 DevTools)
  - Owner (Paul) confirms page meets requirements

**Checkpoint**: Website live and ready for visitors

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup)**: No dependencies - can start immediately
- **Phase 2 (Foundational)**: Depends on Phase 1 completion - BLOCKS all user story work
- **Phase 3 & 4 (User Stories 1 & 2)**: Both depend on Phase 2 completion
  - US1 and US2 can proceed in parallel (different HTML sections, same stylesheet foundation)
  - US1 focuses on header, services, approach sections
  - US2 focuses on footer, contact section
- **Phase 5 (Polish)**: Depends on US1 + US2 completion
- **Phase 6 (Deployment)**: Depends on Phase 5 completion (testing, documentation, final review)

### User Story Dependencies

- **User Story 1 (P1) - View Business Presence**: No dependency on US2 - can be tested independently
- **User Story 2 (P1) - Find Contact**: No dependency on US1 - can be tested independently
- Both stories share Phase 2 foundational tasks but have no direct dependencies on each other

### Within Each Phase

- Setup tasks (Phase 1): Can run in parallel [P]
- Foundational tasks (Phase 2): Styling tasks [P] can run in parallel; structure tasks are sequential
- User Story tasks: Styling tasks [P] can run in parallel with HTML structure tasks (different files)
- Polish tasks: Most validation tasks [P] can run in parallel; Lighthouse report depends on all implementation complete
- Deployment: Sequential - GitHub Pages must be enabled before DNS configuration

### Parallel Opportunities

**Phase 1 (Setup)**:
```
T002 + T003 run in parallel (both create config files)
```

**Phase 2 (Foundational)**:
```
T005 (CSS foundation) + T006 (media queries) can start together
T007 (CSS variables) waits for T005
T008 (focus indicators) can run with T005-T007
```

**Phase 3 (US1)**:
```
T010 + T011 + T012 + T014 + T016 create HTML sections in parallel [P]
T013 + T015 style sections after their HTML exists (sequential per section)
T018 validates after all HTML complete
```

**Phase 4 (US2)**:
```
T019 + T020 + T021 + T022 create footer content in parallel [P]
T023 + T024 style footer after T019
T025 + T026 test after styling complete
```

**Phase 5 (Polish)**:
```
T028 + T029 + T030 run axe + manual accessibility tests in parallel [P]
T032 + T033 + T034 run performance/browser/mobile tests in parallel [P]
T031 (Lighthouse) can run with other tests [P]
T035 edge case testing runs parallel [P]
T036 + T037 documentation tasks run in parallel [P]
T039 + T040 final review after all tests pass
```

---

## Parallel Example: Phase 3 User Story 1 (US1)

```
Timeline:
1. Create HTML content tasks [P]:
   - T010: Add `<h1>` business name
   - T011: Add tagline
   - T012: Add About section
   - T014: Add Services list
   - T016: Add Approach section
   
2. Style tasks (must wait for HTML):
   - T013: Style header (depends on T010)
   - T015: Style services (depends on T014)

3. Validation:
   - T017: Validate heading hierarchy (depends on T010–T016 complete)
   - T018: Test mobile responsiveness (depends on T006 + all HTML complete)
```

**Execution Time**: Create all HTML ~5 min (parallel), style ~3 min, validate ~2 min = ~10 min total for US1

---

## Parallel Example: Phase 5 Polish & Validation

```
Timeline:
1. Accessibility validation [P]:
   - T028: axe DevTools audit
   - T029: Manual WCAG check
   - T030: Screen reader testing

2. Performance validation [P]:
   - T031: Lighthouse audit
   - T032: Page load time
   - T033: Cross-browser testing
   - T034: Mobile device testing

3. Documentation [P]:
   - T036: README.md
   - T037: Business data comments
   - T038: Git commit check

4. Sequential final steps:
   - T039: Visual review (depends on all above)
   - T040: Owner approval (depends on T039)
```

**Execution Time**: Run all [P] tasks concurrently (~15 min), then final review (~5 min) = ~20 min total for Phase 5

---

## Implementation Strategy

### MVP First (Recommended Path)

1. ✅ **Complete Phase 1–2**: Setup + Foundational (10 min)
2. ✅ **Complete Phase 3**: User Story 1 (View Business Presence) (10 min)
3. ✅ **Test US1 independently**: Local browser test (2 min)
4. ✅ **Complete Phase 4**: User Story 2 (Find Contact) (10 min)
5. ✅ **Test US1 + US2 together**: Full page walkthrough (3 min)
6. ✅ **Complete Phase 5**: Polish & validation (20 min)
7. ✅ **Complete Phase 6**: Deploy to GitHub Pages + custom domain (15 min)

**Total MVP Timeline**: ~70 minutes

### Team Execution (Recommended for Parallel Execution)

If multiple people working:

- **Developer A**: Phase 1–2 (Setup + Foundational HTML/CSS) — 15 min
- **Developer B**: Phase 3 US1 (HTML + Styling) — 10 min (can start after T004)
- **Developer C**: Phase 4 US2 (HTML + Styling) — 10 min (can start after T004)
- **All**: Phase 5 (Run tests in parallel) — 20 min (start after Phases 3–4 complete)
- **All**: Phase 6 (Deployment) — 15 min

**Total Timeline with Parallelization**: ~40 minutes (vs. 70 min sequential)

---

## Success Criteria (from spec.md mapped to tasks)

| Spec Success Criterion | Task Coverage |
|---|---|
| SC-001: Locate info within 5 seconds | T010, T011, T019, T021 (prominently positioned HTML) + T024 (styled for visibility) |
| SC-002: Render on all devices with console aesthetic | T006 (responsive CSS), T013–T015, T023–T024 (styling for all sizes), T034 (mobile testing) |
| SC-003: Load < 2 seconds on 4G | T032 (performance validation) + T031 (Lighthouse) |
| SC-004: Owner approval | T040 (owner confirmation) + T036 (documentation) |
| SC-005: WCAG 2.1 Level AA | T028–T030 (accessibility validation), T009 (heading hierarchy), T008 (keyboard accessibility) |

All user stories independently testable and independently deliverable.

