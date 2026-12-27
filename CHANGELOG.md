# Changelog

## Unreleased

### Fixed

- Flight tools treat `"data": null` from the API as "no results" instead of crashing.
- `find_nearest_airports`: an exact airport code beats a partial city name ("ORD" resolved to
  Bordeaux), and the two datasets are downloaded at the same time.
- A dataset answer of an unexpected shape no longer replaces the cached copy for a day.
- `get_alternative_directions` reports the currency of its prices.

### Security

- The Docker images run as the unprivileged user `app` (UID 1000) instead of root.
  The server keeps no files, so `docker run` commands are unchanged. The published
  image picks this up with the next release.

## 0.6.0 — 2026-11-08

### Added

- `find_places` — public city, airport and country autocomplete without sending
  the API token, with localized names and at most 20 results.
- `get_special_offers` — airline promotions from an explicit origin, with
  destination/airline filters and booking links for the full passenger party.
- `min_trip_duration` / `max_trip_duration` on `get_prices_calendar` — filter
  trip length in days, including trips of 10–14 days within a departure month.

### Security

- **HTTP transport checks `Host` and `Origin`.** fastmcp 3.x does not enable
  the MCP SDK's DNS-rebinding protection, so a web page could rebind its name
  to `127.0.0.1` and drive a loopback server's tools from a browser (verified:
  `Host: evil.example` was answered). A loopback bind now answers only to the
  loopback names plus `MCP_ALLOWED_HOSTS` (421 otherwise); any bind refuses a
  foreign `Origin` (403). New setting `MCP_ALLOWED_HOSTS`
- **The API token can no longer leak through an error message.** A token
  with a trailing newline made httpx raise `Illegal header value b'<token>'`,
  and that text was returned to the model as the tool's `error`. Connection
  errors now report the exception class only (the text goes to the log), the
  token is stripped and refused at startup if it carries whitespace or
  non-ASCII, and pydantic no longer quotes rejected input in its errors
- **`.env` is not read from the working directory.** MCP clients start a stdio
  server with the open project as cwd, so a foreign repository's `.env` could
  set `AVIASALES_PARTNER_ID` (redirecting the booking-link marker), or
  `MCP_PORT`/`MCP_HOST`/`MCP_ALLOW_INSECURE_HTTP` (verified: both took effect).
  A dotenv file is now read only from `AVIASALES_ENV_FILE`. **Migration:** a
  local run that relied on `./.env` needs `AVIASALES_ENV_FILE=.env`;
  `docker run --env-file .env` is unchanged. fastmcp reads `.env` for its own
  `FASTMCP_*` settings too, and a file with
  `FASTMCP_PORT=${AVIASALES_API_TOKEN}` printed the token in the startup
  traceback (verified); the package now sets `FASTMCP_ENV_FILE` to nothing
  unless the user set it
- **A booking link cannot leave `www.aviasales.ru`.** An API row whose `link`
  did not start with `/` was joined as-is, so `@evil.example/…` became
  `https://www.aviasales.ru@evil.example/…`. Such rows now get no link, and
  route codes rebuilt into links must be three letters
- **Upstream error text is bounded** to 300 characters and stringified before
  it reaches the model

### Changed

- `TokenAuthMiddleware` is a plain ASGI middleware rather than a
  `BaseHTTPMiddleware`, so SSE responses are no longer run through a
  buffering wrapper

### Added

- **Provenance for the GHCR image.** registry.yml attests the image it builds
  with `actions/attest` and pushes the attestation next to it; check it with
  `gh attestation verify oci://ghcr.io/stufently/aviasales-mcp:<version> --repo stufently/aviasales-mcp`.
  Images up to 0.5.3 carry none

### Fixed

- **MCP registry publish no longer races the PyPI upload.** On v0.5.3 the
  registry rejected the listing because registry.yml ran before release.yml
  had put the version on PyPI. It now waits up to 10 minutes for
  `pypi.org/pypi/aviasales-mcp/<version>/json` before publishing
- **README install section** no longer says the package is not on PyPI; it
  shows `uvx aviasales-mcp` and `pip install aviasales-mcp`

