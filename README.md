# Transaport-Fee-Management-System
# Campus Transport Fee Payment System

**FAST-NUCES Karachi · Introduction to OOP (BFT-3A) · Fall 2026 · Individual project**
Student: Rumaisa (25K-5711) · Instructor: Muhammed Khalid

> All payments in this project are **simulated (sandbox)**. No real money is involved.

---

## 1. What is this project?

A web application that replaces the paper **bank-challan process** for the university point-bus (transport) fee.

Today a student collects a challan, stands in a bank queue, brings back a stamped copy, and the office checks it by hand before issuing a paper card. This system lets the student do everything online and gives the office and bus staff a reliable, real-time view of who has paid.

## 2. The problem it solves

| # | Problem today | How the system fixes it |
|---|---|---|
| P1 | Long queues at the office and bank | Pay online from a phone |
| P2 | Lost or damaged stamped challans | Instant e-receipt and payment history |
| P3 | Late-fee disputes | Late fee is calculated automatically by the office's rule and shown before paying |
| P4 | No quick view of who paid per route | Route-wise paid / unpaid list and defaulters report (CSV export) |
| P5 | Paper cards are easy to copy | Digitally signed bus pass that bus staff verify on the bus |

## 3. Users and features

**Student**
- Sign up and log in with roll number (format `24K-1234`)
- Choose a route and pickup stop
- See fee, due date, and late fee before paying
- Pay by card, mobile wallet (OTP) or Raast QR (simulated)
- E-receipt, digital bus pass, payment history
- Change route in the middle of the semester

**Transport office**
- Manage routes, stops, buses and fees
- Set semester dates, due date and late-fee rule (none, flat, per day with cap, percentage, with grace days)
- Verify payments against the payment service, give refunds
- Route-wise paid / unpaid list, semester collection report, defaulters list
- Rider reports, audit log, backup and restore

**Bus staff**
- Choose their bus and check a pass code: green "Valid" or red "Not valid" with the exact reason
- Report a student riding without a valid pass

## 4. The two hard problems

### Constraint A: never charge twice, never mark "paid" without money

The risky case is when the payment service takes the money but the response times out. The design uses six rules:

1. **Reserve before calling the bank.** The payment is saved as `processing` and the invoice is locked first.
2. **One active payment per invoice.** A double click or a second tab gets the same payment back, with no second charge.
3. **Idempotency key.** The gateway never processes the same key twice.
4. **Timeout means unknown, not failed.** Status becomes `pending_confirmation`; the student is not marked paid and sees "do not pay again".
5. **Learn the truth from the bank.** A signed webhook (HMAC-SHA256) or a reconciliation query every 15 s settles it. Paid only if the captured amount equals the invoice total. If the bank never received the request after 60 s, the payment is marked failed.
6. **Safety net.** If money is ever captured for a fee that is already settled, it is marked `duplicate` and refunded automatically.

Payment states: `processing → succeeded | pending_confirmation → succeeded / reversed / failed`, plus `needs_review`, `duplicate`, `refunded`. Only `succeeded` gives a receipt and a pass.

### Constraint B: fair route change

The difference is **prorated by calendar days** (the change day counts as a day on the new route):

```
totalDays     = days from semester start to end (inclusive)
remainingDays = days from change date to semester end (inclusive)
credit        = round(feePaid   × remainingDays / totalDays)
charge        = round(newFee    × remainingDays / totalDays)
difference    = charge − credit
```

- `difference > 0`: student pays the difference; the old pass is revoked and a new one issued after payment is confirmed.
- `difference ≤ 0`: switch happens immediately; a negative difference becomes a refund request for the office.

Worked example (semester 18 Aug – 20 Dec 2026 = 125 days):

| Change | Date | Remaining | Credit | Charge | Result |
|---|---|---|---|---|---|
| R1 (Rs 32,000) → R3 (Rs 40,000) | 19 Oct 2026 | 63 / 125 | Rs 16,128 | Rs 20,160 | Student pays **Rs 4,032** |
| R3 (Rs 40,000) → R5 (Rs 26,000) | 3 Nov 2026 | 48 / 125 | Rs 15,360 | Rs 9,984 | Refund of **Rs 5,376** |

## 5. Digital bus pass

Pass code format: `TFP1.<payload>.<signature>`
The signature is the first 128 bits of HMAC-SHA256 of the payload. Bus staff validation checks, in order, and stops at the first failure:

format → signature → pass exists → not revoked → current semester → not expired → already valid → bus serves the pass's route

An old pass is rejected immediately after a route change, even though its signature is still genuine.

## 6. Design overview

- **Architecture:** layered. Presentation (screens per role) → Service layer (all business rules, no UI code) → Data layer (transactional store with rollback) → External payment service (PayFake sandbox).
- **Technology:** HTML5, CSS3, JavaScript (ES2020). No framework, no build step, no npm packages.
- **Database:** browser `localStorage` behind a small transactional store (journal + rollback). In production this would move to Node.js + PostgreSQL with a UNIQUE index on the idempotency key and row locks on the invoice.
- **Payment service:** built-in mock gateway that can force success, decline, timeout-after-debit, reversal and lost requests.
- **Security:** salted SHA-256 password hashes (1,000 iterations), same error for unknown ID and wrong password, lock after 5 failed logins in 15 minutes, role checks in the service layer, HTML-escaped output, card numbers and CVCs never stored.

## 7. Testing

24 automated test cases cover all 9 scenarios in the assignment brief, including:

| Scenario | Examples |
|---|---|
| Correct fee before due date | TC-01 |
| Late fee after due date | TC-02, TC-03 |
| Money deducted, then timeout | TC-04, TC-05, TC-06 |
| Double click on Pay | TC-07, TC-08 |
| Route change mid-semester | TC-09, TC-10 |
| Expired / fake / wrong-route pass | TC-11, TC-12, TC-13 |
| Wrong password / unregistered roll number | TC-14, TC-15 |
| Office changes fee while student is paying | TC-16 |
| 200 students pay in the first hour | TC-17 |

Load test result: 200 / 200 payments succeeded, 0 double charges, p95 response 540 ms (target: under 2 s), even when 10% of payments time out after the money is deducted.

## 8. Documentation (SDLC deliverables)

| Phase | Document |
|---|---|
| 1. Planning | `D1_Project_Plan.pdf` |
| 2. Requirements | `D2_Software_Requirements_Specification.pdf` |
| 3. Design | `D3_Design_Document.pdf` |
| 4. Implementation | `D4_Code_and_README.pdf` |
| 5. Testing | `D5_Test_Report.pdf` |
| 6. Deployment | `D6_Deployment_and_User_Guide.pdf` |
| 7. Maintenance | `D7_Maintenance_Plan.pdf` |

## 9. Limitations and future work

- Prototype data lives in each browser's storage; a production version needs a server and database.
- Payments are simulated; a real deployment would connect a bank, wallet or Raast gateway.
- Planned improvements: server back end with a real gateway, camera QR scanning with offline pass checks, and email/SMS reminders with instalment payments.

## 10. AI use note

Parts of the code and the first drafts of the documents were produced with the help of an AI assistant (Claude). All code was reviewed, run and tested by the author.
