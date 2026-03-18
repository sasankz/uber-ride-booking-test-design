# Sample Bug Reports

This document contains example bugs discovered while testing the rider ride-booking flow.

## BUG_01 — Fare estimate doubles after ride type change

**Severity:** High
**Priority:** High

**Environment**

* Android App
* Stable internet connection

**Preconditions**

* User logged in
* Pickup and destination selected

**Steps to Reproduce**

1. Enter pickup location
2. Enter destination location
3. Select **Uber Go** ride type
4. Change ride type to **UberXL**

**Expected Result**

Fare estimate should update based on selected ride type.

**Actual Result**

Fare estimate is displayed as **double the expected amount**.

**Impact**

Users may see incorrect pricing and cancel rides.


## BUG_02 — Login allows empty password

**Severity:** Critical
**Priority:** High

**Environment**

* Android App

**Steps to Reproduce**

1. Open login screen
2. Enter valid email address
3. Leave password field empty
4. Tap **Login**

**Expected Result**

System should display validation error:
"Password cannot be empty"

**Actual Result**

User is logged in successfully.

**Impact**

Major authentication security issue.

---

## BUG_03 — Ride cancellation button unresponsive

**Severity:** Medium
**Priority:** Medium

**Environment**

* Android App
* Ride already requested

**Preconditions**

* Driver assigned
* Driver not yet arrived

**Steps to Reproduce**

1. Tap **Cancel Ride**
2. Confirm cancellation

