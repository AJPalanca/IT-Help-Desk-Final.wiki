# Sprint 1 Planning

## Sprint Information

- Sprint: 1
- Start Date: [START DATE]
- End Date: [END DATE]
- Product Owner: TBD
- Developer and Scrum Facilitator: Adam
- Estimated Work Budget:

## Sprint Goal

Develop a functional IT Help Desk Ticket Management System that allows users to submit and track IT support tickets, update ticket statuses, and access self-service troubleshooting guides.

## Sprint Backlog

| PBI # | PBI Title | Story Points |
|---|---|---|
| 0 | Tech Debt: Set Up ASP.NET Core Project | 1 |
| 1 | KA: Analyze Requirements and Design Help Desk System | 2 |
| 2 | Feature: Create Ticket Model and Database | 3 |
| 3 | Feature: Submit IT Support Tickets | 3 |
| 4 | Feature: View and Track Support Tickets | 2 |
| 5 | Feature: Update Ticket Status | 2 |
| 6 | Feature: Create Self-Service Troubleshooting Knowledge Base | 3 |
| 8 | Tech Debt: Test and Review Application | 3 |
| 9 | KA: Document System and Knowledge Acquired | 2 |
| | Total | 21 |

## Stretch Goal

PBI 7: Feature: Create Help Desk Dashboard (2 story points)

## Planned Work Schedule

### Day 1 - Planning and Requirements

- Refine the Product Backlog.
- Conduct Sprint Planning.
- Create GitHub Issues.
- Analyze system requirements.
- Design the application.
- Initialize the development environment.

### Day 2 - Core Development

- Create the ticket model and database.
- Implement ticket submission.
- Implement ticket viewing and tracking.
- Test completed functionality.

### Day 3 - Remaining Development

- Conduct a mid-Sprint Daily Scrum update.
- Implement ticket status updates.
- Implement self-service troubleshooting guides.
- Complete core application testing.
- Resolve identified defects.

### Day 4 - Review and Documentation

- Review acceptance criteria.
- Conduct Sprint Review.
- Document completed functionality.
- Address remaining issues as needed.

### Day 5 - Retrospective and Presentation Preparation

- Conduct Sprint Retrospective.
- Document knowledge acquired.
- Prepare for the final presentation.
- Verify GitHub repository completeness.

## Development Tools

- Visual Studio Code
- C#
- ASP.NET Core Razor Pages
- SQLite
- Entity Framework Core
- Git and GitHub
- Claude Code
- Matt Pocock AI Coding Skills
- MSTest

## GitHub Development Workflow

1. Select a GitHub Issue.
2. Create a separate branch for the issue.
3. Implement the requirements.
4. Review and test the implementation.
5. Commit changes using the command line.
6. Push the branch to GitHub.
7. Create a pull request linked to the issue.
8. Review and merge the pull request.
9. Close the issue and retain the branch.
10. Update project progress.

## Definition of Done

- [ ] GitHub Issue contains a user story.
- [ ] Task details are documented.
- [ ] Acceptance criteria are documented.
- [ ] Story points and assignee are recorded.
- [ ] A separate branch is created where applicable.
- [ ] All acceptance criteria are satisfied.
- [ ] Appropriate user and unit tests are completed.
- [ ] AI-generated code is reviewed.
- [ ] Meaningful past-tense commits are made using the command line.
- [ ] A pull request is created and linked to the issue.
- [ ] Changes are merged into the main branch.
- [ ] The completed issue is closed.
- [ ] The development branch is retained.
- [ ] Completion is communicated and documented.

## Communication Plan

- Communicate the Sprint schedule through Slack.
- Provide a mid-Sprint Daily Scrum update.
- Communicate questions and blockers to the Product Owner.
- Respond to and acknowledge communications within 24 hours.
- Communicate completed work and Sprint results.

## Risks and Constraints

- Limited development time.
- Individual developer availability.
- Potential errors in AI-generated code.
- Unanticipated technical complexity.
- Requirements requiring Product Owner clarification.

## Scope and Planning Assumptions

The proposed Sprint consists of five days of individual development. The application will operate locally using fictional data.

Production authentication, cloud deployment, and email notifications are outside the proposed scope, pending Product Owner clarification.

The Sprint schedule, scope, and story point estimates are provisional and may be adjusted based on requirements clarification and development progress.

---

## Final Sprint Execution Summary

### Sprint Goal Achievement

The Sprint goal was achieved through the development of a working IT Help Desk Ticket Management System that allows users to submit, track, and manage IT support requests and access self-service troubleshooting guides.

The optional Help Desk Dashboard was also successfully implemented.

### Planned Versus Actual Completion

| Metric | Planned | Actual |
|---|---:|---:|
| Core PBIs | 9 | 9 |
| Stretch PBIs | 0 | 1 |
| Total PBIs | 9 | 10 |
| Story Points | 21 | 23 |
| Remaining Story Points | 0 | 0 |

### Final Sprint Backlog

| PBI | Description | Story Points | Status |
|---|---|---:|---|
| 0 | Project Setup | 1 | Done |
| 1 | Requirements Analysis and Design | 2 | Done |
| 2 | Ticket Model and Database | 3 | Done |
| 3 | Ticket Submission | 3 | Done |
| 4 | Ticket Tracking | 2 | Done |
| 5 | Ticket Status Management | 2 | Done |
| 6 | Troubleshooting Knowledge Base | 3 | Done |
| 7 | Help Desk Dashboard (Stretch) | 2 | Done |
| 8 | Application Testing and Review | 3 | Done |
| 9 | System Documentation and Knowledge Acquired | 2 | Done |

### Sprint Scope Adjustment

The Help Desk Dashboard was originally designated as an optional stretch feature. It was added to the implemented Sprint scope after the core application features were completed.

The additional feature increased the delivered story points from 21 to 23.

### Definition of Done Verification

- All planned application features implemented.
- Optional dashboard feature implemented.
- Acceptance criteria reviewed and tested.
- Application successfully built.
- All 184 automated tests passed.
- Manual application testing completed.
- Regression testing completed.
- Identified defects corrected or documented.
- Database migrations and persistence verified.
- Development branches created and retained.
- Meaningful Git commits completed.
- Pull requests created and merged.
- GitHub issues closed.
- Project board updated.
- Technical and user documentation completed.
- Knowledge Acquired artifacts completed.
- Known limitations documented.

### Quality Assurance Results

| Metric | Result |
|---|---:|
| Automated Tests | 184 |
| Passed | 184 |
| Failed | 0 |
| Skipped | 0 |
| Test Pass Rate | 100% |
| Defects Corrected During Final Regression Testing | 3 |

Detailed testing results and requirements traceability are available in docs/TEST-REPORT.md.

### Sprint Outcome

All development PBIs were completed, including the optional dashboard feature.

The application is ready for demonstration as a local prototype using fictional data.

Product Owner feedback and formal acceptance remain separate from development completion.