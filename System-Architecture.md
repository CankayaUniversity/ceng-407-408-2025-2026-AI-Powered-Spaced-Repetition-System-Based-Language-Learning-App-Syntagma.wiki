## Functional Requirements 

### Chrome Extension 

FR 1.1 Login Interface: The extension shall provide a login form accepting email/password. 
 
FR 1.2 Session Storage: The extension shall store JWT (JSON Web Token) in chrome.storage.local to maintain user sessions across browser restarts. 
 
FR 1.3 Known Word Sync: The extension shall cache a local bloom filter or hash map of the user’s “Known Words” to enable syntax highlighting. 

FR 1.4 Known Words Browser: The user shall be able to view a list of all words and their statuses, known, ignored, learning words 
 
FR 1.5 Subtitle Ingestion: The extension shall detect active caption tracks provided by the streaming service and ingest them as text. 

FR 1.6 Dual Subtitles: The extension shall support rendering two subtitle tracks at the same time, the target language and native language. 

FR 1.7 Subtitle Hiding/Blurring: The user shall be able to toggle a blur effect on subtitles, only revealing them on mouse hover or pause. 

FR 1.8 Auto-Pause: The video player shall automatically pause at the end of every sentence, if the “Auto-Pause” setting is on. 

FR 1.9 Sentence Navigation: The user shall be able to press hotkeys to seek exactly to the start or end timestamp of the current, previous, next subtitle line. 

FR 1.10 Comprehension Score: The extension shall calculate and display a comprehension score (0–100%) for the active page using the formula ((known +  0.5 × learning) / total) × 100, presented with a level badge ranging from Beginner to Native.

FR 1.11 Page Analysis: On page load, the extension shall traverse the DOM of the active tab, identify text nodes, and send the text to the parser engine. 

FR 1.12 Syntax Highlighting: The system shall highlight words with specific CSS classes based on the user’s knowledge status. 

FR 1.13 Hover Logic: Hovering over any parsed word shall trigger a popup menu without requiring a click. 
 
FR 1.14 Card Creation: The user shall be able to create a flashcard directly from the Video Overlay or Dictionary Popup with a single button press. 
 
FR 1.15 Frequency Lists: The user shall be able to select a frequency list to determine how important the word is to learn. 

FR 1.16 Ignore List: The user shall be able to ignore certain words so that it doesn’t show up as an unknown word. 

FR 1.17 Inline Translations: The extension shall render Turkish translations directly above each English word on the page, toggleable by the user at any time via the header bar or keyboard shortcut. 
 
FR 1.18 i+1 Sentence Detection: The extension shall identify and visually highlight sentences containing exactly one unknown word, surfacing optimal vocabulary acquisition opportunities for the user. 
 
FR 1.19 Dictionary Quick-Links: The word popup shall provide one-click links that open the selected word in external reference sources. 

FR 1.20 AI Word Explanation: The extension shall send the selected word, it containing sentence, and the user's proficiency level to an LLM and display a context-aware explanation including the Turkish meaning, English part of speech, and a usage note for Turkish learners.

FR 1.21 AI Sentence Grammar Breakdown: The extension shall request a structured grammatical analysis of the active sentence from an LLM, returning a segment-by-segment meaning, grammar structure identification, tense justification, and Turkish learner tips. 

FR 1.22 AI Sentence Translation: The extension shall request an LLM translation of the active sentence and display a natural Turkish translation alongside a literal word-for-word alternative. 

FR 1.23 Subtitle Timing Offset: The user shall be able to manually adjust the synchronization timing of both the target and secondary subtitle tracks in milliseconds to compensate for drift between audio and captions. 

FR 1.24 Word-Click Pausing: The video player shall automatically pause when the user interacts with a word in the subtitle overlay, and optionally resume after a configurable delay once the interaction ends. 

### NLP

FR 2.1 Raw Text Ingestion: The NLP module shall ingest raw text received from external media sources, such as websites or video subtitles. 
 
FR 2.2 Segmentation and Tokenization The system must split paragraphs and sentences into fundamental units, performing sentence segmentation and word tokenization based on the rules of target language. 
 
FR 2.3 Lemmatization and POS Tagging: The NLP module shall reduce words to their root forms (lemmatization) accurately match the users known vocabulary database and identify their grammatical roles. 
 
FR 2.4 Vocabulary Filtering: The system must filter out irrelevant or non-substantive content by identifying and separating common grammatical structures to focus difficulty scoring on substantive vocabulary by using Named Entity Recognition to exclude name entities from flashcard creation.  
 
