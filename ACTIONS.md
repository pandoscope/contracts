# Actions contract, version 1 (draft)

One way to act on items in the service where they live, so a front end can offer an action on results from
several services without holding a credential of any of them. The first action is `label`: one value put on, or
taken off, the items a person selected.

The [common part](COMMON.md) defines tokens, items, service names, the home of an item, errors and logs.

## Roles

- A **service** offers actions on its own items and writes with its own credential.
- A **front end** shows what a service offers and sends a person's request. It holds an action token per
  service and no credential of the tools behind them.

## What a service offers

`GET <base>/actions/v1`, `Authorization: Bearer <token>`.

```json
{
  "contract": 1,
  "service": "example-service",
  "actions": [
    {
      "name": "label",
      "label": "Label",
      "max_items": 100,
      "remove": true,
      "values": [{ "value": "v1", "label": "A label" }]
    }
  ]
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `name` | yes | the action; this version defines `label` |
| `label` | yes | what a front end calls the action |
| `max_items` | yes | an integer of at least 1: the most items one request may carry |
| `remove` | no | `true` when the action can be taken back through the same route; absent means no |
| `values` | one of the two | the full list a front end may offer, in the order the service wants it shown |
| `lookup` | one of the two | a URL that answers the list |

- A `value` and its `label` are strings of 1 to 200 characters without control characters. An empty list means
  the service offers no value now.
- `lookup` is absolute or relative to `<base>`, on the service's own origin (scheme, host and port); a front end
  ignores any other. It answers `{"contract": 1, "values": [...]}` to the same token. `?q=` narrows a long list,
  and a front end that leaves it out gets the whole list.
- The list is the service's: it may allow fewer values than its tool has, and a front end offers nothing else.
- A value that was listed may still be refused later: the list can change.

## The label action

`POST <base>/actions/v1/label`, `Content-Type: application/json`, `Authorization: Bearer <token>`.

| Field | Required | Meaning |
| --- | --- | --- |
| `items` | yes | 1 to `max_items` item ids |
| `value` | yes | one of the service's values |
| `remove` | no | `true` takes the value off; default `false` |
| `dry_run` | no | `true` answers what would happen and changes nothing; default `false` |
| `request_id` | no | chosen by the caller, at most 200 characters without control characters |

- A front end sends an id once. A service that gets one twice answers the same outcome for each and changes the
  item once.
- `request_id` is echoed in the answer (`null` when none was sent) and written to the service's record. A front
  end sends the same id when it sends a request again.

## The answer

```json
{
  "contract": 1,
  "service": "example-service",
  "dry_run": false,
  "request_id": "r-1",
  "outcomes": [
    { "id": "17", "outcome": "applied" },
    { "id": "18", "outcome": "refused", "reason": "gone" }
  ]
}
```

One outcome per item, with the request's id exactly, in the request's order.

| Outcome | Meaning |
| --- | --- |
| `applied` | the service changed the item and saw the change; in a dry run: it would be changed |
| `already` | nothing to do: the item had the value, or, removing, did not have it |
| `refused` | this item will not be changed: not the service's, gone, or not changeable; sending again does not help |
| `failed` | not reached or not confirmed: safe to send again |

- `reason` is on `refused` and `failed` only: short, in the service's own words, free of personal values.
- An item that has the value and could not be changed anyway is `already`: that is the truth about the item.

## Errors for the whole request

The whole request is answered with an error, and nothing is changed, when:

| Status | When |
| --- | --- |
| 401 | the token is not an action token |
| 400 | the body is malformed, the value is not one the service allows, `remove` where the service offers none, or there are more than `max_items` items |
| 429 | the service is busy with another request; `Retry-After` in seconds |
| 503 | the tool behind the service cannot be reached, before anything was sent to it |
| 500 | the service cannot keep its record: it refuses before changing anything |

- Malformed: not JSON, a field of the wrong type, an empty `items`, an id that is not a string of 1 to 100
  characters. A request with too many items is refused, never cut short.
- Once a change was sent to the tool, the answer is 200: what the service cannot confirm is `failed` per item.

## Rules for a service

- **The value is checked before any item**, against the service's own list read for this request, as an opaque
  string compared exactly: slashes, spaces and non-ASCII letters occur. A service never creates a value by
  applying it.
- **Idempotent:** every step can be repeated. `applied` and `already` stay apart, so an undo removes only what
  came back `applied`.
- **Only this action, only these items:** the route changes the named value on the items named and nothing
  else. It promises nothing about items a tool groups with them, such as a conversation or a bundle.
- **What a tool changes besides:** some tools change more than the value named: a label that brings its parent
  along, a removal that takes what is under the label. The outcome speaks of the named value only. A service
  documents what its tool does besides, and records what came or went besides, by identifier. With a remove it
  takes back what its add brought only where it sees everything that would go with it; what it cannot see whole,
  it leaves.
- **A record:** caller, time, request id, item id, value, add or remove, and outcome of every change (`applied`
  and `failed`), kept by the service, enough to take a change back. The record is opened before the change. A
  dry run records nothing.
- **A dry run** does the reads, changes nothing and answers what would happen; the answer says
  `"dry_run": true`.
- **Removing** follows the same rules as adding.
- **Time:** a service answers a full request within a minute, and holds itself to that with a deadline of its
  own: items it did not reach are `failed`. It closes a connection that stays silent.

## Rules for a front end

- An action is sent only on a person's explicit request, as a request that changes state: never a GET, never
  from loading a page, a search result or a link. It is protected against forged requests as the front end's
  other writes are.
- Before sending, the front end checks what it can: the service is configured and offers the action, the value
  is one the service listed, `remove` only where offered, at most `max_items` items, every item's home is that
  service.
- It shows the person what will be changed before it is: a dry run, with each item's title and its id in the
  home service. A title comes from whoever found the item; the id is what the service will change.
- The answer is the truth it shows, and only an answer to this request: the outcomes' ids in its order, the
  `dry_run` it sent.
- An index behind the home service follows later: a new search right after may still show the old state.
- It waits a little longer than the service's minute. No answer, an unreadable one, or a status outside the
  table above, to a request that was not a dry run: the change may have happened, and sending again is safe.

## Open

- Actions other than `label`. The shape allows them.
- An undo route. The record is what it would read.
- Whether a service's offer names an item's page, so a front end can link the id it shows.
- A JSON Schema for the answers and a conformance test a service runs against itself.
