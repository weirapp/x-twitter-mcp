# Live stream

> Part of the Weir docs for public X (Twitter) data. Copied from https://docs.weirapp.io/live-stream on 1 January 2027. That page is always the current version.

One open connection hears what your [monitors](https://docs.weirapp.io/monitors) find, as they find it. Your program needs no public
address, as it does for a webhook.

```python
import json
import os

import websocket  # pip install websocket-client


def on_message(socket, message):
    event = json.loads(message)
    if event["type"] == "monitor.result.created":
        for post in event["data"]["results"]:
            print(post["url"], post["text"])


websocket.WebSocketApp(
    "wss://api.weirapp.io/v1/stream",
    header={"Authorization": f"Bearer {os.environ['WEIR_API_KEY']}"},
    on_message=on_message,
).run_forever(reconnect=5)
```

In Node.js, with the `ws` package:

```js
import WebSocket from "ws";

const socket = new WebSocket("wss://api.weirapp.io/v1/stream", {
  headers: { Authorization: `Bearer ${process.env.WEIR_API_KEY}` },
});
socket.on("message", (data) => {
  const event = JSON.parse(data);
  if (event.type !== "monitor.result.created") return;
  for (const post of event.data.results) console.log(post.url, post.text);
});
```

The stream carries the results of every monitor in the workspace. How fast they come is up to the monitor: a
[live list](https://docs.weirapp.io/monitors#live-lists) finds a post within seconds, a search at its next run. So make the monitors first,
in the [dashboard](https://weirapp.io/dashboard/monitors) or with `POST /v1/monitors`.

## What it sends

Every message is one JSON object.

| `type`                   | When                                                                                                                         |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| `connected`              | Once, when the connection is open                                                                                            |
| `ping`                   | About every 25 seconds. Nothing to do: WebSocket libraries answer the protocol's own pings                                   |
| `monitor.result.created` | A monitor found something new: the same event a [webhook](https://docs.weirapp.io/monitors#what-a-delivery-looks-like) gets, with up to 100 results |

## Good to know

- **The key** needs the `monitors:read` scope and goes in `Authorization: Bearer` or in `X-API-Key`. It is not
  accepted in the address, because addresses end up in logs.
- **Connect again when it ends.** Each update of Weir ends every connection with the code `1012`. What is found in
  the five minutes after a connection ended is sent to the next one. Now and again an event comes twice, so keep the
  `id` of each event and skip one you have seen.
- **Three connections** at once for a workspace. Each gets every event.
- **No extra cost.** The results are paid for by the monitor that found them, as with a webhook.
- **Anything your program sends is ignored.**

A connection that is refused gets a normal HTTP answer: `401` for a missing or unknown key, `403` for a key without the
scope, `429` for a fourth connection, and `503` with `Retry-After` while Weir is being updated.

## TwitterAPI.io's WebSocket

Programs written for `wss://ws.twitterapi.io` can keep their code. Put this address in its place, with a Weir key in
the same `x-api-key` header:

```
wss://api.weirapp.io/compat/twitterapi-io/twitter/tweet/websocket
```

They get the messages they know: `event_type` `connected`, `ping` and `tweet`, with `rule_id`, `rule_tag` and `tweets`.
[All endpoints of TwitterAPI.io on Weir](https://weirapp.io/migrate/twitterapi-io).

Docs: https://docs.weirapp.io · Pricing: https://weirapp.io/pricing · Not affiliated with X Corp.
