## CTS endpoints

### Room

* GET `/room`

get list of all the rooms, their corresponding sensors, and the inferred and measured inhabitants. 

example:
```json
[
  {
    "inhabitants_inferred": 0,
    "inhabitants_naive": 0,
    "inhabitants_observed": 0,
    "lastEvent": "1628070381",
    "aoi": null,
    "_id": "6101276df20aea2fc4cf03be",
    "roomNumber": "A1",
    "description": "Raum mit gebäudeeingang",
    "passages": [
      {
        "_id": "6101274cf20aea2fc4cf03b2"
      },
      {
        "_id": "61012752f20aea2fc4cf03b8"
      }
    ],
    "__v": 0
  },
  {
    "inhabitants_inferred": 1,
    "inhabitants_naive": 1,
    "inhabitants_observed": 0,
    "lastEvent": "1628070381",
    "aoi": null,
    "_id": "61012787f20aea2fc4cf03ca",
    "roomNumber": "A2",
    "description": "Raum mit 1 Eingang zu A1",
    "passages": [
      {
        "_id": "61012752f20aea2fc4cf03b8"
      }
    ],
    "__v": 0
  },
  {
    "inhabitants_inferred": 0,
    "inhabitants_naive": 0,
    "inhabitants_observed": 0,
    "lastEvent": "1627546355238",
    "aoi": "610264091e6ab65d74c2ba45",
    "_id": "6102641d1e6ab65d74c2ba4b",
    "roomNumber": "B1",
    "description": "",
    "passages": [
      {
        "_id": "610263fc1e6ab65d74c2ba3f"
      }
    ],
    "__v": 0
  }
]
```

* GET `/room?roomnr=A113`
get a room by its name

<hr>