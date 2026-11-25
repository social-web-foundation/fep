---
slug: "8a8e"
authors: [André Menrath <andre.menrath@posteo.de>, les <lesion@autistici.org>]
status: DRAFT
discussionsTo: https://socialhub.activitypub.rocks/t/events-interoperability-validation-minimum-requirements-common-extensions/3849/
dateReceived: 2025-04-23
trackingIssue: https://codeberg.org/fediverse/fep/issues/565
---
# FEP-8a8e: A common approach to using the Event object type

## Summary

ActivityStreams defines the [Object Type `Event`](https://www.w3.org/TR/activitystreams-vocabulary/#dfn-event). In real-world applications, the event object immediately showed the need for extension. Applications featuring `Event` objects have often chosen to add additional attributes and clarifications (i.e., interpretations) in order to implement their particular use case. This proposal clarifies and extends the ActivityPub standard to address the needs that have arisen in real-world implementations.

This includes guidelines for the minimal interoperable event, physical location addresses, virtual locations, timezone, and clarification of how to control the visibility of events in federation.

These differences in how the aforementioned features are implemented have led to fragmentation in how events are published, discovered, and managed across platforms.

## What is not covered

We do not cover recurrence, multiple-scheduled, and connected events.
For more information on that, check out for example:
- [RFC 5545 Section 3.8.5.3](https://www.rfc-editor.org/rfc/rfc5545#section-3.8.5.3)
- [RFC 5545 Section 3.8.4.5](https://www.rfc-editor.org/rfc/rfc5545#section-3.8.4.5)

While this FEP does not directly address the following issues, it refers to other FEPs that solve these problems in a generic way:

- **Event attendance**: [FEP-1cbd]
- **Categorization in federation**: [FEP-2fa1]
- **Attributing event organizers**: [FEP-f12e]

## History

Fediverse applications, such as Mobilizon, Friendica, Gancio, and Hubzilla, have adopted varying approaches for handling ActivityPub events. Their different aims and the varying use cases have led to fragmentation in how events are published, discovered, and managed across federation.

Friendica and Hubzilla, for instance, follow the example set by ActivityStreams 2.0, using `Invite` for events, which seems to be very suited for smaller, more private gatherings, such as a birthday party. `Invite` seems natural when visibility is intentionally limited. On the other hand, applications like Mobilizon or Gancio have a focus on announcing public events and therefore chose to make use of the `Create` activity. Maybe another reason was that using creates eases interoperability with applications that do not support the `Invite` activity (yet). Furthermore, this may be justified because public events should as well be discoverable by anonymous actors, even by people who do not have an account in the Fediverse. This is achieved through federated event calendars, which are assembled by the instance administrators, who can add various federated event sources by following federated ActivityPub actors.

Within Mobilizon, for historical and internal reasons, the federated visibility of events is currently still controlled by whether a `Group` has published the `Event` or not, and whether the `Event` has also been announced at least once, rather than using `to`/`cc` (e.g., like Mastodon's "public silent"). In federation with other applications, this and other discrepancies led to issues, which have proven to be huge blockers. That's why this FEP sets out to define a common ground.

## Requirements

The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “MAY”, and “OPTIONAL” in this specification are to be interpreted as described in [RFC-2119](https://datatracker.ietf.org/doc/html/rfc2119.html).

**The context of attributes:** Attributes that have no context prefix or are displayed as a link are to be interpreted as being in the `https://www.w3.org/ns/activitystreams` context.

## Object Type Event

The ActivityStreams specification already defines an object type `Event` which is inheriting all properties from the base `Object`, so some properties useful for describing an event are already specified, but some others are missing, and an enhanced specification will help.

A publishing application MUST set the following properties on an `Event`, subject to the exception noted for `startTime`:

- [`name`](https://www.w3.org/ns/activitystreams#name): A simple, human-readable, plain-text title for the event. HTML markup MUST NOT be included. Values for the name MUST NOT be an empty string and the name MAY additionally be expressed using multiple language-tagged values.

- [`startTime`](https://www.w3.org/ns/activitystreams#startTime): The date and time describing the moment the event began or is scheduled to begin, in the format specified in the [Activity Stream 2.0 specification](https://www.w3.org/TR/activitystreams-core/#dates). `startTime` MAY be omitted if the event is postponed and a [`previousStartTime`](https://w3id.org/fep/8a8e/previousStartTime) is set instead.

- [`endTime`](https://www.w3.org/ns/activitystreams#endTime): The date and time when the event ends or is scheduled to end in the format as specified in the [Activity Stream 2.0 specification](https://www.w3.org/TR/activitystreams-core/#dates). The `endTime` MUST be a later date than the `startTime`. If the event is open-ended, it still MUST include an end time at which applications (not humans) can treat the event as having ended,and SHOULD set [`displayEndTime`](https://w3id.org/fep/8a8e/displayEndTime) to `false` (see [Events with Open End](#events-with-open-end)).

```json
{
  "@context": [
    "https://w3id.org/fep/8a8e",
    "https://www.w3.org/ns/activitystreams"
  ],
  "type": "Event",
  "id": "https://example.org/foo",
  "name": "New years party",
  "startTime": "2014-12-31T23:00:00Z",
  "endTime": "2015-01-01T06:00:00Z"
}
```

### Events with Open End

If the event is open-ended, or the `endTime` is not intended to be displayed to humans, the property [`displayEndTime`](https://w3id.org/fep/8a8e/displayEndTime) SHOULD be used and set to `false`.

Consuming applications receiving an `Event` with:

- an `endTime` set and no [`displayEndTime`](https://w3id.org/fep/8a8e/displayEndTime) set MUST treat that event as if [`displayEndTime`](https://w3id.org/fep/8a8e/displayEndTime) is set to `true`, requiring the `endTime` to be displayed.
- no `endTime` set: this violates the publisher requirement above, but consuming applications MUST tolerate it and MUST treat the event as if [`displayEndTime`](https://w3id.org/fep/8a8e/displayEndTime) were set to `false`, to avoid misleading users. In such cases, the consuming application MAY infer an `endTime` for internal purposes (for example, sorting or deciding until when the event is listed in a calendar view).

### All-day events

An `Event` that lasts for whole calendar days rather than for specific times can be marked with the [`isAllDayEvent`](https://w3id.org/fep/8a8e/isAllDayEvent) property set to `true`.

Publishers of an all-day event:

- MUST set `isAllDayEvent` to `true`.
- MUST set `startTime` to the start of the first day and `endTime` to the
  last second of the last day (for example `00:00:00` and `23:59:59`),
  both in the event's local time.

Consuming applications that support `isAllDayEvent` and receive it set to `true`:

- MUST display only the dates, not the times.
- MUST take the dates from the local time in the event's `timezone`. If
  there is no `timezone`, use the local time given by the offset in
  `startTime` and `endTime`.
- MUST NOT convert the dates to the viewer's time zone, because an all-day
  event on 24 December is on 24 December for everybody.

If `isAllDayEvent` is absent or `false`, the event is treated as a normal event with specific times.

Consuming applications that do not support `isAllDayEvent` will show the event as a normal event from 00:00 to 23:59, which is an acceptable fallback.

### Time zone

This FEP defines a [`timezone`](https://w3id.org/fep/8a8e/timezone) property to support time zone information for events, enabling consistent handling of local "wall times".

> [!NOTE]
> The "time-offset" component in the `startTime` and `endTime` properties does not correlate to timezones, and while times that include the "time-offset" component work well for timestamps, they cannot be reliably converted to and from local "wall times" without additional information and processing. See [https://www.w3.org/TR/activitystreams-core/#dates](https://www.w3.org/TR/activitystreams-core/#dates)

For this reason, if the `Event` is primarily conducted in a single specific time-zone, the application SHOULD use the [`timezone`](https://w3id.org/fep/8a8e/timezone) property.

In case the [`timezone`](https://w3id.org/fep/8a8e/timezone) property is specified it MUST be a specific IANA time zone identifier included in the [IANA Time Zone Database](https://data.iana.org/time-zones/tz-link.html) (often called tz or zoneinfo, see [https://www.w3.org/TR/timezone/#time-zone-identifiers](https://www.w3.org/TR/timezone/#time-zone-identifiers)).

<!--
  Evaluated @id / @type for @context:
   https://iana.org/time-zones
   https://www.w3.org/2006/timezone
   https://www.w3.org/2006/time#timezone
   https://www.w3.org/2007/uwa/context/common.owl#tzName
   https://www.w3.org/2007/uwa/context/common.owl#TimeZone
   https://www.w3.org/TR/timezone/
   https://www.w3.org/TR/timezone/#tz-definition
   https://www.w3.org/TR/timezone/#time-zone-identifiers -->

```json
{
  "@context": [
    "https://w3id.org/fep/8a8e",
    "https://www.w3.org/ns/activitystreams"
  ],
  "type": "Event",
  "id": "https://example.org/foo",
  "name": "New years party",
  "startTime": "2014-12-31T23:00:00+01:00",
  "endTime": "2015-01-01T04:00:00+01:00",
  "timezone": "Europe/Rome"
}
```

### Location

ActivityStreams provides a flexible framework for representing locations, as outlined in [this section of the specification](https://www.w3.org/TR/activitystreams-vocabulary/#places).
However, its flexibility can sometimes lead to ambiguity.
This section aims to establish a clear and consistent format for representing the locations of events, whether they are physical, virtual, or mixed.

Rather than creating a new schema, this specification cherry picks definitions from [Schema.org](https://schema.org/)

#### Physical


To provide postal information for a physical `Event`, the `Place` object in the event's `location` property SHOULD include an [`address`](https://schema.org/address) property:

- If structured address data is available, [`address`](https://schema.org/address) MUST be a [`PostalAddress`](https://schema.org/PostalAddress).
- Otherwise, [`address`](https://schema.org/address)  MAY be a plain text string.
- Consuming applications MUST accept both forms and convert them to their internal representation.

It is RECOMMENDED to provide geolocation data via `longitude` and `latitude`, as filtering by these properties is crucial in federation. If the coordinates are unknown, omit both properties.

> [!NOTE]
> Even if users don't enter coordinates themselves, the source server should try to geocode the address once when the event is created. This prevents every consuming server from repeating the same lookup.

Example with pure text address:

```json
{
  "@context": [
    "https://schema.org",
    "https://www.w3.org/ns/activitystreams"
  ],
  "type": "Event",
  "id": "https://example.org/new-year-party",
  "name": "New years party",
  "startTime": "2014-12-31T23:00:00+01:00",
  "endTime": "2015-01-01T04:00:00+01:00",
  "location": {
    "type": "Place",
    "name": "Foo Bar",
    "address": "15 Fediverse Street, 8010 Fediverse Town, Austria",
    "latitude": 47.06829,
    "longitude": 15.45634
  }
}
```

Example with address of type `https://schema.org/PostalAddress`:

```json
{
  "@context": [
    "https://schema.org",
    "https://www.w3.org/ns/activitystreams"
  ],
  "type": "Event",
  "id": "https://example.org/new-year-party",
  "name": "New years party",
  "startTime": "2014-12-31T23:00:00-08:00",
  "endTime": "2015-01-01T04:00:00-08:00",
  "location": {
    "id": "https://example.org/locations/1",
    "type": "Place",
    "name": "Foo Bar",
    "address": {
      "type": "PostalAddress",
      "addressCountry": "Austria",
      "addressLocality": "Fediverse Town",
      "addressRegion": "Steiermark",
      "postalCode": "8010",
      "streetAddress": "15 Fediverse Street"
    },
    "latitude": 47.077892,
    "longitude": 15.460744
  }
}
```

#### Virtual

An `Event` may take place online, for example in a meeting room or as a livestream.

If the event has an online location, `location` MUST contain a [`VirtualLocation`](https://schema.org/VirtualLocation) object.

- Publishers SHOULD set `name` and `url`.
- Consumers SHOULD be able to display `name` and link to `url`.
- Consumers MUST NOT assume the link is interactive; it may be a meeting
  room or a one-way stream.

```json
{
  "@context": [
    "https://schema.org",
    "https://www.w3.org/ns/activitystreams"
  ],
  "type": "Event",
  "id": "https://example.org/new-year-party",
  "name": "Fediverse Moderation Meeting",
  "startTime": "2014-12-31T23:00:00-08:00",
  "endTime": "2015-01-01T04:00:00-08:00",
  "location": {
    "type": "VirtualLocation",
    "name": "Jitsi Meet Meeting Link",
    "url": "https://jitsi.example.org/fediverse-moderation-meeting"
  }
}
```

#### Hybrid

An `Event` may have multiple entries in `location`, for example one physical `Place` and one or more `VirtualLocation` objects.

Applications that cannot store or display all entries SHOULD keep as many as they support. If an application supports only one location of a given type (for example, a single physical place), it SHOULD use the first entry of that type and MAY ignore the others.

```json
{
  "@context": [
    "https://schema.org",
    "https://www.w3.org/ns/activitystreams"
  ],
  "type": "Event",
  "id": "https://example.org/new-year-party",
  "name": "Discussion about the Fediverse",
  "startTime": "2014-12-31T23:00:00-08:00",
  "endTime": "2015-01-01T04:00:00-08:00",
  "location": [
    {
      "type": "Place",
      "name": "Fediverse University",
      "url": "https://university.example.com",
      "address": "15 Fediverse Street, 1337 Fediverse Town, Fediverse Country"
    },
    {
      "type": "VirtualLocation",
      "name": "Big Blue Button Participation Link",
      "url": "https://bbb.example.com/meeting-room-1"
    },
    {
      "type": "VirtualLocation",
      "name": "Live Stream",
      "url": "https://peertube.example.com/fediverse-discussion"
    }
  ]
}
```

### Event status

To indicate the status of an `Event`, the `https://w3id.org/fep/8a8e/eventStatus` property SHOULD be used. As a fallback, it is *RECOMMENDED* to also support the `status` property, especially for incoming remote events, which might contain a value from `https://www.w3.org/2002/12/cal/ical#status`.

The possible values for the `https://w3id.org/fep/8a8e/eventStatus` are:
- [EventCancelled](https://w3id.org/fep/8a8e/EventCancelled)
- [EventMovedOnline](https://w3id.org/fep/8a8e/EventMovedOnline)
- [EventPostponed](https://w3id.org/fep/8a8e/EventPostponed)
- [EventRescheduled](https://w3id.org/fep/8a8e/EventRescheduled)
- [EventScheduled](https://w3id.org/fep/8a8e/EventScheduled)
- [EventTentative](https://w3id.org/fep/8a8e/EventTentative)

> [!NOTE]
> `https://w3id.org/fep/8a8e/eventStatus` is almost identical to `https://schema.org/eventStatus`, however it has an additional status type for the event being tentative, which is leaned on iCalendar's `TENTATIVE`.

When consuming applications parse for an event status:

- If no status is present, consumers MUST treat the event as [`EventScheduled`](https://w3id.org/fep/8a8e/EventScheduled).
- If the application does not support all statuses, it MAY map them to the closest internal status. It MUST NOT map a status to one that would mislead users about whether the event takes place (for example, `EventCancelled` MUST NOT be shown as scheduled).
- If the status value is not recognized, consumers SHOULD NOT treat the event as scheduled and SHOULD display it without a status or flag it as unknown.

### Managing attendees in ActivityPub

For an event, the primary goal of a social application might be to communicate about it. At the same time, managing its attendees in the same place might not be wanted.

- **Not managing attendees at all:** If an *event* does not manage attendees at all this MUST be indicated by using the [`joinMode`](https://w3id.org/fep/8a8e/joinMode) property and set it to `none`.
- **Managing attendees externally:** If an application does not handle attendees of an *event* via ActivityPub, but knows of an external URL which handles the attendee management [`joinMode`](https://w3id.org/fep/8a8e/joinMode) MUST be set to `external` and [`externalParticipationUrl`](https://w3id.org/fep/8a8e/externalParticipationUrl) MUST specify that URL.
- **Managing attendees in ActivityPub:** [FEP-1cbd] SHOULD be used.

### Event Banner and Poster Images

#### Flyer

If the event has an image in the style of a flyer or a share-pic which is representing the whole event (i.e., is also containing at least the name and start-date in the image) this image SHOULD be set using the `image` attribute.

#### Banner

If the `Event` has a particular banner image, this image SHOULD be set as the first `attachment` of type `Image` (type `Document` is also valid but not *RECOMMENDED*). To indicate that an image from within the `attachment` attribute of an `Event` SHOULD be preferred over the flyer/share-pic image(s) within `image` attribute, for the use of list pages and header images, the property [`isBannerImage`](https://w3id.org/fep/8a8e/isBannerImage) SHOULD be set.

Federated event calendars usually have thumbnail images with fixed aspect ratios. Therefore, [`focalPoint`](https://docs.joinmastodon.org/spec/activitypub/#focalPoint) SHOULD be set.

> [!NOTE]
> Providing multiple versions of banner images and specifying `width` and `height` gives consuming applications the most flexibility to choose the most appropriate one based on aspect ratio.

```json
{
  "@context": [
    "https://www.w3.org/ns/activitystreams",
    {
      "toot": "http://joinmastodon.org/ns#",
      "focalPoint": {
        "@container": "@list",
        "@id": "toot:focalPoint"
      }
    }
  ],
  "type": "Event",
  "id": "https://example.org/new-year-party",
  "name": "New years party",
  "startTime": "2014-12-31T23:00:00-08:00",
  "endTime": "2015-01-01T04:00:00-08:00",
  "image": {
    "type": "Image",
    "mediaType": "image/jpeg",
    "url": "https://example.com/images/new-year-party-flyer.png",
    "focalPoint": [
      -0.55,
      0.43
    ]
  }
}
```

### Event Categories

Federated event platforms benefit from a shared understanding of general event categories. Categories serve a distinct purpose from user-generated tags or hashtags. While hashtags are typically entered freely and reflect a specific language, event categories are drawn from a limited, generalized set, making them more suitable for tasks like filtering events in aggregated or joined calendars.

#### Interoperable categories

If an `Event`'s topic or form is categorized, [FEP-2fa1] MUST be used. This FEP explains how to use interoperable semantic categories (concepts).

#### Legacy category property

Mobilizon introduced a property category which contained enum-like strings.
For backwards with old Mobilizon instances compatibility it is RECOMMENDED to make use of the [`category`](https://w3id.org/fep/8a8e/category) property as a fallback if no [FEP-2fa1]-like categories are present.

### Discoverability

Fediverse applications that feature `Event` objects MAY provide public calendars, search functions or grouped visualization pages (e.g., for tags or categories) that display events from multiple federated sources.
In both cases these MUST NOT include events from federation that do not have `https://www.w3.org/ns/activitystreams#Public` (also `as:Public` or `Public` is valid) set in `to`. However, they MAY appear within a local representation of the event's attributed actors, if `Public` set in `cc`.

The discoverability of an incoming event from federation MUST NOT be controlled by the type of the actor set in `attributedTo` or by the `Activity` the event was received (e.g., `Announce`, `Create`).

### Attributing the event's organizers

Events SHOULD indicate their organizers by using [FEP-f12e].

### Commerciality

To indicate whether an `Event` is organized for commercial purposes, publishers MAY set the [`eventCommerciality`](https://w3id.org/fep/8a8e/eventCommerciality) property.
Possible values are:

- `nonCommercial`: the event is not organized for profit (for example, community, volunteer or benefit events).
- `commercial`: the event is organized for profit.

The value of [`eventCommerciality`](https://w3id.org/fep/8a8e/eventCommerciality) is a self-declaration by the publisher. Consuming applications

- MAY use it for filtering and display.
- SHOULD NOT assume events where it is absent as non-commercial.

### Monetization

To indicate how visitors pay for an `Event`, publishers MAY set the [`eventMonetization`](https://w3id.org/fep/8a8e/eventMonetization) property. Possible values are:

- `free`: no payment is expected.
- `payAsYouWish`: the visitor chooses the amount, including donations.
- `fixedPrice`: a fixed price is charged.

[`eventMonetization`](https://w3id.org/fep/8a8e/eventMonetization) describes how visitors pay. It is independent of [`eventCommerciality`](https://w3id.org/fep/8a8e/eventCommerciality), which describes the organizer's purpose.
For example, a benefit concert can be `nonCommercial` and `fixedPrice`, or a pub-quiz event might have a `free` entrance while still being for-profit.

Consuming applications

- MUST NOT assume an event is free if [`eventMonetization`](https://w3id.org/fep/8a8e/eventMonetization) is absent. The price is unknown.
- MUST treat unrecognized values as if [`eventMonetization`](https://w3id.org/fep/8a8e/eventMonetization) were absent.

#### Price

_This section is non-normative._

If the price for an event is known, publishers MAY consider

- describing it with a minimal [schema.org `Offer`](https://schema.org/Offer) in [`offers`](https://schema.org/offers).
- using a `Proposal` as defined in [FEP-0837](https://w3id.org/fep/0837).

## Upcoming Events Collection

Every `actor` that has published `Event`s SHOULD have an [`upcomingEvents`](https://w3id.org/fep/8a8e/upcomingEvents) collection to list their future or ongoing events.

This collection MAY also be used on other objects that are involved in upcoming events, such as categories.

This collection MUST follow these rules:

- **Collection Type**:  
  The collection MUST be an `OrderedCollection` or one of its subtypes.

- **Ordering**:
  Events MUST be ordered in ascending order by their `startTime`, with the earliest events appearing first.

- **Items**:  
  Each item in the collection MUST meet the following criteria:
  - **Type**: The item MUST be of type `Event` or one of its subtypes.
  - **Time**: The `Event`'s `endTime` MUST NOT be earlier than the current time, i.e., the event is ongoing or scheduled in the future.
  - **Involvement**: The event MUST be involved in the object containing the collection, for example
    - The `Actor` is included in the `Event`'s `organizers` collection.
    - The `Actor` owns the `Event`, i.e., is part of the `Event`'s `attributedTo`.
    - The `Event` is in the actor's `shares` collection, and the `Event` shares the same host with the `actor` (think of relay and group `Actor`s).

## Terms

Note that the terms `joinMode` and `externalParticipationUrl` are compatible with and also leaned on the extensions [defined by Mobilizon](https://docs.mobilizon.org/5.%20Interoperability/1.activity_pub/).

<section id="displayEndTime" resource="https://w3id.org/fep/8a8e/displayEndTime" typeof="owl:DatatypeProperty">
  <h3>displayEndTime</h3>
  <dl>
    <dt>URI</dt>
    <dd><code>https://w3id.org/fep/8a8e/displayEndTime</code></dd>
    <dt>Label</dt>
    <dd property="rdfs:label" lang="en">Whether to display the endTime</dd>
    <dt>Comment</dt>
    <dd property="rdfs:comment" lang="en">A property that defines whether the end time of an object, like for example an event, should be displayed.</dd>
    <dt>Domain</dt>
    <dd><a property="rdfs:domain" href="https://www.w3.org/ns/activitystreams#Object">as:Object</a></dd>
    <dt>Range</dt>
    <dd property="rdfs:range" resource="xsd:boolean">Boolean</dd>
    <dt>Is defined by</dt>
    <dd><a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e">FEP-8a8e</a></dd>
  </dl>
  <pre title="Example usage of displayEndTime" lang="json">
    <code>
    {
      "@context": [
        "https://w3id.org/fep/8a8e",
        "https://www.w3.org/ns/activitystreams"
      ],
      "type": "Event",
      "displayEndTime": false
    }
    </code>
  </pre>
</section>

<section id="isAllDayEvent" resource="https://w3id.org/fep/8a8e/isAllDayEvent" typeof="owl:DatatypeProperty">
  <h3>isAllDayEvent</h3>
  <dl>
    <dt>URI</dt>
    <dd><code>https://w3id.org/fep/8a8e/isAllDayEvent</code></dd>
    <dt>Label</dt>
    <dd property="rdfs:label" lang="en">Whether the event lasts all day</dd>
    <dt>Comment</dt>
    <dd property="rdfs:comment" lang="en">Indicates that the event covers whole calendar days, so only the dates of startTime and endTime are meaningful.</dd>
    <dt>Domain</dt>
    <dd><a property="rdfs:domain" href="https://www.w3.org/ns/activitystreams#Event">as:Event</a></dd>
    <dt>Range</dt>
    <dd property="rdfs:range" resource="xsd:boolean">Boolean</dd>
    <dt>Is defined by</dt>
    <dd><a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e">FEP-8a8e</a></dd>
  </dl>
  <pre title="Example usage of isAllDayEvent" lang="json">
    <code>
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
    </code>
  </pre>
</section>

<section id="upcomingEvents" resource="https://w3id.org/fep/8a8e/upcomingEvents" typeof="owl:ObjectProperty">
  <h3>upcomingEvents</h3>
  <dl>
    <dt>URI</dt>
    <dd><code>https://w3id.org/fep/8a8e/upcomingEvents</code></dd>
    <dt>Label</dt>
    <dd property="rdfs:label" lang="en">Ordered collection of upcoming Events</dd>
    <dt>Comment</dt>
    <dd property="rdfs:comment" lang="en">An ActivityStreams OrderedCollection of Event objects that have either startTime or endTime property in the future, sorted by startTime with the earliest first.</dd>
    <dt>Range</dt>
    <dd property="rdfs:range" resource="as:OrderedCollection">An OrderedCollection (@id)</dd>
    <dt>Is defined by</dt>
    <dd><a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e">FEP-8a8e</a></dd>
  </dl>
  <pre title="Example usage of upcomingEvents" lang="json">
    <code>
    {
      "@context": [
        "https://w3id.org/fep/8a8e",
        "https://www.w3.org/ns/activitystreams"
      ],
      "type": "Organization",
      "upcomingEvents": {
        "type": "OrderedCollection",
        "items": [
          { "type": "Event", "startTime": "2025-06-01T12:00:00Z" },
          { "type": "Event", "startTime": "2025-07-15T15:30:00Z" }
        ]
      }
    }
    </code>
  </pre>
</section>

<section id="timezone" resource="https://w3id.org/fep/8a8e/timezone" typeof="owl:DatatypeProperty">
  <h3>timezone</h3>
  <dl>
    <dt>URI</dt>
    <dd><code>https://w3id.org/fep/8a8e/timezone</code></dd>
    <dt>Label</dt>
    <dd property="rdfs:label" lang="en">The timezone of an Event</dd>
    <dt>Comment</dt>
    <dd property="rdfs:comment" lang="en">Indicates the timezone for which the time(s) indicated in the event are given. The value provided should be among those listed in the IANA Time Zone Database.</dd>
    <dt>Is defined by</dt>
    <dd><a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e">FEP-8a8e</a></dd>
    <dt>Range</dt>
    <dd property="rdfs:range" resource="rdfs:Literal">IANA Time Zone identifier</dd>
    <dt>Required</dt>
    <dd>No</dd>
    <dt>Functional</dt>
    <dd>No</dd>
  </dl>
  <pre title="Example usage of timezone" lang="json">
    <code>
    {
      "@context": [
        "https://w3id.org/fep/8a8e",
        "https://www.w3.org/ns/activitystreams"
      ],
      "type": "Event",
      "id": "https://example.org/events/new-years-party",
      "name": "New years party",
      "startTime": "2014-12-31T23:00:00Z",
      "endTime": "2015-01-01T06:00:00Z",
      "timezone": "Europe/Vienna"
    }
    </code>
  </pre>
</section>

<section id="joinMode" resource="https://w3id.org/fep/8a8e/joinMode" typeof="owl:DatatypeProperty">
  <h3>joinMode</h3>
  <dl>
    <dt>URI</dt>
    <dd><code>https://w3id.org/fep/8a8e/joinMode</code></dd>
    <dt>rdfs:label</dt>
    <dd property="rdfs:label" lang="en">Join mode</dd>
    <dt>rdfs:comment</dt>
    <dd property="rdfs:comment" lang="en">
      Indicator of how new members may be able to join an event.
      Accepted values: <code>free</code>, <code>restricted</code>, <code>external</code>, <code>none</code>, <code>invite</code>.
      If <code>external</code>, you must also set <a href="https://w3id.org/fep/8a8e/externalParticipationUrl"><code>externalParticipationUrl</code></a>.
    </dd>
    <dt>rdfs:domain</dt>
    <dd>
      <a property="rdfs:domain" href="https://www.w3.org/ns/activitystreams#Event">as:Event</a>
    </dd>
    <dt>rdfs:range</dt>
    <dd property="rdfs:range" resource="xsd:string">A string</dd>
    <dt>rdfs:isDefinedBy</dt>
    <dd>
      <a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e/">FEP‑8a8e</a>
    </dd>
  </dl>

  <pre title="Example: restricted" lang="json">
<code>{
  "@context": [
    "https://w3id.org/fep/8a8e",
    "https://www.w3.org/ns/activitystreams"
  ],
  "type": "Event",
  "url": "http://example.org/events/1234",
  "joinMode": "restricted"
}
</code>
  </pre>

  <pre title="Example: external" lang="json">
<code>{
  "@context": [
    "https://w3id.org/fep/8a8e",
    "https://www.w3.org/ns/activitystreams"
  ],
  "type": "Event",
  "url": "http://example.org/events/1234",
  "joinMode": "external",
  "externalParticipationUrl": "https://www.escample.org/events/1234/participate"
}
</code>
  </pre>
</section>


<section id="externalParticipationUrl" resource="https://w3id.org/fep/8a8e/externalParticipationUrl" typeof="owl:DatatypeProperty">
  <h3>externalParticipationUrl</h3>
  <dl>
    <dt>URI</dt>
    <dd><code>https://w3id.org/fep/8a8e/externalParticipationUrl</code></dd>
    <dt>rdfs:label</dt>
    <dd property="rdfs:label" lang="en">External participation URL</dd>
    <dt>rdfs:comment</dt>
    <dd property="rdfs:comment" lang="en">
      A URL that points to an external platform where people can join the event or where they can buy tickets for the event. Required if <a href="https://w3id.org/fep/8a8e/"><code>joinMode</code></a> is set to <code>external</code>.
    </dd>
    <dt>rdfs:domain</dt>
    <dd><a property="rdfs:domain" href="https://www.w3.org/ns/activitystreams#Event">as:Event</a></dd>
    <dt>rdfs:range</dt>
    <dd property="rdfs:range" resource="xsd:anyURI">xsd:anyURI</dd>
    <dt>rdfs:isDefinedBy</dt>
    <dd><a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e">FEP‑8a8e</a></dd>
  </dl>

  <pre title="Example usage of externalParticipationUrl" lang="json">
<code>{
  "@context": [
    "https://w3id.org/fep/8a8e",
    "https://www.w3.org/ns/activitystreams"
  ],
  "type": "Event",
  "url": "http://example.org/events/1234",
  "joinMode": "external",
  "externalParticipationUrl": "https://www.meetup.com/somegroup/events/00000/"
}
</code>
  </pre>
</section>

<section id="isBannerImage" resource="https://w3id.org/fep/8a8e/isBannerImage" typeof="owl:DatatypeProperty">
  <h3>isBannerImage</h3>
  <dl>
    <dt>URI</dt>
    <dd><code>https://w3id.org/fep/8a8e/isBannerImage</code></dd>
    <dt>rdfs:label</dt>
    <dd property="rdfs:label" lang="en">Image is a banner image</dd>
    <dt>rdfs:comment</dt>
    <dd property="rdfs:comment" lang="en">
      Whether an image is an (events) banner image.
    </dd>
    <dt>rdfs:domain</dt>
    <dd><a property="rdfs:domain" href="https://www.w3.org/ns/activitystreams#Image">as:Image</a></dd>
    <dt>rdfs:range</dt>
    <dd property="rdfs:range" resource="xsd:boolean">Boolean</dd>
    <dt>rdfs:isDefinedBy</dt>
    <dd><a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e">FEP‑8a8e</a></dd>
  </dl>

  <pre title="Example usage of isBannerImage" lang="json">
<code>{
  "@context": [
    "https://w3id.org/fep/8a8e",
    "https://www.w3.org/ns/activitystreams",
    {
      "toot": "http://joinmastodon.org/ns#",
      "focalPoint": {
        "@container": "@list",
        "@id": "toot:focalPoint"
      }
    }
  ],
  "type": "Event",
  "id": "https://example.org/new-year-party",
  "name": "New years party",
  "startTime": "2014-12-31T23:00:00-08:00",
  "endTime": "2015-01-01T04:00:00-08:00",
  "image": {
    "type": "Image",
    "mediaType": "image/jpeg",
    "url": "https://example.com/images/new-year-party-flyer.png",
    "focalPoint": [
      -0.55,
      0.43
    ]
  },
  "attachment": [
    {
      "type": "Image",
      "mediaType": "image/jpeg",
      "url": "https://example.com/images/new-year-party-banner.png",
      "width": 1000,
      "height": 500,
      "isBannerImage": true
    }
  ]
}
</code>
  </pre>
</section>

<section id="eventStatus" resource="https://w3id.org/fep/8a8e/eventStatus" typeof="rdf:Property">
<h3>eventStatus</h3>
<dl>
<dt>URI</dt>
<dd><code>https://w3id.org/fep/8a8e/eventStatus</code></dd>
<dt>Label</dt>
<dd property="rdfs:label" lang="en">The events status is</dd>
<dt>Comment</dt>
<dd property="rdfs:comment" lang="en">An eventStatus of an event represents its status; particularly useful when an event is cancelled or rescheduled.</dd>
<dt>Domain</dt>
<dd><a property="rdfs:domain" resource="as:Event" href="https://www.w3.org/ns/activitystreams#Event">Event</a></dd>
<dt>Range</dt>
<dd><a property="rdfs:range" resource="https://w3id.org/fep/8a8e/EventStatusType" href="https://w3id.org/fep/8a8e/EventStatusType">EventStatusType</a> (@vocab)</dd>
<dt>Required</dt>
<dd property="owl:minCardinality" content="0" datatype="xsd:nonNegativeInteger">No</dd>
<dt>Functional</dt>
<dd property="owl:maxCardinality" content="1" datatype="xsd:nonNegativeInteger">Yes</dd>
<dt>See also</dt>
<dd><a property="rdfs:seeAlso" href="https://w3id.org/fep/8a8e/EventCancelled">EventCancelled</a> | <a property="rdfs:seeAlso" href="https://w3id.org/fep/8a8e/EventScheduled">EventScheduled</a> | <a property="rdfs:seeAlso" href="https://w3id.org/fep/8a8e/EventTentative">EventTentative</a> | <a property="rdfs:seeAlso" href="https://w3id.org/fep/8a8e/EventMovedOnline">EventMovedOnline</a> | <a property="rdfs:seeAlso" href="https://w3id.org/fep/8a8e/EventPostponed">EventPostponed</a> | <a property="rdfs:seeAlso" href="https://w3id.org/fep/8a8e/EventRescheduled">EventRescheduled</a></dd>
<dt>Is defined by</dt>
<dd><a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e">FEP-8a8e</a></dd>
</dl>
<pre title="Example usage of EventScheduled">
<code>
{
  "@context": [
    "https://w3id.org/fep/8a8e",
    "https://www.w3.org/ns/activitystreams"
  ],
  "id": "https://domain.example/events/0",
  "type": "Event",
  "startTime": "2014-12-31T23:00:00Z",
  "endTime": "2015-01-01T06:00:00Z",
  "eventStatus": "EventScheduled"
}
</code>
</pre>
</section>

<section id="EventStatusType" resource="https://w3id.org/fep/8a8e/EventStatusType" typeof="rdfs:Class">
<h3>EventStatusType</h3>
<dl>
<dt>URI</dt>
<dd><code>https://w3id.org/fep/8a8e/EventStatusType</code>
</dd>
<dt>Label</dt>
<dd property="rdfs:label" lang="en">EventStatusType</dd>
<dt>Comment</dt>
<dd property="rdfs:comment" lang="en">EventStatusType is an enumeration type whose instances represent several states that an Event may be in.</dd>
<dt>Subclass of</dt>
<dd property="rdfs:subClassOf" resource="https://schema.org/EventStatusType">https://schema.org/EventStatusType</dd>
<dt>See also</dt>
<dd><a property="rdfs:seeAlso" href="https://w3id.org/fep/8a8e/eventStatus">eventStatus</a></dd>
<dt>Is defined by</dt>
<dd><a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e">FEP-8a8e</a></dd>
</dl>
</section>

<section id="EventScheduled" resource="https://w3id.org/fep/8a8e/EventScheduled" typeof="rdfs:Class">
<h3>EventScheduled</h3>
<dl>
<dt>URI</dt>
<dd><code>https://w3id.org/fep/8a8e/EventScheduled</code>
</dd>
<dt>Label</dt>
<dd property="rdfs:label" lang="en">The event is scheduled.</dd>
<dt>Comment</dt>
<dd property="rdfs:comment" lang="en">The event is normally scheduled and planned.</dd>
<dt>Subclass of</dt>
<dd property="rdfs:subClassOf" resource="https://w3id.org/fep/8a8e/EventStatusType">EventStatusType</dd>
<dt>See also</dt>
<dd><a property="rdfs:seeAlso" href="https://w3id.org/fep/8a8e/eventStatus">eventStatus</a></dd>
<dt>Is defined by</dt>
<dd><a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e">FEP-8a8e</a></dd>
</dl>
</section>

<section id="EventPostponed" resource="https://w3id.org/fep/8a8e/EventPostponed" typeof="rdfs:Class">
<h3>EventPostponed</h3>
<dl>
<dt>URI</dt>
<dd><code>https://w3id.org/fep/8a8e/EventPostponed</code>
</dd>
<dt>Label</dt>
<dd property="rdfs:label" lang="en">The event has been postponed.</dd>
<dt>Comment</dt>
<dd property="rdfs:comment" lang="en">The event has been postponed and no new date has been set. The event's previousStartTime should be set.</dd>
<dt>Subclass of</dt>
<dd property="rdfs:subClassOf" resource="https://w3id.org/fep/8a8e/EventStatusType">EventStatusType</dd>
<dt>See also</dt>
<dd><a property="rdfs:seeAlso" href="https://w3id.org/fep/8a8e/eventStatus">eventStatus</a></dd>
<dt>Is defined by</dt>
<dd><a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e">FEP-8a8e</a></dd>
</dl>
</section>

<section id="EventRescheduled" resource="https://w3id.org/fep/8a8e/EventRescheduled" typeof="rdfs:Class">
<h3>EventRescheduled</h3>
<dl>
<dt>URI</dt>
<dd><code>https://w3id.org/fep/8a8e/EventRescheduled</code>
</dd>
<dt>Label</dt>
<dd property="rdfs:label" lang="en">The event has been rescheduled.</dd>
<dt>Comment</dt>
<dd property="rdfs:comment" lang="en">The event's previousStartTime should be set to the old date and the startTime should be set to the event's new start date.</dd>
<dt>Subclass of</dt>
<dd property="rdfs:subClassOf" resource="https://w3id.org/fep/8a8e/EventStatusType">EventStatusType</dd>
<dt>See also</dt>
<dd><a property="rdfs:seeAlso" href="https://w3id.org/fep/8a8e/eventStatus">eventStatus</a></dd>
<dt>Is defined by</dt>
<dd><a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e">FEP-8a8e</a></dd>
</dl>
</section>

<section id="EventCancelled" resource="https://w3id.org/fep/8a8e/EventCancelled" typeof="rdfs:Class">
<h3>EventCancelled</h3>
<dl>
<dt>URI</dt>
<dd><code>https://w3id.org/fep/8a8e/EventCancelled</code>
</dd>
<dt>Label</dt>
<dd property="rdfs:label" lang="en">The event has been cancelled.</dd>
<dt>Comment</dt>
<dd property="rdfs:comment" lang="en">The event has been cancelled.</dd>
<dt>Subclass of</dt>
<dd property="rdfs:subClassOf" resource="https://w3id.org/fep/8a8e/EventStatusType">EventStatusType</dd>
<dt>See also</dt>
<dd><a property="rdfs:seeAlso" href="https://w3id.org/fep/8a8e/eventStatus">eventStatus</a></dd>
<dt>Is defined by</dt>
<dd><a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e">FEP-8a8e</a></dd>
</dl>
</section>

<section id="EventTentative" resource="https://w3id.org/fep/8a8e/EventTentative" typeof="rdfs:Class">
<h3>EventTentative</h3>
<dl>
<dt>URI</dt>
<dd><code>https://w3id.org/fep/8a8e/EventTentative</code>
</dd>
<dt>Label</dt>
<dd property="rdfs:label" lang="en">The event is tentative</dd>
<dt>Comment</dt>
<dd property="rdfs:comment" lang="en">The event is currently being planned but not confirmed.</dd>
<dt>Subclass of</dt>
<dd property="rdfs:subClassOf" resource="https://w3id.org/fep/8a8e/EventStatusType">EventStatusType</dd>
<dt>See also</dt>
<dd><a property="rdfs:seeAlso" href="https://w3id.org/fep/8a8e/eventStatus">eventStatus</a></dd>
<dt>Is defined by</dt>
<dd><a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e">FEP-8a8e</a></dd>
</dl>
</section>

<section id="EventMovedOnline" resource="https://w3id.org/fep/8a8e/EventMovedOnline" typeof="rdfs:Class">
<h3>EventMovedOnline</h3>
<dl>
<dt>URI</dt>
<dd><code>https://w3id.org/fep/8a8e/EventMovedOnline</code>
</dd>
<dt>Label</dt>
<dd property="rdfs:label" lang="en">The event moved online.</dd>
<dt>Comment</dt>
<dd property="rdfs:comment" lang="en">Indicates that the event was changed to allow online participation.</dd>
<dt>Subclass of</dt>
<dd property="rdfs:subClassOf" resource="https://w3id.org/fep/8a8e/EventStatusType">EventStatusType</dd>
<dt>See also</dt>
<dd><a property="rdfs:seeAlso" href="https://w3id.org/fep/8a8e/eventStatus">eventStatus</a></dd>
<dt>Is defined by</dt>
<dd><a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e">FEP-8a8e</a></dd>
</dl>
</section>

<section id="previousStartTime" resource="https://w3id.org/fep/8a8e/previousStartTime" typeof="owl:DatatypeProperty">
<h3>previousStartTime</h3>
<dl>
<dt>URI</dt>
<dd><code>https://w3id.org/fep/8a8e/previousStartTime</code>
</dd>
<dt>Label</dt>
<dd property="rdfs:label" lang="en">The event's previous start time.</dd>
<dt>Comment</dt>
<dd property="rdfs:comment" lang="en">The events previous start time is the old start time before an event got postponed or rescheduled.</dd>
<dt>Domain</dt>
<dd><a property="rdfs:domain" resource="as:Event" href="https://www.w3.org/ns/activitystreams#Event">Event</a></dd>
<dt>Range</dt>
<dd><a property="rdfs:range" resource="xsd:dateTime" href="https://www.w3.org/TR/xmlschema-2/#dateTime">xsd:dateTime</a> (@vocab)</dd>
<dt>See also</dt>
<dd><a property="rdfs:seeAlso" href="https://w3id.org/fep/8a8e/EventPostponed">EventPostponed</a> | <a property="rdfs:seeAlso" href="https://w3id.org/fep/8a8e/EventRescheduled">EventRescheduled</a></dd>
<dt>Is defined by</dt>
<dd><a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e">FEP-8a8e</a></dd>
</dl>
</section>

<section id="eventCommerciality" resource="https://w3id.org/fep/8a8e/eventCommerciality" typeof="owl:DatatypeProperty">
  <h3>eventCommerciality</h3>
  <dl>
    <dt>URI</dt>
    <dd><code>https://w3id.org/fep/8a8e/eventCommerciality</code></dd>
    <dt>Label</dt>
    <dd property="rdfs:label" lang="en">Whether the event is organized for commercial purposes</dd>
    <dt>Comment</dt>
    <dd property="rdfs:comment" lang="en">
      Indicates whether an event is organized for commercial (for-profit) or non-commercial (not-for-profit) purposes.
      Accepted values: <code>nonCommercial</code>, <code>commercial</code>.
    </dd>
    <dt>Domain</dt>
    <dd><a property="rdfs:domain" href="https://www.w3.org/ns/activitystreams#Event">as:Event</a></dd>
    <dt>Range</dt>
    <dd property="rdfs:range" resource="xsd:string">A string</dd>
    <dt>Required</dt>
    <dd property="owl:minCardinality" content="0" datatype="xsd:nonNegativeInteger">No</dd>
    <dt>Functional</dt>
    <dd property="owl:maxCardinality" content="1" datatype="xsd:nonNegativeInteger">Yes</dd>
    <dt>See also</dt>
    <dd><a property="rdfs:seeAlso" href="https://w3id.org/fep/8a8e/eventMonetization">eventMonetization</a></dd>
    <dt>Is defined by</dt>
    <dd><a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e">FEP-8a8e</a></dd>
  </dl>
  <pre title="Example usage of eventCommerciality" lang="json">
    <code>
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
    </code>
  </pre>
</section>

<section id="eventMonetization" resource="https://w3id.org/fep/8a8e/eventMonetization" typeof="owl:DatatypeProperty">
  <h3>eventMonetization</h3>
  <dl>
    <dt>URI</dt>
    <dd><code>https://w3id.org/fep/8a8e/eventMonetization</code></dd>
    <dt>Label</dt>
    <dd property="rdfs:label" lang="en">How visitors pay for the event</dd>
    <dt>Comment</dt>
    <dd property="rdfs:comment" lang="en">
      Indicates how visitors pay for an event.
      Accepted values: <code>free</code>, <code>payAsYouWish</code>, <code>fixedPrice</code>.
    </dd>
    <dt>Domain</dt>
    <dd><a property="rdfs:domain" href="https://www.w3.org/ns/activitystreams#Event">as:Event</a></dd>
    <dt>Range</dt>
    <dd property="rdfs:range" resource="xsd:string">A string</dd>
    <dt>Required</dt>
    <dd property="owl:minCardinality" content="0" datatype="xsd:nonNegativeInteger">No</dd>
    <dt>Functional</dt>
    <dd property="owl:maxCardinality" content="1" datatype="xsd:nonNegativeInteger">Yes</dd>
    <dt>See also</dt>
    <dd><a property="rdfs:seeAlso" href="https://schema.org/offers">offers</a></dd>
    <dt>Is defined by</dt>
    <dd><a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e">FEP-8a8e</a></dd>
  </dl>
  <pre title="Example usage of eventMonetization" lang="json">
    <code>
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
    </code>
  </pre>
</section>

<section id="category" resource="https://w3id.org/fep/8a8e/category" typeof="owl:DatatypeProperty">
<h3>category</h3>
<dl>
<dt>URI</dt>
<dd><code>https://w3id.org/fep/8a8e/category</code>
</dd>
<dt>Label</dt>
<dd property="rdfs:label" lang="en">Deprecated legacy category of an Event to ensure some compatibility with old Mobilizon instances.</dd>
<dt>Comment</dt>
<dd property="rdfs:comment" lang="en">Recommended event categories include: <code>ARTS</code>, <code>AUTO_BOAT_AIR</code>, <code>BOOK_CLUBS</code>, <code>BUSINESS</code>, <code>CAUSES</code>, <code>CLIMATE_ENVIRONMENT</code>, <code>COMMUNITY</code>, <code>COMEDY</code>, <code>CRAFTS</code>, <code>CREATIVE_JAM</code>, <code>DIY_MAKER_SPACES</code>, <code>FAMILY_EDUCATION</code>, <code>FASHION_BEAUTY</code>, <code>FESTIVALS</code>, <code>FILM_MEDIA</code>, <code>FOOD_DRINK</code>, <code>GAMES</code>, <code>INCLUSIVE_SPACES</code>, <code>LANGUAGE_CULTURE</code>, <code>LEARNING</code>, <code>LGBTQ</code>, <code>MEETING</code>, <code>MEDITATION_WELLBEING</code>, <code>MOVEMENTS_POLITICS</code>, <code>MUSIC</code>, <code>NETWORKING</code>, <code>OUTDOORS_ADVENTURE</code>, <code>PARTY</code>, <code>PERFORMING_VISUAL_ARTS</code>, <code>PETS</code>, <code>PHOTOGRAPHY</code>, <code>SCIENCE_TECH</code>, <code>SPIRITUALITY_RELIGION_BELIEFS</code>, <code>SPORTS</code>, <code>THEATRE</code>, <code>WORKSHOPS_SKILL_SHARING</code>
</dd>
<dt>Domain</dt>
<dd><a property="rdfs:domain" resource="as:Event" href="https://www.w3.org/ns/activitystreams#Event">Event</a></dd>
<dt>Range</dt>
<dd><a property="rdfs:range" resource="xsd:string" href="https://www.w3.org/TR/xmlschema-2/#string">xsd:string</a> (@list)</dd>
<dt>Is defined by</dt>
<dd><a property="rdfs:isDefinedBy" href="https://w3id.org/fep/8a8e">FEP-8a8e</a></dd>
</dl>
</section>

## Credits

This work would not have been possible without the support of [NLnet foundation](https://nlnet.nl/) and [NGI Zero](https://nlnet.nl/NGI0/).

Thanks are also expressed to the people at OFFDEM who laid out [the beginnings of this document](https://event-federation.eu/2024/02/10/fediversity-at-o%e2%82%84ffdem/).

Special thanks go to Laurin Weger, who was available for many time-consuming discussions. Further thanks go to the Cloudfest Hackathon 2025 for providing space and a platform for further discussion of this FEP and especially to Andreas Heigl for his rich feedback and ideas.

## References

- Christine Lemmer-Webber, Jessica Tallon, Erin Shepherd, Amy Guy, Evan Prodromou, [ActivityPub], 2018
- S. Bradner, [RFC-2119: Key words for use in RFCs to Indicate Requirement Levels][RFC-2119], 1997
- Claire, [FEP-044f: Consent-respecting quote posts][FEP-044f], 2025
- David Roetzel, [FEP-7aa9: Featuring recommendations using a dedicated collection][FEP-7aa9], 2026

[ActivityPub]: https://www.w3.org/TR/activitypub/
[FEP-1cbd]: https://w3id.org/fep/1cbd
[FEP-2fa1]: https://w3id.org/fep/2fa1
[FEP-f12e]: https://w3id.org/fep/f12e
[RFC-2119]: https://tools.ietf.org/html/rfc2119.html

## Copyright

CC0 1.0 Universal (CC0 1.0) Public Domain Dedication

To the extent possible under law, the authors of this Fediverse Enhancement Proposal have waived all copyright and related or neighboring rights to this work.
