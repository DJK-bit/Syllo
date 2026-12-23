# Syllo

### Course registration through natural language

Syllo is an AI-powered course registration and academic planning experience designed to simplify how students schedule university courses.

Instead of manually navigating complex registration interfaces, students can describe their academic goals and scheduling preferences in natural language. Syllo combines the Anthropic Claude API, structured course data, and a constraint-based scheduling engine to translate student requests into personalized semester schedules.

> **Project status:** Active development. The current private prototype supports AI-assisted schedule planning. Direct university registration integration is a future objective. This repository is a product showcase; the application source code remains private.

## Natural-language scheduling

Students can express their preferences using everyday language, for example:

- "Find courses related to databases."
- "Avoid classes between 11 AM and noon."
- "Build a schedule that keeps Fridays free."

The goal is to make natural language the primary interface for course registration, while giving students control over their final schedule.

## My Role and Contributions

**David Hwang — Project Coordinator & Frontend Developer | Four-person team**

I co-developed Syllo at the AWS-sponsored Lehigh Valley Collegiate Hackathon and continue to coordinate its development.

- Designed and implemented the frontend structure and interactive semester-planning experience, including the weekly calendar and course selection workflows.
- Helped design the natural-language scheduling interface to make AI-assisted registration planning accessible to students.
- Built the four-year degree-planning visualization, including visual cues for prerequisites and follow-on courses.
- Coordinated team communication, presented the hackathon demo, and collaborated across frontend, backend, data, and AI development.
- Conducted interviews with 10 Lehigh students, secured faculty oversight, and engaged Library and Technology Services (LTS) to explore university system integration.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Backend | Java 21, Spring Boot, REST APIs |
| Database | PostgreSQL |
| AI | Anthropic Claude API for natural-language preference extraction |
| Scheduling | Deterministic Java constraint-based scheduling engine |
| Deployment | Local/private development; Lehigh LTS virtual machine approved for future deployment |

The architecture separates natural-language interpretation from scheduling logic: Claude extracts student preferences, and the deterministic scheduling engine evaluates course combinations against constraints using structured course data.

## Product Preview

### Generate and refine your semester schedule

Apply natural-language scheduling preferences, compare available courses, and review or adjust the resulting weekly schedule in one workspace.

![Syllo semester planner](assets/semester-planner.png)

### Plan registration around your degree path

Map completed and planned courses across semesters while visualizing prerequisites and follow-on relationships to inform registration decisions.

![Syllo degree planner](assets/degree-planner.png)

### Make informed course selections

Explore prototype course and instructor insights, including predicted difficulty, historical rating trends, and prediction confidence.

![Syllo course insights](assets/course-insights.png)

## Core Capabilities

- Natural-language preference extraction
- Constraint-based schedule generation
- Interactive weekly scheduling and course selection
- Multi-semester degree mapping
- Prerequisite and follow-on course visualization
- Course and instructor insight summaries
- Saved schedules and advisor-oriented planning workflows

## Product Direction

Our long-term vision is to integrate natural-language interaction into the university course registration process, allowing students to move from describing their preferences to reviewing a personalized schedule and, ultimately, registering through supported university systems.

To guide this development, our team has conducted interviews with 10 Lehigh students to better understand their registration challenges, secured faculty oversight from Professor Houria Oudghiri, and engaged other software engineering teams to explore collaboration. We are also working with Lehigh's Library and Technology Services (LTS) to explore potential university system integration.

Syllo is currently a private demo using simulated and limited catalog data. It is not yet connected to university registration or single sign-on systems. Degree-planning and course-insight features remain prototypes, not official degree audits or validated academic predictions.

## Branding

![Syllo welcome screen](assets/welcome.png)

## Source Availability

The source code, data pipeline, and product implementation are intentionally private while the project is under active development. This repository contains approved product visuals, my contributions, and a high-level technical overview.

---

**Syllo** — Less planning. More possibilities.
