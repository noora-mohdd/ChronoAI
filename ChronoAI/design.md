# ChronoAI – System Design

## Overview
ChronoAI is an AI-powered timetable assistant that helps students plan their time better, prioritize important tasks, and understand what to study and where to start.

It turns simple goals like “prepare for exams” into structured timetables, protects high-priority tasks, and explains why certain scheduling decisions are made.

---

## Design Goals
- Generate realistic AI-driven timetables
- Respect priorities and deadlines
- Explain scheduling decisions clearly
- Help users discover learning resources
- Keep the system modular and simple
- Support real-time timetable updates

---

## High-Level Architecture

The system has six main parts:
1. User Interface
2. AI Reasoning Layer
3. Planning & Priority Engine
4. Explainability Layer
5. Learning Support Module
6. Data Layer

---

## 1. User Interface Layer
**Purpose:** Where users interact with the system

- Simple web interface 
- Displays timetables and insights
- Accepts natural language commands
- Allows quick edits

Examples:
- “Move this to tomorrow”
- “Increase priority of ML prep”

---

## 2. AI Reasoning Layer
**Purpose:** Understand user intent

This layer uses a Large Language Model (LLM).

### What it does:
- Understand goals and requests
- Convert natural language into structured tasks
- Extract metadata like urgency and effort
- Generate simple reasoning text

### Output:
- Structured tasks
- Priority hints
- Human-readable explanations

---

## 3. Planning & Priority Engine
**Purpose:** Core timetable logic

This is the main scheduling system.

### a. Priority Scoring
Assigns importance using:
- Deadlines
- User-defined priority
- Estimated effort
- Task type

Each task gets a priority score.

---

### b. Non-Negotiable Task Detection
Detects tasks that cannot move:
- Exams
- Submissions
- Fixed commitments

These are locked in the timetable.

---

### c. Smart Scheduler
Builds a realistic timetable using:
- Available time slots
- Task dependencies
- Priority scores

Optional: energy-aware scheduling.

---

### d. Dynamic Rescheduler
Updates timetables when:
- New tasks are added
- Deadlines change
- Priorities shift

Keeps critical tasks fixed while adjusting flexible ones.

---

## 4. Explainability Layer
**Purpose:** Make decisions transparent

The system explains its choices so users understand the timetable.

Examples:
- “This is scheduled earlier due to an upcoming deadline.”
- “This task cannot be postponed because it is high priority.”
- “Lower-priority items were shifted.”

This improves trust and clarity.

---

## 5. Learning Support Module
**Purpose:** Help users actually learn, not just plan

This module supports the learning process.

### Capabilities:
- Suggest helpful resources (videos, docs, tutorials)
- Provide beginner-friendly starting points
- Recommend study materials for tasks
- Optionally summarize complex content

This ensures StudyFlow supports both planning and learning.

---

## 6. Data Layer
**Purpose:** Store user data and plans

Stores:
- Goals
- Preferences
- Generated timetables
- Priority data
- Suggested resources

Possible implementations:
- Local storage (prototype)
- Firebase or Supabase (scalable)

---

## Workflow

1. User enters a goal or request
2. AI understands the intent
3. Tasks are created with metadata
4. Priority engine scores tasks
5. Scheduler generates a timetable
6. Learning module suggests resources
7. Explainability layer generates reasoning
8. UI shows timetable + explanations
9. Updates happen dynamically

---

## Scalability
The modular design allows future growth:
- Multi-user support
- Shared planning
- Institutional usage

Each module can evolve independently.

---

## Future Improvements
- Google Calendar integration
- LMS integrations
- Personalized productivity insights
- Predictive workload balancing
- Mobile support
