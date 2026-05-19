## 1. Introduction

### 1.1 Version Control

| **Version No** | **Description of Changes** | **Date** |
|---|---|---|
| 1.0 | First Syntagma version of the testing and validation document | May 15, 2026 |

### 1.2 Overview
This document describes the test plan, test design, and detailed test cases for the Syntagma application. Syntagma combines a Chrome extension, a Spring Boot backend, and a React Native mobile companion app to help language learners turn web pages and video content into contextual flashcards that are reviewed with a spaced repetition workflow.
Testing focuses on verifying that the implemented system can authenticate users, parse learning content, calculate comprehension, create and organize flashcards, capture subtitle/media context, schedule reviews with the FSRS algorithm, synchronize learning data.

### 1.3 Scope
The scope of this document covers functional validation for the current application version in the repository: backend API modules, Chrome extension workflows, and mobile review behavior. The plan includes expected pass/fail criteria, feature-level test design specifications, and executable-style manual/automated test cases.

### 1.4 Terminology

| **Acronym** | **Definition** |
|---|---|
| AUTH | Authentication and Account Management |
| CPA | Content Parsing and Comprehension Analysis |
| FCC | Flashcard Creation and Collections |
| VSM | Video Subtitle and Media Capture |
| SRS | Spaced Repetition Review and Mobile Learning |
| FSRS | Free Spaced Repetition Scheduler |
| JWT | JSON Web Token |
| TC | Test Case |

## 2. Features to be Tested
This section lists the major Syntagma features that will be validated. Each feature has a corresponding test design specification and detailed test cases later in the document.

### 2.1 Authentication and Account Management (AUTH)
Registration, login, JWT-protected routes, profile retrieval, and profile update behavior for authenticated Syntagma users.

### 2.2 Content Parsing and Comprehension Analysis (CPA)
Chrome extension extraction of page text, tokenization, lemmatization, known-word matching, and comprehension score calculation.

### 2.3 Flashcard Creation and Collections (FCC)
Word popup actions, AI-supported translation/example generation, manual card creation and editing, backend flashcard CRUD, and collection membership.

### 2.4 Video Subtitle and Media Capture (VSM)
Video-platform subtitle extraction, overlay display, fallback subtitle retrieval, screenshot capture, audio capture, and private media upload records.

### 2.5 Spaced Repetition Review and Mobile Learning (SRS)
FSRS scheduling, due-card retrieval, review submission, review logs, statistics, and mobile session feedback.

## 3. Features Not to be Tested
- Complex social functionality, and global leaderboard functionality is out of scope for the current MVP.
- Real-time conversational AI tutoring and voice-based roleplay are not part of this testing cycle.
- Full multi-language support beyond English target content and Turkish native-language assumptions is not included.
- External app-store deployment validation for iOS and Android is outside the scope of this document.
- Third-party platform availability, such as changes in YouTube caption infrastructure, is validated only through application fallback behavior.

## 4. Item Pass/Fail Criteria
A test case passes when the observed application behavior matches the expected behavior stated in the test procedure. A test case fails when the actual output, state transition, stored data, UI behavior, or security response differs from the predicted output.

### 4.1 Exit Criteria
Testing is considered successful when all planned high-priority test cases are executed and pass, at least 90% of planned test cases pass overall, and no critical defects remain in authentication, user-data ownership, flashcard creation, media persistence, or review scheduling.

## 5. References

| **No** | **Reference** |
|---|---|
| [1] | Syntagma Product Vision & Scope Document, 2025-2026 |
| [2] | Syntagma Implementation Details Document, 2025-2026 |
| [3] | Syntagma CENG 408 Project Report, 2025-2026 |
| [4] | Backend source code and tests under backend/src/main and backend/src/test |
| [5] | Chrome extension source code and tests under extension/src |
| [6] | Mobile application source code under mobile/src |

## 6. Test Design Specifications

### 6.1 Authentication and Account Management (AUTH)

### 6.1.1 Subfeatures to be tested

| **Code** | **Subfeature** |
|---|---|
| AUTH.REG | User registration |
| AUTH.LOG | User login |
| AUTH.JWT | JWT authorization enforcement |
| AUTH.PRO | Profile retrieval and update |

### 6.1.2 Requirements

