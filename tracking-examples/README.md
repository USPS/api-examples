# USPS Tracking API examples

Real response examples for the USPS Tracking 3.2 API, organized by tracking event code.

## What's here

| File | Contents |
| --- | --- |
| [Event codes](event-codes.md) | Every event code the API returned, one row per code and wording, with a `trackingEvents` example and a link to the full response. |
| [Full responses](responses/) | Full successful API responses, one JSON file per tracking number. |

## Masking

Tracking numbers and IDs in the responses are masked; the structure and all other values are unchanged. Masked numbers are not real and cannot be tracked.

## Things to know

- `eventType` wording varies for the same `eventCode`. Use `eventCode` in integrations.
- Some codes have more than one wording; each wording seen has its own row in the event codes, but other variants exist.
