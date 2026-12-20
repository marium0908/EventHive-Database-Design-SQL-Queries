# EventHive — Database Design & SQL Queries

## Project Overview

EventHive is a PostgreSQL database project for an event and ticket booking system.
It stores users, events, and bookings, and answers practical questions such as which events have never received a booking, which tech events still have available seats, and how much revenue each popular event has earned.

The project demonstrates relational design (primary keys, foreign keys, and constraints) together with four core SQL query types: `INNER JOIN`, `NOT EXISTS`, `WHERE` / `AND` / `ORDER BY`, and `GROUP BY` / `HAVING` with `COUNT` and `SUM`.

## Design Considerations

- The database has three tables: `users`, `events`, and `bookings`.
- Both `attendee` and `organizer` roles can book tickets, and an organizer can only book tickets for events run by someone else.
- A user can book the same event more than once, and different events can share the same title.
- Roles (`attendee`, `organizer`) and booking statuses (`confirmed`, `cancelled`) use `CHECK` constraints instead of `ENUM` types so allowed values are easy to change later.
- A booking stores `total_price` as `tickets_booked * price` at booking time, so later price changes do not affect earlier booking totals.
- Seat counts enforce `total_seats > 0` and `0 <= available_seats <= total_seats`. New events start with all seats available; confirming reduces seats, and cancelling restores seats while keeping the booking record in history.
- Ticket price cannot be negative (0.00 is allowed) and monetary amounts are stored with two decimal places (`NUMERIC(10, 2)`).
- Passwords are stored as hashes, never as plain text.
- All three tables have a primary key named `id` and automatically populated `created_at` and `updated_at` timestamps (`updated_at` refreshes whenever a row changes).
- SQL keywords are written in `UPPERCASE` and short table aliases (`u`, `e`, `b`) keep queries readable.

## Database Tables

### Users Table (`users`)

Stores the accounts using EventHive.

Attributes:

- `id` (`INTEGER`, Primary Key, auto-generated)
- `name` (`VARCHAR(100)`, required)
- `email` (`VARCHAR(255)`, unique, required)
- `password` (`VARCHAR(255)`, required, hashed)
- `role` (`VARCHAR(20)`, required, `attendee` or `organizer`, default `attendee`)
- `created_at`, `updated_at` (`TIMESTAMPTZ`, auto-populated; `updated_at` refreshes on change)

### Events Table (`events`)

Stores the events created by organizers.

Attributes:

- `id` (`INTEGER`, Primary Key, auto-generated)
- `title` (`VARCHAR(150)`, required, not unique because different events can share a title)
- `description` (`TEXT`, required)
- `category` (`VARCHAR(50)`, required)
- `date` (`TIMESTAMPTZ`, required, date and time with timezone)
- `location` (`VARCHAR(150)`, required)
- `total_seats` (`INTEGER`, required, greater than 0)
- `available_seats` (`INTEGER`, required, between 0 and `total_seats` inclusive; starts equal to `total_seats`)
- `price` (`NUMERIC(10, 2)`, required, 0.00 or more, two decimal places)
- `organizer_id` (`INTEGER`, required, Foreign Key referencing `users(id)`)
- `created_at`, `updated_at` (`TIMESTAMPTZ`, auto-populated; `updated_at` refreshes on change)

### Bookings Table (`bookings`)

Stores every ticket reservation linking users and events.

Attributes:

- `id` (`INTEGER`, Primary Key, auto-generated)
- `event_id` (`INTEGER`, required, Foreign Key referencing `events(id)`)
- `attendee_id` (`INTEGER`, required, Foreign Key referencing `users(id)`)
- `tickets_booked` (`INTEGER`, required, at least 1)
- `total_price` (`NUMERIC(10, 2)`, required, 0.00 or more, fixed at booking time)
- `status` (`VARCHAR(20)`, required, `confirmed` or `cancelled`, default `confirmed`)
- `created_at`, `updated_at` (`TIMESTAMPTZ`, auto-populated; `updated_at` refreshes on change)

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
| --- | --- | --- | --- |
| User organizes events | `1:N` | `N:1` | An organizer can run zero or more events. Each event has one organizer. |
| User makes bookings | `1:N` | `N:1` | A user can make zero or more bookings. Each booking belongs to one user. |
| Event receives bookings | `1:N` | `N:1` | An event can have zero or more bookings. Each booking is for one event. |
| Attendance (`users` ↔ `events`) | `M:N` | `M:N` | A user can attend many events, and an event can have many attendees. Shown through `bookings` using the last two relationships above. The organizer relationship is separate. |

## ERD

[EventHive ERD](https://dbdiagram.io/d/6b26502aa0e1079a3a9abb5e)

## queries.sql Explanation

All four queries are written in `queries.sql`, in order, and each one is labelled with a comment (`-- Query 1`, `-- Query 2`, `-- Query 3`, `-- Query 4`).

### Query 1: Booking history (`INNER JOIN`)

**Requirement:** Return the booking ID, attendee's name, event ID, event title, ticket quantity, original booking total, and status for every booking, including cancelled bookings, ordered by booking ID from lowest to highest.

**Explanation:** `bookings` is joined to `users` through `attendee_id` and to `events` through `event_id` using `INNER JOIN`. Because both foreign keys are required, every booking matches one user and one event, so all 15 rows (including cancelled bookings) are returned ordered by `b.id ASC`.

### Query 2: Events with no booking history (`NOT EXISTS`)

**Requirement:** Find events that have never received a booking. An event with only cancelled bookings still has booking history.

**Explanation:** For each event, the inner `SELECT` checks if any row exists in `bookings` for that event regardless of `status`. `NOT EXISTS` keeps an event only when zero booking rows exist, so an event with a cancelled booking (such as Event 106) is excluded.

### Query 3: Available tech events (`WHERE`, `AND`, `ORDER BY`)

**Requirement:** Find events in the `tech` category with at least one available seat starting on or after `2027-02-01 09:00:00+06` (Dhaka time). Sort by start time, then event ID, both ascending.

**Explanation:** Three conditions are joined with `AND`: `category = 'tech'`, `available_seats >= 1`, and `date >= '2027-02-01 09:00:00+06'::timestamptz`. Using a fixed timezone-aware cutoff produces the same result on any day and timezone.

### Query 4: Ticket sales and revenue (`WHERE`, `GROUP BY`, `HAVING`, `COUNT`, `SUM`)

**Requirement:** Report only events with more than two confirmed bookings, showing event ID, title, confirmed booking count, total tickets sold, and revenue from confirmed bookings. Keep events with the same title separate, highest revenue first, then smaller event ID first.

**Explanation:** `WHERE b.status = 'confirmed'` removes cancelled bookings before grouping. `GROUP BY e.id, e.title` keeps events with the same title separate. `HAVING COUNT(b.id) > 2` filters groups after aggregation, and `ORDER BY revenue DESC, e.id ASC` sorts by revenue descending with event ID ascending as tie-breaker.

## Viva Video

[EventHive Viva Videos](https://drive.google.com/drive/folders/13v9bQCQph3k6AwF5T1bn9N6YLpw4S7pq)

## Conclusion

EventHive shows how an event and ticket booking system can be modelled with three related tables and queried using `INNER JOIN`, `NOT EXISTS`, filtering (`WHERE`, `AND`, `ORDER BY`), and grouped reports (`GROUP BY`, `HAVING`, `COUNT`, `SUM`).
