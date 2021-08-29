## CTS endpoints

### Room
<hr>
* GET `/room`

get list of all the rooms, their corresponding sensors, and the inferred and measured inhabitants. 

|parameter|description|
|--|--|
|roomnr|the name of the room to search for|

example:
```json
GET "http://HOSTNAME/room?roomnr=A1"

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
  }
]
```

<hr> 

### Sensors 

* GET `/sensor`

get list of all sensors, PSS and RSS. 


|parameter|description|
|--|--|
|sensorid|the name of the sensor to search for|
|id|the mongoDB-internal id of the sensor to search for|

example:
```json
GET "http://HOSTNAME/sensor"

[
  {
    "inRoom": "6102641d1e6ab65d74c2ba4b",
    "_id": "610264091e6ab65d74c2ba45",
    "sensorID": "B1.a",
    "description": "RSS test",
    "__v": 0,
    "observation": {
      "timestamp": "1628070398",
      "inhabitants": [
        {
          "x": 0.5,
          "y": 0.5,
          "nearestNeighbor": null
        },
        {
          "x": 0.5,
          "y": 0.7,
          "nearestNeighbor": null
        }
      ]
    }
  },
  {
    "toRoom": "6101276df20aea2fc4cf03be",
    "fromRoom": null,
    "_id": "6101274cf20aea2fc4cf03b2",
    "sensorID": "A1.1",
    "__v": 0
  },
  {
    "toRoom": "6101276df20aea2fc4cf03be",
    "fromRoom": "61012787f20aea2fc4cf03ca",
    "_id": "61012752f20aea2fc4cf03b8",
    "sensorID": "A1.2",
    "__v": 0
  },
  {
    "toRoom": "6102641d1e6ab65d74c2ba4b",
    "fromRoom": null,
    "_id": "610263fc1e6ab65d74c2ba3f",
    "sensorID": "B1.1",
    "__v": 0
  }
]
```
<hr>
* Websocket `ws://{host}:{port}/sensor/rss/:sensorID`

Websocket connection with the observation feed of an rss.

|parameter|description|
|--|--|
|sensorID|the name of the sensor to create websocket connection with|

1. start feed by sending "init"
2. receive observational data whenever new observations have arrived
3. send "close" to close connection

<hr>
* POST `/sensor/pss/:sensorID`

post data from a Passageway Sensor System

|parameter|description|
|--|--|
|sensorID|the name of the sensor to post data for|

body parameters:
|key|description|example|
|--|--|--|
|timestamp|Unix-timestamp in seconds|1618891740|
|evnet|string, "in" or "out"|in|

<hr>
* POST `/sensor/rss/:sensorID`

post data from a Room Sensor System

|parameter|description|
|--|--|
|sensorID|the name of the sensor to post data for|

body parameters:
|key|description|example|
|--|--|--|
|timestamp|Unix-timestamp in seconds|1618891740|
|inhabitants|JSON-formatted array, containing objects with x, y, and NearestNeighbor-values|[{"x":3.5,"y":2.5,"nearestNeighbor":3.5},{"x":0.5,"y":0.7,"nearestNeighbor":3.5}]|
