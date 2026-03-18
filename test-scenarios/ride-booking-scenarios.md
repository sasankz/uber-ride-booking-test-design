# Ride Booking Test Scenarios

## Login

TS_01: Verify user can login with valid credentials.

TS_02: Verify login fails with invalid email ID, mobile number, or password.


## Location Selection

TS_03: Verify user can select pickup location using map or search.

TS_04: Verify user can enter a valid destination location.


## Ride Options

TS_05: Verify user can select ride type (Auto, Uber Go, Go Non AC, UberXL, Go Priority, Bike).

TS_06: Verify fare estimate is displayed after entering pickup and destination.


## Ride Request

TS_07: Verify user can request a ride only after selecting pickup, destination, and ride type.

TS_08: Verify user can change the payment method before confirming the ride.


## Driver Assignment

TS_09: Verify system assigns a nearby available driver after ride request.


## Ride Management

TS_10: Verify user can cancel the ride before driver arrival to avoid additional charges.

TS_11: Verify ride status updates when driver arrives at the pickup location.

TS_12: Verify trip status changes to "Trip Started" when driver begins the ride.

TS_13: Verify ride status updates to "Trip Completed" when driver ends the ride.


## Payment

TS_14: Verify payment is processed after ride completion.