FR 2.5 Frequency and Difficulty Filtering The system shall utilize SUBTLEX word lists to filter out low-frequency or less relevant vocabulary before a comprehension score is generated. 
 
FR 2.6 Audio Generation: The system must be able to extract native audio or, if native audio is unavailable, generate synthetic audio using services for the flashcards. 
 
FR 2.7 Language Configuration Layer Management: The NLP Engine shall maintain a Language Configuration Layer that abstracts language-specific logic, such as dynamically loading the correct tokenizer and lemmatizer models, to allow for future scalability of target languages. 
 
FR 2.8 Flashcard Data Preparation:  The NLP process shall prepare the necessary structured data for flashcard creation, including the word's lemma, the source sentence, and references for audio or screenshots, transforming the processed input into high-quality, context-aware flashcards. 

### Backend

**FR 3.1: User Authentication & Authorization**

FR 3.1.1: The system must allow users to create accounts. 
 
FR 3.1.2: The system must allow users to securely log in with their email address and password. 
 
FR 3.1.3: The system should generate a JWT (JSON Web Token) for the user after a successful login. 
 
FR 3.1.4: The system must perform JWT validation on all protected API requests. 
 
FR 3.1.5: The system should process each request only under the name of the corresponding authenticated user. 

FR 3.1.6: The system must store the user's basic profile information (user ID, email, preferences). 
 
**FR 3.2: User Information**

FR 3.2.1: The system should be able to save the user's learning preferences (notification settings, target daily word count Daily new card limit, etc.).  

FR 3.2.2: The system needs to update the user's last login time and active streak information. 

**FR 3.3: Flashcard Management**

FR 3.3.1: The system must support creating new flashcards from data received via the Chrome Extension. 
 
FR 3.3.2: Each flashcard should contain the following information: 
Word (lemma) 
Source of word’s sentence 
Example sentence (OPTIONAL) 
Translation 
Screenshot if available 
Sentence audio if available 
 
FR 3.3.3: The system must be able to perform CRUD operations (create, read, update, delete) on the user's flashcards. 
 
FR 3.3.4: The system must ensure that flashcards are accessible only by the authorized user. 
 
**FR 3.4: Flashcard Collections**

FR 3.4.1: The system should allow users to group flashcards under collections.  
 
FR 3.4.2: The system must support creating, deleting, and updating collections. 

FR 3.4.3: The system must support adding or removing a flashcard from a collection. 
 
**FR 3.5: AI Integration (Translation & Example Generation)**

FR 3.5.1: The system should be able to generate AI-based translations for the selected sentence. 

FR 3.5.2: The system should generate an example sentence containing the word. 

FR 3.5.3: The system should generate sentence explanation for selected sentence. 

FR 3.5.4: The system should generate word explanation for selected sentence’s context. 

FR 3.5.5: AI services should only be called from the backend (the frontend cannot access them directly). 

**FR 3.6: Spaced Repetition System (SRS)**

FR 3.6.1: The system must store the FSRS (Free Spaced Repetition Scheduler) parameters (stability, difficulty, retrievability) in a dedicated SRS state for each flashcard.   

FR 3.6.2: The system should run the FSRS algorithm based on the user's review rating (e.g., GOOD, AGAIN). 

FR 3.6.3: The system must calculate the next review date for the flashcard after each review. 

FR 3.6.4: The system should be able to generate a daily review list for the user. 

**FR 3.7: Review History Tracking**
  
FR 3.7.1: The system must record each review process along with the date, result, and the option used.  
 
FR 3.7.2: The system should be able to use historical review data to generate statistics.  
 
**FR 3.8: Statistics & Progress Tracking**
  
FR 3.8.1: The system should calculate the following user statistics:  
* Daily review count  
* Accuracy rate  
* Number of words learned  
* Active streak duration	 

FR 3.8.2: The system should show FR 3.8.1 statistics to authorized user.
 
**FR 3.9: Sync & Offline Support**
 
FR 3.9.1: The backend system must provide endpoints to push offline events and pull the latest server state to support the mobile application's offline-first architecture. 

FR 3.9.2: Conflict resolution based on timestamps must be handled by the mobile client before pushing the final synchronized state to the backend.   

**FR 3.10: Media Storage Management**

FR 3.10.1: The system must store media references for audio and screenshot files on flashcards. 
 
FR 3.10.2: The system must ensure that media files can be accessed securely from the backend. 
 
**FR 3.11: Health Check & Monitoring**
 
FR 3.11.1: The system should provide a health check endpoint to verify that the backend services are up and running. 
 
FR 3.11.2: This endpoint should be used for synchronization and the mobile application. 
 
