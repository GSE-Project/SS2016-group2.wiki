### SF_C4
**Url:**        ```/request/stop```

**Method:**     ```POST```

**Payload:**
```
{
    scheduleId: number,
    stopId: number,
    numberOfPersons: number, // Optional for Iteration 3 but should be present in Iteration 4
    deviceID: string // Id of the device. You could use it to undo the requestStop
}
```

### SF_C11

**Url:**       ```/request/stop/custom```

**Method:**     ```POST```

**Payload:**
```
{
    lineId: number,
    time: number,
    location: GeoJSONPoint,
    numberOfPersons: number, // Optional for Iteration 3 but should be present in Iteration 4
    deviceID: string // Id of the device. You could use it to undo the requestStop
}
```

### SF_C12

Will return the state of the **last** send request of ${device_id}. This may be optional for Iteration 3 but should be present in Iteration 4

**Url:**     ```/resquest/stop/status/${device_id}```

**Method:**	 ```GET```

**Payload**
```
{
	request: 'accepted'|'declined'|'unknown',
	reason?: string
}
```

### Responses (same for both requests):
#### Request processed & the stop has been scheduled successfully:

**HTTP Code:** ```200 OK```

**Payload:** The same as the request + some id of the saved request (if you store any) // @GSE-Project/group1 please tell us if you do

#### Request couldn't be stored:

**HTTP Code:** ```555``` 

**Payload:** Server exception why the request couldn't be processed


**Author:** @skaldo

**Status:** _ic/waiting for review_

**Reviewed:** @sholzer
**Reviewers Notes**
- ```555``` is an arbitrary _HTTP Server Error_ code with no official meaning (although otherwise used the 4xx codes represent only errors on the client site). 
- We already handled the convsersion from the timestamps to Date objects. So it's no problem for us to retrieve timestamps
- Added #SF_C12 needs to be defined in the documentation
- Clearified some questions

**Review Status:** _done_