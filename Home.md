# purpose

[tbd]

# main objectives
* Overarching modes
* Return On Investment - structured & understandable  
* Reuse (e.g. NeTEx, OTP outcomes)  

# example use case: search for offers
In this use case, we describe how a traveller searches for travel options at the operator 4W, adds some personal details (because 4W does not allow anonymous travel) and purchases (`books`) the selected travel option. Btw, 4W is a bus operator, but it could have been any operator.

## Search for options
The traveller uses a reseller, who uses a trip planner. The trip planner requests travel options at 4W, one of the legs of the trip can be executed by 4W.

### Request
Reseller calls: https://4W.mobility/OMSA/v1/processes/search-offers/execute
```json
{ "inputs": {
    "type": "SEARCH_OFFER",
    "timestamp": "2025-05-14T12:55:17.170Z",
    "specification": {
      "from": { "placeId": "JL:StopPoint:349-34123" }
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
* the "placeId": it can be a direct reference to an external data source (`Reuse`). To facilitate this, there is another endpoint ( /collections/datasources/items ), which describes where to look when you bump into an external ID starting with e.g. 'JL:StopPoint'. This one probably will refer to a published NeTEx file.
* wordings like 'type: service', 'age group', and '(travel) specification'. These are directly related to Transmodel concepts and attributes.

The list of requirements can be long, including requests for luggage, PRM needs, bikes, etc. But also to specify a specific ServiceJourney, or even a specific asset (bike, seat, etc). To create a simple request, we only added the requirement of a first class service.

### Response
4W can respond with a collection of offers (just one shown):
```json
{
  "type": "OfferCollection",
  "offers": [
    { "id": "5232f7f8-bfab-4330-a8ad-0eecefa3921f",
      "type": "offer",
      "properties": {
        "legs": [ {
            "id": "852a2cb0-35cb-4339-a091-510710c8e6cd",
            "type": "leg",
            "from": { "placeId": "JL:StopPoint:349-34123", "name": "Province Bl" },
            "to": { "placeId": "JL:StopPoint:391-3459", "name": "Destination somewhere" },
            "startTime": "2025-05-14T12:25:17.193Z", "endTime": "2025-05-14T13:55:17.193Z",
            "traveller": "9f7f69ec-d68c-4751-8ec4-fd059f820cb8",
            "state": "not_started",
            "price": { "amount": 3.62, "currencyCode": "EUR" },
            "products": [ "FIRST_CLASS_TICKET" ],
            "mode": "BUS", "assets": [ { "assetId": "JL:ServiceJourney:394-33921", "name": "Line 35" } ],
            "operator": { "organisationId": "4W", "name": "4W Travel org" } } ],
        "products": [ { "type": "product",
                        "productId": "FIRST_CLASS_TICKET",
                        "productName": "First class single trip ticket",
                        "guarantees": [ { "id": "PASSENGER_SUPPORT", "type": "guarantee" } ] } ],
        "price": { "amount": 3.62, "currencyCode": "EUR" },
        "summary": { "refundable": true },
        "expiryTime": "2025-05-13T12:55:17.193Z"
      },
      "links": [
        {
          "rel": "select-offers",
          "href": "/v1/processes/select-offers/execute",
          "type": "application/json",
          "method": "POST",
          "description": "Select this offer",
          "body": {
              "inputs": { "type": "select_offers",
                          "timestamp": "2025-05-14T13:23:25.004Z",
                          "offerIds": [ "5232f7f8-bfab-4330-a8ad-0eecefa3921f" ] }
          }
        }
      ]
    }
  ],
  "numberMatched": 1,
  "numberReturned": 1,
  "links": []
}
```
Some interesting notes:  
* It uses a fixed structure, containing 'type', 'offers' (in other results, this might be 'ancillaries', or other collection names), 'properties' and 'links'. This structure is used in all responses.
* It uses external data here again. Btw. a traveller ID can also be an external ID, like a reference to an eIDAS 2.0 wallet or account based ID.
* It uses 'links' to specify the possible 'next steps'. In this case, the offer can be selected, the result will be a package (SALES OFFER PACKAGE in Transmodel terminology), that can be purchased. Very convenient, and allows operators to specify explicitly the process flow of their implementation).
* Very often, the 'type' of an object is explicitly named, to make it understandable by human readers.
* For the technical people: using 'numberMatched', 'numberReturned' and the links 'next' and 'prev', paging is supported by default, using parameters in the request like 'limit' and 'offset'. 

This structure and generic process handling is facilitated by [OGC APIs](https://ogcapi.ogc.org/). This API implements OGC API Records and Processes (and a thiny bit of Features).

# state transition diagram 
![State Transition Diagram](https://github.com/OMSA-Open-Mobility-Sales-API/OMSA/blob/main/OMSA-STD.png)
This STD shows the general process flows from OMSA. Most transitions correspond with an endpoint in the OMSA specification.

## Transitions
|Transition|Endpoint|Description|
|---|---|---|
| **Offers** | | | 
|search offers| /processes/search-offers/execute | search for offer(s) |
| **Pre-sales** | | | 
|select offers| /processes/select-offers/execute | select the offer(s) into a single package, ready to modify or to purchase |
|update traveller| /processes/update-traveller/execute | update traveller (name, cards, licenses etc) |
|remove traveller| /processes/update-traveller/execute | update traveller (name, cards, licenses etc) |
| **Purchase** | | | 
|purchase offer| not implemented (yet) | directly purchase an offer, without configuring it |
|purchase product| not implemented (yet) | directly purchase a ticket, or use a shared bike |
|purchase package| /processes/purchase-package/execute | results in a pending package (not confirmed) |
|release package| /processes/release-package/execute | release the selected offers in the package |
|confirm package| /processes/confirm-package/execute | confirmation of the purchase |
|rollback package| /processes/rollback-package/execute | the pending purchase is rolled back |
| **After sales** | | | 
|extend expiry time| /processes/extend-expiry-time/execute | extend the purchase window |
|claim refund option| /processes/claim-refund-option/execute | claim one of the refund options |
|confirm refund option| /processes/confirm-refund-option/execute | confirm the option to refund |

As you can see, all endpoints have the same structure: 'processses', followed by an operation on a subject (like 'search' for 'offers') and 'execute'. This is result of the compliance with OGC API Processes. This meta-standard has a lot more advantages, like a standardized way to publish meta data of the complete implementation.

## Data sets
To support the transitions, there is also data required:
|Dataset|Endpoint|Description| 
|---|---|---|
|Datasources|/collections/datasources/items|Specification of external datasources (like NeTEx)|
|Ancillaries|/collections/ancillaries/items|Applicable ancillaries for a package (set of offers)|
|Assets|/collection/ancillaries/items|Applicable assets for a leg (like seats, or bikes)|
|Travel documents|/collections/travel-documents/items| References to tickets, and ways to open shared modes|
|Refund options|/collections/refund-options/items| Refund options applicable for a travel, offer, ticket, ...|

And again, a fixed structure: 'collections', followed by a collection name and 'items'. This time to comply with OGC API Records (and in case of ancillaries, even with OGC API Features, that returns geoJSON).

# FAQ

* Q: Is this usable for zonal tickets?  
  A: Absolutely. It is possible to deliver offers with only products, like zonal tickets.  
* Q: Is it possible to use this for 'swipe-in-swipe-out' scenario?  
  A: Not yet, but due to the structure of the API (complying with OGC APIs), it is not hard to extend it. A /processes/swipe-in-product/execute or something like that can be arranged.  
* Q: Relying on existing (local) data sources makes it hard to resell e.g. abroad. How would you address this?  
  A: OMSA focusses on standardizing the process, not the products. This opens up possibilities to migrate from existing, often peer-2-peer solutions to more commonly accepted specification, without breaking the bank.  
* Q: We don't use a 2-step purchase process. Can OMSA facilitate a purchase, delivering directly a confirmed purchase?  
  A: It can, but we don't want to make a lot of dialects. Therefore, we prescribe to return a PENDING package, but in the links, you can specify that the 'confirm-package' link is not mandatory. This implies that when the rollback expiry time has expired, the package will be confirmed automatically. When the 'confirm-package' link is mandatory to execute, it implies that an explicit confirm is required, otherwise the pending package will expire.
