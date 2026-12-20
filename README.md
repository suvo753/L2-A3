# EventHive — Event Management & Ticket Booking Database

> **B8A3 · Assignment 3 · PostgreSQL Database Design & SQL Queries**

## Project Overview

EventHive is a PostgreSQL database project for an event management and ticket booking platform.

It stores users, events and bookings, and answers practical questions such as which events have never received a booking, how many tickets have been sold, and how much revenue each popular event has generated.

The project demonstrates relational database design using primary keys, foreign keys, constraints and relationships, together with four SQL query concepts: INNER JOIN, NOT EXISTS, filtering and grouping.

---

## Design Considerations

- The database contains three tables: `users`, `events` and `bookings`.
- A user can have the role of `attendee` or `organizer`. The default role is `attendee`.
- An organizer can organize multiple events, but each event belongs to one organizer.
- Both attendees and organizers can book events, but an organizer cannot book their own event.
- One user can book the same event more than once.
- One booking can reserve multiple tickets.
- Cancelled bookings remain in the booking history.
- Confirmed bookings reduce available seats, while cancelled bookings restore the reserved seats.
- Available seats must always remain between zero and the event's total capacity.
- The booking total is calculated using the ticket price at the time of booking. Later price changes do not affect previous booking totals.
- Ticket prices and booking totals use two decimal places.
- User passwords are stored as hashed values, never as plain text.
- All three tables contain automatically populated `created_at` and `updated_at` timestamps.
- SQL keywords are written in uppercase, and table aliases are used to make queries readable.

---

## Database Tables

### Users Table

Stores the information of registered users, including attendees and organizers.

**Attributes:**

- `id` — Primary Key, auto-generated
- `name` — Required
- `email` — Unique and Required
- `password` — Required, hashed password
- `role` — Required, default `attendee`; allowed values: `attendee`, `organizer`
- `created_at` — Automatically populated timestamp
- `updated_at` — Automatically populated timestamp

### Events Table

Stores the information of events organized by users.

**Attributes:**

- `id` — Primary Key, auto-generated
- `title` — Required; different events can share the same title
- `description` — Required
- `category` — Required
- `date` — Required, date and time
- `location` — Required
- `total_seats` — Required, must be greater than zero
- `available_seats` — Required, between zero and `total_seats`
- `price` — Required, zero or greater, two decimal places
- `organizer_id` — Foreign Key referencing `users.id`, Required
- `created_at` — Automatically populated timestamp
- `updated_at` — Automatically populated timestamp

### Bookings Table

Stores every ticket booking and cancellation history. It connects users with events.

**Attributes:**

- `id` — Primary Key, auto-generated
- `event_id` — Foreign Key referencing `events.id`, Required
- `attendee_id` — Foreign Key referencing `users.id`, Required
- `tickets_booked` — Required, must be greater than zero
- `total_price` — Required, two decimal places; calculated using the ticket price at booking time
- `status` — Required, default `confirmed`; allowed values: `confirmed`, `cancelled`
- `created_at` — Automatically populated timestamp
- `updated_at` — Automatically populated timestamp

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|---|---|---|
| User → Events | 1:N | N:1 | An organizer can organize zero or more events. Each event belongs to one organizer. |
| User → Bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings | 1:N | N:1 | An event can receive zero or more bookings. Each booking belongs to one event. |
| Users ↔ Events | M:N | M:N | A user can attend many events, and an event can have many attendees. The `bookings` table manages this relationship. |

---

## ERD

**EventHive Entity Relationship Diagram**

[View EventHive ERD] https://drawsql.app/teams/md-suvo/diagrams/3

The ERD contains three tables: `users`, `events` and `bookings`. It shows their fields, primary keys, foreign keys, data types and relationships.

---

## queries.sql Explanation

All four required PostgreSQL queries are written in the `queries.sql` file, in the specified order. Each query is labelled with a comment.

### Query 1: Booking History — INNER JOIN

**Requirement:**

Show every booking with the attendee's name, event title, ticket quantity, original booking total and booking status. Include cancelled bookings and sort by booking ID in ascending order.