| **Req. ID** | **Requirement** |
|---|---|
| R1 | The system shall allow new users to register with validated credentials. |
| R2 | The system shall issue a JWT after successful login and reject protected requests without a valid token. |
| R3 | The system shall return and update only the authenticated user's profile data. |

### 6.1.3 Test Cases

| **TC ID** | **Description** |
|---|---|
| AUTH.REG.01 | Verify that a new user can register with valid email, password, and profile information. |
| AUTH.LOG.01 | Verify that an existing user can log in and receive a usable JWT. |
| AUTH.JWT.01 | Verify that protected backend endpoints reject unauthenticated requests. |
| AUTH.PRO.01 | Verify that the authenticated user's profile can be retrieved and updated. |

### 6.2 Content Parsing and Comprehension Analysis (CPA)

### 6.2.1 Subfeatures to be tested

| **Code** | **Subfeature** |
|---|---|
| CPA.TOK | DOM text extraction and token blocks |
| CPA.LEM | English token normalization and lemmatization |
| CPA.KNW | Known-word state matching |
| CPA.SCR | Comprehension and i+1 scoring |
| CPA.REA | Reader workspace analysis view |

### 6.2.2 Requirements

| **Req. ID** | **Requirement** |
|---|---|
| R4 | The extension shall parse readable text without disturbing the original web page structure. |
| R5 | The extension shall identify known, unknown, and ignored words using stored lexeme state. |
| R6 | The system shall calculate a comprehension percentage and rank unknown words for learner action. |

### 6.2.3 Test Cases

| **TC ID** | **Description** |
|---|---|
| CPA.TOK.01 | Verify that the extension extracts readable token blocks from supported page elements. |
| CPA.LEM.01 | Verify that extracted English words are normalized into comparable lexical forms. |
| CPA.KNW.01 | Verify that known, unknown, and ignored word states are applied to analyzed text. |
| CPA.SCR.01 | Verify that the comprehension score and unknown-word ranking are calculated correctly. |
| CPA.REA.01 | Verify that the reader workspace opens and displays analyzed text interactively. |

### 6.3 Flashcard Creation and Collections (FCC)

### 6.3.1 Subfeatures to be tested

| **Code** | **Subfeature** |
|---|---|
| FCC.POP | Word popup learning actions |
| FCC.AI | AI translation and example assistance |
| FCC.CRT | Flashcard creation workflow |
| FCC.EDT | Flashcard edit workflow |
| FCC.COL | Collection management |
| FCC.MAP | Backend-to-extension flashcard mapping |

### 6.3.2 Requirements

| **Req. ID** | **Requirement** |
|---|---|
| R7 | The extension shall let users create contextual flashcards from selected words or consumed content. |
| R8 | The backend shall store, list, update, and delete flashcards for the authenticated user. |
| R9 | The backend shall group flashcards into collections and return collection identifiers to clients. |
| R10 | AI endpoints shall return structured assistance for translation, word explanation, sentence explanation, and examples. |

### 6.3.3 Test Cases

| **TC ID** | **Description** |
|---|---|
| FCC.POP.01 | Verify that clicking or selecting a word opens the word popup with learning actions. |
| FCC.CRT.01 | Verify that the user can create a contextual flashcard from extension data. |
| FCC.EDT.01 | Verify that an existing flashcard can be edited without losing attached metadata. |
| FCC.COL.01 | Verify that flashcards can be grouped into collections. |
| FCC.MAP.01 | Verify that backend flashcard responses are mapped correctly in the extension. |

### 6.4 Video Subtitle and Media Capture (VSM)

### 6.4.1 Subfeatures to be tested

| **Code** | **Subfeature** |
|---|---|
| VSM.YT | YouTube subtitle extraction |
| VSM.FB | Timed-text fallback retrieval |
| VSM.DSP | Subtitle overlay display |
| VSM.SS | Screenshot capture |
| VSM.AUD | Sentence audio capture |
| VSM.MEDIA | Media presign and retrieval |

### 6.4.2 Requirements

| **Req. ID** | **Requirement** |
|---|---|
| R11 | The extension shall capture subtitles from supported video pages and convert them into synchronized cues. |
| R12 | The extension shall support screenshot and audio assets when creating richer flashcards. |
| R13 | The backend shall create private media records and provide presigned upload/download URLs. |

