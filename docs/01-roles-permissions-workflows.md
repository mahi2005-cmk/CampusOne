# CampusOne — Roles, Permissions & Module Workflows

**Document:** Stage 1 / Architecture — Part 1
**Status:** Planned (approved decisions, not yet implemented)
**Project:** CampusOne — University Student Services & Operations Portal

---

## 1. Approved Design Decisions

| # | Decision | Chosen option |
|---|---|---|
| D1 | Society review process | One-step review by the society's assigned Faculty Advisor (system role `reviewer`) |
| D2 | Request routing | Each request type is linked to one office; requests are routed automatically. Super Admin can change the mapping. |
| D3 | Equipment booking | No approval step. Booking is confirmed immediately if enough quantity is free. |
| D4 | Society positions | Stored as a relationship (`society_members`), not as a system role. Assigned only by Super Admin. |

---

## 2. User Model

### 2.1 System roles (one per user)

| Role | Who | How the account is created |
|---|---|---|
| `student` | University students | Self-registration |
| `office_staff` | Staff of a university office | Created by Super Admin and linked to one office |
| `reviewer` | Faculty Advisor / Finance reviewer | Created by Super Admin |
| `print_staff` | Campus print shop staff | Created by Super Admin |
| `super_admin` | System administrator | Created through seed data |

Public registration can only create `student` accounts. The backend ignores any role sent by the registration form.

### 2.2 Society positions (relationship, not a role)

A `student` may hold a position in a society: **President**, **Secretary** or **Treasurer**.

- One student account gives access to both Student Services and Society Management.
- The Society Management link appears only if the student has an active society position.
- A society can have only one active President, one Secretary and one Treasurer at a time.
- Only the Super Admin can create societies and assign or remove positions.

### 2.3 Account status

Super Admin can **deactivate** an account (for example, a staff member who has left). A deactivated user cannot log in, but their records and history remain. Users are deactivated, not deleted, so that request history stays correct.

---

## 3. Permission Matrix

Legend: ✅ allowed · 👁 view only · — no access
"Own" = only records the user created. "Office" = only requests routed to the staff member's office. "Assigned" = only societies the reviewer is assigned to.

### 3.1 Platform-level permissions

| Action | Student | Office Staff | Reviewer | Print Staff | Super Admin |
|---|:-:|:-:|:-:|:-:|:-:|
| Edit own profile, change password | ✅ | ✅ | ✅ | ✅ | ✅ |
| View own notifications | ✅ | ✅ | ✅ | ✅ | ✅ |
| Manage users and roles | — | — | — | — | ✅ |
| Manage departments and offices | — | — | — | — | ✅ |
| Manage request types (CRUD) and office mapping | — | — | — | — | ✅ |
| Manage societies (CRUD) and assign positions | — | — | — | — | ✅ |
| Manage equipment records (CRUD) | — | — | — | — | ✅ |
| Manage print price list | — | — | — | ✅ | 👁 |
| View system-wide summaries | — | — | — | — | ✅ |

### 3.2 Module 1 — Student Services

| Action | Student | Office Staff | Super Admin |
|---|:-:|:-:|:-:|
| Submit a request | ✅ | — | — |
| View requests | Own | Office | 👁 all |
| Upload or replace supporting documents | Own, only when Correction Required | — | — |
| Download supporting documents | Own | Office | — |
| Start review, approve, reject, request correction | — | Office | — |
| Resubmit after correction | Own | — | — |
| View status history and remarks | Own | Office | 👁 |

The Super Admin manages the setup but does not approve requests. Approval is the office's responsibility.

### 3.3 Module 2 — Society Management

| Action | President | Secretary | Treasurer | Reviewer | Super Admin |
|---|:-:|:-:|:-:|:-:|:-:|
| Edit society description and contact info | ✅ | — | — | 👁 | ✅ |
| View society members | ✅ | ✅ | ✅ | 👁 | ✅ |
| Add/remove general members (non-office-bearers) | ✅ | ✅ | — | — | ✅ |
| Create, edit, delete Draft events | ✅ | ✅ | — | — | — |
| Submit event proposal + budget | ✅ | — | — | — | — |
| Approve / reject / return proposal | — | — | — | Assigned | — |
| Cancel an event | ✅ | — | — | — | — |
| Book or cancel equipment | ✅ | ✅ | — | 👁 | 👁 |
| Record and edit expenses, upload receipts | — | — | ✅ | — | — |
| Verify or query an expense | — | — | — | Assigned | — |
| View event and financial summaries | ✅ | ✅ | ✅ | Assigned | 👁 |

