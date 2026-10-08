# Chat bots and sessions

nlsearch is one endpoint on purpose. A bot does not have to know index names
or query DSL; it forwards what the person typed and gets back what happened.

## The loop

```
POST /_nl
{"prompt": "<what the user typed>", "session": "<one id per conversation>"}
```

Use any string for `session`: the chat id from Slack, Teams, WhatsApp, a UUID
you keep in the browser. Send the same one for every message of that
conversation and leave it out for one-off requests.

With a session the model sees the earlier turns of that conversation (what the
user asked, what it answered, how that went), so these work:

| user says                               | what happens |
|-----------------------------------------|--------------|
| "red shoes under 50"                    | search |
| "now only the ones in stock"            | same search plus a filter |
| "sort them by price"                    | same search plus sort |
| "delete those"                          | delete_by_query with that query |
| "add two more like the first one"       | bulk, copying the shape of the sample document |

The last 10 turns of a session are kept, in the index `nlsearch-history`, one
document per session. Delete a document there to forget a conversation, or
the whole index to forget everything. The model is never allowed to touch that
index itself.

## Showing the answer

The response has two halves. The top is what the model decided (`action`,
`index`, `body`, ...) and is good for a "here is what I did" line or a debug
view. `result` is the normal Elasticsearch response, so for a search the hits
are in `result.hits.hits`, for an aggregation in `result.aggregations`, for a
write in `result.result` (`created`, `updated`, `deleted`).

When `action` is `reply`, nothing was run and `text` is a sentence to show the
user as is: the request was not about the data, or something was missing.

Errors come back as normal Elasticsearch errors with the matching status:
400 when the plan is unusable, 404 for an index that does not exist, 502 when
the model is unreachable or answered nonsense. The `reason` is written for a
person, so a bot can show it.

## Keeping users safe

- Send `"dry_run": true` first for anything that sounds destructive and show the
  plan to the user before running it for real.
- `delete_index`, `delete_by_query` and `update_by_query` only ever run on one
  named index, never on a pattern.
- Point the bot at a user with the right Elasticsearch privileges: the plugin
  runs with the permissions of whoever calls `_nl`.
- Send the requests of one session one after another. Two at the same time can
  lose a turn of history.
- Use POST. A `GET /_nl?q=` is handy for trying things but it only reads.
- Small local models are fine for one index with clear field names. For many
  indices or vague questions a bigger model (or `gpt-4o-mini` class) answers a
  lot better. Switching is one `PUT _cluster/settings`.
