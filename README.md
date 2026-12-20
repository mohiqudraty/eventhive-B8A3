# EventHive Event Booking System

## Project Overview
EventHive is a PostgreSQL database project for an event management and ticket booking platform.  
It stores users (attendees and organizers), events, and bookings, and answers practical questions such as full booking history, which events have never been booked, which upcoming tech events still have available seats, and how much revenue popular events have earned.

The project demonstrates relational database design (primary keys, foreign keys, constraints, and business rules) together with the four core SQL query types: joins, existence checks, filtering, and grouping.

---

## Design Considerations
- The database has three tables: `users`, `events`, and `bookings`.
- Both `attendee` and `organizer` roles can book tickets, while an organizer can only book tickets for events run by someone else.
- A user can book the same event more than once, and one event can be booked by many users.
- A booking reserves at least one ticket and keeps its `total_price` snapshot as calculated at the time of booking (`tickets_booked * price`). Later ticket price changes do not affect earlier bookings.
- A confirmed booking reduces `available_seats` by the number of tickets booked (rejecting bookings when seats are insufficient), and cancelling a booking restores those seats while keeping the record in booking history.
- `available_seats` starts equal to `total_seats` and always stays between `0` and `total_seats`, inclusive.
- Passwords are stored as hashes, never as plain text.
- Every table has an `id` primary key and automatically populated `created_at` and `updated_at` timestamps, with `updated_at` refreshed whenever a row changes.
- SQL keywords are written in UPPERCASE and every table uses a short alias to keep the queries readable.

---

## Database Tables

### Users Table
Stores the accounts of people who organize or attend events.

Attributes:
- `id` (Primary Key, auto-generated)
- `name` (required)
- `email` (Unique, required)
- `password` (required, hashed)
- `role` (`attendee` or `organizer`, default `attendee`, required)
- `created_at`, `updated_at`

---

### Events Table
Stores the scheduled events created by organizers.

Attributes:
- `id` (Primary Key, auto-generated)
- `title` (required, not unique because different events can share a title)
- `description` (required)
- `category` (required)
- `date` (required, date and time with timezone)
- `location` (required)
- `total_seats` (required, greater than 0)
- `available_seats` (required, between 0 and `total_seats`, starts equal to `total_seats`)
- `price` (required, 0 or more, two decimal places)
- `organizer_id` (Foreign Key referencing `users.id`, required)
- `created_at`, `updated_at`

---

### Bookings Table
Stores every ticket reservation made by a user for an event. It links `users` and `events`.

Attributes:
- `id` (Primary Key, auto-generated)
- `event_id` (Foreign Key referencing `events.id`, required)
- `attendee_id` (Foreign Key referencing `users.id`, required)
- `tickets_booked` (required, at least 1)
- `total_price` (required, 0 or more, two decimal places, fixed at booking time)
- `status` (`confirmed` or `cancelled`, default `confirmed`, required)
- `created_at`, `updated_at`

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User → Events | 1:N | N:1 | An organizer can run zero or more events. Each event has one organizer. |
| User → Bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings | 1:N | N:1 | An event can receive zero or more bookings. Each booking is for one event. |
| Users ↔ Events (Attendance) | M:N | M:N | A user can attend many events and an event can have many attendees. The `bookings` table sits in the middle and stores booking details such as ticket quantity, total price, and status. The organizer relationship is separate. |

---

## ERD
[EventHive ERD on DrawSQL](https://drawsql.app/teams/mohammad-mohiuddin/diagrams/eventhive-erd)

---

## queries.sql Explanation

All four queries are written in [queries.sql](queries.sql), in order, and each one is labelled with a comment.

---

### Query 1: INNER JOIN
Requirement:  
Return the booking ID, attendee's name, event ID, event title, ticket quantity, original booking total, and status for every booking, including cancelled bookings, ordered by booking ID ascending.

Explanation:  
The `bookings` table is joined to `users` through `attendee_id` and to `events` through `event_id`, both using `INNER JOIN`.  
Because every booking references a valid user and a valid event via foreign keys, all bookings (both `confirmed` and `cancelled`) are returned, sorted by `b.id ASC`.

---

### Query 2: NOT EXISTS
Requirement:  
Find events that have never received a booking (an event with only cancelled bookings still has booking history), returning event ID, title, and category ordered by event ID ascending.

Explanation:  
For each row in `events`, the correlated subquery checks whether any row in `bookings` references `e.id`, regardless of status.  
`NOT EXISTS` keeps an event only when no booking record exists at all, and the result is ordered by `e.id ASC`.

---

### Query 3: WHERE
Requirement:  
Find events in the `tech` category that have at least one available seat and start on or after 1 February 2027 at 09:00 in Dhaka (`2027-02-01 09:00:00+06`), sorted by start time and then event ID ascending.

Explanation:  
Three conditions are combined with `WHERE` and `AND`: `e.category = 'tech'`, `e.available_seats > 0`, and `e.date >= '2027-02-01 09:00:00+06'`.  
Events that are sold out, in other categories, or start before the fixed cutoff are filtered out. The result is ordered by `e.date ASC, e.id ASC`.

---

### Query 4: GROUP BY and HAVING
Requirement:  
Report only events with more than two confirmed bookings, showing event ID, title, number of confirmed bookings, total tickets sold, and revenue from confirmed bookings, keeping events with the same title separate, sorted by highest revenue first and then smaller event ID first.

Explanation:  
`WHERE b.status = 'confirmed'` filters out cancelled bookings before grouping.  
`GROUP BY e.id, e.title` creates one group per event so two events with the same title are not merged.  
`HAVING COUNT(b.id) > 2` keeps only events with at least three confirmed bookings, while `SUM(b.tickets_booked)` calculates tickets sold and `SUM(b.total_price)` calculates revenue using the stored booking-time totals. Results are ordered by `revenue DESC, e.id ASC`.

---

## Key Features
- Clean three-table relational design (`users`, `events`, `bookings`) with proper keys and constraints
- Price snapshot stored in `bookings.total_price` at booking time
- Seat availability tracking with cancellation support that preserves booking history
- Use of `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`
- Queries verified in PostgreSQL against the assignment sample dataset (5 users, 7 events, 15 bookings)

---

## Viva Video
[EventHive PostgreSQL Viva Playlist (Questions 1–4)](https://www.youtube.com/playlist?list=PLXufiqsdD2js)

---

## Conclusion
EventHive demonstrates how an event booking platform can be modelled with three related tables and queried using joins, existence checks, filtering, and grouped revenue reports in PostgreSQL.