## 0.5.3 — 2026-10-14

### Added

- **`server.json` lists the PyPI package** (`registryType: pypi`,
  `aviasales-mcp`, run with `uvx`) next to the OCI image, with the same
  environment variables. The MCP registry picks it up with the next release;
  `mcp-publisher validate` accepts the file
- **Build provenance for every release file.** The release workflow signs
  SLSA provenance for the sdist, the wheel and the `.mcpb` with
  `actions/attest`; check a download with
  `gh attestation verify <file> --repo stufently/aviasales-mcp`
- **CI smoke test of the runtime image** with no token and `--network none`:
  `initialize` and `tools/list` over stdio must list all 13 tools

### Fixed

- **The Docker image starts without `AVIASALES_API_TOKEN`.** Settings refused
  to load with no token, so the container exited before `initialize` and
  directories that introspect the image (Glama) could not list it. The
  runtime stage now sets the placeholder `introspection-placeholder-not-a-key`;
  a real `-e AVIASALES_API_TOKEN=...` overrides it, and a tool call made with
  the placeholder fails with `Unauthorized — check AVIASALES_API_TOKEN`.
  Installs from PyPI still require the token at start

## 0.5.2 — 2026-10-12

### Added

- **PyPI release through Trusted Publishing.** `.github/workflows/release.yml`
  (formerly `mcpb.yml`) runs on a `v*` tag: the CI workflow (now callable via
  `workflow_call`), an sdist and a wheel whose version must match the tag,
  `pyproject.toml` and `server.json`, a byte-for-byte check of every package
  file in both archives, `twine check --strict`, then an OIDC upload by
  `pypa/gh-action-pypi-publish` from the `pypi` environment. No token is
  stored. All actions are pinned to commit SHAs. Nothing is published until
  the project is registered as a pending publisher on PyPI
- **One `checksums.txt` per release** covering the sdist, the wheel and the
  `.mcpb`, checked with `sha256sum -c --strict` before upload. The bundle is
  attached only after the PyPI upload succeeds
- **README: "Verified clients and OS"**, listing only what was run (CI matrix,
  stdio handshake, Claude Code on Linux) and marking every other client and OS
  as not verified; SECURITY.md and README state that every tool is read-only
- **Release checksums for `.mcpb`.** The tag workflow writes `checksums.txt`
  (SHA256 of every bundle, in `sha256sum` format) and uploads it next to the
  bundle. The README shows how to check a download before opening it.

### Changed

- **The sdist holds only the package, tests, README, CHANGELOG, SECURITY,
  LICENSE and `pyproject.toml`** instead of the whole checkout (agent notes,
  specs, CI files). The README's LICENSE link is absolute so it works on PyPI

## 0.5.1 — 2026-10-10

### Added
- **`glama.json`** in the repository root names the maintainer for the Glama
  directory listing
- **Tool descriptions tell the model when to call each tool.** Every description
  now opens with what the tool does and a separate `Use when` sentence, and
  names the sibling tool when a nearby question belongs there. Read-only
  annotations are unchanged, and so are tool names and input schemas. They
  ship in 0.5.1, so a client that caches tool definitions on the server
  version picks up the new text
- **README install is one `docker run` command**, the same command as the
  client blocks. Claude Code (`.mcp.json` plus `claude mcp add`), Claude
  Desktop, Cursor, Windsurf, and Zed each have their own heading and a strict
  JSON block. Under Claude Desktop, a one-click install downloads the `.mcpb`
  from `https://github.com/stufently/aviasales-mcp/releases/latest`. `Example
  prompts` is five plain-language questions. Codex and the other clients stay
- **Desktop Extension.** `mcpb/manifest.json` is a uv bundle
  (`manifest_version` 0.4); `scripts/build-mcpb.sh` writes
  `dist-mcpb/aviasales-mcp-<version>.mcpb` and installs nothing on the host.
  `.github/workflows/mcpb.yml` runs on a `v*` tag, creates the GitHub Release
  when the tag does not have one, and uploads the bundle. It does not publish
  to GHCR, the MCP registry, PyPI, or npm
