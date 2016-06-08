### SF_C4
**Url:**        ```/requestStop```

**Method:**     ```POST```

**Payload:**
```
{
    scheduleId: number, // I saw that you use IDs for the schedules. It would be grate to provide these to us too.
    stopId: number,
    numberOfPersons: number, // This would be optional for the future
    deviceID: string // Id of the device. You could use it to undo the requestStop
}
```

### SF_C11

**Url:**       ```/requestCustomStop```

**Method:**     ```POST```

**Payload:**
```
{
    lineId: number,
    time: date, // Or timestamp. Based on the preference of G1
    location: GeoJSONPoint,
    numberOfPersons: number, // This would be optional for the future
    deviceID: string // Id of the device. You could use it to undo the requestStop
}
```

### Responses (same for both requests):
#### Request processed & the stop has been scheduled successfully:

**HTTP Code:** ```200 OK```

**Payload:** The same as the request + some id of the saved request (if you store any)

#### Request couldn't be stored:

**HTTP Code:** ```TODO: find suitable one```

**Payload:** Server exception why the request couldn't be processed


**Author:** @skaldo

**Status:** _ic/waiting for review_

**Reviewed:** @sholzer?

**Review Status:** _ic_