### 6.4.3 Test Cases

| **TC ID** | **Description** |
|---|---|
| VSM.YT.01 | Verify that YouTube subtitle segments are extracted and converted into cue objects. |
| VSM.FB.01 | Verify that subtitle capture falls back to timed-text retrieval when primary extraction returns no cues. |
| VSM.DSP.01 | Verify that synchronized subtitle text is displayed in the video overlay. |
| VSM.SS.01 | Verify that the extension can capture a screenshot frame for flashcard context. |
| VSM.AUD.01 | Verify that sentence audio data can be attached to a flashcard payload. |
| VSM.MEDIA.01 | Verify that media upload and retrieval use backend presigned URL records. |

### 6.5 Spaced Repetition Review and Mobile Learning (SRS)

### 6.5.1 Subfeatures to be tested

| **Code** | **Subfeature** |
|---|---|
| SRS.DUE | Due-card and daily-card retrieval |
| SRS.NEW | New-card FSRS scheduling |
| SRS.LAP | Forgotten-card relearning behavior |
| SRS.REV | Review submission and log persistence |
| SRS.STA | Review statistics |
| SRS.MOB | Mobile review session flow |

### 6.5.2 Requirements

| **Req. ID** | **Requirement** |
|---|---|
| R14 | The system shall schedule flashcards with FSRS state values after each review. |
| R15 | The mobile app shall support daily review sessions and display session outcomes. |
| R16 | The backend shall expose review statistics including total, weekly, monthly, yearly, streak, and average result values. |

### 6.5.3 Test Cases

| **TC ID** | **Description** |
|---|---|
| SRS.DUE.01 | Verify that due and daily card endpoints return cards scheduled for review. |
| SRS.NEW.01 | Verify that a new card receives correct initial FSRS scheduling after a Good rating. |
| SRS.LAP.01 | Verify that a forgotten review card enters relearning state and increments lapse count. |
| SRS.REV.01 | Verify that review submission updates SRS state and creates a review log. |
| SRS.STA.01 | Verify that review statistics are calculated for dashboard and mobile feedback. |
| SRS.MOB.01 | Verify that the mobile app completes a review session and displays a summary. |

## 7. Detailed Test Cases

### 7.1 AUTH.REG.01

| **TC_ID** | AUTH.REG.01 |
|---|---|
| **Purpose** | Verify that a new user can register with valid email, password, and profile information. |
| **Requirements** | R1 |
| **Priority** | High |
| **Estimated Time Needed** | 3 Minutes |
| **Dependency** | Backend application and database are running. |
| **Setup** | Open the registration page or send a POST request to /api/auth/register with valid user data. |
| **Procedure** | [A01] Enter valid registration credentials. <br>  [A02] Submit the registration form or request. <br>  [V01] Verify a success response is returned. <br>  [V02] Verify the response contains authenticated user information and a token. |
| **Cleanup** | Delete the test user if the environment is shared. |

### 7.2 AUTH.LOG.01

| **TC_ID** | AUTH.LOG.01 |
|---|---|
| **Purpose** | Verify that an existing user can log in and receive a usable JWT. |
| **Requirements** | R2 |
| **Priority** | High |
| **Estimated Time Needed** | 2 Minutes |
| **Dependency** | AUTH.REG.01 should pass or an existing test account must be available. |
| **Setup** | A registered user exists in the system. |
| **Procedure** | [A01] Submit valid credentials to /api/auth/login. <br>  [V01] Verify the response status is successful. <br>  [V02] Verify the JWT is present and can be attached to subsequent API requests. |
| **Cleanup** | None. |

### 7.3 AUTH.JWT.01

| **TC_ID** | AUTH.JWT.01 |
|---|---|
| **Purpose** | Verify that protected backend endpoints reject unauthenticated requests. |
| **Requirements** | R2 |
| **Priority** | High |
| **Estimated Time Needed** | 3 Minutes |
| **Dependency** | Security configuration must be active. |
| **Setup** | Prepare a request to a protected endpoint such as /api/flashcards without an Authorization header. |
| **Procedure** | [A01] Send the protected request without a token. <br>  [V01] Verify the request is rejected with an unauthorized or forbidden response. <br>  [A02] Repeat with a valid Bearer token. <br>  [V02] Verify the request is accepted. |
| **Cleanup** | None. |

