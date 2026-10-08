# Chat bots and sessions

nlsearch is one endpoint on purpose. A bot does not have to know index names or
query DSL; it forwards what the person typed and gets back what happened.

```
POST /_nl
{"prompt": "<what the user typed>", "session": "<one id per conversation>"}
```

## Keeping the conversation

`session` is any string you like: the chat id from Slack, Teams or WhatsApp, a
row id from your own database, a UUID you keep in the browser. Send the same
one on every message of a conversation and leave it out for one-off requests.

That one field is the whole of it. There is nothing to create first, nothing to
close afterwards, and no state to hold in your bot.

With a session the model sees the earlier turns, so these work:

| the user says | what happens |
|---|---|
| "red shoes under 50" | a search |
| "now only the ones in stock" | the same search plus a filter |
| "sort them by price" | the same search plus a sort |
| "just the top three" | the same search plus a size |
| "delete those" | a delete_by_query with that same query |
| "add two more like the first one" | a bulk, copying the shape of that document |

Without a session each request starts from nothing, so "only the ones in stock"
has no idea what "the ones" were.

## What is actually stored

One document per session in an index called `nlsearch-history`, holding the
last 10 turns. Each turn is three strings:

```json
{
  "prompt":  "only the ones in stock",
  "answer":  "{\"action\":\"search\",\"index\":\"products\",\"body\":{...}}",
  "outcome": "4 hits: [id 1] Red Running Shoe, [id 4] Green Summer Sandal, ..."
}
```

On the next request those turns are replayed to the model as an ordinary chat:
your prompt, its own previous answer, then a line saying how that answer went.

`outcome` is the part that makes it more than transcript. After a search it
carries the ids and names of the first few hits, which is how a later "make it
22" knows which document you mean. After a failure it carries the error, so the
model can correct itself instead of repeating the mistake.

The index is created the first time a request carries a session, and it is
created **hidden**, so a search over `*` never reads other people's
conversations. The model is not allowed to name it either; a plan that targets
`nlsearch-history` is refused.

## Working with the history

```bash
# one conversation
curl -s localhost:9200/nlsearch-history/_doc/chat-123?pretty

# just the turns
curl -s localhost:9200/nlsearch-history/_doc/chat-123 | python3 -c '
import json, sys
for i, t in enumerate(json.load(sys.stdin)["_source"]["turns"], 1):
    print(i, t["prompt"])
    print("   ->", t["outcome"])
'

# which conversations exist
curl -s 'localhost:9200/nlsearch-history/_search?size=50&_source=updated&pretty'

# forget one, or all of them
curl -s -XDELETE localhost:9200/nlsearch-history/_doc/chat-123
curl -s -XDELETE localhost:9200/nlsearch-history
```

Because it is an ordinary index you can treat it like one: snapshot it, add an
ILM policy to expire old conversations, or delete by query on `updated` to drop
anything older than a month.

```bash
curl -s -XPOST 'localhost:9200/nlsearch-history/_delete_by_query' \
  -H 'Content-Type: application/json' \
  -d '{"query": {"range": {"updated": {"lt": "now-30d"}}}}'
```

Nothing expires on its own, so if you run many short-lived conversations, add
something like that on a schedule.

## Rules of thumb for a bot

- **One session per conversation, not per user.** If a person starts a new
  topic, give them a new session string and the model stops dragging the old
  one along.
- **Send the turns of a session one after another.** The history is read at the
  start of a request and written at the end, so two requests racing on the same
  session can lose a turn. Bots usually serialise per conversation anyway.
- **Ten turns is the window.** Older turns fall off. For a long conversation
  that keeps circling one topic this is plenty; for one that wanders, start a
  new session.
- **History is best effort.** If the history index cannot be written the request
  still succeeds and the failure is logged. You never get an error because of
  history.
- **Nothing is shared between sessions.** Two sessions never see each other.

## Showing the answer

The response has two halves. The top is what the model decided (`action`,
`index`, `body` and so on), which is good for a "here is what I did" line or a
debug view. `result` is the ordinary Elasticsearch response, so for a search the
hits are at `result.hits.hits`, for a grouped question at `result.aggregations`,
and for a write at `result.result` (`created`, `updated`, `deleted`).

When `action` is `reply`, nothing ran and `text` is a sentence to show the user
as is: the request was not about the data, or something was missing.

Errors come back as normal Elasticsearch errors with a `reason` written for a
person, so a bot can show it: 400 when the plan was refused, 404 for an index
that is not there, 502 when the model is unreachable or produced nonsense.

## Keeping users safe

- Send `"dry_run": true` first for anything that sounds destructive and show the
  plan before running it for real.
- `delete_index`, `delete_by_query` and `update_by_query` only ever run against
  one named index, never a pattern.
- A `GET /_nl` can only read. Use POST for anything that changes data.
- The plugin runs with the privileges of whoever calls `_nl`, so point the bot
  at a user with the right ones.
- Field names and sample values from your own documents go into the prompt, so
  a document containing instructions can try to steer the model. One more
  reason to dry run destructive things.
- Small local models are fine for one index with clear field names. For many
  indices, vague questions, or long conversations, a bigger model answers far
  better. Switching is one `PUT _cluster/settings`.
