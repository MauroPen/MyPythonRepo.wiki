# Idea 1
It is possible to retrieve all the **race results**.

For each championship, it is possible to retrieve its calendar (_get_event_schedule_) including both testing sessions (_get_testing_event_) and official events (_get_event_).

1. The _get_event_schedule_ function allows retrieving the whole calendar of events, each of them is characterized by a RoundNumber
2. The _get_event_ function allows retrieving data about a specific official event
3. **TO BE UNDERSTOOD** how to distinguish testing sessions when more than one has been performed during a championship

It is recommended to save those data by adding a column specifying the championship year for each event.
