# OnSite — System Requirements Document

**Version:** 0.2 (Draft)  
**Status:** In Progress  
**Classification:** Confidential — Internal Use Only

---

## Table of Contents

1. [Overview & Purpose](#1-overview--purpose)
2. [Stakeholders & User Roles](#2-stakeholders--user-roles)
3. [Mobile Application](#3-mobile-application)
4. [Work Site Management](#4-work-site-management)
5. [Device Management](#5-device-management)
6. [Tamper Detection & Security](#6-tamper-detection--security)
7. [Dispatch Management](#7-dispatch-management)
8. [CMS Dashboard & Monitoring](#8-cms-dashboard--monitoring)
9. [Reporting](#9-reporting)
10. [Audit Log](#10-audit-log)
11. [Assumptions & Constraints](#11-assumptions--constraints)

> **v0.2 Changes:** Updated sections 3.2, 3.4, 3.5; added sections 3.8 (Biometric Key Binding) and 5.5 (Device Enrolment & Setup Process); updated Section 6.3 incident table.

---

## 1. Overview & Purpose

**OnSite** is an internal staff on-site monitoring and check-in system built for a single organisation. Its primary purpose is to support **HR auditing** by providing a verifiable, tamper-resistant record of when and where employees check in and out of assigned work sites.

The system consists of two components:

- **OnSite Mobile App** — installed on company-provisioned Android devices. Employees use it to verify their identity and check in/out of dispatched work sites based on their current GPS location.
- **OnSite CMS** — a web-based administration portal used by HR, supervisors, and IT to manage employees, sites, dispatches, devices, and reports.

The system is **not** a real-time continuous tracking tool. Location data is captured at discrete check-in and check-out events only. It is designed to be the authoritative record for field attendance, usable as evidence in HR audits or disputes.

---

## 2. Stakeholders & User Roles

### 2.1 Default Role Matrix

The system ships with five default roles. These cannot be deleted, but their permissions can be adjusted by a Super Admin. Additional custom roles can be created via the Role Management module (see 2.3).

| Role | CMS Access | Mobile App Access | Description |
|---|---|---|---|
| Super Admin | Full | None | Complete system access. Manages roles, users, sites, and system configuration. Receives tamper alerts. |
| HR Admin | Full except Device Management | None | Manages employees, sites, dispatches, and reports. Can override dispatch statuses. |
| IT Admin | Device Management only | None | Manages enrolled devices via AMAPI integration. Receives tamper/security alerts. |
| Supervisor | Dispatch Management (own), Employee check-in view (own team) | None | Creates and manages dispatches for their team. Receives late/missed alerts for their dispatches. |
| Employee | None | Full | Can view their active dispatch, check in/out, and view their own dispatch history. |

> **Note:** CMS and Mobile App access are mutually exclusive by role. Employees interact with the system exclusively through the mobile app. All other roles interact exclusively through the CMS.

---

### 2.2 Permission Matrix

| Permission | Super Admin | HR Admin | IT Admin | Supervisor | Employee |
|---|---|---|---|---|---|
| Manage roles & permissions | ✅ | ❌ | ❌ | ❌ | ❌ |
| Manage users / employees | ✅ | ✅ | ❌ | ❌ | ❌ |
| Manage work sites | ✅ | ✅ | ❌ | ❌ | ❌ |
| View all dispatches | ✅ | ✅ | ❌ | ❌ | ❌ |
| Create / manage own dispatches | ✅ | ✅ | ❌ | ✅ | ❌ |
| View own team check-ins | ✅ | ✅ | ❌ | ✅ | ❌ |
| Device management (AMAPI) | ✅ | ❌ | ✅ | ❌ | ❌ |
| View reports | ✅ | ✅ | ❌ | ❌ | ❌ |
| Manage audit log | ✅ | ❌ | ❌ | ❌ | ❌ |
| Override dispatch status | ✅ | ✅ | ❌ | ❌ | ❌ |
| Mobile app check-in/out | ❌ | ❌ | ❌ | ❌ | ✅ |
| View own dispatch history (app) | ❌ | ❌ | ❌ | ❌ | ✅ |

---

### 2.3 Role Management (CRUD)

Super Admins can create custom roles via the Role Management module in the CMS. Each custom role is built by selecting a subset of permissions from the permission list above.

Rules:
- Default roles (listed in 2.1) cannot be deleted, only modified.
- A custom role cannot be granted permissions that exceed the creating admin's own permission set.
- Deleting a custom role requires reassigning all users currently holding that role before deletion is permitted.
- Role changes take effect on the user's next session, or immediately if the session is force-expired by an admin.

---

## 3. Mobile Application

### 3.1 General

The OnSite mobile app is an Android-only application installed exclusively on company-provisioned devices. It is the sole interface for field employees to perform check-ins and check-outs. The app operates under strict device management policies enforced via the Android Management API (AMAPI), detailed in Section 5.

---

### 3.2 Authentication & Identity Verification

- Employees log in using company-issued credentials (username + password) on first launch.
- After initial login, all subsequent identity verification — including check-in and check-out — is performed via **biometric authentication (fingerprint or face unlock)**.
- Biometric capability is a **mandatory hardware requirement** for all company-provisioned devices. Devices without biometric hardware must not be issued to field employees.
- Biometric authentication is implemented via the **Android BiometricPrompt API**, requiring `BIOMETRIC_STRONG` class authenticators only (hardware-backed). Software-based or weak biometric classifiers are rejected.
- A session remains active on the device until explicitly logged out or remotely invalidated by an admin.
- Only one employee account may be active on a device at a time. Multi-user or shared device scenarios are not supported.

---

### 3.3 Dispatch View

Upon logging in, the employee is presented with their **active and upcoming dispatches** for the day, each showing:

- Dispatch location (site name)
- Project code
- Expected check-in time
- Expected check-out time
- Current status (`Pending`, `Checked In`, `Completed`, `Late`, `Missed`)

Employees cannot create, edit, or delete dispatches. The view is read-only, populated from the CMS.

---

### 3.4 Check-In Flow

1. Employee opens their active dispatch.
2. The app retrieves the device's current GPS location.
3. The app presents a dropdown of **work sites currently within geofence range** of the employee's location. Sites outside range are not selectable.
4. Employee selects the correct site, or selects **"Others"** and provides a short free-text description.
5. The app triggers a **BiometricPrompt challenge**, backed by the employee's hardware-bound private key (see Section 3.8).
6. Employee completes biometric authentication.
7. On success, the private key signs the check-in payload. The signature is included in the submission.
8. The app submits a check-in record to the backend containing:
   - Employee ID
   - Device ID
   - Selected site (or "Others" + description)
   - GPS coordinates at time of submission
   - Timestamp
   - Biometric signature (payload signed by hardware-bound private key)
   - Play Integrity API attestation token
9. The backend verifies the signature using the employee's registered public key, validates the geofence and integrity token, and marks the dispatch as `Checked In`.

**Biometric failure handling:**
- If biometric authentication fails 3 consecutive times, the check-in attempt is locked for 5 minutes. The employee cannot fall back to PIN or password for check-in purposes.
- If the device reports no enrolled biometrics, check-in is blocked and the app displays an instruction to contact IT Admin.
- Both events are logged as incidents in the backend (see Section 6.3).

> **Note:** The "Others" option always remains selectable regardless of GPS location, to accommodate genuine edge cases. "Others" check-ins are flagged in the CMS for supervisor review.

---

### 3.5 Check-Out Flow

The check-out flow mirrors the check-in flow (steps 1–9 above), with the following differences:

- Check-out is only available after a successful check-in on the same dispatch.
- On submission, the dispatch status transitions to `Completed`.
- GPS coordinates and timestamp at check-out are stored separately from check-in data.
- A separate biometric signature is generated and stored for the check-out event, providing an independent cryptographic record of both events in the audit trail.

---

### 3.6 Dispatch History

Employees can access a **Dispatch History** screen showing all past dispatches assigned to them, including:

- Date, site, project code
- Actual check-in and check-out times
- Status

This view is read-only and paginated. Employees cannot modify historical records.

---

### 3.7 Offline Handling

- If network connectivity is unavailable at the time of check-in or check-out, the app queues the submission locally and retries automatically when connectivity is restored.
- The original GPS coordinates and timestamp of the submission attempt are preserved in the queued record.
- The employee is shown a clear indicator that their submission is pending and has not yet been confirmed by the server.
- Queued submissions older than 24 hours that have not been transmitted are flagged and require supervisor review upon eventual sync.

---

### 3.8 Biometric Key Binding

**Overview**

Each enrolled device has a unique asymmetric key pair (EC recommended) generated in and bound to the device's **hardware-backed Android Keystore** (TEE or StrongBox where available). The private key never leaves the secure hardware and cannot be extracted. It is only usable when a successful `BIOMETRIC_STRONG` authentication event occurs on that device.

**Key Generation — at enrolment (see Section 5.5)**

During the device enrolment and setup process:

1. The OnSite app generates a key pair inside the Android Keystore with the following constraints:
   - `setUserAuthenticationRequired(true)` — key is only accessible after biometric authentication.
   - `setInvalidatedByBiometricEnrollment(true)` — key is automatically invalidated if new biometrics are enrolled on the device, preventing an attacker from adding their own fingerprint to gain access.
   - StrongBox-backed where device hardware supports it; falls back to TEE.
2. The public key is extracted and transmitted to the backend, stored against the employee + device record.
3. The private key remains on-device and is never transmitted.

**Signing at check-in / check-out**

- The submission payload (employee ID + device ID + site ID + GPS coordinates + timestamp) is hashed and signed using the private key, unlocked by the BiometricPrompt challenge.
- The resulting signature is included in the submission sent to the backend.

**Backend verification**

- The backend retrieves the registered public key for the submitting device.
- It verifies the signature against the received payload. A failed verification rejects the submission and creates an incident record.

**Key invalidation scenarios**

| Scenario | Outcome |
|---|---|
| New biometric enrolled on device | Key automatically invalidated by Android Keystore. Check-in blocked until IT Admin performs re-enrolment (see Section 5.5). |
| Device wiped / factory reset | Key destroyed. Device must be fully re-enrolled. |
| Device replaced | New key pair generated on replacement device during enrolment. Old public key retired in backend. |
| Biometric hardware failure | Check-in blocked. IT Admin must replace the device. |

> **Dev Note:** The private key is generated entirely on-device within the Android Keystore. At no point does the backend or IT Admin have access to the employee's biometric data or private key. The backend stores only the public key.

### 4.1 Site Records

Work sites are managed by HR Admin and Super Admin via the CMS. Each site record contains:

| Field | Type | Notes |
|---|---|---|
| Site Name | Text | Display name shown in employee dropdown |
| Address | Text | Human-readable address for reference |
| GPS Coordinates | Lat/Long | Centre point of the geofence |
| Geofence Radius | Metres (integer) | Configurable per site |
| Status | Active / Inactive | Inactive sites are hidden from the employee dropdown but records are retained |
| Notes | Text (optional) | Internal remarks |

---

### 4.2 Geofence Behaviour

- When an employee opens the check-in screen, the app compares their current GPS position against all **active** site geofences.
- Only sites whose geofence the employee is currently within are presented as selectable options.
- Geofence matching is performed **client-side** for UX responsiveness, but is **re-validated server-side** on submission. A submission that fails server-side geofence validation is rejected and flagged.
- The geofence radius should be set conservatively to account for GPS drift (recommended minimum: 50 metres).

---

### 4.3 Site Deactivation

- Deactivating a site removes it from the employee check-in dropdown immediately.
- Existing dispatch records and check-in history referencing the site are retained and unaffected.
- A site cannot be permanently deleted if it has associated dispatch or check-in records. It can only be deactivated.

---

## 5. Device Management

### 5.1 Overview

All employee devices are company-provisioned Android handsets enrolled as **fully managed devices (Device Owner mode)** under Android Enterprise via the Android Management API (AMAPI). Device management in the CMS is accessible only to **IT Admin** and **Super Admin**.

---

### 5.2 Enforced Device Policies

The following policies are enforced via the AMAPI enterprise policy configuration and cannot be overridden by the device user:

- The device operates in **kiosk / single-purpose mode** — only the OnSite app and approved system components are accessible.
- Installation of unauthorised applications is blocked.
- **Factory Reset Protection (FRP)** is enabled — the device cannot be factory reset or unenrolled without IT Admin authorisation.
- Location services (GPS) must remain enabled at all times.
- USB debugging and developer options are disabled.
- Screen lock and full-disk encryption are enforced.
- The device cannot be used as a personal device — personal Google account addition is blocked.

---

### 5.3 Device Inventory (CMS)

The Device Management section of the CMS provides IT Admin with:

- A list of all enrolled devices with: device ID, assigned employee, device model, OS version, last seen timestamp, and compliance status.
- Filtering by compliance status: `Compliant`, `Non-Compliant`, `Tampered`, `Lost / Stolen`.
- A detail view per device showing full policy compliance state and incident history.

---

### 5.4 Remote Device Actions

IT Admin and Super Admin can perform the following remote actions on any enrolled device from the CMS:

| Action | Description |
|---|---|
| Lock Device | Immediately locks the screen. Employee must contact IT to unlock. |
| Wipe Device | Factory resets the device. Irreversible — requires confirmation prompt. |
| Lost Mode | Locks the device and displays a configurable contact message on screen. |
| Force Policy Sync | Forces the device to re-pull the latest policy from AMAPI. |
| Unenrol Device | Removes the device from the enterprise. Requires reassignment of employee if applicable. |

---

### 5.5 Device Enrolment & Setup Process

**Prerequisites**
- Device is biometric-capable (fingerprint or face, `BIOMETRIC_STRONG` class).
- Device is enrolled into Android Enterprise under AMAPI by IT Admin (kiosk policy applied, OnSite app pushed).
- Employee profile exists in the CMS with status `Pending Device Assignment`.

**Setup steps (performed by IT Admin at time of issuance)**

1. IT Admin opens the Device Management section of the CMS and initiates **New Device Setup** for the target employee.
2. IT Admin physically hands the device to the employee.
3. Employee enrolls their biometric on the device, guided by the OnSite app setup flow. This step is performed by the employee directly — IT Admin does not handle the employee's biometric data at any point.
4. The OnSite app generates the hardware-backed key pair in the Android Keystore (see Section 3.8).
5. The public key is transmitted to the backend and stored against the employee + device record.
6. The CMS updates the device status to `Active` and links it to the employee profile.
7. IT Admin confirms setup is complete in the CMS. The employee's status updates to `Active`.

**Re-enrolment triggers**

Re-enrolment (repeating steps 3–7) is required when:
- The employee's biometric key is invalidated (new biometric added to device — see Section 3.8).
- The device is replaced.
- The employee is reassigned to a different device.

Re-enrolment is initiated by IT Admin from the Device Management section and follows the same steps above.

> **Dev Note:** At no point during enrolment or re-enrolment does the backend or IT Admin have access to the employee's raw biometric data. Biometric data is processed entirely on-device by Android's biometric stack.

### 6.1 Overview

The system uses two complementary mechanisms for tamper detection:

- **Android Management API (AMAPI)** — monitors device-level policy compliance and state changes, pushing events to the backend via Google Cloud Pub/Sub.
- **Google Play Integrity API** — verifies app and device integrity on every check-in and check-out submission server-side.

---

### 6.2 Detectable Tamper Scenarios

| Scenario | Detection Mechanism | Automated Response |
|---|---|---|
| Rooted device / unlocked bootloader | Play Integrity API — device integrity verdict | Reject submission, flag device, email IT Admin + Super Admin |
| Modified / unofficial system image | Play Integrity API — device integrity verdict | Reject submission, flag device, email IT Admin + Super Admin |
| Tampered APK / unofficial app build | Play Integrity API — app integrity verdict | Reject submission, flag device, email IT Admin + Super Admin |
| GPS spoofing / mock location enabled | Android mock location flag on LocationResult | Reject check-in, flag as incident, email IT Admin + Super Admin |
| Policy non-compliance (e.g. location disabled) | AMAPI compliance state change via Pub/Sub | Mark device non-compliant, email IT Admin + Super Admin |
| Unenrolment / factory reset attempt | AMAPI device state change event | Lock device immediately, email IT Admin + Super Admin |
| Unauthorised app installation attempt | AMAPI app policy enforcement | Block install, log violation |
| Device reported lost / stolen | Admin-initiated lost mode | Lock device, display contact message on screen |

---

### 6.3 Incident Records

- Every tamper or security event generates an **Incident Record** in the backend, linked to the device ID and employee ID.
- Incident records are visible in the CMS under a dedicated **Security & Compliance** panel, accessible by IT Admin and Super Admin.
- Each record contains: incident type, timestamp, device ID, employee ID, severity, and automated action taken.
- Incidents cannot be deleted — they can only be marked as **Reviewed** by an IT Admin or Super Admin, with a required review note.

The following biometric-related events generate incident records in addition to the tamper scenarios in Section 6.2:

| Scenario | Severity |
|---|---|
| Biometric authentication failed 3 consecutive times | Medium |
| Check-in submitted with invalid biometric signature | High |
| Biometric key invalidated (new biometric enrolled on device) | High |
| Check-in attempted with no biometrics enrolled on device | Medium |

---

### 6.4 Play Integrity Verification Flow

Client-side attestation alone is never trusted. On every check-in/out submission:

1. The mobile app requests an integrity token from the Play Integrity API on-device.
2. The token is included in the submission payload sent to the backend.
3. The backend verifies the token server-side against Google's Play Integrity API, evaluating:
   - `APP_INTEGRITY` — confirms the APK is unmodified and distributed via Google Play.
   - `DEVICE_INTEGRITY` — confirms the device passes Android hardware attestation (`MEETS_STRONG_INTEGRITY` preferred; `MEETS_DEVICE_INTEGRITY` minimum accepted).
4. If the verdict fails, the submission is rejected and an incident record is created.

> **Dev Note:** Play Integrity requires the app to be published on Google Play or distributed via a managed Google Play private channel. This should be confirmed with the development team early in the project.

---

## 7. Dispatch Management

### 7.1 Overview

The Dispatch module allows Supervisors and HR Admins to assign employees to work sites with defined check-in and check-out time windows. It is the operational backbone of the system, linking employees to sites and providing the basis for attendance tracking and alerts.

---

### 7.2 Dispatch Record

Each dispatch record contains the following fields:

| Field | Type | Notes |
|---|---|---|
| Supervisor | User reference | The supervisor responsible for this dispatch |
| Employee | User reference | The employee being dispatched |
| Project Code | Text | Free-text code or label for HR grouping and report filtering |
| Dispatch Location | Site reference | Must be an active site from Site Management |
| Expected Check-in Time | DateTime | Alert fires if check-in not received by this time |
| Expected Check-out Time | DateTime | Alert fires if check-out not received by this time |
| Date | Date | Allows multiple dispatches per employee per day |
| Notes | Text (optional) | Supervisor remarks, special instructions |
| Status | Enum | Auto-managed — see 7.3 |
| Actual Check-in Time | DateTime (system) | Recorded on successful check-in |
| Actual Check-out Time | DateTime (system) | Recorded on successful check-out |

---

### 7.3 Dispatch Status Lifecycle

Statuses are system-managed and progress automatically based on events. HR Admin and Super Admin may manually override status for edge cases (e.g. employee was present but forgot to check out).

```
Pending → Checked In → Completed
   ↓            ↓
 Late      Missed Check-Out
   ↓
 Missed
```

| Status | Trigger |
|---|---|
| Pending | Dispatch created, check-in not yet received |
| Late | Expected check-in time passed, no check-in received |
| Missed | Configurable grace period past expected check-in time elapsed, no check-in received |
| Checked In | Successful check-in received |
| Missed Check-Out | Expected check-out time passed, no check-out received |
| Completed | Successful check-out received |

> **Open item:** The grace period duration for transitioning from `Late` to `Missed` should be defined — suggested default is 30 minutes, configurable system-wide by Super Admin.

---

### 7.4 Recurring Dispatches

Supervisors can create a **Recurring Dispatch** to avoid manually re-entering the same dispatch daily. A recurring dispatch defines:

- All fields from 7.2, acting as a template
- Recurrence pattern: `Daily`, `Weekly` (select days of week), or `Custom` (specific dates)
- Start date and optional end date

The system auto-generates individual dispatch records from the recurring template on a rolling basis (e.g. 7 days in advance). Each generated dispatch is independent — it can be edited or cancelled individually without affecting the template or other occurrences.

Recurring dispatch templates can be paused, edited, or terminated by the creating Supervisor, HR Admin, or Super Admin.

---

### 7.5 Visibility Rules

| Role | Visible Dispatches |
|---|---|
| Super Admin | All dispatches system-wide |
| HR Admin | All dispatches system-wide |
| Supervisor | Only dispatches they created or are assigned to as supervisor |
| Employee | Their own dispatches (mobile app only) |

---

### 7.6 Dispatch Alerts

All alerts are sent via email. WhatsApp integration is noted as a future enhancement.

| Event | Recipient |
|---|---|
| Employee did not check in by expected time | Assigned supervisor |
| Employee did not check out by expected time | Assigned supervisor |
| Dispatch marked Missed (grace period elapsed) | Assigned supervisor |
| "Others" check-in submitted | Assigned supervisor |

---

## 8. CMS Dashboard & Monitoring

### 8.1 Overview

The CMS dashboard provides a snapshot view of dispatch activity and system health. It is not a real-time continuous tracking interface — data reflects the last received check-in or check-out event per employee.

---

### 8.2 Dashboard Panels

**Dispatch Summary (today)**
- Count of dispatches by status: `Pending`, `Checked In`, `Late`, `Missed`, `Completed`
- Filterable by supervisor (HR Admin / Super Admin view)

**Active Dispatches Table**
- Lists all dispatches for the current date with columns: Employee, Site, Project Code, Supervisor, Expected In, Actual In, Expected Out, Actual Out, Status
- Supervisors see only their own dispatches
- Rows with `Late`, `Missed`, or `Missed Check-Out` status are visually highlighted

**Security & Compliance Panel**
- Unreviewed incident count badge
- List of recent tamper/security incidents with severity, device, employee, and timestamp
- Visible to IT Admin and Super Admin only

---

### 8.3 Scope & Future Considerations

Real-time continuous GPS monitoring (live map tracking) is explicitly out of scope for Version 1.0. It is noted as a potential future enhancement, likely implemented as an opt-in supervisor feature for specific dispatches rather than system-wide tracking.

---

## 9. Reporting

### 9.1 Overview

Two report types are available in Version 1.0. Reports are accessible to HR Admin and Super Admin. Supervisors do not have report access in the default role matrix but this can be granted via a custom role.

---

### 9.2 Attendance Report

Provides a record of employee check-in and check-out activity over a selected date range.

**Filters:**
- Date range (required)
- Employee (optional)
- Site (optional)
- Project code (optional)
- Dispatch status (optional)
- Supervisor (optional)

**Columns:**

| Column | Description |
|---|---|
| Date | Dispatch date |
| Employee Name | Full name |
| Employee ID | System ID |
| Project Code | From dispatch record |
| Site | Dispatch location |
| Supervisor | Assigned supervisor |
| Expected Check-in | Scheduled check-in time |
| Actual Check-in | Recorded check-in time (blank if missed) |
| Check-in Variance | Difference in minutes (negative = early, positive = late) |
| Expected Check-out | Scheduled check-out time |
| Actual Check-out | Recorded check-out time (blank if missed) |
| Check-out Variance | Difference in minutes |
| Status | Final dispatch status |
| Check-in Notes | Populated if "Others" was selected |

---

### 9.3 Tamper & Incident Report

Provides a record of all security and tamper events over a selected date range.

**Filters:**
- Date range (required)
- Employee (optional)
- Device ID (optional)
- Incident type (optional)
- Reviewed / Unreviewed (optional)

**Columns:**

| Column | Description |
|---|---|
| Timestamp | Date and time of incident |
| Employee Name | Assigned employee at time of incident |
| Device ID | Enrolled device identifier |
| Incident Type | e.g. Root detected, GPS spoofing, Policy violation |
| Severity | Low / Medium / High / Critical |
| Automated Action Taken | e.g. Device locked, Submission rejected |
| Reviewed | Yes / No |
| Reviewed By | Admin who marked as reviewed |
| Review Notes | Notes entered on review |

---

### 9.4 Export

Both reports support export in:
- **PDF** — formatted for printing, includes report title, applied filters, date range, and page numbers.
- **CSV** — raw data export for further processing in Excel or other tools.

Report generation for large date ranges is handled asynchronously. The user is notified in-app when the report is ready for download.

---

## 10. Audit Log

### 10.1 Purpose

The audit log provides a tamper-evident record of all significant actions performed within the CMS. It supports HR and administrative accountability, and serves as a secondary layer of evidence alongside check-in records.

---

### 10.2 Logged Actions

The following action categories are captured:

- User management (create, edit, deactivate, role change)
- Role management (create, edit, delete)
- Site management (create, edit, deactivate)
- Dispatch management (create, edit, cancel, status override)
- Recurring dispatch management (create, edit, pause, terminate)
- Device management (lock, wipe, lost mode, unenrol)
- Report generation (who generated what report and with what filters)
- Login events (successful login, failed login, session expiry)
- Security incident reviews (who reviewed, when, notes)

---

### 10.3 Audit Log Viewer

- Accessible by Super Admin only.
- Filterable by: date range, user, action category.
- Columns: Timestamp, User, Role, Action, Target (e.g. employee name, device ID), Detail, IP Address.
- Audit log records cannot be edited or deleted by any user including Super Admin.
- Minimum retention period: 12 months.

---

## 11. Assumptions & Constraints

- The system is a single-organisation internal tool. Multi-tenancy is out of scope.
- All field employee devices are company-provisioned Android handsets running Android 10 or later.
- **All provisioned devices must support `BIOMETRIC_STRONG` class authentication** (hardware-backed fingerprint or face unlock). Devices without biometric hardware must not be issued to field employees.
- IT procurement should verify that shortlisted device models support StrongBox (not just TEE) for the strongest hardware key binding guarantee.
- iOS is explicitly out of scope for Version 1.0.
- Employees do not have CMS access. The CMS is a browser-based desktop tool.
- Work sites are primarily outdoor environments with reliable GPS signal. Indoor-only sites may experience GPS drift and should use a wider geofence radius.
- The system is not a continuous real-time tracking tool. Location is only captured at check-in and check-out events.
- The organisation will establish or already maintains a Google Workspace or Cloud Identity account to configure an Android Enterprise organisation under AMAPI.
- Dispatch creation is the responsibility of Supervisors or HR Admin. The system does not auto-generate dispatches except from recurring templates.
- WhatsApp notification integration is a noted future enhancement and is out of scope for Version 1.0.
- Continuous GPS tracking and live map monitoring are out of scope for Version 1.0.

---

## Open Items

| # | Item | Section | Notes |
|---|---|---|---|
| 1 | Grace period duration for `Late` → `Missed` transition | 7.3 | Suggested default: 30 minutes, configurable by Super Admin |
| 2 | Offline queue expiry window | 3.7 | Currently set to 24 hours — confirm if operationally appropriate |
| 3 | Supervisor report access | 9.1 | Defaulted to no access; grant via custom role if needed |
| 4 | App distribution channel | 6.4 | Must be Google Play or managed Google Play private channel for Play Integrity API to function |
| 5 | StrongBox vs TEE availability | 3.8, 11 | IT procurement to verify shortlisted device models support StrongBox for strongest key binding |
| 6 | Re-enrolment UX design | 5.5 | Employee-facing biometric enrolment flow needs careful UX design — employee performs a security-critical step without IT supervision |

---

*End of Document — OnSite SRD v0.2*
