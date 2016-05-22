# The interface meetings notes are pushed here:

## 22.05.2016
### Participants:
 - Dominik Skalnik (G2)
 - Mohammad Baniasad (G1)

## Topics:

### GeoJSON:
 - use of the GeoJSON as a standard for the coordinates transmission

### TimeStamps:
 - agreed on the use of the unix timestamp: # of seconds since 1 January 1970
 - e.g. 1463926547559 corresponds to Tue Oct 19 2004 10:23:54 GMT+0200 (CEST)
 - timestamp at the end of the dataset should correspond to the last update any item in the dataset.

### RealTime informations:
 - Change of ./busses/:id/ to ./busses/:id/realTimeData
 - this API is going to provide all possible realtime related informations like: position, delay, seats..

### Routes:
 - agreed on using GeoJSON
 - example: in the document
 - precision: double

### Stop's schedules:
 - arrivingTime for time
 - the time is going to be in the 00:00:00 format as string
 - added lineName property

### Update:
 - all the objects are timestamps

### Not solved yet
 - #SF_C4 page 20 of the doc: https://docs.google.com/document/d/1E5iwka3XbtIlKH7SrMoKiDbxiYQo_cI9NPrwxsgaUqY/edit#