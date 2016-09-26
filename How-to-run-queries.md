Query requests are sent to `<base URI>/query` and have the structure

```go
type KeyValueQuery struct {
	Query string
	Nonce uint32
}
```

with PID 2.0.8.1 (GilesKeyValueQueryPID). `Query` contains the Giles query, and `Nonce` is a number *unique to your VK* to help distinguish between query responses.

Results of the query, for a query originating from a VK `3FSemV99-mKc0PSZ-bM_QNOiU0mbVYUuqwWpiQ38e2k=`, will be published on `<base URI>/3FSemV99-mKc0PSZ-bM_QNOiU0mbVYUuqwWpiQ38e2k,queries`. Note that the trailing `=` has been removed from the VK.

## BWQuery

[bwquery](https://github.com/gtfierro/bwquery) is a simple command line tool for interacting w/ the archiver.

To install,

```bash
$ go get https://github.com/gtfierro/bwquery
```

To use,

```bash
$ bwquery iquery -a scratch.ns/archiver
1474916412047886356 [Info] Connected to BOSSWAVE router version 2.4.14 'Hadron'
(bwquery)>select *;
Subscribe to scratch.ns/archiver/s.giles/_/i.archiver/signal/3FSemV99-mKc0PSZ-bM_QNOiU0mbVYUuqwWpiQ38e2k,queries
Publish to scratch.ns/archiver/s.giles/_/i.archiver/slot/query
{
  "UUID": "4b18c590-0cf8-3949-b7d9-b3fec22b1edd",
  "Path": "",
  "Metadata": {}
}{
  "UUID": "a8f316ff-c1cb-3eb7-ab94-ff439446f9a9",
  "Path": "",
  "Metadata": {
    "Computer": "pantry.cs",
    "SourceName": "top",
    "UnitofMeasure": "MEM",
    "lastalive": "2016-09-26 12:00:16.218735505 -0700 PDT"
  }
}{
  "UUID": "b50725b1-bd48-3dc3-a662-fbc395f43ada",
  "Path": "",
  "Metadata": {}
}{
  "UUID": "b5f2c8d6-bcaf-325c-a388-b0dd44ac9177",
  "Path": "",
  "Metadata": {}
}{
  "UUID": "c9590a75-f21c-3ffb-a220-7815027d7d3f",
  "Path": "",
  "Metadata": {}
}{
  "UUID": "573be6a2-b55a-3bd1-a135-1ee888f175ef",
  "Path": "",
  "Metadata": {}
}{
  "UUID": "9659bb84-75b6-3aed-9175-aa0f4d6e4cb4",
  "Path": "",
  "Metadata": {}
}{
  "UUID": "9c2f8ea2-b3e4-39a1-8a68-d688827daa2a",
  "Path": "",
  "Metadata": {}
}{
  "UUID": "cb57bf2d-b0c8-3c74-979f-636f412ea2f7",
  "Path": "",
  "Metadata": {
    "Computer": "pantry.cs",
    "SourceName": "top",
    "UnitofMeasure": "CPU",
    "lastalive": "2016-09-26 12:00:16.218735505 -0700 PDT"
  }
}{
  "UUID": "cf3f426d-f61e-34e1-86d3-686632883eee",
  "Path": "",
  "Metadata": {}
}
```

Note that this tool is still immature and panics when the archiver returns an error; obviously, I'll try to fix this as soon as I have time