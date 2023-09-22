# Custom Types

The project introduces custom types regarding locations and journeys, that are used in communication between Backend and Frontend.

## Need for custom types

The Backend uses some 3rd party APIs (as of today VRR's API) to query for locations and to plan journeys. In consequence types of the results are determined by the external API. Why not using these? Firstly these types are not available to add to a typescript project to assure type safety. Secondly it is not possible (and not desirable too, see third) to use these types with Frontend client generation tools like Swagger OpenAPI. Finally the most relevant reason: Using custom types ensure that our Frontend is decoupled from any 3rd party API that's used by the Backend.

## Design of types

All types are designed based on example structures that were received from VRR's API. See attechements for some examples. The analysis below shows which use cases are differentiated and which fields are always given and which not (only fields that are interesting are being listed).

### Locations

| Use Case                 | Results count | Id | Name | Type | Coordinates | Parent | Assigned Stops | Special Fields     |
|--------------------------|---------------|----|------|------|-------------|--------|----------------|--------------------|
| Searching by name        | multiple      | yes| yes  | yes  | yes**       | yes    | no             | matchQuality       |
| Searching by coordinates | one           | yes| yes  | yes  | yes**       | yes    | yes            | none               |
| Parents of locations     | one           | no*| yes  | yes  | no          | no***  | no             | none               |
| Assigned stops           | multiple      | yes| yes  | yes  | yes**       | yes    | no             | Distance, Duration |

\* There are some cases where there actually is an id.

** Always typed as Number.

*** While there could be a chain of parents, such structures never appeared in examples.


### Journeys