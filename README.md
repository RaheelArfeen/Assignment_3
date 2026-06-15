# Football Ticket Booking System

A simple relational database project for managing football fans, tournament matches, and ticket bookings. Built with SQL — covers table design, constraints, relationships, and a set of practice queries (joins, subqueries, pattern matching, null handling, and pagination).

## Entity Relationship Diagram

![Football Ticket Booking System ERD](./erd.png)

- One **User** can make many **Bookings**
- One **Match** can have many **Bookings**

## Database Schema

### Users
| Column | Type | Notes |
| --- | --- | --- |
| user_id | INT | Primary Key |
| full_name | VARCHAR(100) | |
| email | VARCHAR(100) | Unique |
| role | VARCHAR(20) | `Ticket Manager` or `Football Fan` |
| phone_number | VARCHAR(20) | Nullable |

### Matches
| Column | Type | Notes |
| --- | --- | --- |
| match_id | INT | Primary Key |
| fixture | VARCHAR(150) | e.g. "Real Madrid vs Barcelona" |
| tournament_category | VARCHAR(50) | e.g. "Champions League" |
| base_ticket_price | DECIMAL(10,2) | Must be >= 0 |
| match_status | VARCHAR(20) | `Available`, `Selling Fast`, `Sold Out`, `Postponed` |

### Bookings
| Column | Type | Notes |
| --- | --- | --- |
| booking_id | INT | Primary Key |
| user_id | INT | Foreign Key → Users.user_id |
| match_id | INT | Foreign Key → Matches.match_id |
| seat_number | VARCHAR(10) | Nullable |
| payment_status | VARCHAR(20) | `Pending`, `Confirmed`, `Cancelled`, `Refunded` |
| total_cost | DECIMAL(10,2) | Must be >= 0 |

## Queries Included

[QUERY.sql](./QUERY.sql) contains the full schema, sample data, and 7 queries:

1. Available Champions League matches
2. Search users by name (`LIKE` / `ILIKE`)
3. Bookings missing a payment status (`IS NULL`, `COALESCE`)
4. Booking details with user and match info (`INNER JOIN`)
5. All users with their bookings, including users with no bookings (`LEFT JOIN`)
6. Bookings above the average cost (subquery)
7. Top matches by price, skipping the highest (`LIMIT` / `OFFSET`)

## How to Run

```bash
# PostgreSQL
psql -d your_database -f QUERY.sql

# SQLite (replace ILIKE with LIKE first, SQLite has no ILIKE)
sed 's/ILIKE/LIKE/g' QUERY.sql | sqlite3 your_database.db
```
