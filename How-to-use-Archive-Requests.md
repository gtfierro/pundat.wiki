## What's In an **Archive Request**

| Field Name | Required? | Data Type | Role |
|------------|-----------|-----------|------|
| URI | **yes** | `string` | The URI the archiver subscribes to receive data. This URI can contain wildcards (`+` and `*`) |
| PO  | **yes** | `string` | Which type of payload the archiver should extract from received messages. If multiple payloads with the PO in the same message, the archiver will operate on each of them |
| UUIDExpr | no | `string` | The [`OB`](https://github.com/gtfierro/ob) expression used to extract the UUID from the message. If not specified, the archiver deterministically generates a UUIDv3 in the `b26d2e62-333e-11e6-b557-0cc47a0f7eea` namespace using the concatenation of the `URI`,`PO` and `Name` fields in the Archive Request. |
| ValueExpr | **yes** | `string` | The [`OB`](https://github.com/gtfierro/ob) expression used to extract the *numerical* value from the published message. This will be interpreted as a 64-bit float. |
| TimeExpr | no | `string` | The [`OB`](https://github.com/gtfierro/ob) expression used to extract the time to be associated with the value. If provided, the archiver uses the `TimeParse` field to determine how to parse the extracted value. If this field is *not* provided, then the archiver just associates the server's current timestamp with the received record |
| TimeParse | no | `string` | A [https://golang.org/pkg/time/#Parse](https://golang.org/pkg/time/#Parse) string to decode the timestamp found by the `TimeExpr` field |
| InheritMetadata | no | `bool` | This field is true by default. If true, then the metadata associated with the stream produced by the Archive Request is inherited from each of the prefix URIs of the archive URI. For example, if the archive URI is `/a/b/c`, then metadata will be inherited from `/a/!meta/+`, `/a/b/!meta/+` and `/a/b/c/!meta/+`. If false, then the stream will have no metadata associated with it |

## How to attach/remove Archive Requests