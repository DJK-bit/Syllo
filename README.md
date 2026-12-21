# Syllo

### Intelligent academic planning for clearer paths to graduation

Syllo is an academic planning experience that helps students turn degree requirements, course availability, prerequisites, and personal preferences into an understandable semester-by-semester plan.

> **Project status:** Active development. This repository is a product showcase; the application source code remains private.

## My Role and Contributions

**David Hwang — Project Coordinator & Frontend Developer | Four-person team**

I co-developed Syllo at the AWS-sponsored Lehigh Valley Collegiate Hackathon and continue to coordinate its development.

- Designed and implemented the frontend structure and interactive semester-planning experience, including the weekly calendar and course selection workflows.
- Built the four-year degree-planning visualization, including visual cues for prerequisites and follow-on courses.
- Helped design the natural-language scheduling interface to make AI-assisted planning accessible to students.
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

The AI interprets student preferences; the scheduling engine evaluates course combinations against constraints. Degree-planning and course-insight previews remain prototypes, not official degree audits or validated academic predictions.

## Product preview

### Plan a semester in one workspace

Build a weekly schedule, compare available courses, review predicted difficulty, and apply scheduling preferences without moving between disconnected tools.

![Syllo semester planner](assets/semester-planner.png)

### See the full degree path

Map completed and planned courses across semesters while making prerequisite and follow-on relationships visible.

![Syllo degree planner](assets/degree-planner.png)

### Make informed course decisions

Review predicted instructor quality and course difficulty alongside historical rating trends and prediction confidence.

![Syllo course insights](assets/course-insights.png)

## Core capabilities

- Interactive semester and weekly schedule planning
- Multi-semester degree mapping
- Prerequisite and follow-on course visualization
- Course and instructor insight summaries
- Preference-aware schedule generation
- Saved schedules and advisor-oriented planning workflows

## Product direction

Syllo is being developed as a decision-support tool for students and advisors. The current build is a private demo using simulated and limited catalog data; it is not connected to university registration or single sign-on systems.

## Branding

![Syllo welcome screen](assets/welcome.png)

## Source availability

The source code, data pipeline, and product implementation are intentionally private while the project is under active development. This repository contains approved product visuals, my contributions, and a high-level technical overview.

---

**Syllo** — Less planning. More possibilities.
