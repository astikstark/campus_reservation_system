# Smart Campus Resource & Study Space Reservation System

[![Python Version](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Build Status](https://img.shields.io/badge/tests-passing-brightgreen.svg)]()

A CLI-based campus resource reservation and conflict-checking system written in Python with SQLite, built for the VITyarthi Academic Project Framework.

## Overview

Students and administrators can register, log in, and book study spaces, lab benches, and seminar equipment. Bookings run inside SQLite transactions with overlap checks to prevent double-booking.

## Features

- **Authentication**: Role-based login (`student` / `admin`) using salted PBKDF2-HMAC-SHA256 password hashes.
- **Booking & Conflict Checks**: Enforces overlap checks, max 4-hour duration limits, and 15-minute minimum advance lead time.
- **Usage Stats**: Reports active user/resource counts, booking totals, and the most-booked resource.
- **CSV Export**: Exports reservation records to `data/reservation_audit_report.csv`.
- **Unit Tests**: `unittest` suite using temporary SQLite databases.

## Tech Stack

- **Language**: Python 3.12
- **Database**: SQLite3 (with foreign keys and WAL mode)
- **Password Hashing**: `hashlib` (PBKDF2-SHA256)
- **Testing**: `unittest`
- **Formats**: CSV, ISO-8601 timestamps

## Running & Testing

Run the CLI app:
```bash
python main.py
```

Run the test suite:
```bash
python -m unittest discover -s tests
```

## Project Layout

```text
campus_reservation_system/
├── logs/
│   └── app.log
├── src/
│   ├── analytics.py
│   ├── auth.py
│   ├── booking_engine.py
│   ├── config.py
│   ├── database.py
│   ├── exceptions.py
│   └── models.py
├── tests/
│   ├── test_booking.py
│   └── test_runner.py
├── main.py
├── README.md
└── statement.md
```

### Sample Test Output
```text
....
----------------------------------------------------------------------
Ran 4 tests in 0.513s

OK
```
