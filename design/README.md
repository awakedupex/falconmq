# FalconMQ — Design Overview

## Purpose
Implement a distributed message queue with Raft replication, durable append-only logs, and consumer groups.

## Storage Layout
data/<topic>/<partition>/segment-0000000000.log  
data/<topic>/<partition>/index-0000000000.idx  

Record format: [uint64 length][payload bytes][uint32 crc32]

## API
- Publish(PublishReq) → PublishResp  
- Fetch(FetchReq) → FetchResp  
- CreateTopic(CreateTopicReq)
