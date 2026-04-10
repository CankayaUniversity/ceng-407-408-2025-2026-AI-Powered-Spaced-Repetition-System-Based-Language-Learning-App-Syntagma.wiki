## 1. Introduction
Syntagma is an AI-powered, multi-platform language learning application designed to optimize vocabulary acquisition through advanced Spaced Repetition System (SRS) principles. The primary goal of the project is to lower cognitive load and facilitate long-term memory retention for Turkish-speaking users learning English. By integrating learning directly into the user's daily digital consumption—such as reading web articles or watching videos on platforms like YouTube and Netflix—Syntagma provides a seamless, context-rich educational experience.<br><br>
The Syntagma ecosystem is composed of three primary pillars:
* Backend Application: The robust core built on Spring Boot and PostgreSQL, responsible for managing user data, securing authentication via JWT, and processing the sophisticated FSRS (Free Spaced Repetition Scheduler) learning algorithm.
* Browser Extension: A Chrome Manifest V3 client that acts as the primary data capture tool. It features real-time text tokenization, contextual word popups, and advanced video subtitle interception to generate flashcards organically while the user browses the web.
* Mobile Application: A cross-platform app developed within the React Native/Expo ecosystem, allowing users to review their synced flashcards on the go, utilizing visual narratives and audio support to reinforce memory.

This document details the architectural decisions, technology stacks, core data models, and specific implementation workflows for each of these three subsystems, outlining how they function individually to support the overarching educational platform.

## 2. Backend
This section provides an overview of the backend system structure and technologies used in the project.
### 2.1 Technology Stack
The backend system is implemented using modern and scalable technologies:

* Framework: Spring Boot [1]
* Database: PostgreSQL [2]
* Security: Spring JWT [3] 
* API Documentation: Swagger [4] / Postman [5] 
* Build Tool: Gradle [6]
* Hibernate [7]
### 2.2 Architectural Structure 

* The backend follows a standard multi-layered architecture:
* Controllers (/controller): Exposes REST API endpoints. Handlers map exactly to domain models (e.g., FlashcardController, SyncController). 
* Services (/service): Encapsulates all business logic, algorithms, and orchestration.
* Repositories (/repository): Spring Data JPA interfaces interacting directly with the PostgreSQL database. 
* Entities (/entity): JPA mapped domain classes defining the database schemas. 
* DTOs (/dto): Strict request/response models to prevent entity leakage and simplify communication payloads. 
* Security (/security): Stateless JWT filters enforcing authentication contexts on endpoints.
### 2.3 Core Business Modules 

### 2.3.1 Advanced Spaced Repetition (FSRS Algorithm) 
System uses Java implementation of the FSRS Algorithm, the modern standard recently adopted by Anki [8].

* FsrsAlgorithm.java: Implements standard FSRS math, computing Difficulty, Stability, and Retrievability. 90% threshold rate. [9]
* SrsState & ReviewLog: Tracking individual learning states per flashcard.
### 2.3.2 Flashcards & Collections
* Hierarchical data structures using Collection, CollectionItem, and Flashcard.
* Includes MediaAsset references to bind images and audio logically to learning content without bloating the central database schemas. 
### 2.4 Security & Exception Handling 
* JWT: Auth endpoints distribute JWT tokens; JwtAuthenticationFilter validates and bridges the user identity tightly to all secured resources. 
* GlobalExceptionHandler: Provides uniform JSON-formatted error responses for EntityNotFound, Validation failures, and generic uncaught exceptions.

