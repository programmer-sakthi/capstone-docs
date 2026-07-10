# Module Description

The **Mental Health Companion System** is divided into several functional modules, each responsible for a specific aspect of the application. This modular design improves maintainability, scalability, and ease of development.

---

## 1. Authentication Module

### Description

The Authentication Module is responsible for verifying user identities and controlling access to the application based on user roles.

### Responsibilities

- User registration
- Secure login/logout
- JWT-based authentication
- Password management
- Role-based authorization (Student, Counsellor, Institution Admin)

### Inputs

- Email / Username
- Password

### Outputs

- JWT Access Token
- Authenticated User Session

---

## 2. AI Mental Health Companion Module

### Description

This module provides a 24/7 AI-powered mental health companion that interacts with users through natural conversations, offers emotional support, and provides personalized guidance.

### Responsibilities

- AI chat interface
- Conversation history
- Context and memory management
- Retrieval-Augmented Generation (RAG)
- Prompt engineering
- Regional language support
- Safe response generation

### Inputs

- User messages
- Conversation history

### Outputs

- AI-generated responses
- Conversation logs

---

## 3. Mood Tracking Module

### Description

The Mood Tracking Module enables users to record their daily emotional state and monitor emotional trends over time.

### Responsibilities

- Daily mood check-ins
- Emotion tracking
- Journal entries
- Mood history
- Weekly and monthly mood analytics

### Inputs

- Mood selection
- Notes
- Stress level

### Outputs

- Mood records
- Mood trend reports

---

## 4. Anonymous Self-Assessment Module

### Description

This module allows users to anonymously complete standardized mental health screening questionnaires to assess their emotional well-being.

### Responsibilities

- PHQ-9 assessment
- GAD-7 assessment
- Stress screening
- Automatic score calculation
- Risk categorization

### Inputs

- Questionnaire responses

### Outputs

- Assessment score
- Risk level
- Recommendations

---

## 5. Counsellor Booking Module

### Description

This module enables students to schedule appointments with institution counsellors based on available time slots.

### Responsibilities

- View counsellor profiles
- View available slots
- Book appointments
- Cancel or reschedule appointments
- Appointment history

### Inputs

- Selected counsellor
- Preferred date and time

### Outputs

- Appointment confirmation
- Booking history

---

## 6. Anonymous Peer Support Community Module

### Description

This module provides a secure anonymous platform where students can share experiences, seek support, and participate in community discussions.

### Responsibilities

- Anonymous posting
- Community discussions
- Commenting
- Content moderation
- Abuse reporting

### Inputs

- Posts
- Comments

### Outputs

- Community discussions
- Moderation reports

---

## 7. Crisis Detection Module

### Description

The Crisis Detection Module continuously analyzes user interactions to identify individuals who may require immediate psychological intervention.

### Responsibilities

- Analyze AI conversations
- Analyze mood records
- Analyze assessment scores
- Detect suicidal or self-harm indicators
- Generate emergency alerts
- Notify counsellors when required

### Inputs

- Chat messages
- Mood entries
- Assessment results

### Outputs

- Risk score
- Emergency alerts
- Crisis reports

---

## 8. Mental Health Analytics Module

### Description

This module provides institution administrators with anonymized analytics and insights into the mental well-being of students.

### Responsibilities

- Department-wise stress analysis
- Mood trend visualization
- Assessment statistics
- Counsellor utilization reports
- High-risk student statistics (anonymized where appropriate)

### Inputs

- Mood data
- Assessment data
- Appointment data

### Outputs

- Interactive dashboards
- Institutional reports
- Statistical summaries

---

## 9. Notification Module

### Description

The Notification Module manages all system notifications and reminders.

### Responsibilities

- Appointment reminders
- Crisis alerts
- Assessment reminders
- Email notifications
- Push notifications
- SMS alerts (optional)

### Inputs

- System events
- Alert triggers

### Outputs

- Notifications
- Reminder messages

---

## 10. Administration Module

### Description

The Administration Module allows institution administrators to manage users, counsellors, departments, and system settings.

### Responsibilities

- User management
- Counsellor management
- Department management
- Institution configuration
- Report generation
- System monitoring

### Inputs

- Administrative actions

### Outputs

- Updated system records
- Administrative reports

---

# Module Interaction Overview

| Module             | Interacts With                                             |
| ------------------ | ---------------------------------------------------------- |
| Authentication     | All Modules                                                |
| AI Companion       | Mood Tracking, Crisis Detection, Notification              |
| Mood Tracking      | Analytics, Crisis Detection                                |
| Self Assessment    | Crisis Detection, Analytics                                |
| Counsellor Booking | Notification, Administration                               |
| Peer Support       | Administration                                             |
| Crisis Detection   | AI Companion, Mood Tracking, Self Assessment, Notification |
| Analytics          | Mood Tracking, Assessment, Booking                         |
| Notification       | Booking, Crisis Detection                                  |
| Administration     | All Modules                                                |

---

# Overall Workflow

1. User authenticates into the system.
2. The user can interact with the AI companion, perform self-assessments, record moods, join peer communities, or book counselling sessions.
3. The Crisis Detection Module continuously evaluates chats, assessments, and mood records.
4. If high-risk behavior is detected, emergency notifications are sent to the appropriate counsellor.
5. Anonymous institutional data is aggregated to generate analytics dashboards for administrators.
