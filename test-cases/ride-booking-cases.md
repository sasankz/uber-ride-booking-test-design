# Ride Booking Test Cases

These test cases validate the core ride-booking workflow of the rider application.

---

## TC_01 — Successful login

**Scenario:** TS_01

**Preconditions**

* Existing rider account

**Steps**

1. Open the app
2. Enter valid email or phone number
3. Enter valid password
4. Tap **Login**

**Expected**

* User is logged in
* Rider home screen loads

---

## TC_02 — Login fails with invalid credentials

**Scenario:** TS_02

**Steps**

1. Open the app
2. Enter invalid email or phone
3. Enter incorrect password
4. Tap **Login**

**Expected**

* Login rejected
* Error message shown to user

---

## TC_03 — Select pickup location

**Scenario:** TS_03

**Preconditions**

* User logged in

**Steps**

1. Tap pickup field
2. Search for an address or move map pin
3. Confirm pickup

**Expected**

* Pickup location is set
* Address appears in pickup field

---

## TC_04 — Enter destination

**Scenario:** TS_04

**Steps**

1. Tap destination field
2. Enter valid location
3. Select suggestion

**Expected**

* Destination set
* Route displayed on map

---

## TC_05 — Select ride type

**Scenario:** TS_05

**Preconditions**

* Pickup and destination selected

**Steps**

1. View available ride options
2. Select a ride type

**Expected**

* Selected ride option highlighted
* Fare estimate updates

---

## TC_06 — Fare estimate shown

**Scenario:** TS_06

**Steps**

1. Enter pickup location
2. Enter destination

**Expected**

* Fare estimate appears
* ETA for driver displayed

---

## TC_07 — Request ride

**Scenario:** TS_07

**Preconditions**

* Pickup, destination, and ride type selected

**Steps**

1. Tap **Confirm Ride**

**Expected**

* System begins searching for drivers
* Rider sees matching screen

---

## TC_08 — Change payment method

**Scenario:** TS_08

**Steps**

1. Open payment method section
2. Select another payment option

**Expected**

* Selected payment method updates

---

## TC_09 — Driver assigned

**Scenario:** TS_09

**Steps**

1. Request ride
2. Wait for matching

**Expected**

* Nearby driver assigned
* Driver details visible to rider

---

## TC_10 — Cancel ride before arrival

**Scenario:** TS_10

**Steps**

1. Tap **Cancel Ride**
2. Confirm cancellation

**Expected**

* Ride cancelled
* Confirmation displayed

---

## TC_11 — Driver arrival status

**Scenario:** TS_11

**Steps**

1. Driver reaches pickup

**Expected**

* Status updates to **Driver Arrived**
* Rider receives notification

---

## TC_12 — Trip start

**Scenario:** TS_12

**Steps**

1. Driver starts trip

**Expected**

* Rider app displays **Trip Started**

---

## TC_13 — Trip completion

**Scenario:** TS_13

**Steps**

1. Driver ends trip

**Expected**

* Ride marked **Completed**
* Final fare shown

---

## TC_14 — Payment processed

**Scenario:** TS_14

**Steps**

1. Trip completes

**Expected**

* Payment charged using selected method
* Receipt displayed
