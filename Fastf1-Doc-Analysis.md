# Introduction
In this document, an analysis of the main data available in fastf1 module is conducted. The expected result is a sort of personal documentation to elaborate on during the next steps of the fastf1 MySQL DB Project ().

# get_event_schedule
Returns an _EventSchedule_ object for a specific championship. Every round is characterized by a `RoundNumber` which can be used to retrieve specific _Sessions_.

**Example**: fastf1.get_event_schedule(2022, include_testing=True)

# get_event
Returns an _Event_ object for a specific round. It summarizes the main information linked to a specific round, including:
* `Country`
* `Location`
* `OfficialEventName`
* `EventName`
* `EventFormat` (_conventional_ or _sprint_)
* `Session1`
* ...
* `SessionN`

**Example**: fastf1.get_event(2022, 21)
