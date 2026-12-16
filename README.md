# MCP Inbox

**An MCP extension for delivering server messages to a specific agent session**

- Status: Draft
- Author: Preston Guillory
- Protocol revision: MCP 2026-07-28 or later
- Extension identifier: `io.github.pguillory/inbox` (provisional)

## Abstract

MCP Inbox lets an MCP server deliver messages to one particular agent session of an MCP client. For each server, the client assigns each agent session a stable inbox ID and attaches it to every request it sends to that server. The server keeps an ordered log of messages for each inbox ID, and the client reads that log with a long-polling `inbox/poll` method. A server with nothing coming for a session can say so, and the client then stops polling that inbox until the session next calls one of the server's tools. Each message has the shape of a tool result and is presented to the agent the same way.

Typical uses:

- A meetings server. The agent calls `meeting_join`; afterwards the server delivers transcript chunks and notices of participants joining or leaving, to the session that joined.
- A chat server. The agent calls `channel_join`; afterwards the server delivers channel messages to that session, and may deliver unsolicited invites.

## Motivation

The MCP Events Extension, [SEP-3415](https://modelcontextprotocol.io/seps/3415-events-extension), lets a client subscribe to upstream events through `events/*` methods. Two properties of the current protocol make it a poor fit for the use cases above.

1. **The server cannot tell agent sessions apart.** [SEP-2567](https://modelcontextprotocol.io/seps/2567-sessionless-mcp) removed the protocol-level session from MCP as of revision 2026-07-28, and each request is processed independently. When several agent sessions of one client share a credential, the server sees the same principal for all of them. SEP-3415 keys subscriptions by principal and by what is subscribed to, so it has no way to direct a message to one session and not another.
2. **A tool call cannot create a subscription.** In SEP-3415, subscriptions are created by the client through `events/*` requests. In the use cases above the natural trigger is the agent's own tool call (`meeting_join`, `channel_join`), and the server needs to tie the resulting stream to the session that made that call.

MCP Inbox addresses both with two small pieces: a client-supplied inbox ID carried in `_meta`, and a single polling method.

## Conventions

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT", and "MAY" are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when, they appear in all capitals.

"Session" in this document means an agent session of the client (for example, one conversation or one agent), not a protocol or transport session.

## 1. Inbox ID

The client assigns each agent session an inbox ID for each server it uses. Each inbox ID is globally unique.

- The inbox ID is a string. Clients SHOULD use a randomly generated UUID (version 4, [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562)).
- Clients SHOULD assign each server a different inbox ID for the same agent session, so that a server cannot use the inbox ID it sees to read that session's messages from another server.
- The inbox ID is stable for the whole life of the agent session, including across client restarts.
- The client MUST send the inbox ID on every request to a server that supports this extension, including tool calls and `inbox/poll`. It is carried in the request params' `_meta` under the key:

  ```
  io.github.pguillory/inboxId
  ```

  This key is **provisional** and may change before the extension is stable.
- The inbox ID is not shown to the agent or model. It is protocol metadata, not part of any tool input or output.

The key follows the [`_meta` key naming rules](https://modelcontextprotocol.io/specification/2026-07-28/basic/index#_meta) of MCP 2026-07-28.

## 2. Server state

For each inbox ID it has seen, the server keeps an ordered log of messages, similar to a single partition in a log-based message broker.

- The server appends messages to a session's log whenever it chooses.
- Typically a tool call creates the association. For example, the handler for `meeting_join` reads the inbox ID from the request's `_meta` and ties the joined meeting to that session; later transcript chunks are appended to that session's log.
- The server MAY append unsolicited messages (for example, an invite) to the log of any inbox ID it has seen.
- Messages in a log are delivered in the order they were appended.

## 3. Method: `inbox/poll`

The client reads a session's log with `inbox/poll`. The inbox ID comes from `_meta`, as on every other request.

### Request

| Param | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Opaque cursor returned by a previous poll. Omit it to start from the beginning of what the server holds for the session. See "Unrecognised cursors". |
| `maxBytes` | integer | No | Requested upper bound on the size of the returned messages. The server applies its own default when it is absent and its own cap when it is larger. |

### Behavior

This is a long poll.

- If the log holds messages after `cursor`, the server responds with them.
- Otherwise the server holds the request until messages arrive or its own timeout passes, then responds. A response after timeout may contain no messages.
- If at least one message is waiting, the server MUST return at least one, even if that one message alone exceeds `maxBytes`.
- How the server measures size against `maxBytes` is up to the server; it is a limit on the response, not a contract about exact byte counts.
- A poll acknowledges nothing. The cursor the client sends on its next poll is the only acknowledgment of what it has read. A server SHOULD NOT treat sending a response as acknowledging its messages, since the client may abandon a poll (see "Tool calls and polls") and never read the response.

There is no "more" flag and no client-supplied wait time. Whether a response is full, partial, or empty, the client polls again with the returned cursor, unless the response is dormant (below).

### Result

| Field | Type | Description |
|---|---|---|
| `messages` | Message[] | Messages after the request cursor, in log order. May be empty. |
| `cursor` | string | Opaque cursor to send on the next poll. |
| `dormant` | boolean | Optional. `true` means the server will append nothing more to this inbox until it receives a `tools/call` carrying this inbox ID. See "Dormant inboxes". |

If `inbox/poll` is sent without an inbox ID in `_meta`, the server SHOULD reject it with JSON-RPC error `-32602` (Invalid params).

### Unrecognised cursors

A server may not recognise a cursor the client sends: it may have expired, been issued for another inbox, or been issued before the server was reset.

- The server MAY treat the cursor as absent and answer from the beginning of what it holds for the session, as if the client had sent none.
- Otherwise the server MUST reject the poll with JSON-RPC error `-32602` (Invalid params) and `error.data.reason` equal to `"io.github.pguillory/unknownCursor"`:

  ```json
  {
    "jsonrpc": "2.0",
    "id": 9,
    "error": {
      "code": -32602,
      "message": "Unknown cursor",
      "data": { "reason": "io.github.pguillory/unknownCursor" }
    }
  }
  ```

- A client that gets this error for a poll that carried a cursor discards the cursor and polls again once without one. Messages the agent has already seen may arrive again, and messages the server no longer holds are lost.
- A client does this only when the code is `-32602` and `data.reason` matches exactly. Any other error, including a different `-32602`, is not a recovery case. If the poll without a cursor is rejected the same way, the client treats it as an ordinary error.
- A server that accepts every well-formed cursor never sends this error.

The reason string is **provisional**, like the extension identifier.

### Dormant inboxes

A server that will put nothing in an inbox until the session calls one of its tools answers `dormant: true`, so that the client stops polling.

- `dormant: true` is a promise: the server appends no message to this inbox until it receives a `tools/call` carrying this inbox ID. Unsolicited messages to a dormant inbox are not allowed.
- A dormant response may carry messages: the last ones, with nothing more to come. It still carries a cursor, which the client sends on its next poll.
- A server MUST NOT answer `dormant: true` to a poll from a client that did not declare it understands dormant responses (section 5). A client that doesn't know the field ignores it and polls again, and because a dormant inbox is answered at once rather than held, such a client would poll in a tight loop.
- The server decides from its current state, not from a cache. A wrong dormant answer strands the inbox's messages until the session's next tool call to the server, or the client's next restart.
- A dormant answer applies to this inbox only. Other inboxes, at this server or others, are unaffected.

### Client polling

- The client keeps one outstanding `inbox/poll` per session per server, except while the inbox is dormant and while a tool call to that server is outstanding (below).
- After each successful response, the client issues the next poll with the returned cursor.
- After a dormant response, the client sends no `inbox/poll` for that inbox until it has sent a `tools/call` carrying the inbox ID to that server and that call has ended, whatever its outcome: a result, an error, a timeout or a cancellation, and even if the call may never have reached the server. It then polls from the cursor it holds.
- The client need not remember dormancy. It SHOULD poll each inbox once whenever it starts or resumes a session (for example after a client restart), since messages may be waiting from earlier calls; a server with nothing coming answers dormant at once.
- The client SHOULD use a generous request timeout, on the order of minutes. The timeout exists only to detect a stuck server; normal empty responses come from the server's own timeout.

### Tool calls and polls

While a client has a `tools/call` outstanding to a server for an inbox ID, it has no `inbox/poll` outstanding to that server for that inbox ID.

- Before sending the call, the client abandons any poll it is holding for that inbox. It polls again only after all its calls to that server for that inbox ID have ended. Calls do not wait for one another.
- Abandoning means the client stops waiting for the response and closes the request (for example, it closes the HTTP/1.1 connection or resets the HTTP/2 stream). The server may still be handling the abandoned poll when the call arrives; the client discards any response to it.
- So the poll that follows a call is sent after the call's result has arrived, and sees whatever the call changed, such as a new subscription.
- A long tool call delays delivery of that server's messages to the session until it ends.

## 4. Messages

Each message has the shape of an MCP tool result ([`CallToolResult`](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)): a `content` array of content blocks (text, images, and so on) and an optional `structuredContent` object.

- The meaning of a message is entirely defined by the server. This extension defines no message types.
- Clients present messages to the agent the way they present tool results: as untrusted content attributed to the server that sent it.

## 5. Capability

A server that supports this extension advertises it in the `extensions` field of its capabilities, as described in [Extension Negotiation](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning#extension-negotiation), for example in its `server/discover` result. The settings object is empty.

```json
{
  "capabilities": {
    "tools": {},
    "extensions": {
      "io.github.pguillory/inbox": {}
    }
  }
}
```

A client that supports this extension declares it the same way, in the `extensions` field of the `io.modelcontextprotocol/clientCapabilities` object it sends in `_meta` on every request. This tells the server that the client will poll the inbox, so messages it appends will be read. A client that understands dormant responses (section 3) says so with `"dormant": true` in its settings object; otherwise the settings object is empty, and the server never answers it dormant.

```json
{
  "_meta": {
    "io.modelcontextprotocol/clientCapabilities": {
      "extensions": {
        "io.github.pguillory/inbox": { "dormant": true }
      }
    }
  }
}
```

The extension identifier `io.github.pguillory/inbox` is **provisional**.

A client SHOULD NOT send `inbox/poll` to a server that does not advertise the extension. A server that does not support the extension ignores the unknown `_meta` key and behaves as a core MCP server.

## 6. JSON shapes

```typescript
// Request
interface InboxPollRequest {
  method: "inbox/poll";
  params: {
    cursor?: string;
    maxBytes?: number;
    _meta: {
      "io.github.pguillory/inboxId": string;
      // plus the per-request fields required by MCP 2026-07-28
      [key: string]: unknown;
    };
  };
}

// Result
interface InboxPollResult {
  resultType: "complete";
  messages: InboxMessage[];
  cursor: string;
  // Only to a client that declared { "dormant": true }.
  dormant?: boolean;
}

// The client's settings in its extension declaration
interface InboxClientSettings {
  dormant?: boolean;
}

// Same fields as CallToolResult
interface InboxMessage {
  content: ContentBlock[];
  structuredContent?: { [key: string]: unknown };
}
```

## 7. Example

The agent joins a meeting. The client includes the inbox ID in `_meta`; the agent never sees it.

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "name": "meeting_join",
    "arguments": { "meeting_id": "weekly-sync" },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {
        "extensions": { "io.github.pguillory/inbox": {} }
      },
      "io.github.pguillory/inboxId": "3f6c1e2a-9b4d-4c8e-a7f1-5d2b8e0c9a41"
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "result": {
    "resultType": "complete",
    "content": [{ "type": "text", "text": "Joined weekly-sync. 3 participants." }]
  }
}
```

The client's first poll for this session omits the cursor:

```json
{
  "jsonrpc": "2.0",
  "id": 8,
  "method": "inbox/poll",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {
        "extensions": { "io.github.pguillory/inbox": {} }
      },
      "io.github.pguillory/inboxId": "3f6c1e2a-9b4d-4c8e-a7f1-5d2b8e0c9a41"
    }
  }
}
```

The server responds when it has something:

```json
{
  "jsonrpc": "2.0",
  "id": 8,
  "result": {
    "resultType": "complete",
    "messages": [
      {
        "content": [{ "type": "text", "text": "[weekly-sync] Dana: Let's start with the release date." }],
        "structuredContent": { "kind": "transcript", "speaker": "Dana", "text": "Let's start with the release date." }
      },
      {
        "content": [{ "type": "text", "text": "[weekly-sync] Sam joined." }],
        "structuredContent": { "kind": "participant_joined", "name": "Sam" }
      }
    ],
    "cursor": "c-000042"
  }
}
```

The client polls again at once with the new cursor:

```json
{
  "jsonrpc": "2.0",
  "id": 9,
  "method": "inbox/poll",
  "params": {
    "cursor": "c-000042",
    "maxBytes": 65536,
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {
        "extensions": { "io.github.pguillory/inbox": {} }
      },
      "io.github.pguillory/inboxId": "3f6c1e2a-9b4d-4c8e-a7f1-5d2b8e0c9a41"
    }
  }
}
```

Nothing arrives before the server's timeout, so it returns an empty result, and the client polls again with the same cursor:

```json
{
  "jsonrpc": "2.0",
  "id": 9,
  "result": {
    "resultType": "complete",
    "messages": [],
    "cursor": "c-000042"
  }
}
```

## 8. Explicitly undefined

The following are deliberately left undefined by this extension. Servers and clients decide them for themselves, and later revisions may address them.

- **Retention.** How long a server keeps messages. What a server answers to a cursor it does not recognise is defined in section 3.
- **Session end and cleanup.** How a server learns that a session is over, and when it discards a session's log or the resources tied to it.
- **Multiple concurrent pollers for one session.** What happens if more than one `inbox/poll` for the same session is outstanding at once.
- **Binding inbox IDs to credentials.** Whether and how a server ties an inbox ID to the credential or principal that first used it.
- **Webhooks and push delivery.** Delivery other than long polling.

## 9. Implementation notes (non-normative)

This section is not part of the specification. It lists options some implementations may find useful.

- **Poll absence as liveness.** Because clients keep polling inboxes that aren't dormant, a server may treat a long gap with no polls for a session as a sign the session has ended, and release resources tied to it. A client sends no poll during its tool calls to the server, so a server that does this should count those calls (any request carrying the inbox ID) as signs of life too, and should not expect polls from an inbox it answered dormant.
- **Keying by credential plus inbox ID.** A server may key its logs by the pair (authenticated principal, inbox ID) rather than inbox ID alone, so that an inbox ID presented under another credential reaches a different, empty log.
- **Cursor persistence.** A client that stores the latest cursor with the session can resume after a restart without receiving messages again, while the server still recognises that cursor.
- **Cursor design.** A log offset or sequence number makes a simple cursor; cursors stay opaque to clients either way.

## 10. Security considerations

- **The inbox ID is a bearer-like identifier.** Anyone who knows it may be able to read that session's messages, unless the server also checks the credential. Every server a session uses sees the ID sent to it, so clients should send each server a different one. Clients should generate it with a cryptographically secure random source. Clients and servers should avoid logging it carelessly and should treat it with the same care as other secrets in request metadata.
- **Messages are untrusted content.** A message can carry text written by third parties, such as meeting participants or chat members, and may attempt prompt injection. Clients present it to the agent as untrusted content attributed to the server, as they would a tool result.
- **Unsolicited messages.** A server can append messages the agent did not ask for. Clients may wish to let users limit which servers can deliver messages, or how those messages reach the agent.
- **Response size.** `maxBytes` lets a client bound response size, but a single message may exceed it. Clients should still enforce their own limits on what they accept and on what they pass to the agent.
- **Resource use.** Each session holds one open long poll per server, except for dormant inboxes. Servers should size timeouts and connection limits accordingly, and answer dormant for sessions with nothing coming.

## License

MIT. See [LICENSE](LICENSE).
