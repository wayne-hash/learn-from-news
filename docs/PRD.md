# Product Requirements Document (PRD)
## English Learning Platform - MVP (Cold-Start Phase)

**Document Version:** 1.2
**Product Type:** Mobile App / Responsive Web (PWA-first recommended for MVP)
**Core Positioning:** An English intensive-reading platform based on legally clean content (VOA self-produced, public-domain classics, LibriVox audio), offering step-by-step intensive reading, bilingual explanations, tap-to-translate, shadowing, cloze review, auto-generated notes, and sequential unlocking.

> **Note:** This document is the consolidated English-only version of the MVP requirements.
> If earlier drafts differ from this version, this document is the source of truth.

---

## 1. Product Scope & Objectives

### 1.1 MVP Goals
1. Deliver a complete learning loop: **Guide -> Intensive Reading -> Shadowing -> Cloze -> Notes -> Completion & Unlock**.
2. Let users select content by **Content Domain** and **Difficulty Level**.
3. Enforce **sequential unlocking within each Domain x Difficulty track**.
4. Auto-generate structured intensive-reading notes upon completion.
5. Allow free switching across domains/difficulties without losing progress.
6. Use **My Achievements** as the primary entry point for reviewing completed chapters and re-practice.
7. Ensure copyright-compliant content sourcing during cold start.
8. Keep the MVP learnable on a PWA with guest progress stored locally.

### 1.2 Out of Scope (MVP)
- TED Talks and paid external-magazine deep content, shown as "Coming Soon" until licensed.
- Standalone Review tab/module.
- Difficulty self-assessment or recommended-level test.
- Social features, classroom/enterprise admin, advanced adaptive AI grading.
- Automatic shadowing scoring, recording upload, and advanced speech evaluation.
- Note regeneration.
- Advanced badges, streaks, or gamified achievements.

---

## 2. Target Users
- College students and working professionals with basic English foundations (A2-C1) who want structured intensive reading rather than passive listening.
- Learners who prefer choosing topics of interest and progressing at their own pace.
- Guest users who first want to test the learning loop before upgrading to VIP.

---

## 3. Information Architecture & Navigation

### 3.1 Global Bottom Navigation (3 Tabs)
1. **Discover** - Select Domain -> Select Difficulty -> Content List
2. **Learning** - In-progress units / Continue Learning
3. **Me** - Account Management, Intensive Reading Notes, Vocabulary Book, My Achievements, Settings

> Note: No standalone "Review" tab. Review is accessed via **Me -> My Achievements**, **Intensive Reading Notes**, or **Vocabulary Book**.

### 3.2 Primary User Flow
```text
Guest / VIP
-> Select Domain
-> Select Difficulty
-> Content List
-> Learning Unit (Guide -> Intensive Reading -> Shadowing -> Cloze -> Notes)
-> Completion & Unlock
-> Return to List / Go to My Achievements
```

---

## 4. Content Framework

### 4.1 Content Domains
**Active Domains (8):**
1. News & Current Affairs
2. Daily Life
3. Workplace & Business
4. Campus & Education
5. Motivation & Personal Growth
6. People & Biographies
7. History & Culture
8. Literature & Entertainment

**Coming Soon (2, greyed out):**
- TED Talks
- In-depth Foreign Media (licensed only)

Each domain card displays: domain name, icon, content count, user progress, and unlock status per difficulty.

### 4.2 Difficulty Levels (CEFR-aligned)
| Level | Label | Reference CEFR | Target Skill |
|---|---|---|---|
| L1 | Beginner | A2 | Main clauses, high-frequency chunks |
| L2 | Intermediate | B1 | Complex clauses, translation shifts |
| L3 | Advanced | B2 | Long sentences, tone and rhetoric |
| L4 | Challenge | C1 | Literary expression, cultural context |

> No difficulty self-test or recommendation entry is provided. Users select levels directly based on static descriptions and content counts.

### 4.3 Content Sources & Compliance Rules
| Source | Coverage | Copyright Status | Usage Rule |
|---|---|---|---|
| VOA Learning English (self-produced) | News, Life, Workplace, Campus, People, History, etc. | Public domain; attribution required | Full article allowed; filter out AP / Reuters / AFP / AP Photo / via AP content |
| Project Gutenberg | Literature, Biographies, History, Motivation | Public domain | Select self-contained short stories or excerpts |
| Standard Ebooks | Same as above | CC0 | Preferred for high text-quality units |
| world-english.org Classic Short Stories | Literature, Life, People | Public domain | Use as selection catalog; source actual text from public-domain repositories |
| Internet Archive short-story collections | Literature, Life, People | Public domain | Source short stories where appropriate |
| LibriVox | Shadowing audio pairing | Public-domain recordings | Pair with public-domain texts; manually screen audio quality |

