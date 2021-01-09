## Overview

- Collection of services for processing streams of various data
- Data is processed in "shards" - with each shard able to ingest 1000 records per second
- A default limit of 500 shards, but you can request an increase to unlimited shards.
- Record consists of Partition Key, Sequence Number, and Data Blob (up to 1 MB)
- Transient Data Store - Default retention of 24 hours, but can be configured for up to 7 days

## Kinesis Types

- Kinesis Video Streams
- Kinesis Data Streams
- Kinesis Firehose
- Kinesis Data Analytics
