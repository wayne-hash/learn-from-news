# Product Requirements Document (PRD)
## English Learning Platform — MVP (Cold-Start Phase)

**Document Version:** 1.0  
**Product Type:** Mobile App / Responsive Web (PWA-first recommended for MVP)  
**Core Positioning:** An English intensive-reading platform based on legally clean content (VOA self-produced, public-domain classics, LibriVox audio), offering step-by-step intensive reading, bilingual explanations, tap-to-translate, shadowing, cloze practice, auto-generated notes, and sequential unlocking.

---

## 1. Product Scope & Objectives

### 1.1 MVP Goals
1. Deliver a complete learning loop: **Guide → Intensive Reading → Shadowing → Cloze → Notes → Completion & Unlock**.
2. Let users select content by **Content Domain** and **Difficulty Level**.
3. Enforce **sequential unlocking within each Domain × Difficulty track**.
4. Auto-generate structured intensive-reading notes upon completion.
5. Allow free switching across domains/difficulties without losing progress.
6. Use **My Achievements** as the primary entry point for reviewing unlocked/completed chapters.
7. Ensure copyright-compliant content sourcing during cold start.

### 1.2 Out of Scope (MVP)
- TED Talks and paid external-magazine deep content (shown as “Coming Soon” until licensed).
- Standalone Review tab/module.
- Difficulty self-assessment or recommended-level test.
- Social features, classroom/enterprise admin, advanced adaptive AI grading.

---

## 2. Target Users
- College students and working professionals with basic English foundations (A2–C1) who want structured intensive reading rather than passive listening.
- Learners who prefer choosing topics of interest and progressing at their own pace.

---

## 3. Information Architecture & Navigation

### 3.1 Global Bottom Navigation (3 Tabs)
1. **Discover** — Select Domain → Select Difficulty → Content List
2. **Learning** — In-progress units / Continue Learning
3. **Me** — Account Management, Intensive Reading Notes, Vocabulary Book, My Achievements, Settings

> Note: No standalone “Review” tab. Review is accessed via **Me → My Achievements**, **Intensive Reading Notes**, or **Vocabulary Book**.

