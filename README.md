# Little Lemon Booking System

A restaurant table booking system for Little Lemon, built with MySQL and visualized in Tableau.

## Contents

- little_lemon_schema.sql — Full database schema, data, and 5 stored procedures
- little_lemon_model.mwb — MySQL Workbench data model file
- little_lemon_ER_diagram.png — Entity-Relationship diagram
- little_lemon_booking.ipynb — Jupyter notebook connecting to the database and calling stored procedures
- little_lemon_booking_dashboard.twbx — Tableau packaged workbook with interactive booking dashboard

## Database

5 tables covering customers, bookings, tables, staff, and menu items.

### Stored Procedures

- GetMaxQuantity
- ManageBooking
- AddBooking
- UpdateBooking
- CancelBooking

## Dashboard

Built in Tableau, showing:
- Bookings by Table
- Bookings by Hour

The two charts are linked — clicking a bar in "Bookings by Table" filters "Bookings by Hour" to that table's bookings.