**Editorial Constraint:** Do not publish full translations of copyrighted external media. Use excerpts for teaching/analysis only where permitted. Label AI-assisted explanations as "AI-assisted, editorially reviewed."

---

## 5. Unlocking & Progress State Machine

### 5.1 Track Isolation
- Progress and unlocking are calculated independently per **Domain x Difficulty** track.
- Different difficulty tracks inside the same domain do **not** share progress.
- The first item in every Domain x Difficulty track is unlocked by default.
- Within the same track, the next item unlocks only after the previous item is marked **Completed**.

**Example:**
| Domain | L1 Track | L2 Track | L3 Track | L4 Track |
|---|---|---|---|---|
| News | Item 1 unlocked by default; completing it unlocks Item 2 | Item 1 unlocked by default | Item 1 unlocked by default | Item 1 unlocked by default |

### 5.2 Item Status
| Status | Trigger | Available Actions |
|---|---|---|
| Locked | Previous item in the same track not completed | Cannot enter; show "Complete [Previous Title] to unlock" |
| Unlocked | First item in track, or previous item completed | Can start |
| In Progress | Entered unit but not marked completed | Can resume from the last uncompleted step; does not unlock next item |
| Completed | All five steps completed and user confirms completion on Notes | Auto-generate notes; unlock next item; record in My Achievements |

### 5.3 Cross-Track Switching
- Users may switch domains or difficulties at any time.
- Progress in other tracks is preserved and never reset.
- Exiting mid-unit auto-saves draft and sets status to **In Progress**.
- The next entry resumes from the last uncompleted step in the five-step sequence.

---

## 6. Functional Requirements

### FR-1: Guest Trial & VIP Boundary
- Guest mode is limited to **3 completed units globally**, across any Domain x Difficulty track.
- After the guest reaches 3 completed units, further entry into any new learning unit triggers the VIP / upgrade flow.
- The 3 completed units remain available in local guest progress.
- Guest progress is stored locally in the browser using localStorage or IndexedDB.
- Guest data is not synchronized to an account in MVP.
- The UI must clearly tell users that local guest data may be lost if browser data is cleared or the user switches devices.

### FR-2: Domain Selection
- Display 8 active domain cards + 2 "Coming Soon" greyed-out cards.
- Each active card shows domain name, icon, total units, user completion progress, and unlock status per difficulty.
- "Coming Soon" cards may support interest sign-up, but that is not required in MVP.

### FR-3: Difficulty Selection
- Display L1-L4 with labels, CEFR references, and static descriptions.
- Show number of units and completed count for the selected domain x difficulty.
- Remember last selected domain/difficulty for returning users.

### FR-4: Content List
- Top filter bar: switch Domain and Difficulty freely without losing progress.
- Each list item displays:
  - Title
  - Source tag
  - Difficulty level
  - Word count / estimated duration
  - Feature tags: Audio Available / Text Only / Shadowing Available / Cloze Available
  - Status: Locked / Unlocked / In Progress / Completed
- Locked items: greyed out + lock icon + explicit unlock condition.
- Completed items: enter Review Mode directly.

### FR-5: Learning Unit (5-Step Flow)
Persistent unit header: Title, Source, Difficulty, 5-step progress indicator, Back / Switch Domain, auto-save draft.

| Step | Core Features | Interaction Requirements |
|---|---|---|
| **1. Guide** | Pre-reading introduction, context, learning objectives, audio preview if available | Required step before entering Intensive Reading |
| **2. Intensive Reading** | Paragraph-level text, sentence breakdown, grammar highlights, key word/phrase annotation, tap-to-translate | Tap any word or preset phrase -> popup with translation, phonetic if available, part of speech, meaning, and optional add-to-vocabulary action |
| **3. Shadowing** | Listen, repeat, and user self-evaluation | No scoring in MVP; fallback to browser TTS when available; text-only self-assessment when neither original audio nor TTS is available |
| **4. Cloze** | Auto-generated blanks, word-level or phrase-level, 1-2 blanks per sentence | User must click every blank to reveal the answer; completion requires all generated blanks to be viewed |
| **5. Notes** | Template-based note generation with summary, key words, new words, example sentences, grammar points, and cloze items | Required final step; user can edit or delete the note; completion unlocks the next item |

