# EveDesk - System Design Document

## 1. System Architecture

EveDesk follows a modular client-server architecture:

Frontend (Android + Web)
        |
        |
    API Layer
        |
Backend Services
        |
Database

---

## 2. Architecture Layers

### 2.1 Presentation Layer
- Built using Jetpack Compose
- Responsive UI for mobile and web
- Role-based dashboards

### 2.2 Application Layer
- Business logic handling
- Event validation
- Team management logic
- Recommendation engine integration

### 2.3 Backend Layer
- Authentication service
- Event management service
- Registration service
- Notification service
- Analytics service

### 2.4 Database Layer
Stores:
- Users
- Events
- Registrations
- Teams
- Chat messages
- Analytics data

---

## 3. Database Design (Conceptual)

### Users Table
- user_id
- name
- email
- role
- college
- interests

### Events Table
- event_id
- organizer_id
- title
- description
- category
- date
- time
- venue
- max_participants

### Registrations Table
- registration_id
- user_id
- event_id
- team_id (optional)

### Teams Table
- team_id
- event_id
- leader_id
- members

### Messages Table
- message_id
- event_id
- sender_id
- content
- timestamp

---

## 4. API Design (High-Level)

Authentication APIs:
- POST /register
- POST /login

Event APIs:
- POST /createEvent
- GET /events
- POST /registerEvent

Team APIs:
- POST /createTeam
- POST /joinTeam

Analytics APIs:
- GET /eventStats

---

## 5. AI Recommendation Flow

1. Collect user interests
2. Analyze past registrations
3. Match events with preferences
4. Display recommended events

---

## 6. Security Design

- Secure login system
- Role-based access control
- Data validation
- Encrypted communication

---

## 7. Scalability Considerations

- Modular backend services
- Cloud-ready deployment
- Scalable database structure
- Load-balanced API handling

---

## 8. Future Enhancements

- Microservices architecture
- Event live streaming integration
- AI-based engagement scoring
- Advanced organizer insights dashboard
