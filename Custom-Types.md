# Custom Types

The project introduces custom types regarding locations and journeys, that are used in communication between Backend and Frontend.

## Need for custom types

The Backend uses some 3rd party APIs (as of today VRR's API) to query for locations and to plan journeys. In consequence types of the results are determined by the external API. Why not using these? Firstly these types are not available to add to a typescript project to assure type safety. Secondly it is not possible (and not desirable too, see third) to use these types with Frontend client generation tools like Swagger OpenAPI. Finally the most relevant reason: Using custom types ensure that our Frontend is decoupled from any 3rd party API that's used by the Backend.

## Design of types

All types are designed based on example structures that were received from VRR's API. See attechements for some examples. The analysis below shows which use cases are differentiated and which fields are always given and which not (only fields that are interesting are being listed).

### Locations

| Use Case                 | Results count | Id | Name | Type | Coordinates | Parent | Assigned Stops | Fields for Rating  |
|--------------------------|---------------|----|------|------|-------------|--------|----------------|--------------------|
| Searching by name        | multiple      | yes| yes  | yes  | yes**       | yes    | no             | matchQuality       |
| Searching by coordinates | one           | yes| yes  | yes  | yes**       | yes    | yes            | none               |
| Parents of locations     | one           | no*| yes  | yes  | no          | no***  | no             | none               |
| Assigned stops           | multiple      | yes| yes  | yes  | yes**       | yes    | no             | Distance, Duration |

\* There are some cases where there actually is an id.

** Always typed as Number.

*** While there could be a chain of parents, such structures never appeared in examples.

<details>
  <summary>Example: Searching for name</summary>

  ```json
  [
  {
    "coord": [
      51.50493,
      7.10221
    ],
    "disassembledName": "Hbf",
    "id": "de:05513:5613",
    "isBest": true,
    "isGlobalId": true,
    "matchQuality": 805,
    "name": "Gelsenkirchen, Hbf",
    "parent": {
      "id": "placeID:5513000:9",
      "name": "Gelsenkirchen",
      "type": "locality"
    },
    "productClasses": [
      0,
      1,
      4,
      5,
      7,
      10
    ],
    "properties": {
      "stopId": "20005613"
    },
    "type": "stop"
  },
  {
    "coord": [
      51.53899,
      7.0263
    ],
    "disassembledName": "Buerer Str.",
    "id": "de:05513:5579",
    "isBest": false,
    "isGlobalId": true,
    "matchQuality": 773,
    "name": "Gelsenkirchen, Buerer Str.",
    "parent": {
      "id": "placeID:5513000:9",
      "name": "Gelsenkirchen",
      "type": "locality"
    },
    "productClasses": [
      2,
      4,
      5,
      7,
      10
    ],
    "properties": {
      "stopId": "20005579"
    },
    "type": "stop"
  },
  {
    "coord": [
      51.57824,
      7.05752
    ],
    "disassembledName": "Buer Rathaus",
    "id": "de:05513:4662",
    "isBest": false,
    "isGlobalId": true,
    "matchQuality": 770,
    "name": "Gelsenkirchen, Buer Rathaus",
    "parent": {
      "id": "placeID:5513000:9",
      "name": "Gelsenkirchen",
      "type": "locality"
    },
    "productClasses": [
      4,
      5,
      7,
      10
    ],
    "properties": {
      "stopId": "20004662"
    },
    "type": "stop"
  },
  {
    "coord": [
      51.55516,
      7.06225
    ],
    "disassembledName": "VELTINS-Arena",
    "id": "de:05513:5524",
    "isBest": false,
    "isGlobalId": true,
    "matchQuality": 770,
    "name": "Gelsenkirchen, VELTINS-Arena",
    "parent": {
      "id": "placeID:5513000:9",
      "name": "Gelsenkirchen",
      "type": "locality"
    },
    "productClasses": [
      4,
      5
    ],
    "properties": {
      "stopId": "20005524"
    },
    "type": "stop"
  },
  {
    "coord": [
      51.48126,
      7.11195
    ],
    "disassembledName": "Leithe Gelsenkirchener Str.",
    "id": "de:05911:5112",
    "isBest": false,
    "isGlobalId": true,
    "matchQuality": 709,
    "name": "Bochum, Leithe Gelsenkirchener Str.",
    "parent": {
      "id": "placeID:5911000:3",
      "name": "Bochum",
      "type": "locality"
    },
    "productClasses": [
      5
    ],
    "properties": {
      "stopId": "20005112"
    },
    "type": "stop"
  },
  {
    "coord": [
      51.49626,
      7.10162
    ],
    "disassembledName": "Marienhospital Gelsenkirchen",
    "id": "de:05513:5034",
    "isBest": false,
    "isGlobalId": true,
    "matchQuality": 709,
    "name": "Gelsenkirchen, Marienhospital Gelsenkirchen",
    "parent": {
      "id": "placeID:5513000:9",
      "name": "Gelsenkirchen",
      "type": "locality"
    },
    "productClasses": [
      5
    ],
    "properties": {
      "stopId": "20005034"
    },
    "type": "stop"
  },
  {
    "coord": [
      51.15622,
      6.38889
    ],
    "disassembledName": "Genhülsen Trafo",
    "id": "de:05116:23084",
    "isBest": false,
    "isGlobalId": true,
    "matchQuality": 639,
    "name": "Mönchengladbach, Genhülsen Trafo",
    "parent": {
      "id": "placeID:5116000:60",
      "name": "Mönchengladbach",
      "type": "locality"
    },
    "productClasses": [
      5
    ],
    "properties": {
      "stopId": "20023084"
    },
    "type": "stop"
  },
  {
    "coord": [
      51.15231,
      6.4018
    ],
    "disassembledName": "Abzw. Genhülsen",
    "id": "de:05116:23087",
    "isBest": false,
    "isGlobalId": true,
    "matchQuality": 637,
    "name": "Mönchengladbach, Abzw. Genhülsen",
    "parent": {
      "id": "placeID:5116000:60",
      "name": "Mönchengladbach",
      "type": "locality"
    },
    "productClasses": [
      5
    ],
    "properties": {
      "stopId": "20023087"
    },
    "type": "stop"
  },
  {
    "coord": [
      51.15474,
      6.39439
    ],
    "disassembledName": "Genhülsen Kapelle",
    "id": "de:05116:23085",
    "isBest": false,
    "isGlobalId": true,
    "matchQuality": 637,
    "name": "Mönchengladbach, Genhülsen Kapelle",
    "parent": {
      "id": "placeID:5116000:60",
      "name": "Mönchengladbach",
      "type": "locality"
    },
    "productClasses": [
      5
    ],
    "properties": {
      "stopId": "20023085"
    },
    "type": "stop"
  },
  {
    "coord": [
      51.58827,
      7.07751
    ],
    "disassembledName": "Baut",
    "id": "de:05513:4591",
    "isBest": false,
    "isGlobalId": true,
    "matchQuality": 570,
    "name": "Gelsenkirchen, Baut",
    "parent": {
      "id": "placeID:5513000:9",
      "name": "Gelsenkirchen",
      "type": "locality"
    },
    "productClasses": [
      5
    ],
    "properties": {
      "stopId": "20004591"
    },
    "type": "stop"
  }
  ]
  ```
</details>

<details>
  <summary>Example: Searching for coordinates</summary>

  ```json
  [
  {
    "assignedStops": [
      {
        "coord": [
          5288779,
          790526
        ],
        "disassembledName": "Hbf",
        "id": "de:05513:5613",
        "isGlobalId": true,
        "name": "Gelsenkirchen Hbf",
        "parent": {
          "name": "Gelsenkirchen",
          "type": "locality"
        },
        "productClasses": [
          1,
          0,
          4,
          5,
          7,
          10
        ],
        "properties": {
          "stopId": "20005613"
        },
        "type": "stop",
        "connectingMode": 100,
        "distance": 53,
        "duration": 0
      },
      {
        "coord": [
          5288581,
          790845
        ],
        "disassembledName": "Wildenbruchstr.",
        "id": "de:05513:5731",
        "isGlobalId": true,
        "name": "Gelsenkirchen Wildenbruchstr.",
        "parent": {
          "name": "Gelsenkirchen",
          "type": "locality"
        },
        "productClasses": [
          5
        ],
        "properties": {
          "stopId": "20005731"
        },
        "type": "stop",
        "connectingMode": 100,
        "distance": 328,
        "duration": 5
      },
      {
        "coord": [
          5289219,
          790870
        ],
        "disassembledName": "Neustadtplatz",
        "id": "de:05513:6687",
        "isGlobalId": true,
        "name": "Gelsenkirchen Neustadtplatz",
        "parent": {
          "name": "Gelsenkirchen",
          "type": "locality"
        },
        "productClasses": [
          5
        ],
        "properties": {
          "stopId": "20006687"
        },
        "type": "stop",
        "connectingMode": 100,
        "distance": 417,
        "duration": 6
      },
      {
        "coord": [
          5288450,
          789905
        ],
        "disassembledName": "Machensplatz",
        "id": "de:05513:5344",
        "isGlobalId": true,
        "name": "Gelsenkirchen Machensplatz",
        "parent": {
          "name": "Gelsenkirchen",
          "type": "locality"
        },
        "productClasses": [
          5
        ],
        "properties": {
          "stopId": "20005344"
        },
        "type": "stop",
        "connectingMode": 100,
        "distance": 421,
        "duration": 6
      },
      {
        "coord": [
          5288442,
          789888
        ],
        "disassembledName": "Heinrich-König-Platz",
        "id": "de:05513:6686",
        "isGlobalId": true,
        "name": "GE Heinrich-König-Platz",
        "parent": {
          "name": "Gelsenkirchen",
          "type": "locality"
        },
        "productClasses": [
          4
        ],
        "properties": {
          "stopId": "20006686"
        },
        "type": "stop",
        "connectingMode": 100,
        "distance": 433,
        "duration": 6
      },
      {
        "coord": [
          5289510,
          791014
        ],
        "disassembledName": "Rheinelbestr.",
        "id": "de:05513:5145",
        "isGlobalId": true,
        "name": "Gelsenkirchen Rheinelbestr.",
        "parent": {
          "name": "Gelsenkirchen",
          "type": "locality"
        },
        "productClasses": [
          4,
          5
        ],
        "properties": {
          "stopId": "20005145"
        },
        "type": "stop",
        "connectingMode": 100,
        "distance": 623,
        "duration": 9
      },
      {
        "coord": [
          5289265,
          790251
        ],
        "disassembledName": "Wiehagen",
        "id": "de:05513:6694",
        "isGlobalId": true,
        "name": "Gelsenkirchen Wiehagen",
        "parent": {
          "name": "Gelsenkirchen",
          "type": "locality"
        },
        "productClasses": [
          5,
          10
        ],
        "properties": {
          "stopId": "20006694"
        },
        "type": "stop",
        "connectingMode": 100,
        "distance": 657,
        "duration": 9
      }
    ],
    "coord": [
      5288715,
      790483
    ],
    "disassembledName": "Bahnhofcenter",
    "id": "coord:790483:5288715:MRCV:Altstadt (Gelsenkirchen), Bahnhofcenter:0",
    "name": "Altstadt (Gelsenkirchen), Bahnhofcenter",
    "parent": {
      "id": "placeID:5513000:1500000000",
      "name": "Altstadt (Gelsenkirchen)",
      "type": "locality"
    },
    "type": "address"
  }
  ]
  ```
</details>


### Journeys

```
Journey (multiple)
  |
  |--- interchanges <number>
  |--- legs <Leg>

Leg (at least one)
  |
  |--- duration <number>
  |--- origin <JourneyLocationElement>
  |--- destination <JourneyLocationElement>
  |--- transportation <Transportation>
  |--- hints <Info[]>
  |--- infos <Info[]>
  |--- footPathInfo* <Array<FootPathInfoClass>> [optional -> sometimes without interchange or transportation type === footpath]
  |--- pathDescriptions** <PathDescriptionClass[]> [optional -> only if transportation type === footpath or interchange included]
  |--- coords*** <Array<number>>
  |--- interchange <Interchange> [optional]
  |--- stopSequence <JourneyLocationElement[]>

 ??? |--- distance <number> ??? [never used in examples]
```

* Always typed as FootPathInfoClass
** Always typed as PathDescriptionClass
*** Always typed as Number.

| Use Case                 | count         | Id | Name | Type | Coordinates | Parent | Special Fields                               |
|--------------------------|---------------|----|------|------|-------------|--------|----------------------------------------------|
| Origin Location          | one           | yes| yes  | yes  | yes*        | yes    | departureTimePlanned, departureTimeEstimated |
| Destination Location     | one           | yes| yes  | yes  | yes*        | yes    | arrivalTimePlanned, arrivalTimeEstimated     |

* Always typed as Number.

<details>
  <summary>Example: Journey</summary>

  ```
  
  ```
</details>