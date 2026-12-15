# Forza Club: booking a class

Forza Club is a made-up gym with one room and twelve bikes. Members book a spinning class on their phone. A class has twelve places. This drawing was made by the gym's last web person, who has left.

## The tap

A member taps **Book** on Thursday's 18:30 class.

## The drawing

```
[Dining room: the booking page, on the member's phone]
     │  1. "show me this week's classes"
     ▼
[Kitchen: the gym's server]  →  reads the timetable  →  [Storeroom: the gym's database]
     │
     ▼  the week's classes, with the places left
[Dining room]
     │  2. the page checks there is a place left (fewer than twelve booked)
     │  3. "add this booking"
     ▼
[Storeroom: the gym's database]
```

## The parts

| Part | What it does | Where it runs |
| --- | --- | --- |
| Dining room | Shows the week, counts the places left, sends the booking | The member's phone |
| Kitchen | Reads the timetable for the page | The gym's server, rented online |
| Storeroom | Keeps classes, members and bookings | A database, rented online |
| Suppliers | None | |

## The ticket for the tap (arrow 3)

1. Where it goes: the gym's database, the bookings table.
2. What I want: add a row.
3. The details: Thursday 18:30, member 2041.
4. Who I am: the database's password, `forza-db-7731`, kept in the booking page.
5. What I'd like back: "added".

## The ticket for the week (arrow 1)

1. Where it goes: the gym's server, "this week's classes".
2. What I want: the timetable.
3. The details: this week.
4. Who I am: nothing. The timetable is the same for everyone, and it is on the poster by the door.
5. What I'd like back: each class, with its places left.

## What is made up

The gym, its classes, member 2041 and the password. None of them is real.