- Steps must be completed in strict order: Guide -> Intensive Reading -> Shadowing -> Cloze -> Notes.
- Users cannot skip or reorder steps during the first pass of a unit.
- A unit is completed only when all five steps are completed.
- Review mode is available only after a unit is completed; after completion, users may freely revisit completed steps.

### FR-6: Completion & Unlock Page
- Display completion summary:
  - Note count
  - Key words / new words
  - Cloze blanks revealed
  - Shadowing self-assessment result if available
- System actions:
  1. Generate structured intensive-reading note.
  2. Unlock next item in the same Domain x Difficulty track.
  3. Add completed chapter to My Achievements.
- Buttons:
  1. **Learn Next**
  2. **Return to Content List**
  3. **Go to My Achievements**

### FR-7: Auto-Generated Intensive Reading Notes
Triggered when user completes the Notes step. Notes use a structured template, not free-form LLM generation, in MVP.

Modules:
1. Article metadata
2. Summary
3. Key words
4. New words
5. Example sentences
6. Grammar points
7. Cloze items

Rules:
- Omit a module when there is no meaningful content.
- For short articles, use lightweight generation rules instead of forcing a fixed number of items.
- Notes are viewable, editable, and deletable.
- Note export is recommended but not required in MVP.
- Note regeneration is not included in MVP.

### FR-8: Me / Personal Center
Sections:
- Account / VIP status
- Intensive Reading Notes
- Vocabulary Book
- **My Achievements**
- Settings

### FR-9: My Achievements & Review Entry
- Display completed chapters grouped by Domain and Difficulty.
- Each item shows title, difficulty, and status.
- This is also the entry point for re-practice.
- Clicking any completed chapter opens Review Mode:
  - Revisit Guide, Intensive Reading, Notes
  - Redo Shadowing / Cloze
  - Does not overwrite the original completed state or original note unless the user explicitly saves a new version

---

## 7. Edge Cases & Business Rules
1. **Midway Exit:** Auto-save draft at any step; resume from the last uncompleted step.
2. **Cross-Domain/Difficulty Switching:** Independent track progress; never reset.
3. **Re-learning Completed Chapter:** Enters Review Mode; no duplicate unlocking; original note is preserved unless the user saves a new version.
4. **No Audio:** Use TTS fallback when available; otherwise text-only Shadowing self-assessment; completion is never blocked.
5. **Guest Progress:** Stored locally; no account sync in MVP; warn users about local-only data.
6. **New Content Addition:** Appended to the end of the corresponding Domain x Difficulty track; does not alter existing unlock states.
7. **Lock Prompt:** Must always state which specific previous chapter needs completion.
8. **Cloze Data Gap:** If a blank answer is missing, hide that blank from the completion requirement and record it as a data issue.
9. **Note Generation Failure:** Fall back to a minimal note with summary and key words; allow manual editing.

---

## 8. Data Entities (High-Level)
- **User**: id, login_type, vip_status, language_pref, audio_pref
- **Domain**: id, name, status (active/coming_soon)
- **Unit**: id, domain_id, difficulty, order_index, title, source_tag, word_count, duration, audio_url, feature_tags, copyright_status
- **UserTrackProgress**: user_or_guest_key, domain_id, difficulty, unlocked_unit_ids, completed_unit_ids, in_progress_unit_id
- **UnitProgress**: user_or_guest_key, unit_id, status, current_step, step_states, draft_data, completed_at
- **StepState**: user_or_guest_key, unit_id, step, completed, progress_data
- **VocabularyItem**: user_or_guest_key, word/phrase, phonetic, pos, meaning_en, source_sentence, unit_id, added_at
- **Note**: id, user_or_guest_key, unit_id, metadata, summary, key_words, new_words, example_sentences, grammar_points, cloze_items, updated_at
- **AchievementRecord**: user_or_guest_key, unit_id, domain_id, difficulty, completed_at

---

## 9. Non-Functional Requirements
- Mobile-first responsive UI; PWA recommended for MVP.
- Guest and VIP progress must be stored reliably in local storage; local corruption should allow a reset action.
- Audio playback and TTS fallback must degrade gracefully.
- Tap-to-translate popup latency target: under 500ms for cached/preloaded vocabulary.
- Offline PWA support for cached units is required for MVP usability.
- Content ingestion pipeline must enforce keyword filtering for disallowed wire-service content before publication.
- VOA self-produced content must display source attribution.
- AI-assisted explanations must be reviewed and labeled transparently.