### 7.4 AUTH.PRO.01

| **TC_ID** | AUTH.PRO.01 |
|---|---|
| **Purpose** | Verify that the authenticated user's profile can be retrieved and updated. |
| **Requirements** | R3 |
| **Priority** | Medium |
| **Estimated Time Needed** | 4 Minutes |
| **Dependency** | AUTH.LOG.01 should pass. |
| **Setup** | Log in and attach the JWT to /api/users/me requests. |
| **Procedure** | [A01] Request the current user profile. <br>  [V01] Verify only the current user's profile is returned. <br>  [A02] Update editable profile fields. <br>  [V02] Verify the saved profile reflects the update. |
| **Cleanup** | Restore the original profile values if needed. |

### 7.5 CPA.TOK.01

| **TC_ID** | CPA.TOK.01 |
|---|---|
| **Purpose** | Verify that the extension extracts readable token blocks from supported page elements. |
| **Requirements** | R4 |
| **Priority** | High |
| **Estimated Time Needed** | 4 Minutes |
| **Dependency** | The extension content script must be loaded on a page with readable English text. |
| **Setup** | Open a test page with paragraphs, headings, and unrelated navigation text. |
| **Procedure** | [A01] Start page analysis from the extension. <br>  [V01] Verify supported readable blocks are extracted. <br>  [V02] Verify hidden or unsupported page elements are not treated as learning content. |
| **Cleanup** | Close the test tab. |

### 7.6 CPA.LEM.01

| **TC_ID** | CPA.LEM.01 |
|---|---|
| **Purpose** | Verify that extracted English words are normalized into comparable lexical forms. |
| **Requirements** | R5 |
| **Priority** | High |
| **Estimated Time Needed** | 3 Minutes |
| **Dependency** | Tokenization must produce word tokens. |
| **Setup** | Use a sample sentence containing inflected English words. |
| **Procedure** | [A01] Run the parser and lemmatizer on the sample content. <br>  [V01] Verify punctuation and non-word fragments are ignored. <br>  [V02] Verify inflected words can be matched against their stored lexical state. |
| **Cleanup** | None. |

### 7.7 CPA.KNW.01

| **TC_ID** | CPA.KNW.01 |
|---|---|
| **Purpose** | Verify that known, unknown, and ignored word states are applied to analyzed text. |
| **Requirements** | R5 |
| **Priority** | High |
| **Estimated Time Needed** | 2 Minutes |
| **Dependency** | Extension storage contains lexeme state records. |
| **Setup** | Mark one word as known, one word as ignored, and leave another word unknown. |
| **Procedure** | [A01] Analyze text containing all three words. <br>  [V01] Verify known words are counted as understood. <br>  [V02] Verify ignored words are excluded from difficulty calculations. <br>  [V03] Verify unknown words remain visible for learning actions. |
| **Cleanup** | Remove temporary lexeme state records. |

### 7.8 CPA.SCR.01

| **TC_ID** | CPA.SCR.01 |
|---|---|
| **Purpose** | Verify that the comprehension score and unknown-word ranking are calculated correctly. |
| **Requirements** | R6 |
| **Priority** | High |
| **Estimated Time Needed** | 3 Minutes |
| **Dependency** | CPA.KNW.01 should pass. |
| **Setup** | Prepare a text sample with a known expected ratio of understood to unknown words. |
| **Procedure** | [A01] Run analysis on the sample. <br>  [V01] Compare the displayed comprehension percentage with the expected value. <br>  [V02] Verify the unknown-word list is ordered by relevance or frequency. |
| **Cleanup** | None. |

### 7.9 CPA.REA.01

| **TC_ID** | CPA.REA.01 |
|---|---|
| **Purpose** | Verify that the reader workspace opens and displays analyzed text interactively. |
| **Requirements** | R4, R6 |
| **Priority** | Medium |
| **Estimated Time Needed** | 5 Minutes |
| **Dependency** | Reader page build must be available. |
| **Setup** | Open the extension reader workspace with a sample text source. |
| **Procedure** | [A01] Load the reader page. <br>  [A02] Start analysis. <br>  [V01] Verify text segments are displayed. <br>  [V02] Verify word-level interactions are available from the reader view. |
| **Cleanup** | Close the reader page. |

