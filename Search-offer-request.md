[home](https://github.com/OMSA-Open-Mobility-Sales-API/OMSA/wiki)

The search-offer request can contain this information:
* a travel specification (generic) OR a trip pattern (to connect to trip planners output)
* a list of travellers, including their details and requirements.

# Travel specification
  * start location & time
  * end location & time
  * and vias
  * all places can refer to external data sources (like VJ:StopPoint:3942), use the predefined prefix 'GPS' (like GPS:5.2343,23.34920) or refer to a user defined place, also placed in the request.

# Trip pattern
  * delivered by a trip planner
  * specifying service journeys
  * places (most likely only external specified stoppoints) as from and to
  * an operation date

# Travellers
The travellers are anonymous travellers (user profiles), individual travellers or travelling assets (a rare exception where you have to specify the car, instead of the traveller(s) inside).
  * user profile:
    * count (number of anonymous travellers in this travel party)
    * min/max age or ageGroup
    * min/max height
    * local resident
    * gender limitations
    * entitlements
    * requirements
  * individual traveller:
    * age
    * full name
    * a reference to the customer
    * entitlements
    * requirements
  * travelling asset:
    * reference (to e.g. a license plate)

## Entitlements
For each traveller, it is possible to enlist 'entitlements' (who are you, what do you have?) and requirements (what are you looking for?).  
The possible entitlements are:
* real life entitlements (I'm a soldier, or a student)
* card types (discount, travel, bank, credit, identity, ...)
* card (to exchange card details like numbers, validity dates, places of issue)
* license types (I have a driver's license)
* license (to exchange a driver's license number)
* commercial profiles, like the company promotion code, voucher codes, etc.  
If you don't use all entitlements, you can specify this already in the meta data endpoint /api.

## Requirements
There are many requirements. Luckily, you can specify already in the meta data which requirements you take into account. 
* organisational (I want to travel using DSB)
* spot reservation (I want to reserve a car spot for a car of x meter long), or just a seat location, if you have the seat plan.
* distribution (I want a e-ticket)
* routing 
* service
  * which product to use
  * which asset to use (important for shared modes)
  * which serviceJourney to use 
  * user needs, like PRM (referencing to external data)
  * class
  * requested facilities
* temporal requirements (possible travel window)
* equipment
* should it be cancellable, etc

## Exchange
At the end, you can specify a package you have bought earlier, and you want to exchange it for another.

# OGC Compliance

The request complies to the OGC API Processes standard, so all data can be found in the 'inputs' object, and there is a 'subscriber' element at the bottom, to specify the callback URL whenever the request is an asynchronous request.

# Example

An example request for requesting offers, to go from a stop place to a specific address, for an account based traveller, requesting to bring a bike and he/she needs assistance to board.
```json
{
  "inputs": {
    "type": "SEARCH_OFFER",
    "timestamp": "2025-05-15T06:42:05.358Z",
    "specification": {
      "from": { "placeId": "NYTC:StopPlace:34" },
      "to": { "placeId": "P:USER_DEF_1" },
      "startTime": "2025-05-15T06:42:05.358Z",
      "endTime": "2025-05-15T06:42:05.358Z",
      "placeDefinitions": [ { "placeId": { "placeId": "P:USER_DEF_1" }, 
                              "addressLine1": "Longstreet 9312",
                              "addressLine2": "Somewhere-East 34 NY" } ]
    },
    "travellers": [
      { "type": "individual_traveller",
        "entitlements": [ { "type": "ENTITLEMENT",
                            "id": "Student",
                            "entitlementType": "student" }
        ],
        "requirements": [ { "type": "spotReservation", "spotType": "vehicle_spot", "mode": "BIKE" },
          { "type": "network", "zones": [ { "zoneId": "NY-CTR", "name": "New Yark centrum" } ] },
          { "type": "service", "userNeeds": [ { "id": "NYTC:UN:Assistance", "name": "Boarding assistance" } ] }
        ],
        "id": "NYABT:USR:9420492384" }
    ]
  }
}
```
