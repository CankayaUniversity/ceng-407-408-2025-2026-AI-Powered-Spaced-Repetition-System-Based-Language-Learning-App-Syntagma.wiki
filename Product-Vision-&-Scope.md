## Product Vision

Our product vision is to build an effective and time-efficient language acquisition platform for language learners. We do this by combining passive media consumption with active vocabulary recall sessions. 

While watching content or browsing the web, our extension will parse the content and give the user a comprehension score, the user can then judge the difficulty of the content and decide whether or not the engage with the content. 

Easy flashcard creation based on the content the user consumes allows for later active vocabulary recall sessions.

## Scope Boundaries 

Target Language: English only 

Native Language: Turkish only 

Platforms: Chrome Desktop, iOS & Android (Mobile App) 

AI Integration: translation, example sentence generation.  

## Core Workflow

1. Parse: An NLP engine parses the website or video subtitles. 

1. Providing a percentage understanding rate. 

1. Capture: User can click to generate a flashcard with audio + sentence + screenshot if available. 

1. Review: User can then use the mobile app to review the flashcards with FSRS algorithm. 

## Out of scope

1. Advanced Economy & Marketplace (Complex Gamification) While simple motivators like Streaks and XP are included, complex "virtual economies" are out of scope. 

&emsp; &emsp; * Excluded: Virtual currencies (coins/gems), avatar customization, purchasing items, or an in-app store. 

2. Social & Community Features The application is designed as a solitary learning tool. 

&emsp; &emsp; * Excluded: Adding friends, user-to-user messaging, global leaderboards, or sharing decks with other users. 

3. Real-time AI Tutoring (Chatbot) The AI integration is strictly limited to backend content processing (parsing/translating). 

&emsp; &emsp; * Excluded: Conversational AI interfaces (chatting with a bot), voice-based roleplay scenarios, or grammar correction chatbots. 

4. Mobile Content Creation The mobile application is a "Companion App" focused solely on the review process. 

&emsp; &emsp; * Excluded: Parsing websites or creating new flashcards directly within the mobile app. All content generation happens via the Chrome Extension. 

5. Multi-Language Support (MVP) The system architecture supports internationalization, but the initial release is locked to a single pair. 

&emsp; &emsp; * Excluded: Support for source languages other than English or native languages other than Turkish in the initial release.

## Feature Breakdown 

### Chrome   Extension

1. Content Parser 

&emsp; &emsp; Injects itself as an interactive overlay into the DOM of the browser. 

2. Message Passing 

&emsp; &emsp; Secure passing of “flashcard” information to the backend. 

3. Intuitive and non-obtrusive UI 

&emsp; &emsp; A pop-up interface when words are hovered or clicked, displaying the dictionary definition and “Create a flashcard” button. Audio pronunciation button (Free Dictionary API with Web Speech API fallback), AI action buttons (explain word in context, explain sentence grammar, translate sentence), Quick-link buttons to external dictionaries. Word status controls (Unknown, Learning, Known, Ignored)

4. Level Assesment Quiz

&emsp; &emsp; The extension supports a learner proficiency level setting (Beginner, Elementary, Intermediate, Upper-Intermediate, Advanced). This level is used to adapt AI explanation depth and vocabulary prioritization. A structured level assessment quiz allows new users to determine their starting proficiency level by testing recognition of words drawn from frequency-ranked and CEFR-classified vocabulary lists (A1–C2), placing them at the appropriate level automatically. 

5. Comprehension Analitics

&emsp; &emsp; On each page parse, the extension calculates a comprehension score using the formula: <br> <b>comprehension% = ((known + 0.5 × learning) / total) × 100 </b><br> Results are displayed in the header bar with a donut chart and a level badge (Beginner → Native). Beyond the overall score, the system performs i+1 analysis identifying sentences that contain exactly one unknown word, which represent optimal acquisition opportunities.

6. Hotkeys

&emsp; &emsp; The extension provides a comprehensive keyboard shortcut system across reading and video modes: 

