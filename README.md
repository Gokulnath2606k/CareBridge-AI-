# CareBridge AI

**Community assistance and volunteer management in OutSystems**

CareBridge AI helps families request support and gives volunteers, NGOs, and coordinators a shared way to follow each case. Coordinators can review urgent requests, compare available volunteers, approve assignments, and track completed work.

> **Prototype status** — AI recommendations are simulated. A coordinator reviews and approves every assignment. The dashboard figures below are illustrative.

![CareBridge AI interface mockups showing a support search, grocery request, case review, volunteer matching, and impact dashboard](./CareBridge-AI-LinkedIn.jpg)

## Why CareBridge AI?
    
When requests arrive through separate messages, coordinators can lose track of who needs help, who is available, and which cases still need attention. CareBridge AI organizes those decisions around a single assistance request, from submission through completion.

live link :https://personal-eqyzmy4u.outsystemscloud.com/carebridge/Login?_ts=639340075953295467

## Who uses it?

| Role | Main activities |
| --- | --- |
| Beneficiary | Request assistance and follow the status of a request. |
| Volunteer | Share skills and availability to help coordinators plan assignments. |
| NGO or foundation | Review community needs and coordinate support with volunteers. |
| Coordinator | Prioritize requests, review cases, approve assignments, and monitor outcomes. |

## Features

- **Role-based access** — Separate experiences for people requesting help, volunteers, and organizations.
- **Assistance requests** — Organize needs such as food, shelter, education, and medical support by category and status.
- **Operations dashboard** — Review pending, active, and completed cases and identify requests that need attention.
- **Case management** — Keep progress updates and communication with the relevant case.
- **Volunteer matching** — Compare skills and availability alongside simulated recommendations before approving an assignment.
- **Impact analytics** — Explore request trends, categories, regional distribution, and completed versus pending work.

## How a request moves through the system

```mermaid
flowchart TD
    A[Beneficiary submits a request] --> B[Coordinator reviews the need and priority]
    B --> C[Review available volunteers and simulated suggestions]
    C --> D{Coordinator approves a match?}
    D -->|No| C
    D -->|Yes| E[Assign volunteer]
    E --> F[Track case updates]
    F --> G[Record completion]
    G --> H[Review impact dashboard]
```

### Example case

A family in Chennai requests a grocery kit for four people. A coordinator reviews the request and checks which volunteers are available for food delivery. The coordinator can approve a suggested volunteer or review other options. Once delivery is confirmed, the coordinator marks the case complete and checks the updated dashboard.

## Technology

| Component | Implementation |
| --- | --- |
| Application platform | OutSystems |
| Development environment | OutSystems Service Studio |
| Module file | `carebridge.oml` |
| Decision support | Simulated recommendations with human approval |
| Reporting | Operations and impact dashboards |

## Getting started

You need a compatible version of OutSystems Service Studio, an OutSystems development environment where you can publish modules, and a copy of `carebridge.oml`. The README and preview image alone cannot run the application.

1. Connect Service Studio to your development environment.
2. Open `carebridge.oml` in Service Studio.
3. Review the module in **Manage Dependencies**. Install or refresh any missing references identified by Service Studio.
4. Resolve any remaining validation errors, then use **1-Click Publish**.
5. Open the published application in a browser. Create test accounts and configure the roles required for the screens you want to explore.
6. Use fictional requests and volunteer profiles to walk through the example case.

The exact platform version, required dependencies, and initial role configuration have not been verified in a clean environment.

## Demo checklist

Use these checks to evaluate the prototype after publishing.

- [ ] Submit a food assistance request as a beneficiary.
- [ ] Locate the request in the coordinator queue and review its priority.
- [ ] Compare volunteer availability and skills.
- [ ] Confirm that a suggestion alone does not create an approved assignment.
- [ ] Approve an assignment and record a case update.
- [ ] Complete the case and compare the pending and completed counts.
- [ ] Check that each test account can access only its intended records and actions.

## Limitations and future work

The prototype demonstrates a human-reviewed matching workflow. It does not establish the accuracy of a live AI model or measure real-world impact.

Planned improvements to explore include the following.

- Evaluate a live recommendation service against coordinator-reviewed examples.
- Explain why each volunteer is suggested and let coordinators record why they chose another match.
- Notify beneficiaries and volunteers when a case changes status.
- Add reminders for requests that remain unassigned.

## Privacy and responsible use

Use synthetic data in public demos, screenshots, and sample files. Before deploying with real beneficiary information, verify record-level access, review data retention, and remove credentials and personal data from any files shared publicly.

## Contributing

Open an issue to describe a bug or propose an improvement. For a bug report, include the affected role, steps to reproduce, expected behavior, and actual behavior. Remove personal information from screenshots.
