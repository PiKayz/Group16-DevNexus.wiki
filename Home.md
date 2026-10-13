# Team Roles and Task Allocation

This page records the planned division of work for the Group16-DevNexus population reporting project. It covers all 32 assessment requirements plus one database connection task. Ownership is a proposed working allocation for team planning, not evidence that a task has been completed or a contribution percentage has been agreed.

## Group members and primary responsibilities

| Member | GitHub account | Team role | Planned development ownership | Tasks |
| --- | --- | --- | --- | ---: |
| Han Htal Sein | [PiKayz](https://github.com/PiKayz) | Scrum Master / Developer | Population breakdowns (requirements 23–25), World database connection (DB01), repository control and merge coordination | 4 |
| Htet Aung Lin | [40870386-HtetAungLin](https://github.com/40870386-HtetAungLin) | Developer | All-city reports (requirements 7–11) | 5 |
| Hein Phyo | [Fineshit-fys](https://github.com/Fineshit-fys) | Developer | Capital city reports (requirements 17–22) | 6 |
| Htet Aung Shine | [htetaungshine572005-pixel](https://github.com/htetaungshine572005-pixel) | Developer | Country reports (requirements 1–6) | 6 |
| Khaine Zaw Hein | [KhaineZawHein](https://github.com/KhaineZawHein) | Product Owner / Developer | Population totals (requirements 26–31), Product Backlog prioritisation and acceptance-criteria review | 6 |
| Win Aung | [wina23490-spec](https://github.com/wina23490-spec) | Developer | Top N city reports (requirements 12–16) and language speaker report (requirement 32) | 6 |
| **Total** | | | **32 report requirements + 1 database task** | **33** |

Htet Aung Lin's collaborator account is `40870386-HtetAungLin`; HtetAungLin is the display name shown in the supplied collaborator list. Win Aung (`wina23490-spec`) has repository write access and can work on his assigned feature branches.

City reports are split between two members to balance implementation work. Task counts do not represent contribution percentages or equal effort. The team should review this allocation together at sprint planning and update it when responsibilities change.

## Responsibility details

- **Han Htal Sein:** Implement continent, region and country population breakdowns with city/non-city totals and percentages (requirements 23–25); implement and verify the JDBC/World database connection; control the repository and final PR merges; coordinate Scrum activities, remove blockers, and support Docker Compose and CI troubleshooting.
- **Htet Aung Lin:** Implement all-city reports for world, continent, region, country and district, with descending population order and the required output columns.
- **Hein Phyo:** Implement all-capital and Top N capital reports for world, continent and region using the country.Capital to city.ID relationship.
- **Htet Aung Shine:** Implement all-country and Top N country reports for world, continent and region (requirements 1–6), with all required columns and descending population order.
- **Khaine Zaw Hein:** Implement population totals for world, continent, region, country, district and city (requirements 26–31); validate aggregation and ambiguous place names; prioritise the Product Backlog and review acceptance criteria as Product Owner; coordinate acceptance review and support peer review.
- **Win Aung:** Implement Top N city reports for all five scopes and the combined Chinese, English, Hindi, Spanish and Arabic speaker report, including estimated speakers and world percentages.

Every developer owns the relevant tests, code comments, output evidence and pull request for their tasks. Documentation and peer review are shared responsibilities; each pull request should be reviewed by another team member.

## Requirement, issue and branch mapping

The 32 report requirements are allocated across report categories. Htet Aung Lin and Win Aung use separate city-report branches. Multiple report issues may share a branch. Update each working branch with the latest develop before starting new work. Branch existence and task ownership do not mean that all reports are complete.

| Feature branch | Requirements |
| --- | --- |
| `feature/country-reports` | 1–6 |
| `feature/city-reports-htet-aung-lin` | 7–11 |
| `feature/city-reports-win-aung` | 12–16 |
| `feature/capital-reports` | 17–22 |
| `feature/population-breakdowns` | 23–25 |
| `feature/population-totals` | 26–31 |
| `feature/language-reports` | 32 |

Htet Aung Lin and Win Aung work on their separate branches and coordinate changes to CityReports.java and Main.java during integration. The original feature/city-reports branch remains a legacy category branch. Link each pull request to the relevant report issues.

| Requirement | Report task | Issue | Planned owner | Branch |
| --- | --- | --- | --- | --- |
| 1 | country reports — all world | [#39](https://github.com/PiKayz/Group16-DevNexus/issues/39) | Htet Aung Shine | `feature/country-reports` |
| 2 | country reports — all continent | [#40](https://github.com/PiKayz/Group16-DevNexus/issues/40) | Htet Aung Shine | `feature/country-reports` |
| 3 | country reports — all region | [#41](https://github.com/PiKayz/Group16-DevNexus/issues/41) | Htet Aung Shine | `feature/country-reports` |
| 4 | country reports — top n world | [#42](https://github.com/PiKayz/Group16-DevNexus/issues/42) | Htet Aung Shine | `feature/country-reports` |
| 5 | country reports — top n continent | [#43](https://github.com/PiKayz/Group16-DevNexus/issues/43) | Htet Aung Shine | `feature/country-reports` |
| 6 | country reports — top n region | [#44](https://github.com/PiKayz/Group16-DevNexus/issues/44) | Htet Aung Shine | `feature/country-reports` |
| 7 | city reports — all world | [#45](https://github.com/PiKayz/Group16-DevNexus/issues/45) | Htet Aung Lin | `feature/city-reports-htet-aung-lin` |
| 8 | city reports — all continent | [#46](https://github.com/PiKayz/Group16-DevNexus/issues/46) | Htet Aung Lin | `feature/city-reports-htet-aung-lin` |
| 9 | city reports — all region | [#48](https://github.com/PiKayz/Group16-DevNexus/issues/48) | Htet Aung Lin | `feature/city-reports-htet-aung-lin` |
| 10 | city reports — all country | [#47](https://github.com/PiKayz/Group16-DevNexus/issues/47) | Htet Aung Lin | `feature/city-reports-htet-aung-lin` |
| 11 | city reports — all district | [#49](https://github.com/PiKayz/Group16-DevNexus/issues/49) | Htet Aung Lin | `feature/city-reports-htet-aung-lin` |
| 12 | city reports — top n world | [#50](https://github.com/PiKayz/Group16-DevNexus/issues/50) | Win Aung | `feature/city-reports-win-aung` |
| 13 | city reports — top n continent | [#51](https://github.com/PiKayz/Group16-DevNexus/issues/51) | Win Aung | `feature/city-reports-win-aung` |
| 14 | city reports — top n region | [#52](https://github.com/PiKayz/Group16-DevNexus/issues/52) | Win Aung | `feature/city-reports-win-aung` |
| 15 | city reports — top n country | [#53](https://github.com/PiKayz/Group16-DevNexus/issues/53) | Win Aung | `feature/city-reports-win-aung` |
| 16 | city reports — top n district | [#54](https://github.com/PiKayz/Group16-DevNexus/issues/54) | Win Aung | `feature/city-reports-win-aung` |
| 17 | capital reports — all world | [#55](https://github.com/PiKayz/Group16-DevNexus/issues/55) | Hein Phyo | `feature/capital-reports` |
| 18 | capital reports — all continent | [#56](https://github.com/PiKayz/Group16-DevNexus/issues/56) | Hein Phyo | `feature/capital-reports` |
| 19 | capital reports — all region | [#57](https://github.com/PiKayz/Group16-DevNexus/issues/57) | Hein Phyo | `feature/capital-reports` |
| 20 | capital reports — top n world | [#58](https://github.com/PiKayz/Group16-DevNexus/issues/58) | Hein Phyo | `feature/capital-reports` |
| 21 | capital reports — top n continent | [#59](https://github.com/PiKayz/Group16-DevNexus/issues/59) | Hein Phyo | `feature/capital-reports` |
| 22 | capital reports — top n region | [#60](https://github.com/PiKayz/Group16-DevNexus/issues/60) | Hein Phyo | `feature/capital-reports` |
| 23 | population breakdowns — continent | [#61](https://github.com/PiKayz/Group16-DevNexus/issues/61) | Han Htal Sein | `feature/population-breakdowns` |
| 24 | population breakdowns — region | [#62](https://github.com/PiKayz/Group16-DevNexus/issues/62) | Han Htal Sein | `feature/population-breakdowns` |
| 25 | population breakdowns — country | [#63](https://github.com/PiKayz/Group16-DevNexus/issues/63) | Han Htal Sein | `feature/population-breakdowns` |
| 26 | population totals — world | [#64](https://github.com/PiKayz/Group16-DevNexus/issues/64) | Khaine Zaw Hein | `feature/population-totals` |
| 27 | population totals — continent | [#65](https://github.com/PiKayz/Group16-DevNexus/issues/65) | Khaine Zaw Hein | `feature/population-totals` |
| 28 | population totals — region | [#66](https://github.com/PiKayz/Group16-DevNexus/issues/66) | Khaine Zaw Hein | `feature/population-totals` |
| 29 | population totals — country | [#67](https://github.com/PiKayz/Group16-DevNexus/issues/67) | Khaine Zaw Hein | `feature/population-totals` |
| 30 | population totals — district | [#68](https://github.com/PiKayz/Group16-DevNexus/issues/68) | Khaine Zaw Hein | `feature/population-totals` |
| 31 | population totals — city | [#69](https://github.com/PiKayz/Group16-DevNexus/issues/69) | Khaine Zaw Hein | `feature/population-totals` |
| 32 | language reports — speaker populations | [#70](https://github.com/PiKayz/Group16-DevNexus/issues/70) | Win Aung | `feature/language-reports` |

**Requirement 32** is one combined language report covering Chinese, English, Hindi, Spanish and Arabic, sorted by estimated speakers from largest to smallest with the percentage of world population.

## Database connection task

| Task | Issue | Planned owner | Purpose |
| --- | --- | --- | --- |
| DB01 — Connect application to the World database | [#71](https://github.com/PiKayz/Group16-DevNexus/issues/71) | Han Htal Sein | Provide reliable JDBC access to MySQL World data for all 32 reports. |

DB01 is a technical enabler, not an additional assessment report requirement. Verify database initialisation, configurable connection settings, bounded readiness retries, successful queries, failure exit codes and resource cleanup. All report tasks depend on a working database connection.

## Branch permissions and pull request policy

Han Htal Sein (`PiKayz`) is the repository controller and final merge operator. Khaine Zaw Hein remains Product Owner and reviews backlog priorities and acceptance criteria.

| Feature branch | Assigned developers | Currently permitted to update |
| --- | --- | --- |
| `feature/country-reports` | Htet Aung Shine | htetaungshine572005-pixel and PiKayz |
| `feature/city-reports-htet-aung-lin` | Htet Aung Lin | 40870386-HtetAungLin and PiKayz |
| `feature/city-reports-win-aung` | Win Aung | wina23490-spec and PiKayz |
| `feature/capital-reports` | Hein Phyo | Fineshit-fys and PiKayz |
| `feature/population-breakdowns` | Han Htal Sein | PiKayz |
| `feature/population-totals` | Khaine Zaw Hein | KhaineZawHein and PiKayz |
| `feature/language-reports` | Win Aung | wina23490-spec and PiKayz |

**Win Aung access confirmed:** `wina23490-spec` has repository write access and is permitted to update `feature/city-reports-win-aung` and `feature/language-reports`. Requirements 12–16 (issues #50–54) and requirement 32 (issue #70) are assigned to that account. Han retains repository control and final PR merge permission.

### Rules enforced by GitHub

- Branch ownership restrictions allow assigned developers and Han to update their working branches, including the separate city-report branches.
- A separate rule blocks deletion and force pushes on feature branches, including for their owners.
- `main`, `develop` and `release` require a Pull Request and at least one approving review. New reviewable commits dismiss stale approvals, and review conversations must be resolved.
- A separate merge-control rule restricts updates of those three integration branches to PiKayz, with bypass allowed for Pull Requests only. Han must use the PR merge flow; direct command-line pushes are blocked.
- The mandatory PR/review rule has no bypass actors. Han's permission in the merge-control rule does not bypass the separate review rule. Force pushes and deletion of the integration branches are blocked.

### Before requesting a merge

1. Work on the assigned feature branch and coordinate changes to shared Java files before integration.
2. Update from the latest develop, run the relevant tests and Docker Compose, and push the feature branch.
3. Open a Pull Request with base `develop` and compare set to the feature branch. For release changes, Han coordinates the PRs between develop, release and main.
4. Include the report requirements, linked issues, changes made, test results and output evidence in the PR description. Request review from `PiKayz` for another member's PR.
5. Wait for Han's review and resolve requested changes. Khaine Zaw Hein checks acceptance criteria where needed. Do not merge your own PR into the integration branches.
6. Han checks the diff, tests, CI results and approval, then performs the merge in GitHub. When Han authors the PR, another collaborator must provide the approving review, because an author cannot approve their own PR.
7. Record the merged PR and evidence in the relevant issues and update the Project status to Done when acceptance criteria are met.

CI success is a team merge checklist requirement; a required status-check rule has not been configured. GitHub enforces one approving review, while the team workflow assigns Han as reviewer and final merge controller.

## Product Backlog and Kanban workflow

Use the [GitHub Project](https://github.com/users/PiKayz/projects/1) for the Product Backlog and Kanban Board.

1. **Backlog:** The task is identified and awaits prioritisation.
2. **Todo:** The team agrees its owner, sprint, acceptance criteria and planned dates.
3. **In Progress:** Implementation or testing is actively underway.
4. **Done:** Acceptance criteria are met, relevant tests and CI pass, another member reviews the pull request, the work is merged into develop and output evidence is recorded.

Record the actual start and end dates on the Project. Sprint assignments and dates are to be agreed by the team, rather than inferred from this allocation. Keep Wiki ownership, issue Assignees and Project status consistent when the team confirms or changes ownership.

This page contains a work plan only. Completed features and individual contribution percentages must be supported by commits, reviewed pull requests, tests and assessment evidence.

## Code of Conduct

This team policy applies to meetings, group communication, issues, code reviews and repository work. It is separate from University assessment regulations.

### Team rules

- Communicate respectfully. Harassment, discrimination, threats and personal attacks are unacceptable.
- Contribute to agreed tasks, update the project board and report blockers or likely delays promptly. Attend agreed meetings or explain unavoidable absences.
- Work on assigned branches, preserve other members' contributions and follow the pull request and review process. Do not bypass repository rules. Han coordinates final merges; another collaborator must review a PR authored by Han.
- Credit work honestly. Do not fabricate commits, tests, report screenshots, completion claims or contribution percentages. Discuss individual contributions using evidence.
- Review changes constructively, protect account credentials and do not share private personal information in public issues or Wiki pages.

### Reporting concerns

Raise concerns privately with Han Htal Sein (Scrum Master) or Khaine Zaw Hein (Product Owner), using relevant dates, messages, issues or PRs as evidence. If either person is involved, or a concern is serious, contact the module teaching team directly. The member concerned must have an opportunity to respond and explain mitigating circumstances.

### Breaches and consequences

1. **Minor first breach:** discuss the concern and agree corrective action.
2. **Repeated breach:** record a written warning and an improvement plan with a reasonable review date. Consider workload, time zones, illness and other mitigating circumstances.
3. **Serious or unresolved breach:** present documented evidence to the module teaching team. Serious concerns may be escalated immediately without waiting for earlier stages.

Only the module teaching team makes the final decision on dismissal from the group. The assessment states that dismissal prevents delivery of the group coursework and results in failure; a dismissed member has one week to appeal to the module team with supporting evidence. The group does not impose fines, independently change academic marks or dismiss a member itself.

This Wiki summary should be reviewed by all six members. A repository CODE_OF_CONDUCT.md can provide the full policy when it is added through the team's review process.
