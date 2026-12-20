# EventHive · PostgreSQL event booking reports

EventHive tracks who organizes an event, who books tickets, and how much each event earns. A single booking can reserve several seats. A cancellation releases those seats while keeping the original booking in the history.

[View the ERD on DrawSQL](https://drawsql.app/teams/mohammad-mohiuddin/diagrams/eventhive-erd) · [Read the four SQL reports](queries.sql)

## Database design

Each table has an `id` primary key and two timestamps, `created_at` and `updated_at`. All fields are required.

| Table | What one row represents | Key rules |
| --- | --- | --- |
| `users` | One account | Email is unique. The password field holds a hash. The default role is `attendee`. An `organizer` can also book another organizer’s event. |
| `events` | One scheduled event | Titles can repeat. Capacity is positive, and availability ranges from zero to capacity. Ticket prices use two decimal places and can be zero. |
| `bookings` | One reservation by one user for one event | Each booking starts as `confirmed` and reserves at least one ticket. Its stored `total_price` preserves the amount charged at booking time. |

### Relationships

| Parent key | Foreign key | Relationship |
| --- | --- | --- |
| `users.id` | `events.organizer_id` | An organizer can run zero or more events. Each event has exactly one organizer. |
| `users.id` | `bookings.attendee_id` | A user can make zero or more bookings. Each booking belongs to one user. |
| `events.id` | `bookings.event_id` | An event can receive zero or more bookings. Each booking is for one event. |

Attendance is many-to-many through `bookings`. A user can book the same event twice, so each reservation has its own ID. The organizer relationship is separate.

## Run the reports

Open [queries.sql](queries.sql) in Beekeeper Studio or another PostgreSQL client connected to a populated EventHive database. Run the four labeled statements in order. The file contains read-only reports and assumes the three tables already exist.

The [assignment sample data and expected results](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/QUERY.md) use 5 users, 7 events and 15 bookings. The sample seat counts already reflect those bookings.

| Report | How it works | Sample result |
| --- | --- | --- |
| 1. Booking history | Two `INNER JOIN` clauses match each booking to its attendee and event. The report includes cancellations and sorts by booking ID. | 15 rows, including 3 cancellations |
| 2. Events with no booking history | `NOT EXISTS` checks for any booking, including a cancelled one. Results are ordered by event ID. | 103 and 105 |
| 3. Available tech events | `WHERE` and `AND` require a tech event with a free seat starting at or after 9 AM in Dhaka on 1 February 2027. Start time comes first, then event ID. | 103, then 101 |
| 4. Ticket sales and revenue | `WHERE` keeps confirmed bookings. Grouping by event ID and title separates events with identical names. `HAVING` keeps groups with at least three bookings. | 101, 107, then 104 |

### Why booking counts and ticket totals differ

Event 102 sold five tickets across two confirmed bookings. It falls below the three-booking threshold. The report uses `COUNT(b.id)` for bookings and `SUM(b.tickets_booked)` for tickets.

| Event ID | Title | Confirmed bookings | Tickets sold | Revenue (BDT) |
| ---: | --- | ---: | ---: | ---: |
| 101 | SQL Bootcamp | 3 | 6 | 3,000.00 |
| 107 | Photo Walk | 3 | 5 | 3,000.00 |
| 104 | SQL Bootcamp | 4 | 6 | 1,950.00 |

Event 104 sold three tickets at BDT 300 and three at BDT 350. Summing the stored booking totals gives BDT 1,950. Using the current price for all six tickets would overstate revenue by BDT 150. When revenues tie, the smaller event ID comes first.
