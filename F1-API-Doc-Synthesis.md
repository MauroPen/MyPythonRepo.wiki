This document is a shorter version of the documentation available in https://f1api.dev/it/docs considering the main objective of the project that is creating a DB in MySQL containing all the results of F1 races from 1950 until early days.

**N.b.**: for each API a maximum of 30 results can be retrieved for each call.

# GET api/seasons
It retrieves all the seasons and their basic attributes like its **ID**, **name** and **year**.

There must be up to (currentYear - 1950) results (76 in up to 2025).

Given that the number of seasons is higher than the threshold, multiple calls are required.

# GET api/[year]
It retrieves all the races and their basic attributes like the **round** number.

There must be a number of results depending on the number of races held for each year.

Given that the number of races has never been higher than 30, it is possible to retrieve all the races with a single API call for each year.

# GET api/[year]/[round]
It retrieves all the basic attributes for each round.

With respect to the previous API, additional data might be found.

# GET api/[year]/[round]/race
It retrieves all the results of the race for each given round.

Given that the number of participants has sometimes been higher than 30, multiple calls are required.