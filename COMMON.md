# The common part, version 1 (draft)

What the [search contract](SEARCH.md) and the [actions contract](ACTIONS.md) share. Search reads and actions
write: they are separate interfaces with separate tokens, and this part is what both mean by the same words.

## Callers and tokens

- Every caller has a bearer token of its own per interface (`Authorization: Bearer <token>`). A search token
  permits no action, and an action token no search.
- A token names a caller, not a person. A service logs the caller, never the token.

## Addresses

- A front end calls only addresses from its own configuration, never one taken from a result, a form or a URL.
- A caller follows no redirect: a token goes to the configured address and nowhere else.
- Tokens travel over TLS, or over a network that only the callers and the service share.

## A service's name

Lower-case letters, digits, `-` and `_`, starting with a letter or a digit, at most 40 characters. A front end
knows its providers and its action services by these names.

## An item

| Field | Meaning |
| --- | --- |
| `id` | a string of 1 to 100 characters without control characters, stable within the service |
| `ref` | optional: an identifier the owner uses for the item elsewhere |
| `url` | absolute link to the item in the service's own interface |

## The home of an item

A provider can find an item that lives in another service: a file that a document archive also holds, a message
that a mail service holds. An action on the item goes to the service where it lives, its home.

- A search result may carry `home`: `{"service": name, "id": id}`, the home service and the id that service
  takes in an action.
- Without `home`, the provider is the home and the result's `id` is the id.
- A front end configures which services exist and which homes each provider may name. By default a provider
  names only itself.
- A `home` the front end cannot read, or one that names a service it does not know or does not allow that
  provider, gets no action. It never falls back to the provider.
- A service's own internal identifiers never need to leave it.

## Versions and errors

- `contract` is in every answer, error answers included.
- An error is `{"contract": 1, "error": text}` with the HTTP status. The text is plain, short and free of
  personal values, and a front end may show it.
- A front end does not take an answer that names another contract version on a route that writes.

## Logs

- Logs carry counts, timings, identifiers, callers and action names, never a query, a title, a text or a result.
- A value appears in a log only where it is an opaque identifier that says nothing by itself. Where a value is
  a name, logs carry none.
- A value's label never appears outside the answer that lists it.

## Where things run

Everything runs locally or self-hosted: neither queries, results nor actions go to a third-party service.