### 3.2 Primary User Flow
```text
Login / Guest Trial
→ Select Domain
→ Select Difficulty
→ Content List
→ Learning Unit (Guide → Intensive Reading → Shadowing → Cloze → Notes)
→ Completion & Unlock
→ Return to List / Go to My Achievements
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

Each domain card displays: domain name, icon, content count, user progress (e.g., “2/10 completed”), and first-chapter unlock status per difficulty.

### 4.2 Difficulty Levels (CEFR-aligned)
| Level | Label | Reference CEFR | Target Skill |
|---|---|---|---|
| L1 | Beginner | A2 | Main clauses, high-frequency chunks |
| L2 | Intermediate | B1 | Complex clauses, translation shifts |
| L3 | Advanced | B2 | Long sentences, tone & rhetoric |
| L4 | Challenge | C1 | Literary expression, cultural context |

> No difficulty self-test or recommendation entry is provided. Users select levels directly based on static descriptions and content counts.

### 4.3 Content Sources & Compliance Rules
| Source | Coverage | Copyright Status | Usage Rule |
|---|---|---|---|
| VOA Learning English (self-produced) | News, Life, Workplace, Campus, People, History, etc. | Public domain; attribution required | Full article allowed; **must filter out AP / Reuters / AFP / AP Photo / via AP content** |
| Project Gutenberg | Literature, Biographies, History, Motivation | Public domain | Select 2,000–5,000-word self-contained short stories/excerpts |
| Standard Ebooks | Same as above | CC0 | Preferred for high text-quality units |
| world-english.org “Classic Short Stories” | Literature, Life, People | Public domain | Used as selection catalog; source actual text from Gutenberg/Standard Ebooks |
| Internet Archive short-story collections | Literature, Life | Public domain | Source short stories (e.g., Mansfield, Maupassant, Hemingway) |
| LibriVox | Shadowing audio pairing | Public-domain recordings | Pair with public-domain texts; manually screen audio quality |

**Editorial Constraint:** Do not publish full translations of copyrighted external media. Use excerpts for teaching/analysis only where permitted. Label AI-assisted explanations as “AI-assisted, editorially reviewed.”

---

## 5. Unlocking & Progress State Machine

### 5.1 Track Isolation
- Progress and unlocking are calculated independently per **Domain × Difficulty** track.
- Each Domain × Difficulty track has **4 independent learning lines**.
- **The first item in every Domain × Difficulty track is unlocked by default.**
- Within the same track, the next item unlocks only after the previous item is marked **Completed**.

**Example:**
| Domain | L1 Track | L2 Track | L3 Track | L4 Track |
|---|---|---|---|---|
| News | Item 1 unlocked by default; completing it unlocks Item 2 | Item 1 unlocked by default | Item 1 unlocked by default | Item 1 unlocked by default |

### 5.2 Item Status
| Status | Trigger | Available Actions |
|---|---|---|
| Locked | Previous item in the same track not completed | Cannot enter; show “Complete [Previous Title] to unlock” |
| Unlocked | First item in track, or previous item completed | Can start |
| In Progress | Entered unit but not marked completed | Can resume; does not unlock next item |
| Completed | User clicks “Complete Chapter” on Notes step | Auto-generate notes; unlock next item; record in My Achievements |

### 5.3 Cross-Track Switching
- Users may switch domains or difficulties at any time.
- Progress in other tracks is preserved and never reset.
- Exiting mid-unit auto-saves draft and sets status to **In Progress**.

---

## 6. Functional Requirements

### FR-1: Login & Guest Trial
- Login methods: phone number, email, WeChat / Apple one-tap sign-in.
- Guest mode: may trial **one unit** (default first item or user-selected domain × difficulty first item).
- Trigger login prompt when attempting to complete a chapter, unlock the next item, save/export notes, or sync achievements.
- Merge locally saved guest progress into the account after login.

### FR-2: Domain Selection
- Display 8 active domain cards + 2 “Coming Soon” greyed-out cards (TED, In-depth Foreign Media).
- Each active card shows domain name, icon, total units, user completion progress, and default-unlocked status per difficulty.
- “Coming Soon” cards support interest vote / notification sign-up.

### FR-3: Difficulty Selection
- Display L1–L4 with labels, CEFR references, and static descriptions.
- Show number of units and completed count for the selected domain × difficulty.
- Remember last selected domain/difficulty for returning users.

### FR-4: Content List
- Top filter bar: switch Domain and Difficulty freely without losing progress.
- Each list item displays:
  - Title
  - Source tag (VOA / Public Domain / Standard Ebooks / LibriVox)
  - Difficulty level
  - Word count / estimated duration
  - Feature tags: Audio Available / Shadowing Available / Cloze Available / Text Only
  - Status: Locked / Unlocked / In Progress / Completed
- Locked items: greyed out + lock icon + explicit unlock condition (“Complete [Title] in the same track to unlock”).
- Completed items: enter Review Mode directly.

### FR-5: Learning Unit (5-Step Flow)

Persistent unit header: Title, Source, Difficulty, 5-step progress indicator, Back / Switch Domain (auto-save draft).

| Step | Core Features | Interaction Requirements |
|---|---|---|
| **1. Guide** | Background introduction, excerpt position explanation, learning objectives, audio preview | Do not substitute for original text with full translation |
| **2. Intensive Reading** | Sentence/segment original text, native audio playback, Chinese/English explanation toggle, chunk breakdown, translation techniques | **Tap any word or preset phrase → auto pop-up displaying Chinese translation** (plus phonetic, part of speech, meaning, “Add to Vocabulary Book,” close/tap-outside to dismiss); pop-up must not disrupt reading position |
| **3. Shadowing** | Sentence-by-sentence playback → record → playback → simple scoring / retry | If no audio available, show “Text only / Skip”; skipping must not block completion |
| **4. Cloze** | Three blank types: chunks, prepositions, tenses; instant feedback; record wrong answers | Wrong answers included in auto-generated notes |
| **5. Notes** | Auto-aggregate vocabulary, chunks, translation techniques, cloze mistakes, and free-text user notes; editable | Bottom primary button: **“Complete Chapter, Generate Notes & Unlock Next”** |

- Steps can be navigated back/forward.
- Exiting at any step auto-saves draft; status remains **In Progress**.
- Users may skip Shadowing/Cloze, but chapter completion requires clicking the primary completion button.

### FR-6: Completion & Unlock Page
- Display completion summary: vocabulary count, shadowing sentences completed, cloze accuracy.
- System actions:
  1. Generate structured intensive-reading note.
  2. Unlock next item in the same Domain × Difficulty track.
  3. Add completed chapter to My Achievements.
- Buttons:
  1. **Learn Next** (next unlocked item in same track; if none, show “Track Completed / Awaiting Updates”)
  2. **Return to Content List**
  3. **Go to My Achievements**

### FR-7: Auto-Generated Intensive Reading Notes
Triggered when user clicks “Complete Chapter” on Notes step. Must include:
1. Article metadata: title, domain, difficulty, source
2. Words selected/tapped and added to Vocabulary Book + original sentences
3. Key chunks/phrases
4. Translation technique highlights
5. Cloze wrong answers + correct answers
6. User’s free-text notes

Notes are stored under **Me → Intensive Reading Notes**, editable, and exportable.

### FR-8: Me / Personal Center
Sections:
- Account Management
- Intensive Reading Notes (auto-generated; view/edit/export)
- Vocabulary Book (spaced review)
- **My Achievements**
- Settings (default explanation language, audio preference, note export format)

### FR-9: My Achievements & Review Entry
- Display **unlocked/completed chapters** grouped by Domain and Difficulty.
- Each item shows title, difficulty, status.
- Locked items are hidden or greyed out with unlock condition.
- **Clicking any unlocked chapter → directly enters Review Mode for that chapter:**
  - Access Guide, Intensive Reading, Notes
  - Re-do Shadowing / Cloze
  - Does NOT change completed status, does NOT re-unlock or overwrite original notes (optional “Save as New Version” if edited)

---

## 7. Edge Cases & Business Rules

1. **Midway Exit:** Auto-save draft at any step; next item remains locked until completion.
2. **Cross-Domain/Difficulty Switching:** Independent track progress; never reset.
3. **Re-learning Completed Chapter:** Enters Review Mode; no duplicate unlocking; original note preserved unless user saves a new version.
4. **No Audio:** Shadowing step allows skip or system TTS fallback; never blocks chapter completion.
5. **Guest Progress:** Stored locally; merged on login; local trial progress takes precedence on conflict.
6. **New Content Addition:** Appended to the end of the corresponding Domain × Difficulty track; does not alter existing unlock states.
7. **Lock Prompt:** Must always state which specific previous chapter needs completion.

---

## 8. Data Entities (High-Level)

- **User**: id, login_type, language_pref, audio_pref
- **Domain**: id, name, status (active/coming_soon)
- **Unit**: id, domain_id, difficulty, order_index, title, source_tag, word_count, duration, audio_url, feature_tags, copyright_status
- **UserTrackProgress**: user_id, domain_id, difficulty, unlocked_unit_ids, completed_unit_ids, in_progress_unit_id
- **UnitProgress**: user_id, unit_id, status, current_step, draft_data, completed_at
- **VocabularyItem**: user_id, word/phrase, phonetic, pos, meaning_zh, source_sentence, unit_id, added_at
- **Note**: id, user_id, unit_id, metadata, vocab_snapshot, chunk_snapshot, translation_tips, cloze_mistakes, user_free_text, updated_at
- **AchievementRecord**: user_id, unit_id, domain_id, difficulty, unlocked_at, completed_at

---

## 9. Non-Functional Requirements
- **Mobile-first responsive UI**; PWA recommended for MVP.
- Audio recording/shadowing requires HTTPS and microphone permission handling.
- Tap-to-translate pop-up latency target: ≤300ms for cached/preloaded vocabulary.
- Offline draft saving for in-progress units recommended.
- Content ingestion pipeline must run automated keyword filtering for AP / Reuters / AFP / AP Photo / via AP before publication.
- All VOA self-produced content must display source attribution: `Source: learningenglish.voanews.com`.
- AI-assisted explanations must be reviewed and labeled transparently.

---

## 10. MVP Priority

### P0 (Must Have)
- Login + Guest Trial
- Domain selection (8 active + 2 coming soon)
- Difficulty selection (L1–L4, no self-test)
- Content list with Domain × Difficulty track unlocking
- 5-step Learning Unit
- Tap-to-translate pop-up in Intensive Reading
- Auto-generated notes on completion
- My Achievements → direct Review Mode entry
- Vocabulary Book

### P1 (Should Have)
- Chinese/English explanation toggle refinement
- Shadowing scoring refinement
- Multi-format note export
- Achievement badges / streak stats

### P2 (Future)
- TED / licensed foreign media content
- Adaptive difficulty
- Class/enterprise admin console

---

## 11. Acceptance Criteria (Key Examples)
1. A new user can complete one unit as a guest and is prompted to log in when clicking “Complete Chapter.”
2. Every Domain × Difficulty track shows its first unit as Unlocked by default.
3. Completing Unit 1 in News × L1 unlocks Unit 2 in News × L1, while News × L2 Unit 1 remains independently unlocked.
4. Switching from News to Literature mid-unit preserves News draft as In Progress and does not reset Literature progress.
5. Tapping a word/phrase in Intensive Reading opens a Chinese translation pop-up without losing scroll position.
6. Clicking “Complete Chapter” generates a note containing vocab, chunks, translation tips, cloze mistakes, and user notes.
7. Clicking a completed chapter in My Achievements opens Review Mode without altering unlock/completion state.
8. No standalone Review tab exists in global navigation.