### 3.4 Module 3 — Printing & Binding

| Action | Student | Print Staff | Super Admin |
|---|:-:|:-:|:-:|
| Place an order | ✅ | — | — |
| View orders | Own | All | 👁 all |
| Download the order PDF | Own | ✅ | — |
| Accept or reject an order | — | ✅ | — |
| Set final price | — | ✅ | — |
| Update progress (In Progress, Ready, Completed) | — | ✅ | — |
| Record payment | — | ✅ | — |

**Enforcement rule:** Every permission above is checked in the Express backend through middleware and database ownership checks. Hiding a button in React is only for convenience, never for security.

---

## 4. Module 1 — Student Services Workflow

### 4.1 Request routing (example seed data)

| Request type | Office | Required documents |
|---|---|---|
| NOC | Registrar Office | CNIC copy, reason letter |
| Bonafide Certificate | Registrar Office | CNIC copy |
| Character Certificate | Student Affairs Office | CNIC copy |
| Fee Verification | Accounts Office | Fee challan copy |

Super Admin can change this mapping and the list of required documents.

### 4.2 Status flow

```
Submitted ──(staff clicks "Start Review")──► Under Review
Under Review ──► Approved            (final)
Under Review ──► Rejected            (final, remark required)
Under Review ──► Correction Required (remark required)
Correction Required ──(student resubmits)──► Submitted
```

### 4.3 Real-life rules

1. **Tracking number** format: `SR-2026-000123` (prefix, year, running number). It is unique and never reused.
2. **One active request per type:** A student cannot submit a second NOC while an earlier NOC is still Submitted, Under Review or Correction Required. This prevents duplicate work for the office.
3. **"Start Review"** is a deliberate staff action. This lets the student see that someone has actually picked up the request, so the status is not left as Submitted forever.
4. **Remarks are mandatory** for Rejected and Correction Required, so the student always knows why.
5. **Approval remark tells the student what happens next in the real world**, for example: *"Approved. Collect your certificate from Registrar Office, Room 12, after 2 working days. Bring your original CNIC."* CampusOne tracks the request; the paper certificate is still issued by the office.
6. **Correction keeps history:** The old documents and remarks are not erased. Each resubmission adds a new history entry.
7. **Final means final:** Approved and Rejected requests cannot be edited. If rejected, the student submits a new request.
8. **Nothing is deleted:** Requests are never deleted; status history is the audit trail.

---

## 5. Module 2 — Society Management Workflow

### 5.1 Event status flow

```
Draft ──(President submits)──► Submitted
Submitted ──► Approved
Submitted ──► Rejected            (final, remark required)
Submitted ──► Returned for Changes (remark required)
Returned for Changes ──(edit + resubmit)──► Submitted
Approved ──(after event date, President marks)──► Completed
Draft / Submitted / Approved ──(President)──► Cancelled
```

### 5.2 Real-life rules

1. **CRUD on events:** Draft events can be created, edited and deleted freely. Once submitted, an event is never deleted; it can only be Cancelled, so the review record is kept.
2. **Event date** must be in the future when submitted. A reasonable minimum notice (for example 3 days) is configurable.
3. **Approved budget is locked.** The reviewer may approve a lower amount than requested (a common real practice), with a remark. After approval, the date, venue and budget cannot be edited, because the reviewer approved those specific details. Major changes require cancelling and submitting a new proposal.
4. **Equipment can only be booked for an Approved event**, and only within that event's date and time.
5. **Expenses can only be recorded for Approved or Completed events.** Each expense needs an amount, date, description and a receipt file.
6. **Over-budget is shown, not hidden.** If recorded expenses exceed the approved budget, the system still records them, but shows a red "Over budget by Rs. X" warning to the society and the reviewer. In real life overspending happens, and it must be visible for accountability.
7. **Expense verification:** The reviewer can mark each expense **Verified** or **Queried** (with a remark). A Queried expense can be corrected by the Treasurer. Verified expenses are locked.
8. **Cancelling an event** automatically releases its equipment bookings.

