# Introduction
In this document, an analysis of the main data available in the fastf1 module is conducted. The expected result is a sort of personal documentation to elaborate on during the next steps of the fastf1 MySQL DB Project (https://github.com/users/MauroPen/projects/8/views/1).

# get_event_schedule
Returns an _EventSchedule_ object for a specific championship. Every round is characterized by a `RoundNumber` which can be used to retrieve specific _Sessions_.

**Example**: fastf1.get_event_schedule(2022, include_testing=True)

# get_events_remaining
Returns an _EventSchedule_ object for the remaining calendar of a specific championship. If no arguments are passed the current DateTime is considered for computation.

**Example**: fastf1.get_events_remaining()

# get_event
Returns an _Event_ object for a specific round. It summarizes the main information linked to a specific round, including:
* `RoundNumber`
* `Country`
* `Location`
* `OfficialEventName`
* `EventName`
* `EventFormat` (typically _conventional_ or _sprint_)
* `Session1`
* ...
* `SessionN`

**Example**: fastf1.get_event(2022, 21)

# get_testing_event
Returns an _Event_ object for a specific round of tests. It summarizes the main information linked to a specific round, including:
* `RoundNumber`
* `Country`
* `Location`
* `OfficialEventName`
* `EventName`
* `EventFormat` (typically _testing_)
* `Session1`
* ...
* `SessionN`

**Example**: fastf1.get_testing_event(2023, 1)

# get_session
Returns a _Session_ object for a specific round. The following arguments must be passed to identify a session:
* `Year` --> [int]
* `RoundNumber` --> [int] (see `get_event_schedule` OR `get_event`)
* `Identifier` --> [int] OR [string] (see https://docs.fastf1.dev/events.html#sessionidentifier)

**Remember to call the load() method to access all the available data about a session.**

**Example**: fastf1.get_session(2023, 1, 'Race')

# get_testing_session
Returns a _Session_ object for a specific round of tests. The following arguments must be passed to identify a session:
* `Year` --> [int]
* `TestNumber` --> [int] (see `RoundNumber`in `get_testing_event`)
* `SessionNumber` --> [int] (see `get_testing_event`)

**Remember to call the load() method to access all the available data about a session.**

**Example**: fastf1.get_testing_session(2023, 1, 1)