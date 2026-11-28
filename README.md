# Okta – Dormant Account Lifecycle: 90-Day Auto-Deactivation

**Identity and Access Management Project | Okta | Identity Lifecycle Management | Workflow Automation**

## Project Overview

A practical Identity and Access Management (IAM) project focused on identifying and managing dormant user accounts within Okta.

The project implements a scoped, automated 90-day inactivity control that deactivates eligible accounts that have not signed in to Okta within the defined period.

The implementation uses Okta's built-in Automations functionality, group rules and lifecycle management actions. It also includes a temporary test automation to validate the deactivation process and an optional Okta Workflow to record lifecycle events for audit purposes.

An 80-day warning email is documented as a future enhancement because email actions are unavailable in the Developer/trial environment used for this project.

### Objectives

- Configure a dedicated group to define which users are subject to inactivity controls.
- Implement automatic group membership using Okta Expression Language.
- Exclude administrative and break-glass accounts from the automation scope.
- Configure a daily inactivity evaluation with a 90-day threshold.
- Automatically deactivate eligible dormant accounts.
- Validate the deactivation process using a temporary one-day test automation.
- Review Okta System Log events to establish evidence of lifecycle changes.
- Implement an optional audit logging workflow using Okta Workflows and Google Sheets.
- Document platform limitations and potential improvements.

## Architecture

The architecture illustrates the identity lifecycle process, from HR-sourced group membership through inactivity evaluation, account deactivation and audit logging.

![Dormant Account Lifecycle Architecture](Diagrams/architecture.png)

**Editable architecture diagram:** [Open the draw.io source](Diagrams/architecture.drawio).

### Architecture Workflow

1. HR-sourced identities contain a Source Company attribute.
2. An Okta Group Rule evaluates the Source Company attribute and assigns eligible users to `lifecycle-inactivity-scope`.
3. A daily Okta Automation evaluates users within the defined group.
4. The automation checks whether an account has been inactive in Okta for 90 days.
5. Eligible accounts are deactivated through the Change user lifecycle state action.
6. Lifecycle changes can be recorded in the Okta System Log and an additional Google Sheets audit log using Okta Workflows.

## Technologies Used

| Technology | Purpose |
|---|---|
| Okta Identity Management | Identity and lifecycle administration |
| Okta Groups | Scope management for inactivity controls |
| Okta Group Rules | Automated group membership |
| Okta Expression Language | Attribute-based group assignment |
| Okta Automations | Scheduled inactivity evaluation and deactivation |
| Okta Workflows | Lifecycle event processing and audit logging |
| Google Sheets | Lifecycle audit record storage |
| Okta System Log | Lifecycle event investigation and evidence |
| diagrams.net (draw.io) | Architecture documentation |
| GitHub | Source control and project documentation |

## Lab Environment

The project was configured in an Okta Developer/trial organisation using test identities and HR-sourced user attributes.

The lab included two Source Company values:

- `LabCo`
- `LoopResale`

These values were used to identify eligible users and automatically populate the inactivity scope group.

### Scope Group

| Setting | Configuration |
|---|---|
| Group name | `lifecycle-inactivity-scope` |
| Group rule | `rule-lifecycle-inactivity-scope` |
| Source Company | LabCo or LoopResale |
| Administrative exclusions | Super admin and break-glass accounts |
| Membership | Automatically assigned through the group rule |

### Automation Configuration

| Setting | Configuration |
|---|---|
| Automation name | Inactivity – 90 day deactivate |
| Schedule | Daily at 06:00 |
| Time zone | Europe/London |
| Scope | `lifecycle-inactivity-scope` |
| Inactivity condition | User inactive in Okta for 90 days |
| Lifecycle action | Change user lifecycle state to Deactivated |
| Automation status | Active |

## Project Implementation

### 1. Group-Based Inactivity Scope

A dedicated Okta group named `lifecycle-inactivity-scope` was created to control which accounts were evaluated by the inactivity automation.

A group rule was configured using Okta Expression Language:

`user.sourceCompany == "LabCo" OR user.sourceCompany == "LoopResale"`

The rule automatically assigns users whose Source Company attribute matches either value.

This approach excludes the manually created super administrator account because it does not have a matching Source Company attribute.

Future break-glass accounts must also remain outside the scope group.

The exclusions are achieved through the group membership design rather than relying on manual removal from the automation.

### 2. 90-Day Inactivity Automation

An Okta Automation named `Inactivity – 90 day deactivate` was configured.

The automation runs daily at 06:00 and evaluates users belonging to `lifecycle-inactivity-scope`.

The following condition was configured:

`User inactive in Okta for 90 days`

This evaluates the user's last sign-in activity within Okta against the defined inactivity threshold.

### 3. Automated Account Deactivation

The automation uses the following lifecycle action:

`Change user lifecycle state in Okta → Deactivated`

Deactivation was selected instead of deletion because it prevents sign-in and removes application access while retaining the user account and its history.

The action is reversible through account reactivation.

The automation was activated after confirming its schedule, scope, inactivity condition and lifecycle action.

### 4. Testing and Validation

A separate test group named `lifecycle-test` was created to validate the automation without waiting 90 days.

A temporary automation named `Inactivity – TEST (delete after)` was configured with:

| Setting | Configuration |
|---|---|
| Test group | `lifecycle-test` |
| Scope | One designated test user |
| Inactivity condition | 1 day |
| Lifecycle action | Deactivated |
| Schedule | Daily |

The test automation was used to verify the deactivation process independently from the main 90-day control.

The resulting account status was checked in Okta Directory → People, and the corresponding lifecycle event was reviewed in Reports → System Log.

After testing, the temporary automation and test group were removed, and the test user was reactivated where required.

### 5. Lifecycle Audit Logging

An additional Okta Workflow named `JML 4 – Lifecycle Log` was designed to record lifecycle changes in Google Sheets.

The workflow uses the following components:

| Component | Purpose |
|---|---|
| Okta – User Deactivated | Trigger on a user deactivation event |
| Okta – Read User | Retrieve user details |
| Date & Time – Now | Generate the event timestamp |
| Google Sheets – Create Row | Record the lifecycle event |

The Google Sheets worksheet uses the following columns:

| Field | Description |
|---|---|
| timestamp | Date and time of the event |
| email | User's primary email address |
| displayName | User's display name |
| event | Lifecycle event, such as Deactivated |
| actor | Display name of the event actor |

The audit record provides additional visibility into lifecycle changes and helps distinguish automated activity from manual administrative actions.

## Warning Notification – Future Enhancement

An 80-day inactivity warning email was considered as part of the design.

However, email actions were unavailable in the Okta Developer/trial environment used for the project.

The warning email was therefore not implemented or tested.

A future production implementation could introduce a notification at day 80, providing an opportunity to review an account before the 90-day deactivation threshold.

The lifecycle deactivation remains the implemented core control.

## Screenshots and Implementation Evidence

The following screenshots document the group configuration, automation, test validation and audit logging.

### 1. Scope Group

The dedicated group used to define the users covered by the inactivity control.

![Scope Group](Screenshots/01-scope-group.png)

### 2. Group Rule Configuration

Okta Expression Language used to automatically assign eligible HR-sourced users to the scope group.

![Group Rule Configuration](Screenshots/02-group-rule-configuration.png)

### 3. Scope Group Membership

Example user membership within the inactivity scope group, demonstrating the intended administrative exclusions.

![Scope Group Members](Screenshots/03-scope-group-members.png)

### 4. Automation Configuration

Daily 06:00 schedule, inactivity scope group and 90-day inactivity condition.

![Automation Configuration](Screenshots/04-automation-configuration.png)

### 5. Deactivation Action

Configuration of the Okta lifecycle action to change eligible accounts to Deactivated.

![Deactivation Action](Screenshots/05-deactivation-action.png)

### 6. Active Automation

Confirmation that the 90-day inactivity automation is active.

![Active Automation](Screenshots/06-automation-active.png)

### 7. Test Automation

Temporary one-day inactivity automation scoped to a single test user.

![Test Automation](Screenshots/07-test-automation.png)

### 8. Test Deactivation Result

Evidence showing the test user's resulting Deactivated lifecycle status.

![Test Deactivation Result](Screenshots/08-test-deactivation-result.png)

### 9. Okta System Log

Corresponding lifecycle event recorded in the Okta System Log.

![Okta System Log](Screenshots/09-system-log-event.png)

### 10. Lifecycle Audit Log

Google Sheets audit record containing the timestamp, user details, lifecycle event and actor.

![Lifecycle Audit Log](Screenshots/10-lifecycle-audit-log.png)

## Security Considerations

- Administrative and break-glass accounts must remain excluded from automated inactivity controls.
- Group membership should be reviewed regularly to ensure the automation only affects eligible users.
- Deactivation should be preferred over deletion where account history and reversibility are required.
- The temporary test automation and test group must be removed after validation.
- Okta's inactivity condition measures sign-ins to Okta itself. Direct application usage may not be reflected.
- Users who authenticate directly to applications should be assessed before applying inactivity-based deactivation in production.
- Audit records should be protected against unauthorised access or modification.
- The Google Sheets audit record supplements the Okta System Log; it is not a tamper-proof audit store.
- All testing should take place in a dedicated lab environment.

## Limitations and Future Improvements

The current implementation focuses on Okta-based inactivity detection and account lifecycle deactivation.

The project does not currently implement:

- An 80-day warning email.
- Application-level activity correlation.
- Automated business-owner approval before deactivation.
- Automated exception handling for users on extended leave.
- Integration with an enterprise SIEM for lifecycle event monitoring.
- A tamper-resistant central audit repository.

### Potential Future Improvements

- Implement 80-day warning notifications using a supported email integration.
- Introduce application activity checks before account deactivation.
- Add business-owner approval and exception management.
- Integrate Okta lifecycle events with Microsoft Sentinel.
- Expand audit reporting and retention controls.
- Introduce periodic reviews of the inactivity scope group.
- Develop a Joiner, Mover and Leaver lifecycle process.

## Key Learning Outcomes

This project provided practical experience with:

- Okta identity lifecycle management.
- Group-based access and automation scoping.
- Okta Expression Language.
- Automated account inactivity controls.
- Privileged account exclusions.
- User lifecycle state management.
- Okta Automations and Workflows.
- Audit logging and lifecycle event investigation.
- Test planning and validation of identity controls.
- Documenting IAM governance decisions and technical limitations.

**Focus:** Identity and Access Management | Identity Lifecycle Management | Okta | Identity Governance | Audit Controls