### 7.10 FCC.POP.01

| **TC_ID** | FCC.POP.01 |
|---|---|
| **Purpose** | Verify that clicking or selecting a word opens the word popup with learning actions. |
| **Requirements** | R7 |
| **Priority** | High |
| **Estimated Time Needed** | 3 Minutes |
| **Dependency** | Content overlay must be mounted on the page. |
| **Setup** | Open an analyzed page with unknown words. |
| **Procedure** | [A01] Click an unknown word. <br>  [V01] Verify the popup appears near the selected word. <br>  [V02] Verify dictionary, status, and create-card actions are visible and usable. |
| **Cleanup** | Dismiss the popup. |

### 7.11 FCC.AI.01

| **TC_ID** | FCC.AI.01 |
|---|---|
| **Purpose** | Verify that AI endpoints return structured learning assistance. |
| **Requirements** | R10 |
| **Priority** | Medium |
| **Estimated Time Needed** | 3 Minutes |
| **Dependency** | Backend AI configuration is available or a test double is configured. |
| **Setup** | Prepare valid requests for translation, word explanation, sentence explanation, and example generation. |
| **Procedure** | [A01] Submit each AI request through /api/ai. <br>  [V01] Verify each response follows the expected response model. <br>  [V02] Verify empty or invalid input is handled without crashing the backend. |
| **Cleanup** | None. |

### 7.12 FCC.CRT.01

| **TC_ID** | FCC.CRT.01 |
|---|---|
| **Purpose** | Verify that the user can create a contextual flashcard from extension data. |
| **Requirements** | R7, R8 |
| **Priority** | High |
| **Estimated Time Needed** | 6 Minutes |
| **Dependency** | AUTH.LOG.01 and FCC.POP.01 should pass. |
| **Setup** | Select a word from page or video context and open the card creator. |
| **Procedure** | [A01] Fill front, back, sentence, and optional media fields. <br>  [A02] Save the flashcard. <br>  [V01] Verify the backend returns the created card. <br>  [V02] Verify the card appears in the extension or options workspace list. |
| **Cleanup** | Delete the created flashcard if needed. |

### 7.13 FCC.EDT.01

| **TC_ID** | FCC.EDT.01 |
|---|---|
| **Purpose** | Verify that an existing flashcard can be edited without losing attached metadata. |
| **Requirements** | R8 |
| **Priority** | Medium |
| **Estimated Time Needed** | 5 Minutes |
| **Dependency** | FCC.CRT.01 should pass. |
| **Setup** | Open an existing flashcard in edit mode. |
| **Procedure** | [A01] Change the card back text and one optional field. <br>  [A02] Save the update. <br>  [V01] Verify the changed fields are persisted. <br>  [V02] Verify unchanged fields such as collection membership remain intact. |
| **Cleanup** | Restore original card data or delete the card. |

### 7.14 FCC.COL.01

| **TC_ID** | FCC.COL.01 |
|---|---|
| **Purpose** | Verify that flashcards can be grouped into collections. |
| **Requirements** | R9 |
| **Priority** | High |
| **Estimated Time Needed** | 6 Minutes |
| **Dependency** | Authenticated backend access and at least one flashcard are available. |
| **Setup** | Create or select a flashcard and create a collection. |
| **Procedure** | [A01] Add the flashcard to the collection. <br>  [V01] Verify the collection item is created. <br>  [A02] Request the collection details. <br>  [V02] Verify the flashcard appears in the collection response. |
| **Cleanup** | Remove the collection item and test collection. |

### 7.15 FCC.MAP.01

| **TC_ID** | FCC.MAP.01 |
|---|---|
| **Purpose** | Verify that backend flashcard responses are mapped correctly in the extension. |
| **Requirements** | R8, R9 |
| **Priority** | Medium |
| **Estimated Time Needed** | 4 Minutes |
| **Dependency** | Backend flashcard list endpoint returns at least one card with collectionIds. |
| **Setup** | Open the extension workspace that lists flashcards. |
| **Procedure** | [A01] Load flashcards from the backend. <br>  [V01] Verify front, back, sentence, media fields, and collectionIds are mapped into the extension payload. <br>  [V02] Verify cards can be filtered or displayed by collection membership. |
| **Cleanup** | None. |