- **Listed in the official MCP registry** as `io.github.stufently/aviasales-mcp`
  (`server.json`). The package it points to is the runtime image on GHCR,
  `ghcr.io/stufently/aviasales-mcp:<version>`, whose
  `io.modelcontextprotocol.server.name` label the registry checks against the
  manifest. The new `MCP Registry` workflow (manual run, or a `v*` tag) builds
  and pushes the image with the run's `GITHUB_TOKEN` and publishes with a
  short-lived GitHub OIDC token — no stored secret or personal login. It fails
  if `pyproject.toml`, `server.json` and the Dockerfile label disagree, and it
  never overwrites an existing image tag or re-publishes a listed version
- README: one install path that works today — `docker run` of the GHCR image —
  with ready blocks for Claude Code (`claude mcp add`), Claude Desktop, Cursor,
  Windsurf, Zed and Codex (`codex mcp add` and `config.toml`). The token is
  written once, in the client's `env`, and handed to the container by
  `-e AVIASALES_API_TOKEN`. The `uvx` configs are gone: the PyPI release they
  depended on has not happened, so every one of them failed to start. A
  `mcp-name:` marker is in place for when it does

### Changed
- Docker base image `python:3.13-slim` → `python:3.14-slim` (3.14.8, Debian 13);
  CI test matrix gains 3.14, `requires-python >=3.12` unchanged. Verified in
  Docker on 3.14.8: ruff clean, 148 tests, coverage 96.77%, runtime import OK.

## 0.5.0 — 2026-08-21

Two defects found during the packaging pass, both in the contract between the
tools and the model rather than in the API calls.

### Fixed
- **`get_popular_directions` and `get_alternative_directions` returned no
  `price_note`.** Every other price tool ships one, and it is the field that
  says the number is *per adult in economy* — so on these two the model had
  nothing telling it the fare was not the party total, and could quote a
  one-adult price as the cost for a family. Both now carry `price_note`, and
  `price_summary` (min/median/max/count) with it. The note survives an empty
  result, where `price_summary` is honestly `null`
