# Week 9 Answers

## 1. Why does Booking have `eventId` but Event has no `bookingIds`?

A column can only hold one value, so an event cannot store a list of bookings. Each booking stores its one event in `eventId`. The "many" side always holds the foreign key.

## 2. Why keep `booked`?

It is faster than counting bookings every time, and the seat check is simple. The code must update `booked` in the same transaction every time a booking is created or deleted.

## 3. `prisma migrate dev` vs `prisma generate`

`migrate dev` creates the SQL and runs it, so it changes the database. `generate` only rebuilds the TypeScript client and does not touch the database.

## 4. 1 query vs 21 queries

This is the N+1 problem: 1 query for the events, then 1 more for each event's bookings. `include` loads everything in one go: `prisma.event.findMany({ include: { bookings: true } })`.

## 5. Two students book the last seat

With read-check-update, both read "1 seat left", both pass the check, and both book, so two seats are sold. With `updateMany`, the check and the update happen together in the database, so the second request finds no seat left and gets a 409.
