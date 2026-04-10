## Introduction
Syntagma is an AI-powered, multi-platform language learning application designed to optimize vocabulary acquisition through advanced Spaced Repetition System (SRS) principles. The primary goal of the project is to lower cognitive load and facilitate long-term memory retention for Turkish-speaking users learning English. By integrating learning directly into the user's daily digital consumption—such as reading web articles or watching videos on platforms like YouTube and Netflix—Syntagma provides a seamless, context-rich educational experience.<br><br>
The Syntagma ecosystem is composed of three primary pillars:
* Backend Application: The robust core built on Spring Boot and PostgreSQL, responsible for managing user data, securing authentication via JWT, and processing the sophisticated FSRS (Free Spaced Repetition Scheduler) learning algorithm.
* Browser Extension: A Chrome Manifest V3 client that acts as the primary data capture tool. It features real-time text tokenization, contextual word popups, and advanced video subtitle interception to generate flashcards organically while the user browses the web.
* Mobile Application: A cross-platform app developed within the React Native/Expo ecosystem, allowing users to review their synced flashcards on the go, utilizing visual narratives and audio support to reinforce memory.

This document details the architectural decisions, technology stacks, core data models, and specific implementation workflows for each of these three subsystems, outlining how they function individually to support the overarching educational platform.

