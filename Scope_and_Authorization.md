# Scope and Authorization Statement

**Client:** QuickLend Financial (fictional lender)
**System under review:** QuickLend staging copy (non-production, isolated test environment)
**Prepared and signed by:** Aleeza Khan, Intern, Ezitech
**Date:** 20 December 2026
**Status:** Authorized before any testing begins. No test activity may start before this date.

## 1. Purpose

This document authorizes and defines the boundaries for a security review of QuickLend Financial's staging environment. It is the first deliverable in this engagement and exists to ensure all testing is authorized, isolated and ethical before any technical work starts.

## 2. Lab-Only Testing Rule

All testing under this engagement is performed **only** on one of the following:

- My own personal laptop
- My own isolated virtual machine or container (VirtualBox VM / Docker lab that I control)
- A free, legal security practice platform (for example, OWASP Juice Shop, TryHackMe, or PortSwigger Web Security Academy)

Testing is **never** performed on:

- Ezitech's own systems or infrastructure
- QuickLend Financial's real, production, or any other actual systems
- Any real website, network, or service not owned by the tester or not covered by this specific authorization

## 3. Sample Data

All data used during testing — borrower names, loan amounts, account numbers, identification numbers, contact details — is **synthetic and self-generated** by the tester. No real person's data, and no real QuickLend customer data, is used, stored, or referenced at any point in this engagement.

## 4. In-Scope Controls

The following control areas are in scope for this review, to be tested against the staging copy:

- Authentication and access control
- Input validation (injection, cross-site scripting)
- Session management
- Data encryption in transit and at rest (as simulated in the lab)
- Logging and monitoring

## 5. Out of Scope

- Any production system belonging to QuickLend Financial or any real lender
- Any Ezitech-owned system or infrastructure
- Any third-party or external service not explicitly listed in Section 2
- Denial-of-service testing
- Social engineering or physical security testing
- Any system or network not owned or controlled by the tester

## 6. Evidence Recording

Evidence of testing is recorded as:

- Dated screenshots of each test performed and its result
- Markdown write-ups describing the test, payload or method used, and outcome
- All evidence stored in this repository under version control, with commit timestamps serving as an additional dated record

## 7. Authorization

This statement is authorized and dated prior to any test activity under this engagement. By committing this document, the tester confirms acceptance of the scope, boundaries and rules defined above.

**Signed:** Aleeza Khan
**Role:** Tester (Intern)
**Date:** 20 December 2026