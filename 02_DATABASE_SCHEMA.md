# JCC OS – Software Requirements Specification

Version: 1.0 Draft  
Status: Ready for Development Planning

## 1. Product Definition

JCC OS is an Operations Management Platform for JCC China.

It is not a CRM, hotel reservation system, accounting system, or restaurant management system.

## 2. Core Goals

- No booking should be forgotten.
- No operational task should be forgotten.
- Every active item must have a current responsible party.
- The system should remember deadlines instead of people.
- Sensitive data must not be stored longer than necessary.
- Employees should see what they need to do now.

## 3. Roles

### Owner

There is one Owner.

Owner can:

- Create/disable users.
- Assign roles.
- View all bookings.
- View all tasks.
- Override workflow restrictions.
- Access settings.
- View audit history.
- Manage hotels and notification rules.

### Manager

Manager can:

- Create Draft Bookings.
- Convert Drafts to Active Bookings.
- Edit bookings they created.
- Communicate with customers.
- Create tasks.
- View all tasks.
- Close incomplete bookings after explicit warning.

Manager cannot:

- View bookings created by other managers.
- Create users.
- Modify permissions.
- Access system-wide statistics unless Owner allows.

### Booking Employee

Booking Employee can:

- View assigned bookings only.
- Prepare hotel WeChat packages.
- Communicate with hotel through WeChat.
- Upload confirmations.
- Upload payment links and expiry times.
- Request new payment links.
- Handle booking modifications/cancellations with hotel.

Booking Employee cannot:

- Contact customers.
- View unrelated bookings.
- Close incomplete bookings if required documents are missing.

### Task Employee

Task Employee can:

- View assigned tasks.
- Accept public tasks.
- Complete tasks.
- Upload task files.
- Add internal comments.
- Submit issues/improvements/lessons.

## 4. Booking Model

Every booking starts as a Draft.

A Draft may contain incomplete data and does not start hotel workflow.

When required data is sufficient, a Manager converts the Draft to an Active Booking.

Active Bookings are assigned to one Booking Employee.

## 5. Booking Fields

- Linked phone contact, optional.
- Full guest name.
- Phone number.
- Country, automatically detected from phone prefix when possible.
- Email.
- Hotel.
- Room Items.
- Passport image.
- Credit card image/details OR No Credit Card flag.
- Internal notes.
- Hotel notes.

If a contact is linked, this replaces the need for an internal nickname and implies WhatsApp exists.

Client WeChat is not part of MVP because only very few customers use it.

## 6. Hotels

Default hotel is Shangri-La Guangzhou.

The system must support additional hotels.

Hotel configuration should be minimal in MVP:

- Hotel name.
- Active/inactive.
- Default flag.
- Room types.

Hotel contact profiles are not needed because hotel communication happens in dedicated WeChat groups.

## 7. Room Items

A booking may contain multiple room items.

Each Room Item includes:

- Hotel.
- Room type.
- Quantity.
- Check-in date.
- Check-out date.
- Extra bed: yes/no.
- Notes.

The system must not assume all rooms in one booking are identical.

## 8. Hotel WeChat Package

The system prepares an English package for the Booking Employee to send in the hotel WeChat group.

It includes only hotel-relevant data:

- Guest full name.
- Email.
- Hotel.
- Stay dates.
- Room items.
- Extra bed.
- Hotel notes.
- Passport image.
- Credit card or indication that payment link is required.

It must not include:

- Internal notes.
- Customer phone unless explicitly needed.
- Manager notes.
- WhatsApp/internal contact name.

## 9. Payment Link Workflow

If customer does not provide credit card:

1. Manager marks No Credit Card Provided.
2. Booking Employee sends booking to hotel.
3. Hotel returns temporary confirmation plus payment/credit-card link.
4. Booking Employee uploads:
   - temporary confirmation,
   - payment link,
   - expiry date/time.
5. Manager receives notification.
6. Manager sends the link to the customer.
7. System monitors expiry.
8. If link is close to expiry, Manager is reminded to check with customer.
9. If expired and not completed, Booking Employee is prompted to request a new link.
10. New link is added to the same booking case.

A booking without customer credit card completion cannot be completed unless Manager overrides or booking is cancelled/rejected/waitlisted.

## 10. Waiting List

If hotel is fully booked, booking status becomes Waiting List.

The case remains active.

The system continues reminders until resolved.

## 11. Booking Modifications

All modifications stay inside the same Booking Case.

Do not create a new case for changes.

Examples:

- Add room.
- Change dates.
- Change room type.
- Add/remove extra bed.
- Replace passport.
- Change hotel.

Timeline records all changes.

## 12. Cancellations

If an active booking is cancelled by customer:

1. Manager requests cancellation.
2. Booking Employee cancels with hotel.
3. Booking Employee uploads cancellation confirmation.
4. Manager is notified.
5. Booking can close.

Cancellation policy:

- Up to 14 days before exhibition: normally free.
- After that: normally full charge unless special reason/hotel approval.
- If customer is valuable, Owner/Manager may replace the booking with another guest to avoid cancellation fee.

## 13. Files

Passport:

- Latest passport only.
- Uploading new passport deletes previous passport image.
- Timeline records replacement.

Credit card:

- Stored temporarily only.
- Deleted automatically when booking closes.
- Never archived.

Hotel confirmations:

- Stored and archived with booking.

## 14. Tasks

Tasks can be:

- Public: visible to eligible employees, first to accept owns it.
- Assigned: assigned to specific employee(s).

Fields:

- Title.
- Description.
- Priority.
- Deadline.
- Reminder rules.
- Assignee(s).
- Attachments.
- Internal comments.

Priorities:

- Normal.
- High.
- Urgent.
- Emergency.

Emergency tasks require strong/persistent push notification where supported.

## 15. Improvement Center

Employees may submit:

- Operational Issue: needs current attention.
- Improvement Suggestion: idea for current/future operations.
- Lesson Learned: for post-event review.

Managers may convert items into tasks.

## 16. Dashboard

Home screen is simple.

Main options:

- Bookings.
- Tasks.
- Improvements / Issues.
- Requires Attention.

Owner sees everything.

Managers see their own booking action items and all task/improvement action items.

Employees see only their actionable work.

## 17. Notifications

Must include real phone push notifications, not only in-app messages.

Every notification has:

- recipient,
- related case,
- priority,
- created time,
- read status,
- resolved status.

Action-required notifications stay visible until resolved.

## 18. Timeline / Audit

Every important action creates immutable timeline entry:

- Created.
- Converted from draft.
- Assigned.
- Sent to hotel.
- Confirmation uploaded.
- Payment link uploaded.
- Link sent to customer.
- Passport replaced.
- Booking modified.
- Cancelled.
- Closed.
- Credit card deleted.
- User/permission changes.

## 19. Manager Override

Employees cannot close incomplete bookings.

Managers may close incomplete bookings only after warning modal lists missing required items and manager explicitly confirms.

## 20. Archive

Bookings are archived after completion.

Archive retention: 3 years.

Credit-card data is never archived.
