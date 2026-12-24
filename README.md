# EventHive — Database Design & SQL Queries

## Overview
**EventHive** is an event management and ticket booking database system built with PostgreSQL. Organizers can create and manage events, while attendees (as well as organizers booking events run by others) can reserve tickets, track available seats, and preserve booking histories including cancellations.

## Table Relationships
The database consists of three core tables: **`users`**, **`events`**, and **`bookings`**.

1. **User Organizes Events (`1:N` / `N:1`):** One organizer (`users`) can run zero or many events (`events`). Each event belongs to one organizer via `organizer_id`.
2. **User Makes Bookings (`1:N` / `N:1`):** One user (`users`) can make zero or many bookings (`bookings`). Each booking belongs to one user via `attendee_id`.
3. **Event Receives Bookings (`1:N` / `N:1`):** One event (`events`) can receive zero or many bookings (`bookings`). Each booking belongs to one event via `event_id`.
4. **Many-to-Many (`M:N`) Attendance:** Resolved through the **`bookings`** table (`users` `1:N` `bookings` `N:1` `events`).
