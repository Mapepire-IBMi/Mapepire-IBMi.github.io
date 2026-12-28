---
title: Server protocol
description: Overview of the Mapepire WebSocket protocol, with a link to the full specification
---

:::tip[Full specification]
The protocol is specified in [PROTOCOL.md](https://github.com/Mapepire-IBMi/mapepire-protocol/blob/main/PROTOCOL.md) in the `mapepire-protocol` repository. That document is the source of truth for message types, fields and error handling.
:::

Clients talk to the Mapepire server over a WebSocket, exchanging JSON objects.

Every request has an `id` (a string chosen by the client) and a `type` (the kind of request):

```json
{"id": "q1", "type": "sql", "rows": 4, "sql": "select * from qiws.qcustcdt"}
```

Every response repeats the `id` of its request and reports `success`. Responses can arrive in a different order than the requests were sent, so clients must match them by `id`.