### 7.16 VSM.YT.01

| **TC_ID** | VSM.YT.01 |
|---|---|
| **Purpose** | Verify that YouTube subtitle segments are extracted and converted into cue objects. |
| **Requirements** | R11 |
| **Priority** | High |
| **Estimated Time Needed** | 5 Minutes |
| **Dependency** | A YouTube watch page with English captions is available. |
| **Setup** | Open a supported YouTube video and enable the extension video subsystem. |
| **Procedure** | [A01] Request subtitle capture for English. <br>  [V01] Verify cue text, start time, end time, and index are populated. <br>  [V02] Verify the cue order matches the video timeline. |
| **Cleanup** | Close the video tab. |

### 7.17 VSM.FB.01

| **TC_ID** | VSM.FB.01 |
|---|---|
| **Purpose** | Verify that subtitle capture falls back to timed-text retrieval when primary extraction returns no cues. |
| **Requirements** | R11 |
| **Priority** | Medium |
| **Estimated Time Needed** | 5 Minutes |
| **Dependency** | Primary extractor failure can be simulated. |
| **Setup** | Use a video page or mocked response where initial extraction returns an empty segment list. |
| **Procedure** | [A01] Start subtitle capture. <br>  [V01] Verify the fallback request is attempted. <br>  [V02] Verify returned fallback cues are converted into the same cue model. |
| **Cleanup** | Restore normal extractor behavior. |

### 7.18 VSM.DSP.01

| **TC_ID** | VSM.DSP.01 |
|---|---|
| **Purpose** | Verify that synchronized subtitle text is displayed in the video overlay. |
| **Requirements** | R11 |
| **Priority** | High |
| **Estimated Time Needed** | 5 Minutes |
| **Dependency** | VSM.YT.01 should pass. |
| **Setup** | Load a video with captured subtitle cues. |
| **Procedure** | [A01] Play the video. <br>  [V01] Verify the overlay displays the current subtitle cue. <br>  [A02] Seek forward or backward. <br>  [V02] Verify the displayed cue updates according to playback time. |
| **Cleanup** | Disable the overlay. |

### 7.19 VSM.SS.01

| **TC_ID** | VSM.SS.01 |
|---|---|
| **Purpose** | Verify that the extension can capture a screenshot frame for flashcard context. |
| **Requirements** | R12 |
| **Priority** | Medium |
| **Estimated Time Needed** | 4 Minutes |
| **Dependency** | A playable video element is available. |
| **Setup** | Pause a video at a visually identifiable frame. |
| **Procedure** | [A01] Trigger screenshot capture. <br>  [V01] Verify a JPEG data URL is produced. <br>  [V02] Verify fallback capture behavior is used if intrinsic video dimensions are unavailable. |
| **Cleanup** | Remove the temporary screenshot from draft data. |

### 7.20 VSM.AUD.01

| **TC_ID** | VSM.AUD.01 |
|---|---|
| **Purpose** | Verify that sentence audio data can be attached to a flashcard payload. |
| **Requirements** | R12 |
| **Priority** | Medium |
| **Estimated Time Needed** | 4 Minutes |
| **Dependency** | Browser media recording support is available. |
| **Setup** | Open the video card creation workflow. |
| **Procedure** | [A01] Record or attach a sentence audio clip. <br>  [V01] Verify the audio data URL is accepted by the payload model. <br>  [V02] Verify generated file names include flashcard context and a supported extension. |
| **Cleanup** | Discard the temporary recording if not saved. |

### 7.21 VSM.MEDIA.01

| **TC_ID** | VSM.MEDIA.01 |
|---|---|
| **Purpose** | Verify that media upload and retrieval use backend presigned URL records. |
| **Requirements** | R13 |
| **Priority** | High |
| **Estimated Time Needed** | 7 Minutes |
| **Dependency** | S3-compatible storage configuration is available. |
| **Setup** | Create a flashcard and prepare a small image or audio file. |
| **Procedure** | [A01] Request a media presign URL. <br>  [V01] Verify uploadUrl, objectKey, and expiration are returned. <br>  [A02] Create a media record after upload. <br>  [A03] Request a download URL. <br>  [V02] Verify the URL is returned only for authorized access. |
| **Cleanup** | Delete the media record. |

