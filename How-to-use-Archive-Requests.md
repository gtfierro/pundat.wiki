## Why **Archive Request**s?

A **stream** is the unit of archival and data access. A stream consists of:
* a timeseries (a single progression of `<time, value>` pairs)
* metadata (a bag of `key = value` pairs)
* a UUID (a unique 16-byte identifier)

This is essentially the same as a sMAP stream. The difference is in how streams are created. In sMAP, a stream was an explicit creation by a driver that chose to push its streams to a designated archiver or set of archivers.

In BOSSWAVE, drivers simply push their data into the overlay network where anyone with permission can listen to the data. In order to archive data in BOSSWAVE, instead of explicitly instructing a driver to push data to a particular archiver (which would require prior knowledge of an archiver), we instead tell the archiver to listen to URIs on which drivers or services publish data.

Upon startup, Durandal is configured to listen to a set of BOSSWAVE namespaces. On each of these namespaces, Durandal listens for published messages on the `!meta/giles` key (using the subscription `<namespace/*/!meta/giles`). These messages, which take the form of **AR**s or **Archive Requests** (described below) are by convention *persisted* on URIs. ARs are added/removed/inspected using the [`savepoint`](https://github.com/gtfierro/savepoint) tool

## What's In an **Archive Request**

| Field Name | Required? | Data Type | Role |
|------------|-----------|-----------|------|
| URI | **yes** | `string` | The URI the archiver subscribes to receive data. This URI can contain wildcards (`+` and `*`) |
| Name | **yes** | `string` | A human-readable name for this stream that serves to disambiguate it from other streams that might be produced from the same URI |
| PO  | **yes** | `string` | Which type of payload the archiver should extract from received messages. If multiple payloads with the PO in the same message, the archiver will operate on each of them |
| UUIDExpr | no | `string` | The [`OB`](https://github.com/gtfierro/ob) expression used to extract the UUID from the message. If not specified, the archiver deterministically generates a UUIDv3 in the `b26d2e62-333e-11e6-b557-0cc47a0f7eea` namespace using the concatenation of the `URI`,`PO` and `Name` fields in the Archive Request. |
| ValueExpr | **yes** | `string` | The [`OB`](https://github.com/gtfierro/ob) expression used to extract the *numerical* value from the published message. This will be interpreted as a 64-bit float. |
| TimeExpr | no | `string` | The [`OB`](https://github.com/gtfierro/ob) expression used to extract the time to be associated with the value. If provided, the archiver uses the `TimeParse` field to determine how to parse the extracted value. If this field is *not* provided, then the archiver just associates the server's current timestamp with the received record |
| TimeParse | no | `string` | A [https://golang.org/pkg/time/#Parse](https://golang.org/pkg/time/#Parse) string to decode the timestamp found by the `TimeExpr` field |
| InheritMetadata | no | `bool` | This field is true by default. If true, then the metadata associated with the stream produced by the Archive Request is inherited from each of the prefix URIs of the archive URI. For example, if the archive URI is `/a/b/c`, then metadata will be inherited from `/a/!meta/+`, `/a/b/!meta/+` and `/a/b/c/!meta/+`. If false, then the stream will have no metadata associated with it |

## How to attach/remove Archive Requests