**FR 3.12: Logging & Error Tracking** 
 
FR 3.12.1: The system must log all critical backend operations. 
 
FR 3.12.2: Errors should be logged at appropriate log levels (INFO, WARN, ERROR). 
 
FR 3.12.3: Logging should be done in a way that does not disclose user data. 

**FR 3.13: Word Knowledge Management**

FR 3.13.1: The system must track the knowledge status (e.g., KNOWN, LEARNING) of individual words (lemmas) for each user across the entire platform. 

FR 3.13.2: The Spaced Repetition System should automatically update a word's status to KNOWN after a certain number of successful reviews (e.g., reaching a specific interval in FSRS). 

FR 3.13.3: The system must allow users to manually mark specific words or a batch of words as already known. 

FR 3.13.4: The system should support marking a set of words as known based on the user's current proficiency level (e.g., automatically marking A1 level words as KNOWN). 

### Mobile App

FR 4.1: User Authentication  
The mobile application shall allow users to log in using their existing account credentials. 
Authenticated users shall only be able to access their own flashcards, review history, and statistical data. 
 
FR 4.2: Flashcard Synchronization  
The mobile application shall synchronize flashcards, review schedules, and user progress data with the backend system. 
This synchronization shall ensure data consistency between the Chrome extension and the mobile application. 
  
FR 4.3: SRS-Based Review Sessions  
The mobile application shall provide vocabulary review sessions based on a Spaced Repetition System (SRS – FSRS algorithm). 
Flashcards presented during review sessions shall be selected according to the review schedule determined by the system. 
 
FR 4.4: Flashcard Detail View  
The mobile application shall provide a detailed view for each flashcard. 
This view shall display the word’s meaning, audio pronunciation (if available), example sentence, and usage context on a single screen. 
 
FR 4.5: User Self-Assessment  
The mobile application shall allow users to indicate whether they remember a flashcard or not. 
The feedback provided by the user shall be used to update the review schedule of the SRS algorithm. 
  
 
FR 4.6: Offline Operation Support (Offline Mode)  
The mobile application shall be able to operate in environments without an internet connection (e.g., subway, airplane). 
For this purpose, required data shall be stored locally on the device and automatically synchronized when an internet connection becomes available. 
 
FR 4.7: User Progress Dashboard  
The mobile application shall provide a progress dashboard that displays the user’s daily reviewed flashcard count, learning streak information, and overall learning and progress statistics. 
  
FR 4.8: Streak System  
The mobile application shall provide a streak system that tracks usage and review activities performed on consecutive days in order to encourage daily application usage. 
 
FR 4.9: Badge and Achievement System  
The mobile application shall unlock badges when users reach specific language proficiency levels (e.g., A2, B1). 
The user’s progress within the current proficiency level shall be visually represented. 
 
FR 4.10: Notification System  
The mobile application shall send push notifications to remind users of scheduled review times. 
Notification frequency shall be configurable by the user and limited to a non-intrusive level. 
 
FR 4.11: Local Data Storage  
The mobile application shall store flashcards, review history, and synchronization-related data locally on the device to support offline usage. 
  
FR 4.12: Synchronization and Error Handling <br>
The mobile application shall be able to detect errors that occur during synchronization. 
When the connection is restored, failed synchronization operations shall be retried automatically. 
User progress shall not be lost due to temporary connectivity issues. 

FR 4.13: Flashcard Knowledge Status Tracking <br>
The mobile application shall allow users to assign a knowledge status to each flashcard as “known,” “learning,” “unknown,” or “ignored.” 
The selected knowledge status shall be stored in the backend system and synchronized across all platforms. 

FR 4.14: Gamification – Mascot Customization and Rewards System           
Users shall unlock and equip mascot accessories, such as clothes and glasses, as rewards for achieving point milestones and maintaining daily streaks. 

## Use Case Diagrams

### Chrome Extension

![alt](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-AI-Powered-Spaced-Repetition-System-Based-Language-Learning-App-Syntagma/blob/main/Documents/extension.png?raw=true)

### Mobile App

![alt](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-AI-Powered-Spaced-Repetition-System-Based-Language-Learning-App-Syntagma/blob/main/Documents/mobile%20app.png?raw=true)

## DFDs

### Level 0

![alt](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2025-2026-AI-Powered-Spaced-Repetition-System-Based-Language-Learning-App-Syntagma/refs/heads/main/Documents/Level%200.jpg)

### level 1

![alt](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2025-2026-AI-Powered-Spaced-Repetition-System-Based-Language-Learning-App-Syntagma/refs/heads/main/Documents/Level%201.jpg)