### 5.3 Budget calculation

```
Remaining Budget = Approved Budget − Sum of all recorded expenses for that event
```

Example: Approved Rs. 20,000 − Expenses Rs. 16,500 = Remaining Rs. 3,500.
The value is calculated from the database each time, not stored separately, so it can never go out of sync.

### 5.4 Equipment availability check

Each equipment record has a **total quantity** (for example: Projector = 2, Chairs = 150, Sound System = 1).

Two bookings **overlap** when:

```
existing.start_time < new.end_time  AND  new.start_time < existing.end_time
```

A new booking is allowed only if:

```
requested quantity ≤ total quantity − sum of quantity in overlapping active bookings
```

Example: 150 chairs. Society A booked 100 chairs from 10:00 to 13:00. Society B asks for 80 chairs from 12:00 to 15:00. The times overlap, so only 50 are free, and the request is refused with the message "Only 50 available in this time slot". Society B can request 50 or choose another time.

The check and the insert are done inside one database transaction so two societies cannot take the same last item at the same moment.

---

## 6. Module 3 — Printing & Binding Workflow

### 6.1 Order status flow

```
Submitted ──► Accepted ──► In Progress ──► Ready ──► Completed
Submitted ──► Rejected (reason required, e.g. "File is password-protected")
```

### 6.2 Payment status (derived from recorded payments)

```
amount_paid = 0                      → Unpaid
0 < amount_paid < final_price        → Partially Paid
amount_paid ≥ final_price            → Paid
```

### 6.3 Price calculation

Configurable price list (example):

| Item | Rate |
|---|---|
| Black & White, per page side | Rs. 5 |
| Colour, per page side | Rs. 20 |
| Spiral binding, per copy | Rs. 80 |
| Tape binding, per copy | Rs. 50 |
| No binding | Rs. 0 |

```
Pages selected   = number of pages in the chosen page range
Printing cost    = Pages selected × rate (B&W or Colour) × copies
Binding cost     = binding rate × copies
Estimated price  = Printing cost + Binding cost
```

Example: Pages 1–40, B&W, 3 copies, spiral binding → (40 × 5 × 3) + (80 × 3) = 600 + 240 = **Rs. 840**.

Double-sided printing changes the sheet count, not the per-side price. This matches how most campus shops charge.

### 6.4 Real-life rules

1. **PDF only**, with a size limit (for example 20 MB). The server reads the real page count of the PDF, and the page range is validated against it (pages 1–40 of a 30-page file is refused).
2. The estimate is shown to the student **before** submission and is clearly labelled "Estimated".
3. **Final price is set by staff** when accepting. If it differs from the estimate, a remark is required (for example "Extra charge for A3 diagrams") and the student is notified.
4. **Order cannot be marked Completed unless payment status is Paid.** In real life the student pays at the counter before collecting.
5. Rejected and Completed orders are final and kept as history.
6. Order number format: `PO-2026-000045`.

---

## 7. Notifications (in-app only)

| Event | Who is notified |
|---|---|
| Request routed to office | Office staff of that office |
| Request status changed (Under Review, Approved, Rejected, Correction Required) | Student |
| Request resubmitted | Office staff |
| Event proposal submitted / resubmitted | Assigned reviewer |
| Proposal approved, rejected or returned | President and Secretary |
| Expense queried | Treasurer |
| Equipment booked or released | President and Secretary |
| New print order | Print staff |
| Print order accepted (with final price), rejected or Ready | Student |

---

## 8. File Access Rules

| File | Who can download |
|---|---|
| Request supporting documents | Owning student, staff of the routed office |
| Expense receipts | Society office-bearers of that society, assigned reviewer |
| Print PDFs | Owning student, print staff |

Files are stored outside the public web folder and are served only through an authenticated API route that runs these checks.

---

## 9. Out of Scope (reconfirmed)

Official certificate issuance, online payments, printer integration, SMS/WhatsApp/email, ERP or official student database integration, AI features. These are handled manually in the real world and are outside CampusOne.
