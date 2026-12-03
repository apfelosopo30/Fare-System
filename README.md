# Fare-System
# Fare System

A Python fare calculator demonstrating object-oriented programming concepts (abstraction, inheritance, encapsulation, and polymorphism) for Philippine public transport vehicles (`Jeepney` and `Tricycle`).

## Authors
- [Developer: Arcel Felosopo]
- [Developer: Ysobelle Carlos]

## Structure
- `Vehicle` (Abstract Base Class): Stores plate number and passenger capacity with validation, and defines abstract methods `compute_fare()` and `describe()`.
- `Jeepney`: Charges ₱13.00 for the first 4 km and ₱1.80 per additional km.
- `Tricycle`: Charges ₱20.00 for the first 2 km and ₱5.00 per additional km.

## How to Run
```bash
python fare_system.py
