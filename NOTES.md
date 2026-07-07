## Bug Fixes

### 1. Equipment Maintenance Check

Fixed the maintenance rule in `app.py` by checking equipment status before confirming a booking. The new `is_equipment_under_maintenance()` helper blocks any item whose status is `maintenance`, and `/api/bookings` now returns an error instead of saving the booking.

### 2. Double-Booking Overlap Logic

The original logic was wrong because it only checked whether the new start date fell inside an existing booking.

**Example:** A new booking from `2026-01-01` to `2026-01-12` was wrongly allowed against an existing `2026-01-10` to `2026-01-15` camera booking.

**Fix:** The overlap check now uses:
This correctly blocks all real overlaps.

### 3. AI Tool Usage

Used GitHub Copilot mainly for autocomplete, brainstorming, and comparing fix options. Verified the output by:

- Reading the affected code paths
- Comparing the logic against business rules
- Checking saved data and request flow to confirm the changes matched intended behavior
