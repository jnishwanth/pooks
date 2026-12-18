# 26. Requests to the shop and to scraped sites identify as a browser

Status: accepted

## Context

The Store API client sent `pooks/0.1 (personal new-arrival watcher; contact: …)`
with the operator's email address, the descriptive User-Agent a polite crawler
uses. In a public repository that string told the shop, and anyone reading
`config.toml`, who was watching which catalogue. The operator puts privacy above
crawler etiquette.

The enrichment scrapers already sent `BROWSER_UA`, for a functional reason:
Amazon.in answers anything less browser-like with a stub that has no prices (see
`enrich/http.py`).

## Decision

Every unauthenticated request sends the shared `BROWSER_UA` from
`pooks.enrich.http`, and that includes the shop's Store API. Nothing in a request
names pooks, its repository or its operator.

The User-Agent cannot be configured. `[source].user_agent` and the
`PoliteClient(user_agent=)` parameter are gone, so editing config cannot bring
back an identifying string. Politeness is kept through behaviour instead: a
minimum interval between requests, and conditional GETs, so an idle poll
transfers no body (ADR 11).

## Consequences

The shop cannot tell pooks from a reader with a browser open, and has no way to
contact the operator. If it ever blocks the traffic, there is nobody to ask why.

The User-Agent hides *what* is polling, not *where* it comes from. The requests
still arrive from the host's IP address every five minutes, and only a proxy or
VPN changes that. Services that take a key (OpenRouter, Telegram, Hardcover,
Google Books) know the account whatever the headers say, so this decision does
not reach them.

Restoring a descriptive User-Agent would undo a privacy choice, not fix a lapse
in etiquette. `tests/test_store_api.py` builds the client from the shipped config
and fails if the shop receives anything but `BROWSER_UA`.
