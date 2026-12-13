<<<<<<< HEAD
# Mall Escape — Databases Enhancement (CS 499 Capstone)

This repository contains the **Databases** milestone enhancement of the *Mall Escape* text adventure game, transitioning the original hardcoded Python terminal prototype into a database-backed application with persistent player state, world progression, and multi-user data isolation.

## Key Enhancements
* **Relational Database Persistence:** Replaced volatile in-memory state and static hardcoded room/item state with a relational database layer (SQLAlchemy / PostgreSQL) to persist player stats, inventory, spells, and room state across sessions.
* **Data Modeling & Schema Design:** Structured normalized models for users, player characters, inventory items, and per-user world states so multiple players can play independently without state collisions.
* **Data-Driven Configuration:** Decoupled world definitions and RPG expansion data from core control logic into structured JSON/database seeding workflows.
* **Input Validation & Data Integrity:** Enforced parameterized queries via ORM models, credential hashing, and validation checks to protect stored player records.

## How to Run
Requires Python 3 and the project dependencies listed in `requirements.txt`:

1. **Install dependencies:**
   ```powershell
   pip install -r requirements.txt
=======
# MallEscape-Databases-Enhancement
>>>>>>> 69d0b07a537aef05bf6dd97fd7432ad5409971c9
