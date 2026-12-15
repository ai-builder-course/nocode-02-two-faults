# Brace e Fumo: ordering lunch ahead

Brace e Fumo is a made-up food truck that parks in a different street each day. People order their lunch on their phone in the morning and pick it up at noon without queueing. The cook prints the morning's orders at 11:30. This drawing was made by the owner's nephew.

## The tap

A customer taps **Order** for one smoked sandwich, pickup at 12:15.

## The drawing

```
[Dining room: the order page, on the customer's phone]
     │  1. "where is the truck today?"
     ▼
[Kitchen: the truck's server]  →  2. today's street  →  [Supplier: a map service]
     │
     ▼  a map with the truck on it
[Dining room]
     │  3. "add this order"
     ▼
[Kitchen: the truck's server]
     │  keeps the morning's orders in a list in its memory
     │  4. at 11:30 the cook asks for the list and prints it
     ▼
[The cook's printer]
```

## The parts

| Part | What it does | Where it runs |
| --- | --- | --- |
| Dining room | Shows the menu, the map and the order form | The customer's phone |
| Kitchen | Knows today's street, takes the orders, keeps the list, prints it | A small server, rented online. It restarts by itself when a new version of the page goes up, and once a night |
| Storeroom | None | |
| Suppliers | A map service: it draws the street with the truck on it | The map company's computers |

## The ticket for the tap (arrow 3)

1. Where it goes: the truck's server, "orders".
2. What I want: add an order.
3. The details: one smoked sandwich, pickup 12:15, the name Sam.
4. Who I am: nothing. Anyone can order, and pays at the window.
5. What I'd like back: "see you at 12:15, Sam".

## The ticket to the map (arrow 2)

1. Where it goes: the map company, "draw a map".
2. What I want: a map of one street.
3. The details: today's street, and a pin for the truck.
4. Who I am: the truck's map key. It lives in the kitchen, never on the page.
5. What I'd like back: a picture of the map.

## What is made up

The truck, its streets, its sandwiches and Sam. None of them is real.
