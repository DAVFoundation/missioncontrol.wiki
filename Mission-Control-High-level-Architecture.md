## API Server

Write Thrift IDL and generate RPC interface to Captain in JavaScript. Create REST or GraphQL interface for same data for the app. Both should use common functions to get data but construct different responses.

Mission Control opens and closes RPC sockets to Captain on demand. Leaves them open during missions, and when sending them a request for bid (closing it if that captain is not chosen).

## Data

All data except drone status is written directly to PostgreSQL database.

Drone status including RPC host:port (if open) is written directly to Redis, and using Firehose batched into S3 files and then batch inserted to PostgreSQL (without RPC details). Redis only holds the latest status. PostgreSQL contains full history.

Current drone coordinates are also written to [Tile38](http://tile38.com/).

All data except drone status is read from PostgreSQL database.

Current drone status is read from Redis.

When looking for all drones in a certain radius, get their ids from Tile38, and then their details from Redis.

