This is the schema for the **msdb** (Master Server Database):

![SVG Diagram of MSDB Schema](https://github.com/brata-hsdc/brata.masterserver/blob/start_django_project_issue4/transition/generated/msdb_schema_diagram.png)

## Explanation

### School
The `School` table holds one record for each school involved in the competition.

### Mentor
The `Mentor` table holds one record for each teacher, mentor, coach, or chaperone participating in the competition.  `Mentor` has a one-to-one relationship with a Django `User` record, so essentially it extends `User`.

A `Mentor` may be associated with more than one `Team`.

### Team
The `Team` table holds one record for each team in the competition.  A `Team` may have more than one `Mentor`.
A `Team` record holds identifying information for the team as well as competition-related information.  However, the intent is to keep most of the event related data separate from the `Team` table.  See `PiEvent`.

The many-to-many relationship between `Team` and `Mentor` is implemented by a hidden join table that Django just takes care of automatically.

### PiStation
The `PiStation` table holds information about the Raspberry Pi units that drive the different competition events.  There will be one `PiStation` record for each active Raspberry Pi unit.  There may be additional entries for RPi units that are not present.  The `PiStation` records could be extended to hold some status information or other data.

### PiEvent
The `PiEvent` table will record individual incoming events from the RPi units during the competition.  Each `PiEvent` identifies a `PiStation` and a `Team`, and contains data about the event, as well as a *timestamp*.  The `PiEvent` table can be queried to generate scores, calculate statistics, or play back a sequence that occurred during the competition.

---

## TBD
1. Should individual team members also log in and get a `User` record?
2. Should there be a place for teams to list their members?  For example, other teams could call up the list on their mobile app.