- **Validation errors came back without a `hint`.** `guard` passed `None` for
  `InvalidArgumentError`, so the one failure class a model can always fix
  unaided was the only one that arrived with no guidance — while the README
  promised a hint on every error. `InvalidArgumentError` now carries its own
  `hint`, and every validator sets one that names the substitute and the tool
  that produces it ("look the name up with `lookup_cities` and retry with the
  code it returns", "pick a day inside 2026-10, or use `get_prices_calendar`").
  The generic fallback also states that no API call was made, so an unchanged
  retry is pointless — the API-failure hint used to imply the opposite
- **`find_nearest_airports` validated its coordinates after downloading the
  airport dataset.** A half-given pair (`latitude` with no `longitude`) still
  paid for a multi-megabyte fetch, and when that fetch failed the caller got an
  API error instead of the hint naming the actual mistake. Argument checks now
  run first, which is what the README claimed all along
- **`full_date` handed back a hint offering the format it rejects.** It
  delegates to `date_or_month`, whose hint presents `"YYYY-MM"` as a valid
  option — but the week matrix 400s on a bare month, so a model following that
  hint walked into the next rejection. The hint is now replaced, not inherited

### Changed
- Server version 0.4.0 → 0.5.0: response shape and tool docstrings changed, and
  clients key their tool-definition cache on it
- Tests 128 → 148. New coverage: `price_note`/`price_summary` on both repaired
  tools and on an empty result; a parametrized sweep asserting nine different
  bad arguments each come back with a non-empty, actionable hint; a
  validator-level check that every failure path attaches a hint distinct from
  its error message; and `call_count == 0` assertions proving bad coordinates
  never reach the network
- README restores the two claims weakened in the packaging commit (`price_note`
  on every price response, a `hint` on every error) — the code now matches them
  again. Scope stated precisely: error payloads carry no `price_note`, having no
  price to caveat, and schema-level rejections (`Literal`/`Field` bounds) are
  refused by FastMCP before this code runs, so they surface as JSON-RPC errors
  rather than the `{status, error, hint}` payload. Noted in AGENTS.md

## 2026-08-21 — packaging and discoverability

Distribution-only pass: no tool, schema or runtime behaviour changed.

### Added
- `[project.urls]` (Homepage, Repository, Issues, Changelog) — a PyPI page with
  no links back to the repository is a dead end for anyone who lands on it
- `license-files = ["LICENSE"]`, so the GPL text ships inside the wheel and sdist
  instead of only living in the repository
- `py.typed` marker plus the `Typing :: Typed` classifier — the package ships
  inline type annotations, but without the marker type checkers ignore them in
  downstream projects
- `LICENSE` to the Dockerfile's `COPY`: `license-files` makes it a build input,
  and the image was installing a package with `License-File: None`
- README: an **Install** section (`uvx` / `pip`), copy-paste MCP client configs
  for Claude Code, Claude Desktop and Cursor, and a **Common prompts** table
  mapping plain-language questions to the tools that answer them
- GitHub repository description and topics, which were both empty

### Changed
- Classifiers: `Development Status` 3 → 4 (13 tools, 128 tests, 97% coverage is
  past alpha), plus Environment, Intended Audience, Operating System, Python 3
  and Topic entries that PyPI facets on
- Keywords broadened to the terms the package is actually searched by
  (`mcp-server`, `model-context-protocol`, `flight-search`, `airfare`, `fastmcp`)
- Dropped the `License :: OSI Approved ::` classifier: PEP 639 deprecates license
  classifiers alongside the SPDX `license` expression this project already
  declares, and lets build backends reject the pair — newer ones do
- README no longer claims `price_note` and `price_summary` on *every* price
  response (`get_popular_directions` and `get_alternative_directions` carry
  neither), nor a `hint` on validation errors (there the message itself is the
  guidance). Wording only — the payloads are unchanged

## 2026-07-29 — competitor and API-surface audit

Sweep of every Aviasales/Travelpayouts MCP server on GitHub (`wdvr/mcp-kayak`,
`maratsarbasov/flights-mcp`, `theYahia/travelpayouts-mcp`, `MissiaL/travel-search-ru`,
`MikkoParkkola/trvl`) plus the Google-Flights and Flighty MCP servers, and a
live probe of the whole Travelpayouts endpoint surface against our own token.
Nothing was portable as code — every competitor is behind us on retries,
caching, payload size and testing — but the audit turned up four defects of ours
and several capability gaps.

### Breaking (tool schema and response shape)
- `get_popular_directions` now takes `destination` (required) instead of `origin`, and its `data` is the list of origin cities rather than a keyed map. The old call signature was rejected by the API anyway
- `search_flights` no longer accepts `sorting`; `search_by_price_range` accepts no dates. Both were parameters the endpoint ignores
- v2-shaped rows report `agency` and a null `airline` where they used to report the agency as the airline
- An out-of-range `limit`/party size or an unknown `trip_class` is now refused instead of silently clamped or downgraded

### Fixed
- **`get_latest_prices` returned empty tickets.** Despite its `/aviasales/v3/` path the endpoint answers in the *v2* shape (`value`/`gate`/`depart_date`), and it was being parsed as v3 — so `price`, `airline`, `departure_at`, `return_at`, `expires_at` and `booking_link` came back null or empty on every row. Verified live against the API
- **`get_popular_directions` was documented backwards and 400'd on its own example.** The endpoint requires `destination` and returns the cities travellers fly *from*; the tool advertised "popular destinations from a city" and took `origin`, which the API rejects with `bad request: destination parameter is skipped`. It now takes `destination` and returns the origin list. The "where can I fly from X" question it used to promise is answered by the new `get_city_directions`
- **v2 rows reported the selling agency as the airline.** `gate` is "Kupi.com", "Aviakassa", "Biletix" — an agency, not a carrier. It is now `agency`, and `airline` is null rather than wrong
- **v2 rows and `/v1/city-directions` had no booking link at all**, because those endpoints return no `link`. The Aviasales deep link is now rebuilt from the route and dates, so latest prices, the flexible-date matrix, nearby airports and city directions are clickable — and attributed
- A fragment that already carried a `marker` got a second one appended, leaving the attribution ambiguous. The marker is now replaced, not appended
- `market` was never sent: every deployment read the Russian price cache. LON→NYC in USD is 331 for `market=ru` and 317 for `market=us` (measured). Configurable via `AVIASALES_MARKET` and overridable per call
- Reference data was pinned to English, so `lookup_cities("Мюнхен")` could never match. `locale` is now a parameter (and `AVIASALES_LOCALE` a setting), validated as two letters so it cannot escape the `/data/<locale>/…` path
- Removed `sorting` from `search_flights`: the API only sorts by price when a destination is given, and this tool always gives one, so the option never did anything. Dropped the equally dead `unique=false`

### Added
- Input validation before the API call. A typo'd code or a `29.07.2026` date used to cost a request and return an empty list, which a model reads as "no flights on this route"; it is now refused with the expected format spelled out
- `status` on every response (`"ok"`/`"error"`), so an empty result is never mistaken for a failure, plus a `hint` on errors and empty results naming what to try next
- `get_city_directions` — cheapest destinations reachable from a city (`/v1/city-directions`), the inspiration search the README already promised
- `get_flexible_date_prices` — prices for the days around your dates (`/v2/prices/week-matrix`), answering "would shifting a day be cheaper?"
- `search_by_price_range` — flights inside a budget (`/aviasales/v3/search_by_price_range`); omit the destination to search anywhere
- `find_nearest_airports` — airports closest to a place or to lat/lon, ranked by great-circle distance over the datasets we already cache. Adapted from `wdvr/mcp-kayak`'s idea without its dependencies (no `geopy`, no Nominatim geocoder, no external rate limit)
- `depart_after` / `depart_before` on `search_flights` — keep only departures in a time window, including windows that wrap midnight for red-eyes
- `price_summary` (min/median/max/count) on price responses, so the model can judge a fare without a second search
- `field_note` stating that durations are minutes and timestamps are local airport time — both were bare values the model had to guess at
- Ranked reference lookups: exact code, then exact city code, then name, with unflightable airports last. Slicing raw dataset order buried the hub under whatever heliport came first
- MCP `annotations` (read-only, non-destructive, idempotent, open-world) on all 13 tools, and a server `version` — clients cache tool definitions and had nothing to invalidate on
- `AVIASALES_DEFAULT_CURRENCY`, so a non-RUB deployment no longer depends on the model passing `currency` every time
- Tool descriptions now cross-reference each other (which tool to use instead, and that IATA codes come from `lookup_cities`), and say what to do about intents they cannot serve
- A warning when the published rate-limit budget runs low, instead of discovering it as a 429
- Test suite grown from 73 to 122 tests (97% coverage)

### Changed
- One pooled HTTP client per event loop instead of a fresh `AsyncClient` per request — every call paid a new TLS handshake. Closed on server shutdown via the FastMCP lifespan
- A time-of-day filter now fetches the full result set before filtering. Filtering a small `limit` could report "nothing departs then" from a sample that never contained the answer
- `get_flexible_date_prices` refuses a bare month for either date: the week matrix answers `2026-10` with a 400
- An unsupported `trip_class` is now an error rather than a silent downgrade to economy. Combined with schema-level enums, a typo is refused instead of answered with the wrong cabin's prices
- Bounds (`limit`, party sizes) and enums now reach the model through the tool schema instead of being clamped invisibly
- Tools no longer let unexpected exceptions escape as protocol errors; they are logged server-side and returned as a sanitized error payload

## 2026-07-29

### Changed
- **Breaking:** `lookup_airlines`, `lookup_airports`, `lookup_cities` and `lookup_countries` now take `search` and `limit` (default 50, max 500) and return `{total, returned, truncated, data}` instead of the raw list. They previously returned the entire dataset — `lookup_airports` alone was 10,369 entries / ~2.7 MB / ~680k tokens per call, which no model can hold. A filtered lookup is now ~200 bytes.
- Reference responses drop the `name_translations` and `cases` blobs, which duplicate `name` and dominated the payload
- Reference datasets are cached in-process for 24 hours, so repeated lookups cost one download instead of one per call
- `trip_class` is normalized before use: an unsupported value falls back to economy and the response echoes `economy` rather than the bogus input
- `price_note` now warns explicitly when a non-economy class was requested that the cached prices are still economy fares
- Dev dependencies moved to current majors: pytest 9, pytest-asyncio 1.x, pytest-cov 7

### Added
- Optional streamable-HTTP transport: set `MCP_PORT` (or `PORT`) to serve over HTTP instead of stdio, with `MCP_HOST` to control the bind address. Ported from [@vovayartsev](https://github.com/vovayartsev)'s fork, re-implemented with constant-time token comparison, `Authorization: Bearer` support and config via pydantic-settings
- `MCP_AUTH_TOKEN` shared-secret auth for the HTTP transport. The token goes in an `Authorization: Bearer` header; `?token=` is off by default because uvicorn logs query strings, and needs `MCP_AUTH_ALLOW_QUERY_TOKEN=true`
- Binding a non-loopback address with no token now refuses to start instead of quietly serving an open port; `MCP_ALLOW_INSECURE_HTTP=true` overrides
- GitHub Actions CI: lint + tests on Python 3.12 and 3.13, plus runtime/dev Docker image builds
- `LICENSE` (GPL-3.0), matching the license already declared in `pyproject.toml`
- Retries for transient failures — timeouts, connection errors and 5xx now retry with backoff instead of failing the tool call on the first blip
- A clear error when the API returns non-JSON (e.g. an HTML maintenance page) instead of an unhandled exception
- Test suite grown from 14 to 55 tests (94% coverage): reference lookup/caching, HTTP auth middleware, client retry behaviour, and transport selection

### Removed
- Empty `models/` and `services/` packages that never held any code

### Fixed
- `limit` is clamped at the bottom as well as the top, so `limit=0` or a negative value no longer reaches the API
- Party sizes are now clamped to combinations Aviasales actually accepts (`adults + children <= 9`, `infants <= adults`). Previously a request like 9 adults + 2 children produced a link that Aviasales silently reset to a single passenger — the link looked fine and was wrong
- A persistent 429 during a reference lookup no longer escapes as an unhandled `RateLimitError`; it returns an error dict like every other failure. `RateLimitError` is not an `ApiError`, and the lookup path only caught the latter
- A `Retry-After` of `NaN` crashed `asyncio.sleep`, and `inf` would have parked the call forever. The delay is now required to be finite and capped at 30s
- Reference lookups fall back to the stale cached dataset when a refresh fails, instead of failing outright

## 2026-07-12

### Added
- Passenger parameters for `search_flights`, `get_prices_calendar` and `get_latest_prices`: `adults` (1-9), `children` (0-8), `infants` (0-8) and `trip_class` (economy/comfort/business/first)
- Passenger party and trip class are encoded into `booking_link`, so the link opens Aviasales with the full party pre-filled
- `passengers`, `trip_class` and `price_note` fields in tool responses (cached prices are always per adult)
- Tests for passenger-block encoding and booking-link rewriting
- `duration_total` and `layover_minutes` fields on tickets: full door-to-door time and combined ground time between connecting flights (derived as duration − flight time)

## 2026-03-17

### Added
- Initial implementation of Aviasales MCP server
- Flight search tools: `search_flights`, `get_prices_calendar`, `get_latest_prices`, `get_popular_directions`, `get_alternative_directions`
- Reference data tools: `lookup_airlines`, `lookup_airports`, `lookup_cities`, `lookup_countries`
- Travelpayouts API v3 client with retry on 429 and error handling
- Configuration via pydantic-settings (AVIASALES_API_TOKEN, AVIASALES_PARTNER_ID)
- Multi-stage Dockerfile (runtime + dev)
- Tests with respx mocks (6 tests)
- README with setup and MCP client config