Reading Mode: 

- Alt+A — Toggle word overlays (parse / remove) 

- Alt+T — Toggle inline translations 

- Alt+S — Dictionary lookup for selected text 

- 1 / U — Mark word as Unknown 

- 2 / T — Mark word as Learning 

- 3 / K — Mark word as Known 

- 4 / I — Mark word as Ignored 

- Q — Quick flashcard creation 

- E — Open Advanced Card Creator for the selected word 

- Ctrl+X — Cancel card creation 

- Esc — Close popup 

Video Mode: 

- ← / A — Previous subtitle, → / D — Next subtitle 

- ↓ / S — Replay current subtitle 

- Alt+← / Alt+→ — Seek backward/forward 5 seconds 

- R — Show/hide all subtitles 

- ↑ / W — Toggle target subtitle visibility 

- Shift+↑ / Shift+W — Toggle secondary subtitle visibility 

- B — Bookmark active subtitle cue 

- C — Copy subtitle text to clipboard 

- G — Show/hide subtitle browser 

- N — Look up next unknown word in active subtitles 

7. LLM integration

&emsp; &emsp; The extension integrates with large language models. All AI requests are one-shot (non-conversational) and streamed back to the popup in real-time for low perceived latency. Three distinct AI functions are available:  

- Explain Word in Context — Given the selected word, its containing sentence, and the user's proficiency level, returns a short Turkish meaning in context, the English part of speech, a usage note, and common confusion points for Turkish learners, etc. 
- Explain Sentence Grammar — Provides a structured breakdown of the full sentence: segment-by-segment meaning, grammar structure, tense justification, and Turkish learner tips. 
- Translate Sentence — Returns a natural Turkish translation, a literal word for-word translation, and an optional alternative phrasing. 

All prompts are parameterized with the user's learner level to ensure explanations are appropriately scoped. 

### NLP Engine

1. **Text Processing**
&emsp; &emsp; The module is responsible for ingesting raw text from the content parser.

* Tokenization 

&emsp; &emsp; Splits paragraphs and sentences into tokens based on the target language rules. 

* Lemmatization 

&emsp; &emsp; Reduces words to their roots to accurately match the user’s known vocabulary database. 

* Stop-word filtering  

&emsp; &emsp; Identifies and separates common grammatical structures (like “the”,” at”,” is”) to focus difficulty scoring on substantive vocabulary. 

2. **Language Configuration Layer**

Abstracts language-specific logic to allow for future scalability (e.g., switching Target Language from English to Spanish). 

* **Locale Handler:** Dynamically loads the correct tokenizer and lemmatizer models based on the selected target language. 

### Backend 

1. **APIs**

* Authentication & Users 

&emsp; &emsp; Handles account creation, secure login, and user identity verification. It uses JWT. Flashcards, collections, SRS review history, and
preferences are always protected and managed by the correct authenticated user.

* Difficulty scoring

&emsp; &emsp; Analyzes the user’s collection of cards and returns a percentage score representing how many unique words in content the user knows. 

* Cards

&emsp; &emsp; Manages CRUD operations related to flashcards. 

* Collections of flashcards

&emsp; &emsp; Manages all operations related to a group of flashcards.

* Review

&emsp; &emsp; User reviews flashcard to perform SRS [1].

* Statistics of usage 

&emsp; &emsp; User can track his stats.

&emsp; &emsp; &emsp; * Accuracy 

&emsp; &emsp; &emsp; * Progress 

&emsp; &emsp; &emsp; * Streaks 

* Sync [2]

&emsp; &emsp; To enable offline usage. 

* Storage for media data 

&emsp; &emsp; Manages media data to store. 

&emsp; &emsp; &emsp; * Screenshots 

&emsp; &emsp; &emsp; * Audio files 

* AI API (Translation & Sample Sentence Generation) 

&emsp; &emsp; It connects to the desired AI to translate the word and get an example sentence with it.

* Health Check

