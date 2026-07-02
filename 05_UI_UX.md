# JCC OS – Operational Scenarios

## Booking Complete

Customer sends all required data. Manager creates draft, converts to booking, employee sends to hotel, confirmation is uploaded, manager sends to customer, booking closes.

## Missing Passport

Draft can exist without passport. Active booking should require passport unless manager explicitly overrides.

## Missing Credit Card

Booking continues with No Credit Card flag. Employee expects payment link from hotel.

## Payment Link Expires

System alerts Manager. If customer did not complete, Booking Employee requests new link from hotel.

## Hotel Fully Booked

Booking moves to Waiting List.

## Customer Adds Room

Same booking case. Add Room Item. Employee requests modification.

## Multiple Room Types

Same booking contains multiple Room Items.

## Customer Cancels

Cancellation workflow. 14-day rule. Possible replacement booking.

## New Passport

Uploading new passport deletes old file.

## Wrong Confirmation

Manager rejects confirmation and sends case back to employee.

## Employee Unavailable

Owner reassigns active bookings.

## Manager Override

Manager can close incomplete case only after explicit warning.

## Draft Abandoned

Manager receives reminder after configurable period.

## Emergency Task

Persistent push notification until acknowledged.

## Operational Issue

Employee reports issue. Manager may convert to task.
