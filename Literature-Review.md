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

![alt](https://upload.wikimedia.org/wikipedia/commons/8/82/Leitner_system_alternative.svg)

### 2.3.2 FSRS 

FSRS aims to learn your memory patterns and schedule reviews more efficiently than SM-2. 

FSRS is based on the Three Component Model of Memory​ [8]​. The model asserts that three variables are sufficient to describe the status of a unitary memory in a human brain. These three variables include: 

Retrievability (R): The probability that the person can successfully recall a particular information at a given moment. It depends on the time elapsed since the last review and the memory stability (S). 

Stability (S): The time, in days, required for R to decrease from 100% to 90%. For example, S = 365 means that an entire year will pass before the probability of recalling a particular card drops to 90%. 

Difficulty (D): The inherent complexity of a particular information. It represents how difficult it is to increase memory stability after a review. 

In FSRS, these three values are collectively called the "memory state". The value of R changes daily, while D and S change only after a card has been reviewed. Each card has its own DSR values, in other words, each card has its own memory state. To accurately estimate the DSR values, FSRS analyzes the user's review history and uses machine learning to find parameters that provide the best fit to the review history.

Beyond the theoretical explanation of FSRS, practical software implementations are also available. Java-FSRS, developed by the Open Spaced Repetition project, is an open-source Java library that enables developers to implement the Free Spaced Repetition Scheduler in Java-based systems. The library includes essential components such as Scheduler, Card, Rating, and ReviewLog, and supports configurable settings including desired retention, learning and relearning steps, maximum interval, and fuzzing. This makes Java-FSRS​ [42]​ particularly relevant for backend architectures based on Java and Spring Boot, as it provides a direct and reusable implementation of the FSRS scheduling logic. 

## 3. System Architecture Components: 

### 3.1 Backend System 

**Gradle** 

Gradle is a build automation tool used to compile, test, and package Java projects (like Spring Boot applications)​ [9]​. 
It manages dependencies — the external libraries your project needs — and automates repetitive tasks such as building .jar files, running tests, or deploying the app. 

Gradle uses Groovy or Kotlin scripts instead of XML (like Maven), which makes it faster and more flexible. 
It also supports incremental builds, meaning it only rebuilds the parts of the project that changed, saving time. 

In this project, Gradle is used for: 

Manage dependencies (Spring Boot, Hibernate, Lombok, etc.) 

Build and run the backend application 

**Hibernate + Spring Data JPA**

Hibernate is an Object-Relational Mapping (ORM) tool that connects Java objects to relational database tables​ [10]​. 
It automatically generates SQL queries from your Java code, so you don’t need to write raw SQL for CRUD operations. 

Spring Data JPA builds on Hibernate to simplify database operations even further. 
By defining repository interfaces, developers can perform complex queries and manage entities without writing SQL or boilerplate code. 

In this project, Hibernate is used for: 

Eliminates manual SQL query writing 

Reduces boilerplate code 

Manages entity relationships and transactions automatically 

**Lombok** 

Lombok is a Java library that reduces boilerplate code​ [11]​by automatically generating commonly used methods such as getters, setters, constructors, toString(), and equals/hashCode(). 

It integrates with IDEs and the build system, allowing to write cleaner and shorter code while maintaining full functionality​ [12]​. 

In this project, Lombok is used for: 

Eliminates repetitive code for entity classes and other Java objects 

Simplifies maintenance and improves readability 

Speeds up development by reducing manual coding of boilerplate methods​ [11]​ 

**Mockito**

Mockito is a popular Java library used for unit testing by creating mock objects​ [13]​. 
Mocking allows to simulate the behavior of external dependencies such as databases, APIs, or services, so that tests can focus only on the component being tested​ [14]​. 

In this project, Mockito is used for: 

Eliminates the need to access real databases or external services during testing 

Makes unit tests faster, more reliable, and isolated 

Allows developers to control and verify interactions with dependencies 

**Spring Boot**

Spring Boot is a sub-framework derived from the Spring ecosystem. In the modern trend of separating the front-end and back-end layers, Spring Boot allows developers to build server-side applications quickly and efficiently. Its auto-configuration mechanism significantly reduces the need for manual setup and enhances development productivity​ [15]​ 

Traditional Spring projects often required large and complex configuration files, but Spring Boot eliminates this problem by introducing an automated and lightweight configuration process. Through Spring Boot starters, the framework automatically manages the necessary dependencies for the application. With the help of build automation tools such as Maven or Gradle, developers can easily add essential modules, including web and data access components. This approach enables them to focus on implementing business functionality rather than spending time on extensive configuration tasks. 

Spring Boot's microservices architecture enhances the scalability and maintainability of these applications, allowing for the seamless addition of microservices to meet evolving service requirements. 

Spring Boot's role in creating a Service-Oriented Architecture (SOA)-based REST service API at the Atmospheric Radiation Measurement (ARM) Data Center showcases its utility in bridging the divide between frontend user interfaces and backend databases​ [16]​ 
 
**SLF4J**

The Simple Logging Facade ​[17]​ for Java, serves as a simple facade or abstraction for various logging frameworks. SLF4J allows the end-user to plug in the desired logging framework at deployment time ​[18]​. 

In this project, SLF4J is used for: 

SLF4J is facade and we can write code once but switch to another logging framework without changing any line of code. 

Reduces coupling​ [19]​ between application and logging framework 

**Logback**

Logback is a logging framework that works perfectly with Spring-Boot applications​ [20]​. 

In this project, Logback is used for: 

Built-in support for SLF4J 

**PostgreSQL**

Several studies have compared relational databases in the context of e-learning and high-performance data management applications, often highlighting the advantages of PostgreSQL over conventional systems like MySQL. 

Jeyaraj et al. (2022) proposed a system designed to promote the adoption of PostgreSQL by demonstrating its strengths and advantages compared to other relational databases, particularly MySQL ​[21]​. The authors highlight that PostgreSQL, as an object-relational database management system (ORDBMS), offers advanced SQL compliance and superior performance capabilities. However, they also noted that its complex textual interface and lack of beginner-friendly tools limit its widespread use. To address this, their study developed a visual and interactive learning platform that helps users understand PostgreSQL’s structure, query manipulation, and relational modeling. The research emphasizes PostgreSQL’s potential as the most advanced open-source RDBMS and its value for educational and industrial database systems. 

Further substantiating this position, Salunke and Ouda (2024) conducted a comprehensive benchmarking study comparing the performance of PostgreSQL and MySQL under real-world, high-load scenarios. Their research introduced a Python-based benchmarking framework to evaluate query execution time, latency, and concurrent processing capabilities. Experimental results demonstrated that PostgreSQL achieved significantly lower latency than MySQL—up to faster in select queries and faster in conditional selects—while maintaining stable performance during simultaneous operations ​[22]​. These findings confirm PostgreSQL’s suitability for applications requiring low data latency and high concurrency, making it an optimal choice for large-scale backend systems such as learning platforms or continuous authentication environments. This collective body of research indicates a growing trend toward adopting PostgreSQL for scalable and educational database systems due to its superior architectural and performance advantages. 

**DBeaver** 

DBeaver is a universal database management tool. DBeaver allows for easy data editing in a spreadsheet-like interface​ [23]​.  

DBeaver was chosen for the Spring Boot-based development process to visualize and manage the database structure more efficiently. This tool significantly simplifies the processes of reviewing, editing, and managing database designs within the project. 

**Docker** 

Mhatre (2023) examined the role of Docker and Kubernetes within microservices-based software architectures, emphasizing their contributions to scalability, flexibility, and reliability in modern development.​ [24]​ Docker ensures consistent runtime environments across development, testing, and production stages, eliminating deployment discrepancies, while Kubernetes provides automated orchestration, scaling, and load balancing for containerized applications. 

In this project, however, Docker was preferred over Kubernetes because, although Kubernetes offers powerful orchestration capabilities for large-scale distributed systems, it introduces higher complexity, greater resource consumption, and longer setup time for small to medium-sized projects. Docker provides a simpler configuration, faster deployment, and sufficient scalability for the project’s backend and database services. Moreover, using Docker Compose, multiple services (e.g., Spring Boot backend and PostgreSQL database) can be easily linked within the same container network. 

Thus, Docker was selected as the primary containerization technology to simplify deployment, ensure portability, and improve development efficiency. 

**Swagger** 

Lama (2025) emphasizes in his study that API documentation is a critical component in software projects that directly impacts interteam communication and development efficiency.  

He stated that traditional, static documentation methods lead to problems such as outdatedness, inconsistency, and lack of interaction, which in turn prolongs development time and leads to integration errors.  

The study recommends the automated, standardized, and interactive documentation structure provided by Swagger to address these issues.  

Swagger integrates with Java-based frameworks such as Spring Boot, automatically keeping API endpoints, request/response models, and data schemas up-to-date. 

This approach both streamlines the flow of information between developers and enables new team members to quickly adapt to the system. 

The study's results demonstrate that Swagger provides transparency, accuracy, and speed in API management and forms the foundation of interactive API ecosystems in modern software development​ [25]​. 

**Postman** 

Kore et al. (2022) presented an overview of Postman, a leading platform for API testing and automation widely adopted by developers and enterprises​ [26]​ 

The study outlines how traditional manual API testing methods fail to scale in modern software ecosystems where applications interact with hundreds of APIs simultaneously. 

Postman simplifies this process by providing a graphical interface for designing, executing, and validating RESTful API requests (GET, POST, PUT, DELETE) while offering integrated support for headers, parameters, and authentication. 

Additionally, the paper discusses Newman, Postman’s CI/CD add-on, which enables automated and continuous testing as part of DevOps pipelines. 

Their implementation in a banking and financial services project demonstrated how Postman enhances collaboration, efficiency, and test repeatability, making it a valuable tool for verifying API reliability and security. 

### 3.2 Chrome Extension with NLP-Based Flashcard Generation 

Since most of our media consumption is done on browsers, it makes sense to embed our learning tools directly into the user’s web experience. The Chrome extension acts as the gateway between web content and Syntagma’s personalized language learning system. 

**Subtitle and Text Extraction** 

The extension will interface with video platforms and general websites to extract readable text content. 

Technologies can be used: 

yt-dlp: A command-line tool to download videos and subtitles from platforms like YouTube​ [27]​. 

netflix-to-srt: A GitHub tool that allows subtitle extraction from Netflix videos​ [28]​. 

Readability.js: Mozilla’s tool for cleaning articles by stripping cluttered HTML from web pages​ [29]​ 

**Dictionary Lookup and Interaction** 

Users can click or hover on words in subtitles or website text. The extension displays a pop-up with dictionary definitions, translations, and example usage. 

**NLP-Driven Flashcard Creation** 

This stage transforms selected or parsed sentences into high-quality flashcards using multiple NLP components: 

a. Sentence Segmentation and Tokenization 

wink-nlp: A fast JavaScript NLP library supporting sentence segmentation and word tokenization ​[30]​. 

compromise.js: Provides tokenization, lemmatization, and POS tagging for browser environments ​[31]​. 

b. Lemmatization and POS Tagging 

These help reduce words to their root forms and identify their grammatical roles. 

c. Frequency and Difficulty Filtering 

SUBTLEX word lists will be used to filter low-frequency or less relevant vocabulary​ [32]​. 

e. Named Entity Recognition (NER) 

spaCy ​[33]​ (for Python) and compromise.js (for JavaScript) to filter out named entities that don’t require flashcard creation. 

f. Audio Extraction and TTS Generation 

Native audio can be extracted using yt-dlp. 

If unavailable, synthetic audio can be generated using Google TTS​ [34]​. 

### 3.3 Frontend and Design 

**User Interface (UI) Design and User Experience (UX)** 

The front-end design of mobile language learning applications is one of the most critical components directly affecting the user experience. The User Interface (UI) in these applications is not merely a visual element but a key factor that determines the effectiveness of the learning process ​[35]​. 

Research on leading applications such as Duolingo, Memrise, Babbel, Busuu, and LingQ shows that all of them commonly adopt a philosophy of simple, user-friendly, and engagement-oriented design. The interfaces of these applications are mostly button-based, aiming to allow users to act quickly and intuitively during the learning process. Menu structures are intentionally kept minimal and guiding, thereby avoiding unnecessary distractions. 

Each application establishes a unique identity through its distinctive color palette and iconography. This consistent visual theme strengthens user attachment to the application and reinforces visual coherence. 

UI/UX design principles focus on avoiding complex transitions and information overload. Instead, designers prioritize visual elements that support learning: 

Clear Icons: Symbols whose meaning is immediately comprehensible. 

Consistent Typography: Font styles that enhance readability and reflect brand identity. 

Intuitive Navigation: Components that enable users to easily reach their desired location. 

Furthermore, instant feedback mechanisms play a vital role in the user experience. Users immediately see whether their answers are correct or incorrect, reinforcing learning through immediate response and repetition. This fast feedback loop creates an interactive and supportive learning environment ​[35]​. 

**Gamification and Motivation** 

Gamification is one of the most widely used strategies to enhance user motivation in mobile language learning applications. This approach integrates game-like elements into the learning process. 

Key Gamification Elements: 

Rewards and Points (XP): Ensures users see a tangible return for their efforts. 

Badges and Achievements: Creates a sense of accomplishment upon reaching specific milestones. 

Levels and Streaks: Establishes continuous progression and a habit of regular practice. 

These elements increase both the frequency of engagement and the retention of acquired knowledge​ [36]​. Through gamification, users tend to open the app more frequently, set specific goals, and feel a sense of accomplishment upon completing them. These mechanisms provide immediate motivation in the short term, while aiding in the construction of sustainable learning habits over the long term. 

Applications like Duolingo​ [1]​, Memrise​ [2]​, and Busuu​ [4]​ extensively apply these elements. For example, in Duolingo, users who practice daily without skipping sessions earn "streak" points or receive badges for completing milestones. These systems not only make learning enjoyable but also foster a positive emotional connection between the user and the app. 

Significantly, gamification encourages voluntary engagement rather than forced participation. Studies have shown that voluntary users interact with language learning applications more frequently and for longer durations compared to mandatory users. This highlights that the inclusion of motivation-enhancing features is critical for maintaining long-term user engagement and consistent application use ​[36]​. 

**Personalization and Adaptive Learning** 

Personalization is another defining feature of modern mobile language learning applications. These systems analyze user data—such as learning habits, progress pace, and areas of strength or weakness—to create individualized recommendations, reminders, and review schedules​ [37]​. 

This adaptive design allows each learner to control their own learning journey. For instance, LingQ enables learners to progress at their own pace while providing relevant vocabulary and content recommendations tailored to their interests and current proficiency level. This makes the learning experience more relevant and efficient​ [37]​. 

Push Notifications also play a critical role in sustaining user engagement​ [38]​.  Regularly sent reminders encourage users to return to the app, helping maintain consistency in their learning routine. These features not only enhance user commitment but also help prevent interruptions in the learning process​ [37]​. 

**Accessibility and Mobile Learning Advantages** 

Mobile language learning apps make education flexible, personalized, and available anywhere​ [37]​. Unlike traditional classroom settings, Mobile-Assisted Learning allows users to study anytime using their smartphones or tablets. This is ideal, especially for individuals with limited time or restricted access to formal education​ [37]​. 

A key benefit of mobile accessibility is ubiquitous access. Users can find learning opportunities even during short daily breaks, such as commuting. Apps like Duolingo and Memrise offer short "micro-lessons" that fit easily into busy routines. Furthermore, many applications support an offline mode, increasing inclusivity for users in areas with poor internet connectivity ​[37]​. 

Finally, multimodal learning and push notifications sustain engagement. Combining text, audio, and visuals strengthens vocabulary and pronunciation ​[39]​, while reminders and progress tracking encourage consistent study habits ​[37]​. Overall, mobile accessibility enables a flexible, inclusive, and continuous approach to language learning. 

<table>
  <tr>
    <th>Application</th>
    <th>UI/UX Design </th>
    <th>Gamification Level</th>    
    <th>Personalization & Adaptive Learning</th>
    <th>Notification Usage</th>
    <th>Vocabulary / Word Management</th>
    <th>Additional Notes</th>
  </tr>
  <tr>
    <td>Duolingo</td>
    <td>Colorful, minimal, icon-based; fast tap-interaction</td>
    <td>Very high: streaks, XP, badges, levels</td>
    <td>Moderate: adjusts lesson difficulty based on progress</td>
    <td>Frequent daily reminders</td>
    <td>Basic vocabulary tracking; limited customization</td>
    <td>Highly gamified; widely used; simple micro-lessons</td>
  </tr>
  <tr>
    <td>Memrise</td>
    <td>Visual-focused; simple layout; includes user-generated video clips</td>
    <td>Medium: points, levels</td>
    <td>Low–medium: adjusts pace slightly</td>
    <td>Frequent motivational reminders</td>
    <td>Strong flashcard system; users can create their own decks</td>
    <td>Uses real native-speaker videos; community-driven content</td>
  </tr>
  <tr>
    <td>Babbel</td>
    <td>Clean, serious, professional UI; lesson-focused</td>
    <td>Low: minimal gamification</td>
    <td>Strong: structured lesson paths based on level</td>
    <td>Moderate notifications</td>
    <td>Strong review system; spaced repetition</td>
    <td>More academically structured; requires subscription</td>
  </tr>
  <tr>
    <td>Busuu</td>
    <td>Modern design; strong community integration</td>
    <td>Medium: achievements and goals</td>
    <td>High: personalized study plan + AI reviews</td>
    <td>Regular reminders</td>
    <td>Personal vocabulary list; community corrections</td>
    <td>Social learning: natives correct your writing/speaking</td>
  </tr>
  <tr>
    <td>LingQ</td>
    <td>Text-heavy, simple UI; color-coded words</td>
    <td>Very low</td>
    <td>Very high: personalized content, smart suggestions, vocabulary-based adaptation</td>
    <td>Moderate</td>
    <td>One of the most advanced vocab systems (highlighting, stats, word tracking)</td>
    <td>Best for reading & listening immersion; highly customizable</td>
  </tr>
</table>

**Push Notification Frequency and User Behavior**

Push notifications play a central role in sustaining user engagement in mobile learning environments by prompting users to return to the application and maintain consistent study habits. However, notification frequency is a decisive factor that can significantly influence user behavior, perceived app intrusiveness, and long-term retention. The empirical findings of Wohllebe et al. (2021) provide one of the most comprehensive experimental analyses on this topic, making it directly relevant for mobile-based language learning applications​ [40]​. 

In their large-scale experiment involving 17,500 real app users, five different notification frequency groups were observed over a seven-week period. The results demonstrated that higher notification frequency leads to a substantial increase in uninstall rates. Specifically, users receiving two notifications per week exhibited noticeably higher uninstall percentages compared to groups receiving weekly or bi-weekly notifications ​[40]​. This indicates that excessive notifications can be perceived as intrusive, ultimately harming user retention. 

Regarding user interaction patterns, the study reported that direct open rates (opening the app by tapping the notification) decrease significantly as notification frequency increases. Users become less responsive to notifications when they feel overwhelmed by their frequency. Conversely, indirect open rates (opening the app within 12 hours without tapping the notification) did not show a statistically significant decline. This suggests that while users may ignore overly frequent notifications, they do not entirely lose interest in the app content. 

Parallel findings in the broader literature also support this relationship between excessive notifications and reduced user receptiveness. Prior research shows that users typically tolerate up to three notifications per day before negative reactions occur, especially in learning or health-related applications — beyond that threshold, interaction rates begin to drop and perceived annoyance rises ​[40]​. 

Overall, push notifications remain an essential mechanism for activating and re-engaging users; however, the evidence shows that overly frequent, non-personalised notifications can lead to a rapid decline in direct engagement and increase app abandonment. For language learning applications, notification strategies must therefore be: 

* optimally timed 

* moderate in frequency 

* context-aware 

* personalized to user behavior and progress 

Such a balanced approach helps reinforce learning habits while avoiding the user fatigue and churn associated with excessive notification frequency. 

 

**React Native in Mobile App** 

React is an open-source JavaScript library developed by Facebook, focused exclusively on building user interfaces (UIs) and forming the foundation of modern, fast, and scalable web applications​ [41]​. The core strength of React lies in its philosophy of breaking down complex interfaces into small, independent, and reusable "components," a modular architecture that significantly speeds up development and prevents code duplication. Its most critical advantage is the Virtual DOM (Document Object Model); instead of directly manipulating the real browser structure, React efficiently updates only the changed parts of the UI, ensuring superior performance and a highly responsive user experience, which is essential for data-intensive and dynamic projects. Ultimately, adopting React for your project provides robust scalability, easier debugging due to its declarative and one-way data flow, a massive supportive community, and future-proof potential, including cross-platform development via React Native, all of which contribute to reduced technical debt and long-term project success.  

**System Architecture and Technology Stack** 

The project relies on a robust backend and specialized front-end components: 

<table>
  <tr>
    <th>Component Category</th>
    <th>Key Technologies</th>
    <th>Function and Rationale</th>
  </tr>
  <tr>
    <td>Backend Framework</td>
    <td>Spring Boot</td>
    <td>Allows quick, efficient construction of server-side a, creating a Service-Oriented Architecture (SOA)-based REST service API.</td>
  </tr>
  <tr>
    <td>Data Persistence</td>
    <td>PostgreSQL</td>
    <td>Selected for its advanced SQL compliance and superior performance capabilities in high-concurrency environments, demonstrating significantly lower latency than alternatives like MySQL.</td>
  </tr>
  <tr>
    <td>Data Management</td>
    <td>Hibernate + Spring Data JPA</td>
    <td>Acts as an Object-Relational Mapping (ORM) tool, automatically generating SQL queries and eliminating the need to write raw SQL for CRUD operations.</td>
  </tr>
  <tr>
    <td>Development Tools</td>
    <td>Gradle, Lombok, Mockito, Swagger, Postman</td>
    <td>Gradle manages dependencies and automates tasks; Lombok reduces boilerplate code for better readability; Mockito is used for faster, isolated unit testing by simulating dependencies; Swagger standardizes and automates interactive API documentation; and Postman is used for designing, executing, and validating RESTful API requests.</td>
  </tr>
  <tr>
    <td>Deployment</td>
    <td>Docker</td>
    <td>Used for containerization to ensure a consistent runtime environment and simplify deployment, offering sufficient scalability for small to medium-sized projects compared to Kubernetes.</td>
  </tr>
  <tr>
    <td>Content Generation</td>
    <td>Chrome Extension & NLP</td>
    <td>The extension extracts text/subtitles (using tools like yt-dlp and Readability.js). Natural Language Processing (NLP) components, including tokenization, lemmatization, POS tagging, and filtering using SUBTLEX word lists, are then applied to create high-quality, context-aware flashcards.</td>
  </tr>
  <tr>
    <td>Mobile Application</td>
    <td>React Native, Gamification</td>
    <td>React Native is used to build the mobile application. The UI/UX is designed to be simple and engagement-oriented. Gamification elements (streaks, badges, points) are included to enhance motivation and build continuous study habits.</td>
  </tr>
  <tr>
    <td>User Engagement</td>
    <td>Personalization & Notifications</td>
    <td>Systems analyze user data to create individualized recommendations. However, the research stresses that high Push Notification Frequency leads to increased uninstall rates and decreased direct open rates, requiring notifications to be moderate, personalized, and optimally timed.</td>
  </tr>
</table>

## 4. References

​[1] | ​Duolingo, “Main Page,” [Online]. Available: https://tr.duolingo.com/. [Accessed 4 Nov 2025].

​[2] | ​Memrise, “Memrise : Learn a Language,” [Online]. Available: https://www.memrise.com. [Accessed 11 Nov 2025].

​[3] | ​Babbel, “Babbel – Language Learning,” [Online]. Available: https://www.babbel.com. [Accessed 11 Nov 2025].

​[4] | ​Busuu, “Busuu: Learn Languages,” [Online]. Available: https://www.busuu.com. [Accessed 11 Nov 2025].

​[5] | ​Rosetta Stone Ltd., “Rosetta Stone: Language Learning,” [Online]. Available: https://www.rosettastone.com. [Accessed 11 Nov 2025].

​[6] | ​LingQ Inc., “LingQ – Language Learning App,” [Online]. Available: https://www.lingq.com. [Accessed 7 Nov 2025].

​[7] | ​Anki, “What spaced repetition algorithm does Anki use?,” 2023. [Online]. Available: https://faqs.ankiweb.net/what-spaced-repetition-algorithm.html. [Accessed 4 Nov 2025].

​[8] | ​SuperMemo Guru, “Three component model of memory,” [Online]. Available: https://supermemo.guru/wiki/Three-component_model_of_memory. [Accessed 27 Nov 2025].

​[9] | ​Gradle, “Gradle User Manual,” [Online]. Available: https://docs.gradle.org/current/userguide/userguide.html. [Accessed 4 Nov 2025].

​[10] | ​Hibernate, “Introduction to Hibernate ORM,” [Online]. Available: https://docs.hibernate.org/orm/7.1/introduction/html_single/. [Accessed 4 Nov 2025].

​[11] | ​Amazon Web Services, “What Is Boilerplate Code?,” [Online]. Available: https://aws.amazon.com/what-is/boilerplate-code/. [Accessed 27 Nov 2025].

​[12] | ​Baeldung, “Introduction to Project Lombok,” [Online]. Available: https://www.baeldung.com/intro-to-project-lombok. [Accessed 4 Nov 2025].

​[13] | ​GeeksforGeeks, “Software Engineering \| Mock Introduction,” [Online]. Available: https://www.geeksforgeeks.org/software-engineering/software-engineering-mock-introduction/. [Accessed 27 Nov 2025].

​[14] | ​Baeldung, “Mockito Annotations,” [Online]. Available: https://www.baeldung.com/mockito-annotations. [Accessed 4 Nov 2025].

​[15] | ​C. A. H. A. a. M. P.-G. F. J. Palacios-Hidalgo, “Origins, concept and didactic applications – systematic review of literature (2012–2019),” Technology, Knowledge and Learning, vol. 25, no. 4, p. 853–879.

​[16] | ​R. D. a. K. K. K. Guntupally, “Spring Boot based REST API to improve data quality report generation for big scientific data: ARM Data Center example,” in Proc. IEEE Int. Conf. Big Data, Seattle, WA, USA, 2018.

​[17] | ​Wikipedia, “Facade pattern,” [Online]. Available: https://en.wikipedia.org/wiki/Facade_pattern. [Accessed 27 Nov 2025].

​[18] | ​QOS.ch, “Name of Web Page:,” [Online]. Available: https://www.slf4j.org/manual.html. [Accessed 27 Nov 2025].

​[19] | ​Wikipedia, “Coupling (computer programming),” [Online]. Available: https://en.wikipedia.org/wiki/Coupling_(computer_programming). [Accessed 2025 Nov 2025].

​[20] | ​QOS.ch, “Logback Manual,” [Online]. Available: https://logback.qos.ch/manual/index.html. [Accessed 27 Nov 2025].

​[21] | ​M. N. Jeyaraj, S. Sucharitharathna, C. Senarath, Y. Kanagaraj and I. Udayakumara, “Cognitive visual-learning environment for PostgreSQL,” arXiv, 2022.

​[22] | ​S. V. Salunke and A. Ouda, “A performance benchmark for the PostgreSQL and MySQL databases,” Future Internet, vol. 16, no. 10, p. 382, 2024.

​[23] | ​DBeaver Community, “DBeaver: Free Universal Database Tool,” [Online]. Available: https://dbeaver.io. [Accessed 27 Nov 2025].

​[24] | ​A. L. Mhatre, “Microservices architecture using Docker and Kubernetes,” Int. J. for Multidisciplinary Research, vol. 5, no. 5, p. 1–8, 2023.

​[25] | ​A. Lama, “Documenting APIs with Swagger: Enhancing Developer Experience,” International Journal of Science and Technology, vol. 15, no. 2, pp. 165-169, 2025.

​[26] | ​P. P. Kore, M. J. Lohar, M. T. Surve and S. Jadhav, “API testing using Postman tool,” Int. J. Research in Applied Science and Engineering Technology, vol. 10, no. 12, p. 841–843, 2022.

​[27] | ​y.-d. Developers, “yt-dlp: A Feature-Rich Video Downloader (Fork of youtube-dl),” GitHub, 2021. [Online]. Available: https://github.com/yt-dlp/yt-dlp. [Accessed 11 Nov 2025].

​[28] | ​I. Bernat, “netflix-to-srt: Export Netflix subtitles to SRT format,” GitHub Repository, 2019. [Online]. Available: https://github.com/isaacbernat/netflix-to-srt. [Accessed 7 Nov 2025].

​[29] | ​Mozilla, “Readability,” Github, [Online]. Available: https://github.com/mozilla/readability. [Accessed 7 11 2025].

​[30] | ​Graype Systems, “WinkNLP – Developer Friendly NLP in Node.js,” WinkJS Documentation, 2023. [Online]. Available: https://winkjs.org. [Accessed 11 Nov 2025].

​[31] | ​S. K. Small, “compromise.js,” Github, 2015. [Online]. Available: https://github.com/spencermountain/compromise.

​[32] | ​B. N. M. Brysbaert, “SUBTLEXus: Word frequencies based on 51 million words from American English television subtitles,” Behavior Research Methods, vol. 41, no. 3, p. 978–990, 2009.

​[33] | ​I. M. S. V. L. a. A. B. M. Honnibal, “spaCy: Industrial-strength Natural Language Processing in Python,” 2020. [Online]. Available: https://spacy.io. [Accessed 7 Nov 2025].

​[34] | ​Google, “Text-to-Speech API,” Google, [Online]. Available: https://cloud.google.com/text-to-speech. [Accessed 11 Nov 2025].

​[35] | ​X. Z. a. Y. G. D. He, “Mobile-assisted language learning: A review of recent developments,” Journal of Information Technology & Software Engineering, vol. 9, no. 2, p. 1–6, 2019.

​[36] | ​M. W. Y. Reinders, “The effects of gamification on language learning: A study using a mobile language learning app,” Computer Assisted Language Learning, vol. 36, no. 2, p. 195–216, 2023.

​[37] | ​R. Gafni, D. B. Achituv and G. J. Rachmani, “Learning foreign languages using mobile applications,” Journal of Information Technology Education: Research, vol. 16, p. 301–317, 2017.

​[38] | ​R. B. a. J. Nielsen, “User Interface Design for Mobile Applications,” 2019 IEEE International Conference on Engineering, Technology and Innovation (ICE/ITMC), 2019.

​[39] | ​O. Viberg and Å. Grönlund, “Mobile assisted language learning: A literature review,” 11th World Conf. Mobile and Contextual Learning (mLearn 2012), vol. 955, p. 9–16, Oct 2012.

​[40] | ​A. Wohllebe, D.-S. Hübner, U. Radtke and S. Podruzsik, “Mobile Apps in Retail: Effect of Push Notification Frequency on App User Behavior,” Innovative Marketing, vol. 17, no. 2, p. 102–111, 2021.

​[41] | ​B. Eisenman, Learning React Native: Building Native Mobile Apps with JavaScript, Sebastopol, CA, USA: O’Reilly Media, 2016.

[42] ​Open Spaced Repetition, “java-fsrs: Free Spaced Repetition Scheduler implementation in Java,” GitHub, [Online]. Available: https://github.com/open-spaced-repetition/java-fsrs. [Accessed 20 March 2026]. 