---

## 10. Content Production Pipeline

The content pipeline is required before content can enter the product.

Pipeline steps:
1. Select source article or public-domain excerpt.
2. Normalize text, remove disallowed wire-service content, and split into 300-500 word units.
3. Map the unit to a Domain.
4. Apply machine difficulty classification.
5. Add paragraph segmentation, key-word annotations, grammar highlights, and bilingual explanation blocks.
6. Generate cloze blanks automatically and verify blank density.
7. Pair shadowing audio where available; otherwise mark the unit as text-only shadowing.
8. Run template validation for note generation.
9. Human editorial review of difficulty label, annotations, cloze blanks, and copyright status.
10. Publish to the corresponding Domain x Difficulty track.

Pipeline output must be a structured content package containing:
- Text
- Audio source or text-only flag
- Paragraph segmentation
- Key-word / phrase annotations
- Grammar highlights
- Bilingual explanations
- Cloze data
- Difficulty label
- Metadata and copyright information

During cold start, machine-generated difficulty labels must be confirmed by a human before publication.

---

## 11. Exception & Edge Rules
- **Audio failure:**
  - Retry loading the audio source.
  - Fall back to browser TTS if available.
  - If TTS is unavailable, allow text-only Shadowing self-assessment so the unit can still be completed.
- **Missing tap-to-translate data:**
  - Show the word/phrase and a basic definition if available.
  - Mark the missing explanation for editorial follow-up without blocking reading.
- **Missing cloze answer:**
  - Hide that specific blank from the cloze step and record it as a data issue.
  - Do not count the missing blank toward the "all blanks revealed" completion requirement.
- **Note generation failure:**
  - Fall back to a minimal note containing only summary and key words.
  - Mark the note as degraded and allow manual editing.
- **PWA offline:**
  - Cached units remain learnable offline.
  - Non-cached units must show a clear offline notice.
- **Corrupt local guest data:**
  - Offer a "Reset local guest progress" action.
  - Preserve VIP/account data separately from local guest data when accounts are later supported.

---

## 12. All MVP Addenda (Confirmed Decisions)
- Guest: 3 completed units globally, cross-track allowed, local storage only, VIP prompt after limit.
- Unit: one article, 300-500 words, strict 5-step order, no skipping on first pass.
- Guide: required pre-reading step.
- Intensive Reading: paragraph-level reading, sentence breakdown, grammar points, key-word annotation, tap-to-translate.
- Shadowing: listen + repeat + self-assessment only; no scoring in MVP.
- Cloze: auto-generated, word/phrase level, 1-2 blanks per sentence, click-to-reveal, all blanks must be viewed.
- Notes: template-based, omit empty modules, editable, deletable, no regeneration in MVP.
- Achievements: completed-chapter list and review entry only.
- Difficulty: machine classification with human confirmation during cold start.
- Page priority: P0 learning loop, P1 lists and personal center, P2 advanced features.

---

## 13. Page Priority
- **P0:**
  - Discover domain selection
  - Difficulty selection
  - Content list with unlock states
  - Learning unit shell with 5-step ordered flow
  - Guide page
  - Intensive Reading page with tap-to-translate
  - Shadowing listen/repeat/self-assessment page
  - Cloze reveal-and-complete page
  - Notes template page
  - Completion & unlock page
- **P1:**
  - Learning tab with in-progress unit list
  - My Achievements list
  - Intensive Reading Notes list
  - Vocabulary Book
  - Basic settings
- **P2:**
  - Badges / advanced achievements
  - Note export formats
  - Review analytics
  - Social or account sync features

---

## 14. Acceptance Criteria (Key Examples)
1. A guest can complete 3 units globally and then must be prompted to upgrade before entering a new unit.
2. Every Domain x Difficulty track shows its first unit as Unlocked by default.
3. Completing Unit 1 in News x L1 unlocks Unit 2 in News x L1, while News x L2 Unit 1 remains independently unlocked.
4. Exiting a unit at Shadowing and re-entering resumes at Shadowing, not Guide.
5. A unit is completed only when Guide, Intensive Reading, Shadowing, Cloze, and Notes are all completed.
6. In Cloze, the user must click every generated blank to reveal the answer before the step is complete.
7. If audio is unavailable, the user can complete Shadowing via TTS or text-only self-assessment without being blocked.
8. Clicking a completed chapter in My Achievements opens Review Mode without altering unlock/completion state.
9. No standalone Review tab exists in global navigation.
