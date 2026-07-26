```markdown
# User Acceptance Testing (UAT) Findings

**Project:** Human Resource Management System (HRMS) – Phase 1: Core HR  
**Organization:** City Government of Butuan – City Information and Communications Technology Department (CICTD)  
**Document Type:** UAT Findings Report  
**Date:** July 24, 2026

---

## Summary

This document consolidates the findings gathered during the User Acceptance Testing (UAT) of the Human Resource Management System (HRMS) - Phase 1: Core HR. The findings include functional issues, usability improvements, security recommendations, and enhancement requests identified by the end users.

### Severity Summary

| Severity | Count |
|----------|------:|
| Critical | 1 |
| High | 6 |
| Medium | 13 |
| Low | 6 |
| **Total Findings** | **26** |

---

# UAT Findings

| Module | Requirement | Finding | Severity | Recommended Action |
|--------|-------------|---------|----------|--------------------|
| Authentication | User can log in using email, username, or Employee ID | Password length is not restricted. | Medium | Implement minimum and maximum password length requirements aligned with the organization's password policy. |
| Authentication | Login security | Notify users before reaching the login rate limit or account lockout threshold. | Low | Display a warning indicating the remaining login attempts before temporary lockout. |
| Employee Portal | User can view their own Service Record and Appointment History | Feature is dependent on internet connectivity during viewing. | Low | Display an offline message or graceful error state when no internet connection is available. |
| Organizational Structure Management | User can view organizational structure in Tree/List/Sector views | Functional, Organizational, and Sectoral classifications need clearer definitions. | Medium | Define and document each organizational classification consistently throughout the system. |
| Organizational Structure Management | Organizational Structure hierarchy | "Planning Section" should use **Section Head** instead of **Department Head**. | Medium | Update the position title to match the organizational hierarchy. |
| Organizational Structure Management | Create Department | Parent assignment logic is inconsistent across office types. | High | Enforce hierarchy validation based on office type (Office, Department, Division, Section, Unit). |
| Organizational Structure Management | Create Department | Sector field is missing. | Medium | Add a Sector field during department creation and editing. |
| Organizational Structure Management | Edit Office/Division/Section/Unit | Changes are not reflected after editing. | High | Investigate update/save logic and ensure edits persist and refresh correctly. |
| Position & Item Management | Manage Position & Item records | Position Level should only allow values **1** and **2**. | Medium | Restrict input to valid position level values. |
| Position & Item Management | Position qualification requirements | Experience requirements should follow CSC standards and depend on the selected position. | Medium | Validate experience requirements dynamically based on the selected position and CSC guidelines. |
| Position & Item Management | Position qualification requirements | Training qualifications should also depend on the selected position. | Medium | Apply position-specific validation for training requirements. |
| Position & Item Management | Position qualifications | Missing columns for Civil Service eligibility and training preferences. | Low | Add dedicated fields or columns for Civil Service eligibility and preferred training. |
| Employee Movement | Record employee movements | Review movement types, specifically **Secondment**, **Transfer**, and **Reassignment**. | Medium | Validate movement type definitions with HR and update system options accordingly. |
| Digital 201 | Request access to another employee's Digital 201 documents | Requests should require a justification before submission. | High | Make justification a mandatory field for restricted document access requests. |
| HR Dashboard | Workforce Dashboard | Inclusion Ratio graph should include PWD, Senior Citizens, and LGBTQ statistics for better visualization. | Low | Enhance dashboard visualizations by adding additional workforce inclusion metrics. |
| Scheduled Reports | Create scheduled reports | Report templates should support recipient selection. | Medium | Allow administrators to configure recipients per scheduled report. |
| Scheduled Reports | Create scheduled reports | Users should be able to choose which data will be included in reports. | Medium | Add configurable report content and filtering options. |
| Scheduled Reports | Scheduled reports | Users should be able to access scheduled reports from their profile. | Low | Add a **My Reports** section where users can access generated and scheduled reports. |
| Employee ID Requests | Process Employee ID requests | Add support for new employee ID requests. | Medium | Include a **New Employee** option during ID request processing. |
| Employee ID Requests | Process Employee ID requests | Supporting document upload may be required. | Medium | Allow administrators to configure mandatory proof/document uploads before approval. |
| Employee ID Requests | Process Employee ID requests | Support multiple employee ID types. | Low | Allow configuration and management of different employee ID types. |
| Employee Data Management | Administrative features | Administrative actions should remain visible but be restricted based on permissions. | Medium | Display disabled actions or permission notices instead of completely hiding features. |
| Employee Data Management | Update employee records | Changes cannot be saved after updating employee information. | **Critical** | Investigate the save/update process and API persistence. This issue should be resolved before production deployment. |
| Employee Movement | Salary Schedule (SSL) | Employee movement should update the corresponding Salary Schedule (SSL). | High | Synchronize employee movement records with Salary Schedule updates automatically. |
| Education Master Data | Update Education Titles | Users without edit permission can still access the Edit action. | High | Enforce authorization checks before enabling edit functionality. |
| Education Master Data | Permission handling | Users without permission should receive an informative access denied message. | Medium | Display a clear permission error when unauthorized users attempt restricted actions. |

---

# Critical Findings

The following issues should be prioritized before production deployment:

| Module | Finding |
|--------|---------|
| Employee Data Management | Employee information cannot be saved after editing. |

---

# High Priority Findings

| Module | Finding |
|--------|---------|
| Organizational Structure Management | Parent hierarchy validation is inconsistent. |
| Organizational Structure Management | Changes are not reflected after editing organizational records. |
| Digital 201 | Document access requests should require justification. |
| Employee Movement | Salary Schedule (SSL) is not updated after employee movement. |
| Education Master Data | Users without permission can still access edit functionality. |
| Employee Data Management | Employee update process contains critical persistence issues. |

---

# Enhancement Requests

The following are enhancement requests that improve usability but do not prevent system usage:

- Define Functional, Organizational, and Sectoral classifications.
- Rename "Department Head" to "Section Head" for Planning Section.
- Add a Sector field to Organizational Structure.
- Restrict Position Level values to valid options.
- Validate experience and training requirements according to CSC standards.
- Add Civil Service eligibility and training preference fields.
- Expand Inclusion Ratio dashboard to include:
  - Persons with Disabilities (PWD)
  - Senior Citizens
  - LGBTQ
- Allow scheduled reports to:
  - Configure recipients
  - Select report contents
  - Be viewed under **My Reports**
- Support multiple Employee ID types.
- Allow configurable proof/document uploads during Employee ID requests.
- Display administrative features as disabled when access is restricted instead of hiding them.
- Display clear permission messages for unauthorized actions.

---

# Overall Assessment

The system successfully passed the majority of the User Acceptance Test scenarios. Most findings consist of usability improvements, business rule refinements, and authorization enhancements.

However, the following issues should be resolved prior to production deployment:

1. Employee records cannot be saved after editing (**Critical**).
2. Organizational Structure editing does not persist changes.
3. Salary Schedule synchronization during employee movement.
4. Authorization enforcement for restricted editing functions.
5. Digital 201 access requests should require mandatory justification.

Once these issues have been addressed and verified through regression testing, the system will be in a significantly stronger state for production rollout.
```
