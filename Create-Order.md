## General  ##

* List of [Order] available status
```
"submitted"    // Order is submitted, not dispatched yet, No cancel penalty
"confirmed"    // Rider assigned and ready for dispatch
"processed"    // Rider dispatched and order processing
"cancelled"    // Order cancelled by Vendor or any other reason
"completed"    // Order completed
```

## POST   /order  ##

Endpoint ini untuk membuat data order baru.

* Example
```
https://api.porter/v1/public/order
```

* [Body Json Schema](https://github.com/Qasico/porter-api/wiki/body-json-schema-(order))
* [Sample Json Body](https://github.com/Qasico/porter-api/wiki/Sample-Json-Body-(order))
* Response
```json
{
    "data": {
        "id": 190,
        "order_number": "200000081",
        "order_type": "standard",
        "standard_type": "regular",
        "cost_delivery": 32243,
        "order_status": "submitted",
        "created_at": "2018-03-29T11:17:01+07:00"
    },
    "status": "success",
    "total": 1
}
```