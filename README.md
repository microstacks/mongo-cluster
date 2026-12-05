<!-- Copyright 2026 Infranet Technologies, PBC; Author: Ashish Thakwani
SPDX-License-Identifier: BUSL-1.1
Change Date: Four years after first public distribution of this version under BUSL-1.1.
Change License: MPL-2.0 (see LICENSE). -->

# MongoDB Sharded Cluster

Run a query router, three config servers, and two two-member shards behind Compass Web.

This repository is a [Microstacks Block Stack](https://github.com/microstacks/stack).
Use a [Shell](https://github.com/microstacks/shell) build with GitHub deployment
support; the published alpha.1 binary does not include it.

## Deploy

```sh
stack deploy --stage github.com/microstacks/mongo-cluster
stack scale mongo-cluster.microstacks.local/query/config
stack scale mongo-cluster.microstacks.local/query/config
stack scale mongo-cluster.microstacks.local/query/shard0
stack scale mongo-cluster.microstacks.local/query/shard1
stack snap -r mongo-cluster.microstacks.local
stack ps -r mongo-cluster.microstacks.local
```

Visit [mongo-cluster.microstacks.local](http://mongo-cluster.microstacks.local/). Allow for several database processes on the same host. Once the `init` and `config` jobs succeed, open Compass Web.

## Clean Up

```sh
stack kill -r mongo-cluster.microstacks.local
```
