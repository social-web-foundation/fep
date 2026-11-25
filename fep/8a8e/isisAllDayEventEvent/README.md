# isAllDayEvent

URI
: `https://w3id.org/fep/8a8e/isAllDayEvent`

Label
: Whether the event lasts all day

Comment
: Indicates that the event covers whole calendar days, so only the dates of startTime and endTime are meaningful.

Domain
: [as:Event](https://www.w3.org/ns/activitystreams#Event)

Range
: Boolean

Is defined by
: [FEP-8a8e](https://w3id.org/fep/8a8e)


## Examples

Example usage of isAllDayEvent

```json
    {
      "@context": [
        "https://w3id.org/fep/8a8e",
        "https://www.w3.org/ns/activitystreams"
      ],
      "type": "Event",
      "id": "https://example.org/christmas-market",
      "name": "Christmas Market",
      "startTime": "2026-12-24T00:00:00+01:00",
      "endTime": "2026-12-24T23:59:59+01:00",
      "timezone": "Europe/Vienna",
      "isAllDayEvent": true
    }
    ```
