# CodeQuest — Technical Architecture

## 1. Architecture Overview

CodeQuest will use a modular architecture designed to support future growth.

The first release will focus on Android, while keeping the project structure prepared for future platforms.

The main components are:

- Android mobile application.
- Backend API.
- PostgreSQL database.
- AI tutor integration.
- Learning content and progression system.

The architecture should prioritize simplicity, security, maintainability, and scalability.

## 2. Technology Stack

### Mobile Application

- Language: Kotlin.
- UI: Jetpack Compose.
- Architecture: MVVM.
- Asynchronous programming: Kotlin Coroutines and Flow.
- Dependency Injection: Hilt, when needed.
- Navigation: Navigation Compose.

The Android application is the first development priority.

### Backend

- Language: Kotlin.
- Framework: Ktor.
- Architecture: REST API.
- Authentication and authorization.
- Business logic and progression rules.
- AI integration.

### Database

- PostgreSQL.

The database will store:
- User accounts.
- Learning paths.
- Modules and lessons.
- Exercise definitions.
- User progress.
- XP and achievements.
- Learning history.
- AI tutor interaction records, when necessary.

### AI Integration

The AI tutor will be integrated through the backend.

The mobile application must never contain private AI API keys.

The backend will be responsible for:
- Receiving learner questions.
- Sending requests to the AI provider.
- Applying learning context and instructions.
- Controlling usage limits.
- Returning responses to the application.

The AI provider and integration details may evolve over time.

## 3. High-Level System Architecture

The expected communication flow is:

1. The learner interacts with the Android application.
2. The application sends requests to the backend API.
3. The backend validates requests and applies business rules.
4. The backend reads or writes information in PostgreSQL.
5. When necessary, the backend communicates with the AI provider.
6. The backend returns the result to the application.

The backend is responsible for protecting sensitive information and enforcing important progression rules.

## 4. Mobile Application Structure

The mobile application should be organized into independent features.

Suggested structure:

- core: shared utilities and common components.
- data: repositories and data sources.
- domain: business rules and use cases.
- feature/auth: authentication.
- feature/home: home screen.
- feature/learning: learning paths and lessons.
- feature/exercises: exercises and challenges.
- feature/progress: XP, levels, and achievements.
- feature/profile: learner profile.
- feature/ai-tutor: AI learning assistant.

Each feature should have clear responsibilities.

The project should avoid unnecessary complexity during the first development stages.

## 5. Backend Structure

The backend should be organized into modules with clear responsibilities.

Suggested areas:

- authentication.
- users.
- curriculum.
- lessons.
- exercises.
- progress.
- gamification.
- achievements.
- AI tutor.

Business rules should remain on the backend whenever they affect important user data, security, or learning progression.

## 6. API Communication

The mobile application and backend will communicate through HTTPS using REST endpoints.

The API should:
- Use consistent endpoint naming.
- Validate incoming data.
- Return predictable response formats.
- Handle errors clearly.
- Support authentication.
- Version the API when necessary.

Example endpoint groups:

- /auth
- /users
- /learning-paths
- /lessons
- /exercises
- /progress
- /achievements
- /ai-tutor

These are initial conventions and may change during implementation.

## 7. Database Design Principles

The database should support relationships between:

- Users.
- Learning paths.
- Modules.
- Lessons.
- Exercises.
- User lesson progress.
- Exercise attempts.
- XP transactions.
- Achievements.
- AI tutor usage.

Important rules:

- User progress must be associated with the correct account.
- XP changes should be traceable.
- Important progression records must be validated.
- Sensitive information must be protected.
- Database migrations should be version-controlled.

The detailed database schema will be designed when the relevant features are implemented.

## 8. Learning and Gamification Rules

The backend should validate important learning milestones.

Examples:
- Completing a lesson.
- Passing a module assessment.
- Unlocking a learning stage.
- Earning achievements.
- Advancing Byte's evolution.

XP rewards should be controlled by defined rules to prevent abuse.

XP alone must not be sufficient to demonstrate mastery.

## 9. AI Security and Privacy

Security is a fundamental requirement.

The system must:
- Keep API keys on the backend.
- Never expose private credentials in the mobile application.
- Validate and limit AI requests.
- Protect user information.
- Apply authentication and authorization.
- Avoid storing unnecessary personal data.
- Monitor AI usage and costs.
- Prevent users from accessing other users' private information.

AI responses should be treated as assistance, not as an unquestionable source of truth.

## 10. Testing Strategy

Testing should be introduced progressively.

### Mobile
- Unit tests.
- ViewModel tests.
- UI tests.
- Navigation tests.

### Backend
- Unit tests.
- API integration tests.
- Authentication tests.
- Business rule tests.

### Learning System
- Exercise validation tests.
- XP calculation tests.
- Progression rule tests.

## 11. Development Strategy

Development should happen in small, testable stages.

### Phase 1 — Project Foundation
- Initialize the repository.
- Configure the Android project.
- Create the initial application structure.
- Establish visual foundations.

### Phase 2 — First Android Experience
- Onboarding.
- Home screen.
- Learning path screen.
- Lesson interface.
- Basic navigation.

### Phase 3 — Learning Engine
- Lesson content.
- Exercises.
- Answer validation.
- Progress tracking.

### Phase 4 — Gamification
- XP.
- Levels.
- Daily missions.
- Achievements.
- Byte evolution.

### Phase 5 — Backend
- Ktor API.
- PostgreSQL.
- Authentication.
- User progress synchronization.

### Phase 6 — AI Tutor
- Backend AI integration.
- Context-aware explanations.
- Progressive hints.
- Usage controls.

### Phase 7 — Expansion
- Additional learning paths.
- More advanced challenges.
- iOS and other platforms.

These phases are a roadmap, not a requirement to build everything before testing the application.

## 12. Future Platform Strategy

Android is the initial platform.

The architecture should avoid unnecessary dependencies on Android-specific business logic.

Kotlin Multiplatform may be evaluated in the future to share selected code with iOS.

The project should not adopt multiplatform complexity before there is a clear need.

## 13. Architecture Principles

- Keep the architecture understandable.
- Build incrementally.
- Separate responsibilities.
- Prefer reusable components.
- Protect user data.
- Test important business rules.
- Avoid premature optimization.
- Document important technical decisions.
- Prioritize learning and product quality.
