### LITERATURE REVIEW

## Absract
Syntagma is a smart language learning app that uses artificial intelligence (AI) to help people learn foreign languages more effectively. The project’s main goal is to turn regular media consumption, like watching videos or reading online, into an effective way to learn vocabulary and achieve fluency. 

Our philosophy is based on the idea that people learn languages best through "comprehensible input"—meaning content they understand, but which contains just enough new information to push them forward. Therefore, Syntagma avoids traditional grammar drills and textbooks, focusing instead on fun, interesting media to keep users engaged and reduce learning stress. 

To ensure users remember what they learn, the app uses a system called Spaced Repetition (SRS). This system schedules reviews for words at the perfect moment—right before the user would normally forget them—to maximize memory retention while minimizing study time. We use a modern, advanced algorithm called FSRS, which uses machine learning to analyze the user’s memory patterns and predict the ideal time to review each flashcard. 

The application has two main parts: 

1.  The Server (Backend): This robust system is built using reliable tools like Spring Boot and PostgreSQL (a high-performance database). The whole setup is packaged using Docker to ensure the app works consistently everywhere. 

2.  The User Interface and Content Tool: A Chrome Extension is used to extract subtitles and text from websites and video platforms. This extracted text is processed using Natural Language Processing (NLP) tools that automatically identify important words, filter out irrelevant content, and create high-quality, context-aware flashcards. 

The mobile app is designed to be highly motivating. It includes gamification features like points, streaks, and badges to encourage users to practice daily and build learning habits. The system also uses personalization to adapt content and review schedules to the individual learner’s progress. By combining media consumption with efficient, data-driven memory training, Syntagma delivers a personalized and engaging path toward language fluency. 

## 1. Introduction
