# slack

A Slack app for Okkama. It covers:

- messages to channels and threads through the Web API;
- typed failures, including rate limits;
- one endpoint for the Events API and interactive callbacks.

The endpoint checks Slack's signature, acknowledges at once, drops Slack's retries, and queues each delivery for your worker. The package is pure Okkama over std's HTTP client and server (0.7.5 or later).

```typescript
let slack = SlackClient(token: Environment().text("SLACK_BOT_TOKEN"));
let posted = await slack.post(channel: "C0123456789", text: "Deploy started");
await slack.post(channel: posted.channel(), text: "Done", thread: posted.ts());
```

## Installation

```toml
[dependencies]
slack = { path = "../okkama-slack", version = "0.1.0" }
```

with this repository checked out beside your project; `blade sync` installs it into `pkg/slack`.

## Sending

`SlackClient(token:, base:, client:, timeout:)` takes the bot token (`xoxb-…`). The token goes only in the `Authorization` header and never into a failure.

| Call | Does |
|---|---|
| `post(channel:, text:, thread:, blocks:)` | `chat.postMessage`: to a channel id, or into the thread of the message whose timestamp is `thread` |
| `update(channel:, ts:, text:, blocks:)` | `chat.update` |
| `respond(response_url:, text:, ephemeral:, replace:)` | answers an interaction through its response URL |
| `call(method, body)` | any other Web API method, with a JSON body |

**Addressing.**

- A message is named by its channel id and its timestamp: `SlackMessage` has `channel()` and `ts()`.
- To reply in a thread, pass the parent's `ts()` as `thread`.
- An event's `thread()` is the thread it belongs to: the parent's timestamp, or its own when the event starts a thread.
- `blocks` takes Block Kit JSON. Keep `text` as well: Slack shows it in notifications.

## Failures and rate limits

`SlackFailure`:

- `rate_limited(retry_after)`: HTTP 429. Wait `retry_after` seconds. Limits are per method and per workspace, and `chat.postMessage` allows about one message a second per channel.
- `unauthorized(error)`: a token that is wrong, revoked or expired, or the app was uninstalled (`invalid_auth`, `not_authed`, `token_revoked`, …).
- `api(error)`: `ok: false` with Slack's error, for example `channel_not_found` or `not_in_channel` (invite the app to the channel).
- `http(status)`: another failed status.
- `unknown(reason)`: no answer within `timeout`, a lost connection, or a 5xx. The message may have been posted: look before posting again.
- `malformed(reason)`.

## Receiving: events and interactivity

```typescript
let inbox is Channel<SlackDelivery> = Channel(capacity: 1000);
let endpoint = SlackEndpoint(
    signature: SlackSignature(Environment().text("SLACK_SIGNING_SECRET")),
    inbox: inbox.sending()
);
// Serve endpoint with std's HttpServer at your Request URL (Events API and Interactivity).

loop {
    let delivery = await inbox.receiving().item();
    if delivery.kind() == DeliveryKind.event {
        let event = delivery.event();
        if event.type() == "app_mention" && !event.from_bot() {
            await slack.post(channel: event.channel(), text: "On it!", thread: event.thread());
        }
    }
    else {
        let interaction = delivery.interaction();
        await slack.respond(response_url: interaction.response_url(), text: "Approved " + interaction.value());
    }
}
```

**What the endpoint does with each request.** It checks `X-Slack-Signature` against the raw body and `X-Slack-Request-Timestamp`: HMAC-SHA256 of `v0:timestamp:body`, compared in constant time, and refused when more than 5 minutes away from now. Then:

- `url_verification`: answers with its challenge.
- An event (`event_callback`): queued once. Slack resends an event it thinks was not acknowledged, with the same `event_id`; such a retry is answered 200 and dropped. `ProcessedEvents` remembers the last 10000 ids.
- An interaction (a form with a `payload` field: buttons, menus, modal submissions, shortcuts): queued.
- Every verified request is answered 200 as soon as it is queued, well inside Slack's 3 seconds. A forged or stale request gets 401, and a body that is neither an event nor an interaction gets 400.

**The worker.** It reads the queue at its own pace. Once a request is acknowledged, Slack will not send it again, so retrying failed work is the worker's job. The queue is bounded: when it is full, the endpoint waits for room before answering.

**What a delivery has.**

- A `SlackEvent` has `id()`, `type()`, `channel()`, `user()`, `text()`, `ts()`, `thread()`, `team()`, `from_bot()` and `event()`. Use `from_bot()` to skip messages written by bots, your own included, so that your bot does not answer itself in a loop.
- A `SlackInteraction` has `type()`, `user()`, `channel()`, `action_id()`, `value()`, `message_ts()`, `response_url()`, `trigger_id()` and `payload()`.

## Minimal permissions

Give the app only the bot scopes it uses:

- `chat:write`, to post and update its own messages in channels it is in;
- `app_mentions:read`, for `app_mention` events;
- `channels:history` (and `groups:history` for private channels), only if it must read every message in a channel; mentions alone do not need it.

Interactivity needs no scope, only the Request URL. Subscribe only to the events you handle.

## Quickstart

`examples/quickstart.ok` posts a message to a channel and replies in its thread:

```sh
SLACK_BOT_TOKEN=xoxb-… blade run -- C0123456789
```

`SLACK_API_BASE` points it at another endpoint; the tests use that to reach the fake.

## Tests

```sh
scripts/okkama-tests.sh
```

The script builds a clean Blade project with a copy of this repository and serves the fake Web API of `tests/fake.ok` with `tools/fake_server.ok` on 127.0.0.1. It runs the quickstart against the fake and compares its output, then runs these suites:

- messages into channels and threads, and updates;
- a wrong token, a missing channel, a rate limit and a timeout;
- the endpoint end to end, with a worker reading the queue: `url_verification`, a mention answered in its thread, Slack's retry of it dropped, the bot's own message ignored, forged, stale and malformed requests refused, and a button answered through its response URL.

The signature check also has a fixed vector made with Python's `hmac`. The tests use no real token and contact nothing beyond 127.0.0.1.

A live smoke test is opt in. Install a test app in a test workspace, invite it to a test channel, and run the quickstart with its bot token there. Never use a production workspace.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or <https://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <https://opensource.org/licenses/MIT>)

at your option.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in this package by you,
as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.
