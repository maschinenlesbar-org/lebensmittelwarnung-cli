# Developing & integrating

This document covers `lebensmittelwarnung-cli` as a **TypeScript library**, plus its
architecture, testing and release setup. If you just want to use the command-line
tool, start with the **[README](README.md)** and **[Usage.md](Usage.md)** instead.

The package ships both a CLI (`lebensmittel`) and a typed API client
(`LebensmittelwarnungClient`) for Germany's official product-warning portal,
[lebensmittelwarnung.de](https://www.lebensmittelwarnung.de) — the recalls
(*Rückrufe*) published by the sixteen Länder and the Bundesamt für Verbraucherschutz
und Lebensmittelsicherheit (BVL).

**Design goals**

- **Zero runtime HTTP dependencies** — built on Node's built-in `http`/`https`
  (no axios, no fetch polyfill) and a **hand-rolled, dependency-free RSS parser**
  (no `fast-xml-parser`, no `rss-parser`, no `xmldom`).
- **One small dependency** for the CLI: [`commander`](https://github.com/tj/commander.js).
- **Strongly typed** — a typed `Warning` shape over each RSS item, with the HTML
  `<description>` parsed into first-class fields (reason, manufacturer, affected
  states, …) plus a generic `fields` label→value map and the raw markup.
- **Well tested** — unit tests on Node's built-in test runner (`node --test`),
  every HTTP response mocked. The RSS parser has its own edge-case suite.

## The one thing to know: the API choice (RSS, not the old JSON API)

There used to be a JSON API for lebensmittelwarnung.de documented under the
[bundesAPI / bund.dev](https://github.com/bundesAPI) project and served via
`megov.bayern.de`. **That API is defunct.** Since the portal relaunch it responds
`HTTP 200` with `Content-Length: 0` — an empty body — and the bundesAPI repo carries
open "API down" issues. The old "public API key" note in the workspace `apis.md` is
**stale**: there is no working keyed JSON endpoint.

This client therefore wraps the portal's **official RSS 2.0 feeds** instead — the
same feeds the site offers on its
[RSS-Feed page](https://www.lebensmittelwarnung.de/___LMW-Redaktion/RSSNewsfeed/rssnewsfeed_node.html).
**No API key exists or is needed.** The single feed path is:

```
/___LMW-Redaktion/RSSNewsfeed/Functions/RssFeeds/rssnewsfeed_Alle_DE.xml
```

with two optional, combinable query parameters, both applied server-side:

- `state=` — one of sixteen Bundesland slugs (see `enums.ts` / `lebensmittel states`);
- `type=` — one of five product-type slugs (`lebensmittel`, `kosmetischemittel`,
  `bedarfsgegenstaende`, `mittelzumtaetowieren`, `babyundkinderprodukte`).

If a response ever comes back as the website's **HTML shell**, or as an **empty
body** (the legacy-API failure mode), the engine detects it and throws a
`LebensmittelwarnungParseError` with a plain-language message — the empty-body case
names the defunct JSON API explicitly — rather than a cryptic parse failure. Every error about
an answer (the HTML shell, an empty body, no RSS, an unknown charset, an empty unfiltered feed)
starts with the request, `GET <url>: ` (`describeUrl`: userinfo redacted), so it says which host
gave the bad answer.
Verified live against the endpoints on 2026-07-13.

## Build from source

```bash
npm install
npm run build        # compiles every workspace (tsc -b) to its dist/
```

Run the locally built CLI without a global install:

```bash
node apps/cli/dist/src/cli/index.js --help    # or: npm start -- --help
# or, after `npm link --workspace apps/cli`:
lebensmittel --help
```

## Library usage

```ts
import {
  LebensmittelwarnungClient,
  LebensmittelwarnungParseError,
  listRecalls,
  searchRecalls,
} from "@maschinenlesbar.org/lebensmittelwarnung-cli";

const client = new LebensmittelwarnungClient();

try {
  const all = await client.warnings();                     // Warning[]
  console.log(all.length, all[0]?.title, all[0]?.reason);

  const bavarianFood = await client.warnings({
    state: "bayern",
    type: "lebensmittel",
  });
  const w = bavarianFood[0];
  console.log(w?.affectedStates, w?.manufacturer);

  // Client-side narrowing, the same as the CLI's --since / --search / --limit.
  const recent = await client.warnings({ since: "2026-09-01", search: "bio", limit: 5 });

  // The skills' use cases, with their traps built in (see "MCP server" below): a product search
  // that widens before it says "no recall", the list by Land, issuer, type, reason and date.
  const tahini = await searchRecalls(client, { product: "Tahini" });   // finds "Tahina" by its stem
  const salmonella = await listRecalls(client, { reason: "Salmonellen", days: 30 }); // Krankheitserreger
} catch (err) {
  // warnings() rejects: the feed returned the HTML shell or an empty body.
  if (err instanceof LebensmittelwarnungParseError) console.error(err.message);
  else throw err;
}
```

### Narrowing: `state`, `type`, `since`, `search`, `limit`

`warnings(query)` takes the server-side filters `state` and `type` (one slug each, see
`STATE_SLUGS` / `TYPE_SLUGS`) and three client-side ones, applied after the fetch in
this order — the CLI's `--since`, `--search` and `--limit` call exactly this:

- `since` (`YYYY-MM-DD`) keeps warnings whose `published` day **in German time**
  (Europe/Berlin, `berlinDay`) is that day or later, and drops a warning without a
  readable `pubDate` (the CLI says on stderr how many it left out). `parsePubDate` reads
  `pubDate` strictly: RFC 822 as the feed serves it (English or German month and zone
  names, `CEST`/`MESZ`, a numeric zone), ISO 8601 and `DD.MM.YYYY HH:MM`, a stamp without
  a zone as German time; anything else is not guessed (`Date.parse` read
  `02.10.2026` as 10 February and a zone-less stamp in the host's time zone). A notice stamped `00:00:00 +0200` counts for its own day, although
  the UTC date part of `published` is the day before — comparing UTC days would miss it;
- `search` keeps warnings whose `title` or `product` contains the needle, compared in
  two folded forms (`searchForms`): lower-cased, NFC, whitespace collapsed, `ß` → `ss`,
  and then umlauts transliterated (`ä` → `ae`) or all diacritics dropped (`ä` → `a`). So
  `kaese`, `KÄSE`, a decomposed `käse` and `Kase` find "Käse", `Erdnuss` finds
  "Erdnüsse". It stays a substring match (`Tahini` doesn't find "Tahina");
- `limit` keeps the first `n` (1..`MAX_WARNINGS_LIMIT`, 100 000), in feed order.

Every option is checked before the request: an unknown slug, an impossible date
(`calendarDateProblem`: `2026-02-30`), a `search` that is blank or holds only invisible characters or combining marks, or one with a lone surrogate, a control or a format character (`textProblem`; folded, a needle of marks only was `""` and matched every warning), a `state`/`type` with an invisible or control character (`tokenProblem`; a slug is sent trimmed and NFC, `normalizeToken`, then checked against the list) or a
`limit` outside its range (`limitProblem`) rejects with a
`LebensmittelwarnungValidationError` (`Invalid since: Not a valid calendar date.`).
`filterWarnings(list, { since, search, limit })` applies the same narrowing to a list
you already have. A key these objects don't have (`States`, `serach`, a `__proto__` key
from `JSON.parse`) is a `LebensmittelwarnungValidationError` too (`Invalid query: Unknown
key "States"; expected one of state, type, since, search, limit.`) — it used to be
ignored, and the whole unfiltered feed came back; so is an unknown client option
(`timeout` for `timeoutMs`; the known ones are `ENGINE_OPTION_KEYS`).
`apps/cli/test/conformance-p10-strict-filters.test.ts` checks unknown keys, unknown slugs, arrays
and NaN, and repeated `--state`/`--limit` flags. The global value options (`--base-url`,
`--timeout`, `--user-agent`, `--max-retries`, `--max-response-bytes`, `-o`) go through the
same `once()` wrapper, which counts occurrences in a closure (so a default value is not
one); `buildProgram` builds fresh wrappers for every run.

### Client options

```ts
new LebensmittelwarnungClient({
  baseUrl: "https://www.lebensmittelwarnung.de",
  timeoutMs: 15_000,
  maxRetries: 3, // 429/503 and resets; linear backoff, or a longer Retry-After (<= 30 s; longer: no retry)
  maxResponseBytes: 100 << 20, // the default (100 MiB); set to 0 for no limit
  userAgent: "my-app/1.0",
  onWarning: (message) => console.warn(message), // text replaced with U+FFFD (see the RSS parser)
  transport: customTransport,
});
```

An option given as `undefined` means its default, as an omitted one does, here and in
`warnings()`'s query and `filterWarnings`'s filter. The types say so (`?: T | undefined`),
so a consumer compiled with `exactOptionalPropertyTypes` can pass
`{ baseUrl: process.env.X }` (`packages/client/test/types.test.ts`).

**Custom transports.** `timeoutMs` and `maxResponseBytes` hold for every transport, not
only the built-in one: the engine races the call against its own deadline and passes an
`AbortSignal` in `HttpRequest.signal` (hand it to `fetch(url, { signal })`), aborted with
its timeout error as the reason, and it checks the size of the body it gets back. The default
transport stops with the signal's reason; for a signal some other caller aborted (the MCP
server's tool call: its deadline, a cancellation) it says "Request aborted by its caller before
it finished", never a deadline it didn't have. The default transport joins small chunks of a body as they
arrive (at most 1024 of them or 64 KiB), so its memory follows the bytes, not the number of
chunks a server sends. A transport may return its headers as a fetch `Headers`
object, a `Map` or a record with names in any case (`Retry-After` is read from all of
them), and its body as a `Buffer`, any ArrayBuffer view (fetch's `Uint8Array`) or an
`ArrayBuffer`, from any realm. A reset connection (`ECONNRESET`, `EPIPE`, `ECONNABORTED`,
undici's `UND_ERR_SOCKET`, anywhere in the `cause` chain) is retried like a 503; whatever a
transport throws or returns that isn't a response becomes a
`LebensmittelwarnungNetworkError`. Its message names the request, `GET <url> failed:
<reason>` (userinfo redacted; ` (after N retries)` when resets were retried), for a timeout,
the size cap, a refused connection, a DNS failure and a reset alike, and the original error
is its `cause`. `apps/cli/test/conformance-p5-transport-contract.test.ts` checks
this with a never-answering transport, `fetch` against a silent server, a 2 MiB body and
every body and header shape.

**Retries never burst.** The linear backoff (`retryDelayMs * attempt`, 200 ms by default)
is the floor: a `Retry-After` can make a wait longer, never shorter, so `Retry-After: 0`
or a date in the past no longer sends the retries back to back. A `Retry-After` above
`MAX_RETRY_AFTER_MS` (30 s) is not retried; the `LebensmittelwarnungApiError` says so,
names the requested wait and carries it as `retryAfterMs`.
`apps/cli/test/conformance-p6-retry-policy.test.ts` checks both.
Each retry is announced: the engine option `onRetry(event: RetryEvent)` (exported type:
`{ retry` (1-based), `maxRetries`, `delayMs`, `status?` (absent for a reset), `url` (userinfo
masked) `}`) is called once per retry right before the sleep, never when there is none, and
a throw in it is swallowed. The CLI's `action()` sets it to log one `WARN` record of
`lebensmittel.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s` (`retryMessage`; host only,
whole seconds, ms under 1 s). Tests: `packages/client/test/engine.test.ts`, `apps/cli/test/retry-log.test.ts`.

`userAgent` and every `defaultHeaders` value are checked in the constructor with the
same rule as the CLI's `--user-agent` (`headerValueProblem`, also exported as
`assertHeaderValue(name, value)`): a blank value, a control character other than tab
(CR/LF would inject a header), DEL or a character above U+00FF throws a
`LebensmittelwarnungValidationError` before any request. Only an omitted `userAgent`
selects the default `lebensmittelwarnung-cli`. `defaultHeaders` names must be HTTP
tokens.

**`Accept` and `User-Agent` are the engine's.** The engine builds each request's headers
as `{ ...defaultHeaders, Accept: …, "User-Agent": userAgent }`, so `defaultHeaders` cannot
set either: under the same spelling the engine's value replaces it, and under another case
(`user-agent`, `accept`) both keys reach the transport, the engine's last. The built-in
transport (`node:http`) then sends only the engine's values (it keeps the last of two
differently-cased keys); a custom transport sees both and should do the same. Set the
User-Agent with `userAgent`; `Accept` (`application/rss+xml, application/xml`) is fixed.
Every other header in `defaultHeaders` goes through unchanged.

### The `Warning` shape

`warnings()` returns one `Warning` per RSS `<item>`:

| Field | Source | Notes |
|---|---|---|
| `title` | `<title>` | Product name (entity-decoded). If the feed serves an unrendered template there (`$esc.escapeXml(…)`, every item in September 2026; `isUnrenderedTitle`), `product` instead, absent without one |
| `product` | "Produktbezeichnung/ -beschreibung" | Product name/description from the notice body |
| `link` | `<link>` | Detail-page URL (a reference, not scraped) |
| `pubDate` | `<pubDate>` | RFC-822 string, as served |
| `published` | derived | `pubDate` as ISO-8601 in UTC, read strictly by `parsePubDate` (absent if it isn't a known form) |
| `reason` | "Grund der Meldung" | Why the recall was issued |
| `manufacturer` | "Hersteller / Inverkehrbringer" | The postal address over several lines (`\n`), as the notice gives it |
| `affectedStates` | "Betroffene Bundesländer nach derzeitigem Stand" | Split into a `string[]` |
| `lotNumbers` | "Chargennummer / Los-Kennzeichnung" | |
| `bestBefore` | "Haltbarkeit" | |
| `packaging` | "Verpackungseinheit" | |
| `imageUrls` | `<img src>` | Every image in the description, in order; http(s) or relative only (a `javascript:` or `data:` `src` is dropped) |
| `images` | `<img src>` + "Bildquelle" | The same images as `{ url, credit? }`, each with the credit caption that follows it (`fields.Bildquelle` keeps only the last) |
| `fields` | all `<b>Label:</b> value` pairs | The complete label→value map (superset); every label is an own entry, `__proto__` too |
| `rawDescription` | `<description>` | The original HTML, verbatim |

> **Maintenance:** the typed accessors map fixed German labels (in `client.ts`'s
> `LABEL` table). If the portal renames a label, the typed field goes empty but the
> value still appears in `fields` under the new label — revisit `LABEL` when the feed
> changes. Non-food product types were checked (2026-07-13) and use the same labels.
> `REQUIRED_LABELS` (product, reason, manufacturer, affected states — on every live item,
> 255 of 255 on 2026-10-06) and `missingLabels(warnings)` detect such a rename: the
> `warnings` command fetches the feed with only the server-side filters, checks it, prints
> one `WARN` record of `lebensmittel.api` on stderr when a required label is missing from every
> item, and then narrows with `filterWarnings` (the same order `client.warnings()` uses).

## The RSS parser

[`parseRss`](packages/client/src/rss.ts) turns a feed document into `{ channel, items }`:

- it is a single forward scan that finds every terminator with `indexOf`, so parsing
  time is **linear** in the body size whatever it contains (the earlier lazy-regex
  parser was quadratic on unclosed tags: 742 KiB took 14 s, and `--timeout` covers
  only the transport, not the parse). A close tag of a name that is not open is ignored
  without scanning the open-element stack (a count per name; the scan made 280 KB of deep
  nesting and stray close tags take 4 s);
- the document must have the documented RSS 2.0 shape: its document element is
  `<rss>` and the `<channel>` a direct child of it. Anything else — an XML error
  envelope, an Atom feed, a JSON body, a channel wrapped in another element — is a parse
  error (exit 1), never an empty list of warnings. So is an `<item>` anywhere but directly
  inside the first `<channel>` (an `<items>` wrapper, a second channel): it would be
  dropped unread. And `client.warnings()` rejects an **unfiltered** feed (no `state`, no
  `type`) with no items as a `LebensmittelwarnungParseError` — the all-Germany feed lists
  years of notices, so empty means a failing portal; a `state`/`type` feed may be empty;
- channel metadata (`title`/`link`/`description`/`language`/`ttl`) is read from the
  **direct children** of the first `<channel>`, so an item's own `<title>` can never
  be mistaken for the channel's;
- each `<item>`'s leaves (`title`/`link`/`pubDate`/`guid`/`description`) are
  extracted: text is entity-decoded, **CDATA** sections are kept verbatim, and the
  result is trimmed. Comments, processing instructions and declarations are skipped;
- an **unterminated** element, comment, CDATA section, tag or attribute value throws
  (the engine reports it as `GET <url>: the answer is not valid RSS: <reason>`,
  exit 1), so a truncated or hostile body is an error rather than a partial feed;
  so is a feed with more than 100 000 items (a DoS guard; the live feed has a few
  hundred).

[`parseDescription`](packages/client/src/rss.ts) then turns one item's HTML `<description>`
into `{ fields, imageUrls, images }`, again in one linear scan: it collects every `<img src>`
(a relative `src` resolved against the notice's `link`, or the feed URL; a `src` of another
scheme than http(s), such as `javascript:` or `data:`, is dropped with its credit) and lets each
bold label (`<b>` or `<strong>`, attributes allowed) own the text up to the next label,
dropping residual tags and HTML comments. A value keeps its line breaks — the notice's
own newlines (an address, one batch or product per line: 244 of 255 live items have
one) and a `<br>` or block tag inside it — as `\n`; other whitespace is collapsed to one
space, each line trimmed and empty lines dropped (`toLines`). A bold run is a
label only at the start of a line (the start, or after a `<br>`, a block tag or an
image — where every label of the live feed sits); bold text inside a value
(`L-1111 <b>sowie</b> L-2222`) is emphasis and stays in the value. A label the notice
repeats (a notice for two products gives a name and a lot number per product) keeps
every distinct value, joined with `"; "` (`REPEATED_LABEL_SEPARATOR`) once after the scan
(a set per label; joining at every repeat was quadratic: 409 KB took 2.9 s), in `fields` and
in the typed field; `affectedStates` is split on `,` and `;`. A leaf's text (`parseRss`) and a
label's and a value's text (`parseDescription`) are joined in batches (`TextBuilder`), and the
description is tokenised one token at a time, so a title or a value made of millions of tags
(15 MB) is read within a 128 MB heap.
[`decodeEntities`](packages/client/src/rss.ts) handles the five predefined XML entities, the HTML 4 named references (`&auml;`, `&ndash;`,
`&euro;`, … in [`entities.ts`](packages/client/src/entities.ts); `&nbsp;` gives U+00A0), and
numeric (`&#228;` / `&#xE4;`) refs; a pair of surrogate references (`&#xD83D;&#xDE00;`) is the
character it encodes, a lone one becomes U+FFFD, counted (`ReplacementTally`); an unknown
name or a reference past U+10FFFF is left as written. It reads one reference at a time and
joins the pieces in batches (`TextBuilder`), so millions of references (six million lone ones,
48 MB) are decoded within a 128 MB heap. The engine decodes the body by the encoding it is declared
in, in RFC 7303's order: a byte-order mark (UTF-8, UTF-16), then the Content-Type's
`charset`, then the XML declaration's `encoding`, else UTF-8. An encoding Node's
`TextDecoder` doesn't know is a `LebensmittelwarnungParseError`; bytes invalid in the
declared encoding become U+FFFD, counted (a fatal decode first, then a replacing one; for
UTF-8 the U+FFFD the server sent are not counted). Text is never changed silently: the engine
option `onWarning(message)` is told once per answer, `GET <url>: N characters of the answer
were not valid text (invalid bytes or a lone surrogate) and replaced with U+FFFD.` (`getFeed`
after the feed; `client.warnings()` after the descriptions too, through `readFeed` and
`reportReplaced`); a throw in it is swallowed, and the CLI logs it as a `WARN` record of
`lebensmittel.api`. One bad character never sinks a whole answer. A body too large to be one
string (512 MB and more, possible with `maxResponseBytes: 0`) is a
`LebensmittelwarnungParseError`, `GET <url>: the answer is too large to read as text (N bytes;
the longest string is 536870888 characters).`, never a plain Error; an error status with such a
body keeps its `LebensmittelwarnungApiError`, without the body.

It is deliberately **not** a general-purpose parser (no namespaces, DTDs, or full
mixed-content reconstruction) — just enough for these shallow feeds, and exercised
hard in [`packages/client/test/rss.test.ts`](packages/client/test/rss.test.ts).

## Architecture

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         # private workspace manifest: no version, never packed
apps/cli/            # @maschinenlesbar.org/lebensmittelwarnung-cli — the published package
  package.json       # its version, bin, files (no workspace package in dependencies)
  src/index.ts       # library entry: re-exports @maschinenlesbar.org/lebensmittelwarnung-client
  src/cli/           # the CLI (below)
  test/              # CLI tests and every conformance-*.test.ts
packages/client/     # @maschinenlesbar.org/lebensmittelwarnung-client — private, shipped inside the CLI's tarball
  src/               # the API client (below)
  test/              # tests that only touch the client, + the transport helpers and fixtures (a mock of the portal's feed)
apps/mcp/            # @maschinenlesbar.org/lebensmittelwarnung-mcp — the MCP server, released with the CLI
packages/log/        # the log records (text/jsonl), shared by both apps
tools/image/         # the container images of both apps (build, push, smoke, SBOM)
tools/interop/       # the built MCP server against the official MCP client (own lockfile)
tools/pack/          # prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       # version bump + commit + tag of every published app (npm run bump)
tools/sbom/          # the CycloneDX SBOM tool, own lockfile (release.yml's sbom job only)
tsconfig.docs.json   # TypeDoc only: the package entry, with the client read from its sources
```

- **The client is its own package** so a later MCP app can share it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { LebensmittelwarnungClient } from
  "@maschinenlesbar.org/lebensmittelwarnung-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/lebensmittelwarnung-client/internal/engine`) for
  what the CLI needs beyond that; `"./test/*"` reaches the client's test helpers and
  fixtures from the CLI's tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`** (and, the same, in `apps/mcp/package.json`).
  The root has none; a plain `npm version` at the root is refused. Release with
  `npm run bump -- <patch|minor|major>`, which bumps every published app together, commits (the
  bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/
    rss.ts       # dependency-free RSS parser + description/field extractor + entity decoder
    entities.ts  # the HTML 4 named character references
    enums.ts     # the state/type slug vocabularies + display names + guards
    types.ts     # Warning / WarningsQuery
    dates.ts     # berlinDay: the calendar day of a timestamp in German time
    query.ts     # dependency-free query-string builder
    http.ts      # the Transport interface + default node:http/https transport
    engine.ts    # URL building, retry/backoff, RSS decode + HTML-shell/empty guard, errors
    errors.ts    # LebensmittelwarnungError / …ApiError / …NetworkError / …ValidationError / …ParseError
    validate.ts  # the Problem type + assertValid: input rules shared by library and CLI
    operations.ts # the skills' use cases: searchRecalls / listRecalls / countRecalls / getRecall
    client.ts    # LebensmittelwarnungClient — warnings() + field projection
    index.ts     # the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    io.ts        # injectable I/O seam (stdout/stderr/file), the logger and the clock
    log.ts       # the stderr log: records with ts, level, topic; --log-format text|jsonl
    shared.ts    # option parsers (thin wrappers over the library's rules), global-option resolver
    output.ts    # the JSON renderer: stdout or the -o file (checkOutputTarget), control characters escaped
    commands/    # warnings.ts — warnings / states / types
    program.ts   # assembles the commander program from injectable deps
    run.ts       # parses argv -> exit code (no process.exit; testable)
    index.ts     # #! bin shim
```

**Closed pipes.** The bin shim installs `handleOutputErrors()` (`io.ts`) before `run()`:
an EPIPE on stdout (`| head`, a `jq` that exits early) exits 0 quietly; an EPIPE on
stderr is ignored, so a failed run keeps its own exit code (`2>&1 | true` used to turn a
usage error into 0); any other stdout error is an ERROR record of `lebensmittel.output`
and exits 1. stdout redirected to a regular file (`> out.json`) is written with every byte
checked (`stdoutWriter`): a short write (EFBIG, ENOSPC), which Node's stream ignored with exit 0,
is that error, exit 1.
`apps/cli/test/conformance-p7-pipes-exit-codes.test.ts` runs the built bin for both.

**The `-o` file.** `action()` calls `checkOutputTarget` before any request: `--force`
without `-o`, a directory, an existing path (a dangling link too) without `--force`, and a file
whose directory is missing, not a directory or not writable (`OutputFiles.parentProblem`, which
follows the links with `--force`; a link loop too) are usage errors (exit 2), so a refused target
costs no request; `-o -` is stdout. A stream (`state` → `"stream"`: a character device such as
`/dev/null`, a FIFO, a socket, or a descriptor path, `/dev/stdout`, `/dev/fd/N` from `>(…)`) is
written in place, with no claim, no temporary file and no `--force` needed: nothing in it can be
lost, and a device or a pipe can't be renamed over. The open creates nothing (`O_WRONLY |
O_APPEND`, no `O_CREAT`) and the descriptor is checked (`fstat`): a path that is no FIFO, device
or socket by then (a link switched to a regular file after the check) is not appended to but
takes the way of a file below, so without `--force` it is refused (a descriptor path keeps
whatever the shell opened). Any other target goes through
`CliDeps.files` (`OutputFiles`; unset, `nodeFiles`, the real file system) atomically: without
`--force` the name is claimed with an exclusive create (so a file that appears during the request
is refused too: a write failure, exit 1, not a usage error, as the request was made), then a
temporary file beside the target, `.<name>.<pid>-<random>.tmp` within NAME_MAX (a long name is
shortened, the random part kept), is written and renamed over it; the old file's mode is kept,
`--force` writes through a symlink, or a chain of them, to the file it points to (`linkTarget`;
a dangling link's target is created, the link stays), and on a failure neither the temporary file
nor the claimed name is left. The links are read by hand (`linkTarget`), so the kernel's
`fs.protected_symlinks` never sees them; the same rule is applied at every hop instead: a link is
followed only when the caller or the owner of its directory made it, or nobody else can write to
that directory (neither sticky nor writable by others). Another user's link in `/tmp` is refused
(`… is a link another user made in a directory others can write to; it is not followed`, exit 2
before the request, an output error at write time). `nodeFilesFor(owners)` takes the user id and
the owner lookup (`LinkOwners`) as a seam, so a test can be another user without root. A path
`state()` can't inspect (EACCES on the way to a link's target) is reported as that (exit 2), not
taken for an existing file that `--force` may replace. From the first file write on, SIGINT, SIGTERM and SIGHUP remove the
claim and the temporary file of a write under way and exit `130`, `143`, `129` (`removeOnSignals`;
SIGKILL can't be handled). An error never names the temporary file (`reasonOf` drops Node's
`, open '<path>'` tail). `apps/cli/test/output.test.ts` runs these against real files; conformance
test P26 cuts a write short under `ulimit -f`, to the `-o` file and to stdout redirected to a
file, writes `/dev/null`, a FIFO and `/dev/stdout`, follows a dangling link, and interrupts a
write with SIGINT and SIGTERM.

**Rendering.** `renderJson` (`output.ts`) prints pretty JSON, or one line with
`--compact`. Printing can fail two ways, each an `OutputError` (exit 1, an ERROR record of
`lebensmittel.output`) that names the cause, never "Maximum call stack size exceeded" or
"Unexpected error": an answer nested too deeply (`The answer is nested too deeply to
pretty-print.`) and one whose JSON would pass V8's longest string (`The answer is too large
(more than 536870888 characters of JSON) to print.`). `; try --compact` is added only when the
compact form of this very answer prints (`compactPrints`, probed, since it depends on the Node
version and the stack). `--compact` takes V8's fast path, the only one that prints very deep
nesting on Node 26, unless the answer holds a string or key of 64 Mi characters or more
(`holdsHugeString`, iterative and without an allocation per value): on such a string the fast
path aborts Node 26, and the path with an empty gap prints the same text. The escaping below is
measured first and built in chunks of 64 Ki characters (`escapeControlChars`), so an answer full
of DEL characters prints within memory, or, past V8's longest string once escaped, is an
`OutputError` (`The answer is too large to print (N characters once its control characters are
escaped).`). `apps/cli/test/output.test.ts` pins all of this; conformance test P27 runs the built
bin under a small heap. The printed
JSON, on stdout and in the `-o` file, escapes what `JSON.stringify` leaves raw although a
terminal acts on it: DEL, C1 (U+0080–U+009F) and the bidi controls (`isBidiControl`:
U+061C, U+200E, U+200F, U+202A–U+202E, U+2066–U+2069), so a U+202E prints as `\u202e`.

**Two seams make the whole thing testable in-process (no subprocesses):**
`Transport` (the single HTTP function; tests inject a mock returning canned RSS)
and `CliDeps` (a client factory + I/O object; `run.ts` returns an exit code
instead of calling `process.exit`).

### Redirects & base URL

`--base-url` is trusted input, but only `http:`/`https:` are accepted (a stray
`file:`/`ftp:` fails at parse time, exit `2`). The rule is the library's: the
`RequestEngine` constructor checks the raw `baseUrl` with the exported
`validateBaseUrl` (rule: `baseUrlProblem`, which the CLI's `--base-url` parser calls
too). A blank value, surrounding whitespace or a control character (`new URL()` would
drop them silently, and a trailing space ended up in the request path), an unparseable
URL, a scheme other than `http:`/`https:`, a query or fragment (request paths are
appended to the base URL as a string), a backslash (WHATWG ends an http(s) host at `\`, so
`https://u:pw@a.example\@b.example` sends the credentials to `a.example` while a text-based
reader sees `b.example`), a `%` in the userinfo that isn't an escape
(Node would fail to decode it for the Authorization header; write `%25`), and a scheme not
followed by exactly `//` and the host (`http:host`, `http:/host`, `http:///host`, which WHATWG
repairs into `http://host` silently: `Expected an absolute http(s) URL ("https://" and the
host).`) each throw a
`LebensmittelwarnungValidationError` (`Invalid baseUrl: <reason>`) before any request —
a configuration error, not a `LebensmittelwarnungNetworkError`. No reason quotes the value, so
a base URL typed without its scheme (`user:pw@host`, `TOKEN:@host`) never shows its password
or token. Only an omitted
`baseUrl` selects the default. Requests go to the base URL as WHATWG parses it
(`validateBaseUrl` returns that spelling: host lower-cased, a default port dropped, the path
percent-encoded where WHATWG does it), the reading every check of it makes, so a custom
transport that reads the request URL as text reaches the same host. `credentialsIn` reads a
userinfo where WHATWG does: after the slashes and backslashes a special scheme skips
(`http:///u:pw@h`, `https:\\u:pw@h`), up to a backslash too, so a refused value is never
echoed with its password. **Redirects are not followed** — a
`3xx` surfaces as an error (the canonical host serves the feed directly) that names
where the redirect points (scheme, host and path of its `Location`, query left out,
credentials scrubbed), says it wasn't followed and that the feed may have moved, with a
hint to check `--base-url`. A 404/410 says the feed may have moved too, a 5xx and a 429
to try again later (`adviceFor` in the engine). Credential headers are never sent cross-host
(there are none here — the feed needs no auth).

A `user:password@` in the base URL (a mirror behind a login) never reaches the CLI's
output. `credentialsIn(value)` finds the exact userinfo of a URL, parseable or not; only
a URL with a scheme counts, since a bare `a:b@c` is a search text, an `-o`
file name or a User-Agent as often as a credential. Such a URL is found wherever it starts in an
argument (`urlsWithin`, linear: each `://` found with indexOf, at most 64 URLs per argument:
padded, after a dash, inside a `--search` phrase), and its userinfo is
replaced as typed, terminal-escaped, JSON-quoted and percent-encoded (the `--base-url` value is the
exception: `run.ts` reads it as if it had a scheme, `BASE_URL_FLAGS`), and
`redactCredentials(text, list)` replaces each `secret@` with `***@`; `redactUrl` falls
back to them for a value that doesn't parse. `run()` starts with
`withRedactedOutput(deps, argv)`, which collects the credentials of every argument (and
of the value part of `--opt=value`, `redactionFor`) and redacts every line printed on
stdout and every record's message — commander's usage errors echo rejected values
(`argument '…' is invalid`, `unknown command '…'`, `too many arguments … got 1: …`). The
log replaces them in the *message*, before the record is cut and escaped, and writes it
to the raw stderr: the frame (time, level, topic) is never touched, and a password with
DEL, C1 or bidi characters is matched in its raw form. The forms a server echoes a
userinfo back in are replaced too: the `Basic` value and the decoded `user:password` on
stdout and stderr, the password alone (4 characters or more) on stderr only, since it may
well occur in the data. A userinfo without a password (`https://TOKEN@host`,
`https://TOKEN:@host`) is a token: Node sends it as Basic `TOKEN:`, so that value, `TOKEN:` and
the token itself are the forms. Behind these exact strings, the userinfo of every URL in a printed
text is replaced as a pattern (`redactUrlUserinfo`, client `errors.ts`): one linear pass (each
`://` found with indexOf, its scheme by walking back), which also catches a URL glued onto the
one before it (`https://host://u:p@h`); the scheme regex it replaces was quadratic on a run of
scheme characters (`a.a.…`) in an answer. `apps/cli/test/conformance-p1-cli-redaction.test.ts`
checks ten passwords in seven URL shapes at nine argv positions (the schemeless shape as
the `--base-url` value only).

A base URL (`--base-url`, and the environment variable where the CLI reads one) is read as
a URL however its scheme is typed (`typedUrlCredentials`): missing (`alice:pw@host`) or
mistyped (`http//alice:pw@host`, the colon left out, whose userinfo is everything between the
first slashes and the last `@`), so commander's echo of a refused one shows no password.

The library keeps them out of what a caller logs, too. The engine holds the base URL in
a real `#private` field (so `console.log(client)`, `util.inspect` and `JSON.stringify`
never show it) next to its userinfo, raw and percent-decoded, and scrubs that, and the
forms a server echoes it back in (the `Basic` value, the decoded `user:password`, the
password alone from 4 characters — the user name when there is no password, a token sent as
Basic `TOKEN:`: `echoedCredentialForms`; each also percent-encoded, and the
userinfo also as WHATWG writes it), from error bodies (`LebensmittelwarnungApiError.body`/`detail`), transport error text and the
`cause` chain. A password is matched whole, an inner space included. An error body that is JSON
(a proxy's or a mirror's) and spells a credential with escapes (`\"`, `\u00e4`), which the scrub
of the text as sent misses but a caller who parses `.body` sees, is kept as the decoded JSON
written again with the credential as `***` (and the `detail` snippet is taken from that); one too
deeply nested to write again is `""`. Every value of a 2xx answer the client quotes into its own
errors — the element names in the parser's reason (the document element, an unterminated tag or
element, the parent of a misplaced `<item>`, each as the answer spells it, never lower-cased) and
the declared charset — is scrubbed too, before it is cut. `LebensmittelwarnungApiError.url` is the request URL with its userinfo
redacted. Whatever a custom transport throws (a string, fetch's `TypeError` naming the
URL) reaches the caller as a `LebensmittelwarnungNetworkError` with the original,
scrubbed, as its `cause`. Relative image URLs of an item without a `<link>` are resolved
against the feed URL without its userinfo. `apps/cli/test/conformance-p2-library-redaction.test.ts`
checks the client, nine failing transports and five rejected base URLs.

### Error types

[`errors.ts`](packages/client/src/errors.ts): `LebensmittelwarnungApiError` (non-2xx, carries
`status`/`detail`, with `isRetryable`/`isNotFound`), `LebensmittelwarnungNetworkError`
(transport failure/timeout, and the default transport's per-hop scheme check; a bad
configured `baseUrl` is a `LebensmittelwarnungValidationError` instead), `LebensmittelwarnungParseError` (the body was not RSS —
usually the HTML shell or the empty-body legacy-API failure), and
`LebensmittelwarnungValidationError` (a rejected input, thrown before any request:
an unknown `state`/`type` slug in `warnings()`, `Invalid state: expected one of …,
got "bogus".`, a bad `since`/`search`/`limit`, `Invalid limit: Must be >= 1.`, a bad
`baseUrl`, `userAgent` or `defaultHeaders` value, or an engine option outside its range, `Invalid option timeoutMs:
expected an integer from 0 to 2147483647, got NaN.` — `maxRetries` 0..`MAX_RETRIES`
(10), `retryDelayMs` 0..`MAX_RETRY_AFTER_MS`, `maxResponseBytes` 0..2^53−1), all
extending `LebensmittelwarnungError`. A wrong-typed input is that validation error too,
never a raw `TypeError`: a non-object query (`warnings("bayern")`, `warnings(null)`), a
non-array list for `filterWarnings`, a `transport` or `sleep` that isn't a function.
A refused value is quoted visibly (`quoteValue`, exported): as JSON, with DEL, C1, U+2028/2029
and every format character (a zero-width space, a soft hyphen, a bidi control) escaped, so
`Invalid state: expected one of …, got "bay\u200bern".` says what is wrong; the CLI escapes
commander's own echo of a rejected value the same way (`escapeCommanderError`). Echoed values
and server text are cut at 500 characters in messages
(`cutForMessage`), a plain-text error body at 200, never inside a surrogate pair
(`cutText`), so the message stays well-formed; the error's properties keep the full value.
The other values the library quotes are bounded too (an unknown key at 60 characters, a
charset at 100, a parser's reason at 500), so `err.message` stays bounded for a library
caller; commander's echo of a typed value and the `-o` path in `Wrote N bytes to …` are
left to the record's own cap.
`apps/cli/test/conformance-p8-p9-p13-responses-and-errors.test.ts` checks the declared charset
(P8), the RSS shape (P9) and twenty wrong-typed calls (P13).

### Input validation

The library owns every rule about what a request may contain; the CLI calls the same
functions instead of keeping its own copy. A rule is a pure, exported `Problem`
([`validate.ts`](packages/client/src/validate.ts)): it returns the reason a value is invalid, or
`undefined`. The library enforces it with `assertValid(name, value, problem)`, which
throws `LebensmittelwarnungValidationError` with the message `Invalid <name>: <reason>`
before any request (a constructor throws; a method returning a promise rejects). The
CLI's commander parsers turn the same reason into a usage error (exit 2), and `run.ts`
maps a `LebensmittelwarnungValidationError` raised during an action to exit 2 too,
logged as an `ERROR` record of `lebensmittel.cli`.

## Testing

```bash
npm test          # builds, then runs `node --test` over each workspace's dist/test
npm run coverage  # the same tests in one run, with a coverage report
node --test apps/cli/dist/test/cli.test.js   # one file, after a build
```

The client's tests are in `packages/client/test/` (`rss`, `query`, `http`, `engine`,
`client`), with the transport helpers (`helpers.ts`, which `apps/cli/test/helpers.ts`
re-exports next to the CLI's own helpers) and the canned feeds (`fixtures.ts`);
everything that drives the CLI is in `apps/cli/test/`.

- **`rss.test.ts`** — the RSS parser: channel-vs-item isolation, CDATA verbatim,
  entity decoding, the label→value extraction, image collection, edge cases.
- **`query.test.ts`** — query-string serialisation (state/type).
- **`http.test.ts`** — the default transport against a real loopback server.
- **`engine.test.ts`** — RSS decoding, the HTML-shell + empty-body guards, `429`/`503`
  retry, the 3xx-is-an-error rule, error mapping — mocked transport.
- **`client.test.ts`** — the field projection, `affectedStates` split, ISO date
  derivation, the `state`/`type` query parameters, and the `since`/`search`/`limit`
  narrowing (`filterWarnings`, `berlinDay`) — mocked transport.
- **`cli.test.ts`** — command parsing, the `--state`/`--type` choice validation, the
  `--limit`/`--since`/`--search` options, `--output`, and exit codes — mocked client.
- **`log.test.ts`** — the record helpers of `apps/cli/src/cli/log.ts` on their own
  (`escapeForRecord`, `formatLogRecord`, `installWarningLog`); the CLI-level checks are
  P23's. `io.test.ts` tests `handleOutputErrors` and `stderrAfterStdout` with fake streams
  (a closed pipe, a stdout write error as a record, a record held behind stdout's backlog).
- **`parity.test.ts`** — the same input through `run()` and through the library (via
  `parity()`) gives the same outcome.
- **`validate.test.ts`** — `assertValid`, the `run.ts` mapping of
  `LebensmittelwarnungValidationError`, and the `parity()` helper (`apps/cli/test/helpers.ts`),
  which sends one input through `run()` and through the library on one recording mock
  transport so a test can assert both give the same outcome.
- **`conformance-*.test.ts`** — the checks shared by every maschinenlesbar.org CLI (fix
  plan of 2026-10-06), each copied from the reference with only its adapter block
  changed: `p1` no base-URL password in any output line; `p2` none in a logged client or
  error; `p4-p19` base-URL rules (P19 skipped: no environment variable); `p5` the
  transport contract (deadline, size cap, header and body shapes, resets); `p6` the retry
  floor and the above-cap message; `p7` closed pipes and exit codes (runs the built bin);
  `p8-p9-p13` charset, RSS shape and wrong-typed input; `p10` unknown keys, slugs, value
  types and repeated flags. The follow-up round of 2026-10-06 added `p20`: a remote plain
  `http:` base URL gets one `WARN` record of `lebensmittel.http` on stderr from the library's
  `cleartextProblem`, printed by `action()` in `shared.ts` right before the client is built
  (no base-URL variable and no secret here, so those two cases are skipped), and `p21`:
  every relative link in `README.md` points to a file `package.json` `files` ships, since
  npmjs.com shows the README; other documents are linked by their GitHub URL. `p23`
  (2026-10-09): every stderr line is a log record, `--log-format text|jsonl`. The kit
  rollout of 2026-10-21 added `p24` (an input is canonicalised or refused: no case applies
  here, since `--search` is matched client-side and the feed has one fixed path, so both
  lists are empty, with the reason), `p25` (an answer is exact or an error: the number cases
  are skipped, the feed is RSS text; an empty answer is an error, exit 1) and `p26` (`-o`
  never loses a file: a write cut short under `ulimit -f` leaves the old file and no
  temporary one, stdout cut short is an error, streams are written in place, a signal leaves
  nothing behind; runs the built bin). The fix round of 2026-10-21 added `p27` (a big or odd
  answer is printed or refused in one clean record within memory: DEL characters under a small
  heap; a lone surrogate reference or invalid bytes are U+FFFD with one WARN; an answer in two
  million one-byte chunks is read under a 256 MB heap; the large flat answer is skipped, the
  feed being RSS text). The security audit of 2026-10-27 added `p28` (a hostile error answer
  ends in one clean error in time and within memory, and no error quotes a credential of the
  base URL however the server spells it: the number case is skipped, the feed is RSS text; the
  quoted-2xx-value case too, as the only values this client quotes from an answer are XML names
  and the charset, which can't hold the test's password, and are checked with a token in
  `packages/client/test/engine.test.ts`; redirects are not followed, so a 302 reads `HTTP 302`),
  `p29` (base-URL credentials: a token userinfo scrubbed, a backslash or a repaired scheme
  refused, requests to the parsed host, the stdout redaction linear), `p30` (`--force` follows no
  other user's link in a shared directory, EACCES isn't "exists", a stream is checked on its
  descriptor) and `p31` (the release pipeline: the SBOM tool locked in `tools/sbom/`, three jobs,
  pinned actions). `kitParity` (`apps/cli/test/helpers.ts`) maps `parity`
  to the kit's shape for P24, P25, P27 and P29.

## Continuous integration

GitHub Actions workflows under `.github/workflows/`:

- **ci.yml** — type-check, build and test on Node 22/24/26 for every push and PR; then pack each
  published app (the CLI and the MCP server), check the pack left nothing behind, install it
  globally with the registry out of reach and run its bins; its `interop` job runs the MCP
  server against the official client.
- **images.yml** — build, smoke-test and scan both container images on every push and weekly
  (see [Container image](#container-image)).
- **release.yml** — on a `v*` tag (made by `npm run bump`), three jobs. **pack** (read-only):
  verify the tag matches `apps/cli/package.json`, test, `npm pack --workspace apps/cli`, record
  the tarball's and the notes' sha256 as job outputs. **sbom** (read-only): `npm ci
  --ignore-scripts`, then the CycloneDX tool from the isolated, lockfile-pinned `tools/sbom/`
  toolchain (`npm ci --ignore-scripts --prefix tools/sbom`, run from its `node_modules/.bin`,
  never `npx`), two SBOMs scoped to the `apps/cli` workspace. **release** (the only job with
  `contents: write`): download both artifacts, check them against the pack job's digests,
  create the GitHub Release with `gh` (tarball, SBOMs, notes). So no third-party code runs
  where the tarball is built or where the write token is. Update the tool by changing its
  version in `tools/sbom/package.json` and running `npm install --package-lock-only
  --ignore-scripts` there; don't chain its install into an npm script.
  Conformance test P31 (`apps/cli/test/conformance-p31-release-pipeline.test.ts`) reads the
  workflow and the lockfile and checks it. The release also carries both image archives, their
  SBOMs, `SHA256SUMS` and signed provenance (see [Container image](#container-image)).
- **publish.yml** — manual dispatch from the release tag (`gh workflow run publish.yml --ref vX.Y.Z`; the version is the tag's): publishes the release's own files, both tarballs to npm via OIDC **Trusted
  Publishing** (no stored `NPM_TOKEN`) with provenance and both images to ghcr.io, each checked
  first against the immutable release and the provenance `release.yml` signed.
- **docs.yml** — build the project website (`site/`, English and German) with the TypeDoc API docs
  under `/api/`, and deploy both to GitHub Pages on each `v*` tag.
  TypeDoc runs from the isolated, lockfile-pinned `tools/docs/` toolchain because it
  needs the TypeScript 6 compiler API, which TypeScript 7 no longer ships; locally,
  run `npm ci --prefix tools/docs` once before `npm run docs`.

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/lebensmittelwarnung-mcp` (bin
`lebensmittel-mcp`), released in lockstep with the CLI: `npm run bump` bumps every
published app under `apps/` together, one version, one tag. Its npm README is the root
`MCP.md` (prepack packs `<APP>.md` for an app that has one).

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions (searchRecalls, listRecalls, countRecalls, getRecall), with their traps built in: a Land is read as a name, code, English name or slug (`resolveState`) and sent as the feed's `state`, which is the distribution list, not the issuer; the issuer is the Land code in the notice's URL (`noticeInfo`; in the folder or, for a few notices, only in the file name); a product type is read from a word (`matchType`/`resolveType`: Kosmetik, Tattoo; a mapped word is said); a reason is one of the seven categories, and a word the feed never uses is mapped to its category and said with the part it was read by (`resolveReason`: Salmonellen → Krankheitserreger); for both the longest matching word decides, never the order of the lists (Schwermetalle → Rückstände und Kontaminanten by "schwermetall", not Fremdkörper by "metall"), and a word read as two categories by parts equally long is refused; searchRecalls adds a single word's stem (`searchTerms`: Tahini → Tahin), searches each word of a term on its own (in any order, each with its stem; a recall must have every word; a word under 4 letters only at a word's start or as a compound's last part after at least 3 letters, so "Ei" finds Eier and Hühnerei, not Reis; a word with an umlaut is compared only transliterated, so "Öl" is not the "ol" of Schokolade), in the product names, then every field and the URL's words, and names the terms and the words that alone match a product name when nothing matched; `date` is the German day of `pubDate`, `noticeDate` the day in the URL, `updated` marks a notice more than 3 days after it was issued; `bestBeforeUntil` is the latest date the best-before text names; every recall carries the prescribed citation, every list the `CITATION_NOTE`; counts say why the groups add up to more than the total. Public API of both packages. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the four tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters), the instructions, the licence (the portal's terms: copyright-protected, quote unaltered with the citation), the hints the server's messages give. |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`LebensmittelwarnungClient` as `Client`, `LebensmittelwarnungError` as `ClientError`, …, `apiBase`). A result's `source` is the feed URL with the `state` and `type` the server applied. This client is built without credentials, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses is a usage error (exit 2), never a crash. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) plus the client's cancellation, cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop; never here, since this client follows no redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

Accepted SDK behaviour on stdio: a client that sends `notifications/initialized` and a request
before the answer to its `initialize` (the MCP lifecycle says it must wait) gets its answers
late, at the next event on the connection, because `serveStdio` decides the protocol era from
the opening exchange. Real clients wait, so nothing is worked around here.

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml`, `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../lebensmittelwarnung-cli` (run in create-cli-template; `--check` lists the
drift).

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the kit's
`harness.ts`). The rules every server follows are the shared conformance tests `conformance-m1-…` to
`conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin, stdio with the built bin,
config, limiter, result shaping, drain, call errors, MCP.md, credentials, the HTTP bearer token of
`--auth-token-file`: `auth.ts`, required where `api.ts` exports `HTTP_NEEDS_AUTH_TOKEN = true`, for
an API called with a personal account), each with an adapter block naming this repo's calls and mock
answers (this API needs no credentials, so the credentials tests are skipped); `tools.test.ts` holds
this server's own (the four tools, the traps). The mock portal is the client's `test/fixtures.ts`
(`portal`): live-shaped notices of 2026-11-19, filtered by `state` (the distribution list) and
`type` as the live feed does. The stdio tests start the built bin (30 s each). `tools/interop/`
checks the built server against the official client 2.5.0 (stdio and HTTP; legacy, auto and pinned
2026-07-28) in ci.yml's `interop` job; it has its own lockfile and is never installed by the
workspace, release or publish runs; the calls it makes and the mock's answers are in
`tools/interop/interop.json`.

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24 (Debian 13, `nonroot`, uid 65532), so the image
holds exactly the files npm users get. The base, BuildKit, the test registry, skopeo (local runs
only), syft and grype are pinned in `pins.json`; bump them in the deps round. A Node or Debian
security fix reaches the image only through a new base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest; compare index digests, not files. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error, one request to a mock upstream (`smoke.json`: `warnings --limit 1` against a recorded feed), and `docker stop`, which must end a waiting call with 143 in under 5 s. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5000:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5000/lebensmittelwarnung-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5000/lebensmittelwarnung-cli@<index digest>
```

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.
`publish.yml` publishes the release's own files: both tarballs to npm and both archives to
`ghcr.io/maschinenlesbar-org/lebensmittelwarnung-cli` and `…/lebensmittelwarnung-mcp` (with the run's `GITHUB_TOKEN`), each checked
first against the immutable release (`gh release verify-asset`) and the provenance `release.yml`
signed for that tag (`gh attestation verify`).
`apps/cli/test/conformance-p32-image-pipeline.test.ts` (shared) pins these rules.

As PID 1 the bin shim listens for SIGINT, SIGTERM and SIGHUP (`exitOnSignalsAsPid1`): without
a listener the kernel drops them, and `docker stop` would wait 10 s and kill. In a container
the CLI reads the cgroup limits (`limits.ts`): under a memory limit the default
`--max-response-bytes` is an eighth of it, under a pids limit below 12 it refuses before any
request, and a leading program name (`docker run <image> lebensmittel warnings`) is dropped.

## Website

The project website — <https://maschinenlesbar.org/lebensmittelwarnung-cli/> in
English and <https://maschinenlesbar.org/lebensmittelwarnung-cli/de/> in German — is
built from `site/` with [Jekyll](https://jekyllrb.com/),
[banira](https://sebs.github.io/banira/) web components and [Fylgja](https://fylgja.dev/) CSS,
and deployed by `docs.yml` together with the TypeDoc API reference under `/api/`. Its content
comes from this repository: the README intro and quick start, the command tree of the built CLI
(`site/scripts/cli-reference.mjs`), `Usage.md`, `GLOSSARY.md` and its German version
`GLOSSARY.de.md`, the skills, and the skill examples in `EXAMPLE.md` and `EXAMPLE.de.md`. The
only repo-specific files are `site/_config.yml` (which also says where the published manifest
and the built program are: `manifest: apps/cli/package.json`, `program:
apps/cli/dist/src/cli/program.js`) and `site/_data/project.yml` (the German intro and the
access requirements); the rest of `site/` is identical in every maschinenlesbar.org CLI. Its
originals are in `kit/` of the organisation website's repository
(`maschinenlesbar-org.github.io`): change them there and copy them into every CLI with `node
kit/sync.mjs`. `site/kit.json` holds the kit's version and the checksums; the site build
stops if a shared file was edited here. When the README intro changes, update the German
intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/lebensmittelwarnung-cli/
```

## License

Licensed under **[AGPL-3.0-or-later](LICENSE)** —
see **[LICENSING.md](LICENSING.md)**. This project does **not** accept external
code contributions; see **[CONTRIBUTING.md](CONTRIBUTING.md)**.

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `lebensmittel.<area>`. `--log-format text` (the default)
writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path, can split it,
forge another one or steer the terminal. Before that a lone surrogate (half a
character, which jq rejects, stopping the whole stream) becomes U+FFFD (`toWellFormed`),
and a message longer than `MAX_RECORD_MESSAGE` (4000 characters, exported) is cut at a
code point and ends in `… (N more characters)`. The library's error messages clean a server's
text with `sanitizeServerText` (engine): it reads at most the first 16 384 characters, drops
whole terminal escape sequences (CSI, OSC and the other control strings, not only their control
bytes; a control string ends at the next introducer), then the remaining C0/C1 controls, DEL and
every format character (bidi controls, zero-width characters, soft hyphen, BOM), and folds
whitespace into single spaces; each step is one linear regex replace, so a hostile answer (a
16 MB tag name in the parser's reason, a run of unterminated control-string introducers) costs
neither seconds nor the heap. An error body's snippet is that cleaned text cut at 200
characters (a 16 MB body ends in one short message under a small heap). The record escapes whatever is left, and what a user typed. The areas are `cli` (usage errors, commander's messages, unexpected errors), `api` (the API's answers and the notes on them: HTTP errors and the 3xx hint, a malformed answer — a `LebensmittelwarnungParseError`: the HTML shell, an empty body, no RSS, unterminated XML, an unknown charset, an empty unfiltered feed —, the missing-label warning, the `--since` note, text replaced with U+FFFD), `http` (the connection, the size-cap hint, the cleartext warning, one WARN per retry before it waits) and `output` (`Wrote N bytes` after `-o`, any failure to write that file, `Could not write to "<path>": <reason>`, or the refusal of an existing file, a directory or a file whose directory can't take it, `Cannot write to "<path>": …` — an `OutputError`, exit 1, or 2 for a refusal before any request — and a failed write to stdout). A failed write to stdout other than a closed pipe (`handleOutputErrors`, in the bin shim, outside `run()`) is an ERROR record of `lebensmittel.output` (`Could not write to stdout: …`), and the shim's last-resort `Unexpected error: …` an ERROR of `lebensmittel.cli`, both in the format argv asks for and redacted like the run's log (`processLogger`), and so are Node's own process warnings (`NODE_TLS_REJECT_UNAUTHORIZED=0`), WARN records of `lebensmittel.cli`: the shim installs `installWarningLog`, which removes Node's default `warning` listener and logs `(node) <name>: <message>`. In `defaultDeps` a record waits for stdout (`stderrAfterStdout`): it is held while stdout has a backlog and written, in order, once it is gone, so with `2>&1 |` and a slow reader it never lands inside the data. Code logs through `logOf(deps)` and never writes diagnostics
with `io.err` directly. `run()` builds the logger from argv before commander parses it
(`logFormatFromArgv`, used only for the records of a parse error: it takes the first
`--log-format`, the one `once()` keeps, and skips the value of the program's own value
options, as commander does; a `preAction` hook then sets the format commander parsed,
so `--user-agent --log-format=jsonl` logs text),
so commander's own usage errors are records too: its `error: …` an ERROR of `cli` (a
`(Did you mean …?)` line joined to it), the help it shows after one an INFO record per
line, and a run with options but no command (or `help` with an unknown name) an ERROR
"missing command: `lebensmittel <subcommand>`" before that help, so every failed run has
an ERROR record (`writeCommanderErr`). The log is built with the run's redaction
(`withRedactedOutput`), which replaces a secret in the message only, before it is
escaped: the frame is never touched, and a secret is kept out of the log in either format. `CliDeps.now` makes the timestamps
testable. stdout carries data only. Conformance test P23 checks all of this, and its
body is shared across the *-cli repos.
