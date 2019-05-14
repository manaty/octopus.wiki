Web API provides the means for building a browser-based administrative console for the Octopus server.

## Web socket Admin API

**Endpoint:** `ws://<host>:<port>/<jetty-context>/admin`

E.g. if the Jetty configuration is as follows:

```
jetty:
  context: /
  connectors:
    - type: http
      port: 9998
```

Then the Admin WS endpoint will be `ws://<host>:9998/admin`

Admin API sends the following messages:

1) List of known Octopus servers

```json
{
  "id" : <unique-numeric-id>,
  "type" : "servers",
  "syncResultsByAddress" : {
    "sadpotato1:9992" : [ {
      "finished" : 1557831685908,
      "delay" : 0,
      "error" : "Connection refused: 192.168.1.132:9992"
    } ]
  }
}
```

`syncResultsByAddress` field is a dictionary with keys being the remote server address and values being arrays of synchronization results (from the least to the most recent; currently, the array will contain only the single, most recent result). Synchronization result contains three fields:

- `finished`, which is the result's timestamp in UTC epoch milliseconds
- `delay`, which is a (signed) integer, designating the number of milliseconds, that it takes on average for the message to reach the remote server; this value is `0`, when there was a synchronization failure
- `error`, which is a textual description of the synchronization failure; this value is `null`, if the synchronization finished successfully

2) List of known clients (i.e. mobile apps)

```json
{
  "id" : <unique-numeric-id>,
  "type" : "clients",
  "syncResultsByHeadsetId" : {
    "EPOCPLUS-3B9ADF08": [ {
      "finished" : 1557831685908,
      "delay" : 1,
      "error" : null
    } ]
  }
}
```

`syncResultsByHeadsetId` field is a dictionary with keys being the headset ID and values being arrays of synchronization results (from the least to the most recent; currently, the array will contain only the single, most recent result). Synchronization result contains three fields:

- `finished`, which is the result's timestamp in UTC epoch milliseconds
- `delay`, which is a (signed) integer, designating the number of milliseconds, that it takes on average for the message to reach the client; this value is `0`, when there was a synchronization failure
- `error`, which is a textual description of the synchronization failure; this value is `null`, if the synchronization finished successfully

3) List of clients' mood states

```json
{
  "id" : <unique-numeric-id>,
  "type" : "clientstates",
  "statesByHeadsetId" : {
    "EPOCPLUS-3B9ADF08": [ {
      "state": "NEUTRE",
      "since": 1557831685908
    } ]
  }
}
```

`statesByHeadsetId` field is a dictionary with keys being the headset ID and values being arrays of state change events, received from the client (from the least to the most recent; currently, the array will contain only the single, most recent event). State change event contains two fields:

- `state`, which is a literal name of the `net.manaty.octopusync.api.State` gRPC enum; possible values are: `NEUTRE`, `FAIBLE_PLAISIR`, `PLAISIR_INTENSE`, `FRISSON_MUSICAL`
- `since`, which is the event's timestamp in UTC epoch milliseconds

4) List of known headsets

```json
{
  "id" : <unique-numeric-id>,
  "type" : "headsets",
  "statusByHeadsetId" : {
    "EPOCPLUS-3B9ADF08" : {
      "connected" : true,
      "clientSessionCreated" : true
    },
    "EPOCPLUS-HU74KZ12" : {
      "connected" : false,
      "clientSessionCreated" : false
    }
  }
}
```

`statusByHeadsetId` field is a dictionary with keys being the headset ID and values being the current headset status. Headset status contains two fields:

- `connected`, which is a boolean indicator of whether the headset is connected to the Emotiv PRO software or not (information is collected from the Emotiv PRO API)
- `clientSessionCreated`, which is a boolean indicator of whether the headset has been claimed by some client (i.e. a session has been created for this headset)