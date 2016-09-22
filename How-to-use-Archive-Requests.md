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

First, install `savepoint`:

```bash
$ go get -u github.com/gtfierro/savepoint
$ savepoint
NAME:
   savepoint - Utility for managing Archive Requests

USAGE:
   savepoint [global options] command [command options] [arguments...]
   
VERSION:
   0.0.6
   
COMMANDS:
     archive  Request that a given URI be archived
     addc     Load archive requests from config file
     rmc      Remove archive requests identified by config file
     remove   Request that a URI stop being archived (does not delete data)
     scan     Scan for archive requests
     help, h  Shows a list of commands or help for one command

GLOBAL OPTIONS:
   --help, -h     show help
   --version, -v  print the version
```

The easiest way to use `savepoint` is to write an `archive.yml` file that contains a high-level description of an Archive Request and can be interpreted by `savepoint` to perform the actual management using the `addc` and `rmc` commands.

Here is an example `archive.yml` file that contains all of the relevant components. This archive file is for a hypothetical service that publishes data for several sensors on URIs like `scratch.ns/service/s.sensor/<sensorname>/i.board/signal/reading`; we want to extract the "Temperature" and "Occupancy" fields from the published messages for all sensors.

```yaml
# For long URIs, it can be helpful to factor out a long shared prefix to make the rest of the file more readable.
# When interpreted, "Prefix" will be prepended to all URIs mentioned in the file
Prefix: scratch.ns/service
# list of Archive Requests to be attached
Archive:
   - AttachURI: s.sensor # where to place the AR message
     ArchiveURI: s.sensor/+/i.board/signal/reading # the actual URI argument to the AR
     Value: temperature # here and below are all AR fields
     Name: temperature
     PO: 2.0.0.0
     InheritMetadata: true
   - AttachURI: s.sensor
     ArchiveURI: s.sensor/+/i.board/signal/reading
     Value: occupancy
     Name: occupancy
     PO: 2.0.0.0
     InheritMetadata: true
```

Saving this as `sensor_archive.yml`, we can attach the Archive Requests using 

```
$ savepoint addc -c sensor_archive.yml
```

and then verify that it was attached by

```
$ savepoint scan -u scratch.ns/service/*
RETRIEVING from scratch.ns/service/*/!meta/giles
---------------
PublishedBy: dgKG0DKVUw40PmpY2UqpBDFWdvKD5-KNyXQun2jQkNs=
Archiving: scratch.ns/service/s.sensor/+/i.board/signal/reading
Name: temperature
Extracting PO: 2.0.0.0
Autogenerating UUIDs
Value Expr: temperature
Using server timestamps
Metadata:
Inheriting metadata from URI prefixes
---------------
PublishedBy: dgKG0DKVUw40PmpY2UqpBDFWdvKD5-KNyXQun2jQkNs=
Archiving: scratch.ns/service/s.sensor/+/i.board/signal/reading
Name: occupancy
Extracting PO: 2.0.0.0
Autogenerating UUIDs
Value Expr: occupancy
Using server timestamps
Metadata:
Inheriting metadata from URI prefixes
```

To remove requests, use `rmc` instead of `addc` when specifying the archive YAML file, or just use the `remove` command on a URI to remove all ARs on that URI.

**NOTE: currently Durandal only respects removal of ARs on restart**

### More Advanced Example: Anemometer

Some anemometer data is published on URIs  like:

```
ucberkeley/anemometer/data/+/+/s.anemometer/+/i.anemometerdata/signal/feed
```

where each message follows the following structure with PO 2.0.11.1:

```go
type OutputData struct {
	// The time, in nanoseconds since the epoch, that this set of measurements was taken
	Timestamp int64 `msgpack:"time"`
	// The symbol name of the sensor (like a variable name, no spaces etc)
	Sensor string `msgpack:"sensor"`
	// The name of the vendor (you) that wrote the data processing algorithm, also variable characters only
	// This gets set to the value passed to RunDPA automatically
	Vendor string `msgpack:"vendor"`
	// The symbol name of the algorithm, including version, parameters. also variable characters only
	// This gets set to the value passed to RunDPA automatically
	Algorithm string `msgpack:"algorithm"`
	// The set of time of flights in this output data set
	Tofs []TOFMeasure `msgpack:"tofs"`
	// The set of velocities in this output data set
	Velocities []VelocityMeasure `msgpack:"velocities"`
	// Any extra string messages (like X is malfunctioning), these are displayed in the log on the UI
	Extradata []string `msgpack:"extradata"`	
        //Uncorrectable link errors
        Uncorrectable int `msgpack:"uncorrectable"`
        //Correctable link errors
	Correctable   int `msgpack:"correctable"`
        //Total datagrams
	Total         int `msgpack:"total"`
}

// TOFMeasure is a single time of flight measurement. The time of the measurement
// is inherited from the OutputData that contains it
type TOFMeasure struct {
	// SRC is the index [0,4) of the ASIC that emitted the chirp
	Src int `msgpack:"src"`
	// DST is the index [0,4) of the ASIC that the TOF was read from
	Dst int `msgpack:"dst"`
	// Val is the time of flight, in microseconds
	Val float64 `msgpack:"val"`
}

type VelocityMeasure struct {
	//Velocity in m/s
	X float64 `msgpack:"x"`
	Y float64 `msgpack:"y"`
	//Z is the vertical dimension
	Z float64 `msgpack:"z"`
}
```

We want the archiver to track the velocity measurements; we need 3 Archive Requests to do this: one each for X, Y and Z values.

Our `archive.yml` file is as follows:

```yaml
Prefix: ucberkeley/anemometer
Archive:
    - AttachURI: data
      ArchiveURI: data/+/+/s.anemometer/+/i.anemometerdata/signal/feed
      Value: velocities[:].x
      Name: velocityX
      PO: 2.0.11.1
      InheritMetadata: true
    - AttachURI: data
      ArchiveURI: data/+/+/s.anemometer/+/i.anemometerdata/signal/feed
      Value: velocities[:].x
      Name: velocityY
      PO: 2.0.11.1
      InheritMetadata: true
    - AttachURI: data
      ArchiveURI: data/+/+/s.anemometer/+/i.anemometerdata/signal/feed
      Value: velocities[:].z
      Name: velocityZ
      PO: 2.0.11.1
      InheritMetadata: true
```