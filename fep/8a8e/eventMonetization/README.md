# eventMonetization

URI
: `https://w3id.org/fep/8a8e/eventMonetization`

Label
: How visitors pay for the event

Comment
: Indicates how visitors pay for an event.
Accepted values: `free`, `payAsYouWish`, `fixedPrice`.

Domain
: [as:Event](https://www.w3.org/ns/activitystreams#Event)

Range
: A string

Required
: No

Functional
: Yes

See also
: [offers](https://schema.org/offers)

Is defined by
: [FEP-8a8e](https://w3id.org/fep/8a8e)


## Examples

Example usage of eventMonetization

```json
    {
      "@context": [
        "https://w3id.org/fep/8a8e",
        "https://schema.org",
        "https://www.w3.org/ns/activitystreams"
      ],
      "type": "Event",
      "id": "https://example.org/concert",
      "name": "Object theatre",
      "startTime": "2026-12-12T20:00:00+01:00",
      "endTime": "2026-12-12T21:00:00+01:00",
      "eventMonetization": "payAsYouWish",
      "offers": [
        {
          "type": "Offer",
          "price": "10.00",
          "priceCurrency": "EUR",
          "name": "Reduced Ticket",
          "url": "https://tickets.example.org/concert"
        },
        {
          "type": "Offer",
          "price": "15.00",
          "priceCurrency": "EUR",
          "name": "Standard Ticket",
          "url": "https://tickets.example.org/concert"
        },
        {
          "type": "Offer",
          "price": "20.00",
          "priceCurrency": "EUR",
          "name": "Supporter Ticket",
          "url": "https://tickets.example.org/concert"
        }
      ]
    }
    ```