### 7.22 SRS.DUE.01

| **TC_ID** | SRS.DUE.01 |
|---|---|
| **Purpose** | Verify that due and daily card endpoints return cards scheduled for review. |
| **Requirements** | R14 |
| **Priority** | High |
| **Estimated Time Needed** | 5 Minutes |
| **Dependency** | At least one flashcard with SRS state exists. |
| **Setup** | Set one card as due and one card as not due. |
| **Procedure** | [A01] Request /api/srs/due. <br>  [V01] Verify due cards are returned. <br>  [A02] Request /api/srs/daily. <br>  [V02] Verify the daily response includes the expected review candidates. |
| **Cleanup** | Restore original schedule values if manually changed. |

### 7.23 SRS.NEW.01

| **TC_ID** | SRS.NEW.01 |
|---|---|
| **Purpose** | Verify that a new card receives correct initial FSRS scheduling after a Good or Easy rating. |
| **Requirements** | R14 |
| **Priority** | High |
| **Estimated Time Needed** | 4 Minutes |
| **Dependency** | FSRS algorithm service is available. |
| **Setup** | Create a new SRS state for a flashcard. |
| **Procedure** | [A01] Submit a Good rating. <br>  [V01] Verify the card enters learning state with a short next-review interval. <br>  [A02] Submit an Easy rating for a new state. <br>  [V02] Verify the card can graduate directly to review state. |
| **Cleanup** | Reset or remove the test SRS state. |

### 7.24 SRS.LAP.01

| **TC_ID** | SRS.LAP.01 |
|---|---|
| **Purpose** | Verify that a forgotten review card enters relearning state and increments lapse count. |
| **Requirements** | R14 |
| **Priority** | High |
| **Estimated Time Needed** | 4 Minutes |
| **Dependency** | An existing review-state card is available. |
| **Setup** | Prepare a card with REVIEW state and a prior review date. |
| **Procedure** | [A01] Submit an Again rating. <br>  [V01] Verify the card state becomes RELEARNING. <br>  [V02] Verify lapse count increments and the next review is scheduled soon. |
| **Cleanup** | Remove the test card or restore its state. |

### 7.25 SRS.REV.01

| **TC_ID** | SRS.REV.01 |
|---|---|
| **Purpose** | Verify that review submission updates SRS state and creates a review log. |
| **Requirements** | R14, R16 |
| **Priority** | High |
| **Estimated Time Needed** | 5 Minutes |
| **Dependency** | Authenticated user owns the target flashcard. |
| **Setup** | Open a review request for a user-owned flashcard. |
| **Procedure** | [A01] Submit a review result from mobile or API. <br>  [V01] Verify a review log is saved. <br>  [V02] Verify the returned SRS state reflects the rating and next review schedule. |
| **Cleanup** | Delete temporary review data if required. |

### 7.26 SRS.STA.01

| **TC_ID** | SRS.STA.01 |
|---|---|
| **Purpose** | Verify that review statistics are calculated for dashboard and mobile feedback. |
| **Requirements** | R16 |
| **Priority** | Medium |
| **Estimated Time Needed** | 4 Minutes |
| **Dependency** | Review logs exist for the authenticated user. |
| **Setup** | Create or select a user with weekly, monthly, and yearly review logs. |
| **Procedure** | [A01] Request /api/reviews/stats. <br>  [V01] Verify total, weekly, monthly, yearly, streak, and average result values are returned. <br>  [V02] Verify a user with no logs receives sensible zero/default values. |
| **Cleanup** | None. |

### 7.27 SRS.MOB.01

| **TC_ID** | SRS.MOB.01 |
|---|---|
| **Purpose** | Verify that the mobile app completes a review session and displays a summary. |
| **Requirements** | R15 |
| **Priority** | High |
| **Estimated Time Needed** | 8 Minutes |
| **Dependency** | Mobile app can reach the backend or a mocked API layer. |
| **Setup** | Log in on the mobile app and ensure due flashcards are available. |
| **Procedure** | [A01] Start a review session from the mobile home or review screen. <br>  [A02] Answer cards using available rating controls. <br>  [V01] Verify each answer advances the session. <br>  [V02] Verify the session summary shows completed count and progress feedback. |
| **Cleanup** | Log out of the test account if using a shared device. |
