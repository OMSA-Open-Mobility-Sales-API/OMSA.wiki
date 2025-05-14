# purpose

[tbd]

# main objectives
* Overarching modes
* Return On Investment - structured & understandable  
* Reuse (e.g. NeTEx, OTP outcomes)  

# example use case: offer & book
In this use case, we describe how a traveller searches for travel options at the operator 4W, adds some personal details (because 4W does not allow anonymous travel) and purchases (`books`) the selected travel option. Btw, 4W is a bus operator, but it could have been any operator.

## Search for options
The traveller uses a reseller, who uses a trip planner. The trip planner requests travel options at 4W, one of the legs of the trip can be executed by 4W.

Reseller calls: https://4W.mobility/OMSA/v1/processes/search-offers/execute
```json
{ "inputs": {
    "type": "SEARCH_OFFER",
    "timestamp": "2025-05-14T12:55:17.170Z",
    "specification": {
      "from": { "placeId": "JL:StopPoint:349-34123", "name": "Province Bl" }
      "to": { "placeId": "GPS:4.43243,51.3492340" },
      "startTime": "2025-05-14T12:55:17.170Z"
    },
    "travellers": [
      { "type": "user_profile",
        "requirements": [ { "type": "service", "class": "FIRST_CLASS" } ],
        "id": "9f7f69ec-d68c-4751-8ec4-fd059f820cb8",
        "ageGroup": "ADULT" }
    ]
  }
}
```
A few things can be noted in this request:
* the "placeId": it can be a direct reference to an external data source ('Reuse'). To facilitate this, there is another endpoint ( /collections/datasources/items ), which describes where to look when you bump into an external ID starting with e.g. 'JL:StopPoint'. This one probably will refer to a published NeTEx file.
* wordings like 'type: service', 'age group', and '(travel) specification'. These are directly related to Transmodel concepts and attributes.

The list of requirements can be long, including requests for luggage, PRM needs, bikes, etc. But also to specify a specific ServiceJourney, or even a specific asset (bike, seat, etc).

# state transition diagram 
* the relation between states, transitions and the OMSA implementation
* [[overview of functionality]]  

# FAQ