&emsp; &emsp; To sync [2] necessary SRS data from offline mode. It does not create a new flashcard because offline mode is only available for mobile app and mobile app does not create flashcards. 

2. **Database**

Relational SQL database that stores users, flashcards, reviews, sync [2] changes and media references. The database stores: 

* User accounts and authentication information 

* Statistics for each user

&emsp; &emsp; &emsp; * Streak

&emsp; &emsp; &emsp; * Last login

* Groups of flashcards

* Information about flashcards

* The information that is important for SRS [1]  

&emsp; &emsp; &emsp; *  Is the word in flashcard remembered or not 

&emsp; &emsp; &emsp; *  When was the flashcard last time reviewed 

&emsp; &emsp; &emsp; *  Repetition number

* Data that needs to be synchronized between platforms

* References for media data for the cards

3. **SRS [1]**

* SRS Scheduling Algorithm (FSRS or SM-2) 

* Difficulty scoring 

* Date for the next review calculation 

4. **Logging**

We have a logging feature to track application behavior, debug issues, and monitor errors. 

Technologies used: 

* SLF4J 

* Logback 

### Mobile App

1. **SRS [1] Review Experience**

It is the heart of the application, built upon the FSRS algorithm. 

* **Interface:** A simple, button-based, and fast touch interaction structure is used, similar to applications like Duolingo. 

* **Content:** The word, sound, screenshot of the scene if available, and an example sentence are presented on a single screen. 

* **Operation:** The user flips the card and selects how well they know it. This feedback allows the algorithm (FSRS) to calculate the next review time. 

2. **Flashcard Viewer**

The card detail screen provides the user with all information about the word in an integrated manner. 

* **Context:** It displays not just the meaning of the word, but also its usage within an example sentence and its translation on the same screen. 

3. **Dashboard** 

It is the main screen that motivates the user. 

* **Operation:** It shows the total number of words reviewed daily and allows for the review of learned words. 

* **Design:** Clear icons and easy-to-read fonts are used to increase readability.

4. **Meaning / Dictionary Integration**

It is the feature that allows looking up words without leaving the application.

* When the user clicks on an unknown word in a subtitle or text, the meaning and usage examples open in a "popup" window. 

5. **Gamification**

Game-like elements are used to increase motivation.

* **Streak System:** A "don't break the chain" mechanism to ensure the user logs in every day. 

* **Badges:** Achievement-based rewards that are unlocked when users reach specific proficiency levels. Each badge represents a clearly defined level (e.g., A2, B1), and the system visually indicates the user’s current progress within that level, such as 60% completion toward B1. This helps users understand both their current level and how close they are to the next one. 

6. **Push Notifications**

Reminders that call the user back to the application.

* **Strategy:** Notifications are sent at the right time and are personalized for the user. 

* **Frequency Setting:** Since sending notifications too frequently causes users to uninstall the app, they are sent at a non-intrusive frequency (less than 3 per day). 

7. **Offline Review Support**

Allows studying even without the internet. 

* Data is saved to the phone locally to allow studying in places like subways, planes, or where there is no internet reception. 

* Progress is automatically saved when the internet becomes available. 

### User Stories 

**1. Teacher:**

As a teacher teaching English, I want to keep track of my students known words, so that I can assess their comprehension levels and assign reading material accordingly.  

<br>

**2. Self-taught learner:** 

As a self-taught learner, I want to have instant translations available for words I do not know, so that I can understand the plot and learn passively. 

<br>

**3. Commuter Learner:**

As a learner that commutes for hours, I want to open my phone and review my flashcards, so that I can study during my downtime. 

<br> 

**4. Busy Professional:**

As a busy user, I want quick daily notifications that remind me to review so I don’t break my learning streak. 

<br>

**5. Power User:** 

As a dedicated learner, I want my data to sync across devices so that I can study seamlessly on Chrome and mobile application. 

<br>
<br>

[1] Space Repetition System 

[2] Synchronized 