**Explanation:**

The `bookings` table is joined with the `users` table using `attendee_id` and with the `events` table using `event_id`.

Both relationships use `INNER JOIN`.

The query returns booking details along with the related user and event information. Cancelled bookings are also included because there is no status filter.

The result is sorted by booking ID from lowest to highest.

### Query 2: Events with No Booking History — NOT EXISTS

**Requirement:**

Find events that have never received any booking, including events with no confirmed or cancelled booking history.

**Explanation:**

The outer query selects events from the `events` table.

The subquery checks whether any booking exists for each event by matching `bookings.event_id` with `events.id`.

`NOT EXISTS` returns an event only when no matching booking record is found.

An event with only cancelled bookings is not included because it still has booking history.

The result is sorted by event ID in ascending order.

### Query 3: Available Tech Events — WHERE

**Requirement:**

Find tech events with at least one available seat and a starting date on or after 1 February 2027 at 09:00 in Dhaka.

**Explanation:**

The query uses the `WHERE` clause with multiple conditions connected by `AND`.

- The event category must be `tech`.
- The event must have more than zero available seats.
- The event date must be on or after `2027-02-01 09:00:00+06`.

The fixed date and time ensure that the query produces consistent results regardless of the day it is executed.

Finally, `ORDER BY` sorts the events by their starting date and then by event ID, both in ascending order.

### Query 4: Ticket Sales and Revenue — GROUP BY and HAVING

**Requirement:**

Show events with more than two confirmed bookings, including the number of confirmed bookings, total tickets sold and total revenue.

**Explanation:**

The query joins the `events` and `bookings` tables using the event ID.

The `WHERE` clause filters the bookings and keeps only records with `confirmed` status. Cancelled bookings are excluded from ticket sales and revenue.

`GROUP BY` groups the records by event ID and title. Grouping by event ID keeps different events separate even when they have the same title.

The aggregate functions calculate:

- `COUNT(b.id)` — Number of confirmed bookings.
- `SUM(b.tickets_booked)` — Total tickets sold.
- `SUM(b.total_price)` — Total revenue from confirmed bookings.

The `HAVING` clause keeps only events with more than two confirmed bookings.

The final result is sorted by revenue from highest to lowest. If two events have the same revenue, the smaller event ID appears first.

---

## Key Features

- Three-table relational database design.
- Primary keys and foreign keys for valid relationships.
- UNIQUE, NOT NULL, DEFAULT and CHECK constraints.
- One-to-many relationships and many-to-many attendance through bookings.
- Multiple tickets in a single booking.
- Booking history retains cancelled records.
- Available seat management for confirmed bookings and cancellations.
- Original booking totals remain unchanged after ticket price updates.
- Use of INNER JOIN, NOT EXISTS, WHERE, GROUP BY, HAVING, COUNT and SUM.
- Four PostgreSQL queries following the exact required output column names.

---

## Viva Video

**Assignment:** B8A3 — EventHive Database Design & SQL Queries

**Video Link:** https://drive.google.com/file/d/1YiX-LaPi5a1ey7MXpu2vPMHFSit2OI0b/view or 
 https://drive.google.com/file/d/1b1w64zBZIqnr21xaWYWPEaaz6-HYqMVR/view  or 
 https://drive.google.com/file/d/1PbgCZkvAGrZMWnF5GAl7caizNACrsX3E/view or 
 https://drive.google.com/file/d/1x3L8NgZjpriLWnI-SAGc7nAUgzzu30Fx/view?usp=sharing 

The viva video covers all four required topics:

1. Primary Keys
2. Foreign Keys
3. WHERE vs HAVING
4. INNER JOIN vs LEFT JOIN

---

## Conclusion

EventHive demonstrates how a ticket booking platform can be designed using a relational PostgreSQL database.

The project uses three connected tables to manage users, events and bookings while maintaining data integrity through database constraints and relationships.

The four SQL reports demonstrate how relational queries can retrieve booking history, identify events without booking history, filter available tech events and calculate ticket sales and revenue.

This project provides practical experience in PostgreSQL database design, relational modelling and SQL reporting.