# GitHubers Wiki – Home

Welcome to the GitHub wiki for the **Squad Events** project (SOEN341 F25). This home page introduces the structure of the wiki so contributors and stakeholders can quickly locate specs, guides, and operational runbooks.

---

## 📘 What You'll Find

| Section | Description | Primary Files |
| --- | --- | --- |
| Project Overview | Vision, roadmap, stakeholder context | `README`, `SprintPlan` |
| Role Guides | Student, Organizer, Admin experiences | `student_user_guide.md`, `organizer_user_guide.md`, `admin_user_guide.md` |
| Architecture | System diagrams, API endpoints, data contracts | `SystemArchitecture.md`, `api_endpoints.md` |
| Operations | Deployment, ticket lifecycle, coding standards | `deployment_guide.md`, `ticket_lifecycle.md`, `styANDCONV.md` |
| Logs & Minutes | Sprint logs, meeting minutes, retro notes | `Sprint4/Logs`, `Minutes/` |

---

## 🧭 Navigation Map

```mermaid
flowchart TD
  Home --> Guides[Role Guides]
  Home --> Architecture
  Home --> Operations
  Home --> Sprints
  Guides --> StudentGuide
  Guides --> OrganizerGuide
  Guides --> AdminGuide
  Architecture --> SystemOverview
  Architecture --> APIEndpoints
  Operations --> Deployment
  Operations --> TicketLifecycle
  Operations --> StyleGuide
  Sprints --> SprintPlans
```

---

## ✅ Getting Started Checklist

- [ ] Read the [User Manual](user_manual.md) for a high-level walkthrough.
- [ ] Confirm coding conventions in [styANDCONV.md](../../styANDCONV.md).
- [ ] Review the latest [Sprint 4 Plan](../SprintPlan.md) to understand current scope.
- [ ] If deploying or demoing, follow the [Deployment Guide](deployment_guide.md).

---

## 📬 Questions?

- Use the GitHub Discussions board for async clarifications.
- Tag `@ScrumMaster` (Ranjit) in wiki issues for approvals or structural changes.
- Log documentation gaps under the Documentation label to ensure they hit the next sprint backlog.

