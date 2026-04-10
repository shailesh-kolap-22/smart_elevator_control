# Smart Elevator Control - Database Design

Database design (ER diagram) for a multi-building intelligent elevator control platform managing buildings, floors, elevator shafts, ride requests, assignments, maintenance tracking and usage analytics.

For the full problem statement, see [PROBLEM.md](PROBLEM.md).

## ER Diagram

![ER Diagram](smart_elevator_controltled_er_diagram.svg)

## Entities

| Entity | Purpose |
|---|---|
| **buildings** | Commercial sites connected to the platform -- name, address, city, total floors |
| **floors** | Individual floors within a building -- floor number, label (e.g., "G", "B1"), accessibility flag |
| **elevator_shafts** | Physical shafts within a building -- shaft label, zone grouping; each shaft houses exactly one elevator |
| **elevators** | The lift unit itself -- capacity, speed, install date, active flag; static configuration only |
| **elevator_floor_service** | Junction table linking elevators to the floors they serve (resolves many-to-many) |
| **elevator_statuses** | Current operational state of an elevator -- status, direction, door state, current floor |
| **floor_requests** | Passenger-generated requests from a floor -- direction, destination, processing status |
| **ride_assignments** | Allocates a pending floor request to a specific elevator with assignment and completion timestamps |
| **ride_logs** | Completed trip record for analytics -- origin, destination, duration, passenger count |
| **maintenance_records** | Append-only maintenance history per elevator -- type, performer, scheduling, and time window |

## Key Design Decisions

- **Elevator config vs operational state separation** -- `elevators` holds static attributes (capacity, speed, install date); `elevator_statuses` holds real-time state (current floor, direction, door state). This avoids mixing configuration with volatile runtime data.
- **`elevator_shafts` as a separate entity** -- models the physical shaft-to-elevator 1:1 relationship and supports zone-based grouping for dispatch algorithms.
- **`elevator_floor_service` junction table** -- handles the many-to-many between elevators and floors. Multiple elevators can serve the same floor, and one elevator serves multiple floors.
- **`floor_requests` separate from `ride_assignments`** -- a request exists independently before allocation. This cleanly tracks pending, assigned, and completed states without null-heavy rows.
- **`ride_logs` separate from `ride_assignments`** -- the assignment records the allocation decision; the ride log records the actual trip outcome with timing and passenger data for analytics.
- **`maintenance_records` as append-only history** -- maintenance events never overwrite elevator configuration. Each record captures type (scheduled, emergency, inspection), performer, and time window.

## Relationships

- One building contains many floors.
- One building contains many elevator shafts.
- One elevator shaft houses exactly one elevator.
- One elevator serves many floors (via `elevator_floor_service`).
- One floor can be served by many elevators (via `elevator_floor_service`).
- One elevator has exactly one current status record.
- One floor can originate many floor requests.
- One floor request results in zero or one ride assignment (pending requests have none yet).
- One elevator handles many ride assignments over time.
- One ride assignment produces zero or one ride log (in-progress rides have none yet).
- One elevator accumulates many ride logs daily.
- One elevator has many maintenance records over its lifetime.

## Tools Used

- [Mermaid](https://mermaid.js.org/) for ER diagram generation
