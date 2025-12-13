## Absract
Syntagma is a smart language learning app that uses artificial intelligence (AI) to help people learn foreign languages more effectively. The project’s main goal is to turn regular media consumption, like watching videos or reading online, into an effective way to learn vocabulary and achieve fluency. 

Our philosophy is based on the idea that people learn languages best through "comprehensible input"—meaning content they understand, but which contains just enough new information to push them forward. Therefore, Syntagma avoids traditional grammar drills and textbooks, focusing instead on fun, interesting media to keep users engaged and reduce learning stress. 

To ensure users remember what they learn, the app uses a system called Spaced Repetition (SRS). This system schedules reviews for words at the perfect moment—right before the user would normally forget them—to maximize memory retention while minimizing study time. We use a modern, advanced algorithm called FSRS, which uses machine learning to analyze the user’s memory patterns and predict the ideal time to review each flashcard. 

The application has two main parts: 

1.  **The Server (Backend):** This robust system is built using reliable tools like Spring Boot and PostgreSQL (a high-performance database). The whole setup is packaged using Docker to ensure the app works consistently everywhere. 

2.  **The User Interface and Content Tool:** A Chrome Extension is used to extract subtitles and text from websites and video platforms. This extracted text is processed using Natural Language Processing (NLP) tools that automatically identify important words, filter out irrelevant content, and create high-quality, context-aware flashcards. 

The mobile app is designed to be highly motivating. It includes gamification features like points, streaks, and badges to encourage users to practice daily and build learning habits. The system also uses personalization to adapt content and review schedules to the individual learner’s progress. By combining media consumption with efficient, data-driven memory training, Syntagma delivers a personalized and engaging path toward language fluency. 

## 1. Introduction

The Syntagma project introduces a new, smart application designed to make learning foreign languages easier and more effective. Many popular learning platforms, like Duolingo, focus on making lessons fun games, but they often do not present the deep, contextual study needed for fluency. Other powerful tools, such as the combination of Yomitan and Anki, are highly effective but are difficult and time-consuming for most learners to set up and maintain. Syntagma aims to solve this gap by bringing together the fun parts of learning with the efficiency of advanced study techniques. Our approach is built on the educational framework known as Stephen Krashen’s Monitor Model. This theory suggests that fluency comes from natural acquisition (like a child learning their first language) rather than just the conscious study of grammar rules. Our main goal is to reduce stress (the "affective filter") and allow users to learn from content they genuinely enjoy, such as videos or dramas. To make this learning system efficient, Syntagma focuses on providing comprehensible input (i + 1)—content that is mostly understood but contains just enough new information to drive progress. We achieve this through two main technical components. First, a Chrome Extension is used to extract subtitles and text directly from external media sources. This raw text is then processed using smart tools, known as Natural Language Processing (NLP), to automatically create high-quality, contextual flashcards. Second, to ensure that vocabulary is remembered long-term, the system uses an advanced Spaced Repetition System (SRS). This system employs the FSRS algorithm, which uses machine learning to accurately predict a user's memory state and schedule reviews at the exact moment needed to maximize retention while minimizing study time. Finally, the mobile application uses gamification elements, like streaks and points, along with personalization, to keep users motivated and help them build strong, consistent learning habits. 

## 2. Existing Works
### 2.1 Existing Language Learning Applications

These are the tools that are widely used for foreign language acquisition. 

**Gamified Platforms (Duolingo​ [1]​, Memrise​ [2]​):**

Duolingo is a market leader in terms of user numbers, targeting casual beginners with short, game-like lessons, points, streaks, etc. Their approach is fundamentally different from Syntagma’s, prioritizing engagement and habit formation through extrinsic motivators over deep, contextual learning. 

**Curriculum-Based Platforms (Babbel​ [3]​, Busuu​ [4]​, Rosetta Stone​ [5]​):**

These applications provide more structured, course-like experiences that are closer to traditional classroom learning. 

**Language Reactor:**

Operating as a freemium browser extension or a website with integrated content from sites such as YouTube or Netflix. However, there are no way to upload your own content, or study those materials effectively. 

**LingQ:** 

LingQ is built around a reading-centric approach​ [6]​. It boasts an extensive library of texts with synchronized audio and tracks vocabulary progress. While its methodology is very similar to Syntagma’s, it’s focus is more on text. 

**Yomitan + Anki:** 

For technically proficient learners, these combinations of free, open-source tools are free to use. Yomitan serves as a pop-up dictionary extension, and Anki is used for spaced repetition​ [7]​. These tools can replicate much of Syntagma’s core functionality however these tools are very hard to set up and can cost a lot of time for language learners.

### 2.2 Foreign Language Acquisition Theories 

The input hypothesis and i + 1: 

The philosophical foundation of Syntagma is a direct application of Stephen Krashen’s monitor model, particularly his influential input Hypothesis. This theory has several claims that are included in the application’s design. 

**The Acquisition-Learning Distinction:** 

Krashen distinguishes between “acquisition” which is a subconscious process similar how a child learns their first language and “learning”, the conscious study of grammar rules. He hypothesizes that fluency comes from acquisition, not learning. Syntagma’s rejection of traditional textbooks and grammar drills in favor of fun, interesting media consumption is an embodiment of this principle. 

**Comprehensible Input ( i + 1 ):**  

The core of this hypothesis is that “acquisition” occurs when learners are exposed to “comprehensible input” that is just one step beyond their current level of understanding, previously stated as ( i + 1). 

The input must be understood but also contain new elements to drive progress. Syntagma implements this concept directly by tracking the user’s vocabulary and making a “comprehension score” of each piece of media. The suite of dictionary, translation, AI explanation tools also serve to make difficult ( i + 2, i + 3 etc ) sentences into more easily digestible (i + 1) sentences. 

**The Affective Filter Hypothesis:** 

Krashen also proposed that emotional factors like anxiety, stress, and low motivation can create an “affective filter” that blocks comprehensible input from being processed. 

Syntagma’s emphasis on allowing users to learn from content they genuinely enjoy such as YouTube videos, dramas, anime is a practical strategy for lowering this filter and making the learning process engaging. 

### 2.3 Spaced Repetition System (SRS) 

Spaced repetition systems (SRS) schedule reviews at expanding intervals to exploit the spacing effect and the forgetting curve: easier items are scheduled less often, harder items more often, so a learner maintains a target recall level while minimising reviews.

### 2.3.1 SM-2 (SuperMemo-2) 

SM-2 is a lightweight algorithm originally used in SuperMemo that updates a card’s easiness factor and interval based on the user’s grade for each review. 

**Key variables (per card):** 

EF = easiness factor (initial 2.5 by default) 

I[n] = interval after nth successful repetition (in days) 

n = repetition count (consecutive successful reviews) 

q = quality response from user, typically 0–5 (in Anki it’s mapped to 4 choices) 

**Core SM-2 rules (text):** 

If q < 3 (failure), set n = 0, schedule the card for immediate/short repeat (e.g., 0 or 1 day). 

If q >= 3: 

If n = 0 → I[1] = 1 

If n = 1 → I[2] = 6 

If n >= 2 → I[n+1] = I[n] * EF 

Update EF: EF := EF + (0.1 - (5 - q) * (0.08 + (5 - q) * 0.02)) 

If EF < 1.3 then EF := 1.3 (lower bound) 

![alt](https://en.wikipedia.org/wiki/Spaced_repetition#/media/File:Leitner_system_alternative.svg)