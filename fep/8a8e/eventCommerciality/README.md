# eventCommerciality

URI
: `https://w3id.org/fep/8a8e/eventCommerciality`

Label
: Whether the event is organized for commercial purposes

Comment
: Indicates whether an event is organized for commercial (for-profit) or non-commercial (not-for-profit) purposes.
Accepted values: `nonCommercial`, `commercial`.

Domain
: [as:Event](https://www.w3.org/ns/activitystreams#Event)

Range
: A string

Required
: No

Functional
: Yes

See also
: [eventMonetization](https://w3id.org/fep/8a8e/eventMonetization)

Is defined by
: [FEP-8a8e](https://w3id.org/fep/8a8e)


## Examples

Example usage of eventCommerciality

```json
    {
      "@context": [
        "https://w3id.org/fep/8a8e",
        "https://www.w3.org/ns/activitystreams"
      ],
      "type": "Event",
      "id": "https://example.org/community-concert",
      "name": "Community Concert",
      "startTime": "2026-12-12T20:00:00+01:00",
      "endTime": "2026-12-12T21:00:00+01:00",
      "eventCommerciality": "nonCommercial"
    }
    ```
