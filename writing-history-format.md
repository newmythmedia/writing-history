# The Writing History store format

**Version 1.** Published, with its reference verifier and test vectors, at
<https://github.com/newmythmedia/writing-history>. The verifier,
`verify-writing-history.py`, reads everything below in dependency-free Python:

```sh
python3 verify-writing-history.py /path/to/project
```

A Writing History is an append-only, hash-chained record of how a manuscript
grew, kept by the writing app Garret inside the project folder. This document
exists so that the record can be checked **without Garret**. That was the
deciding criterion for the format: if the only tool that can verify a Garret
writing history is Garret, the record is worthless to a skeptic, because
*"your app says your app was honest"* is not an argument.

Everything here is checkable in a few lines of any language. If you are
building a checker, read [Terms](#terms), [Conformance](#conformance), then
[Log segments](#log-segments) through [Blobs](#blobs); that is a complete
verifier. The [record reference](#record-reference) and the sections after it
are what you need to *report* on a record rather than only check it.

## Terms

- **Project**: the writer's folder of documents. The record lives inside it.
- **Store**: the folder `.project/provenance/` holding the record.
- **Device**: one install of Garret, identified by a v4 UUID. A writer with a
  laptop and a desktop has two.
- **Segment**: one device's log, `log/<device-id>.jsonl`. Only that device
  ever writes to it.
- **Record**: one line of a segment, one JSON object.
- **Chain**: within a segment, each record carries the `hash` of the one before
  it, so a record edited or removed after the fact no longer fits.
- **Blob**: a gzip-compressed, content-addressed copy of a document at one
  moment.
- **Head**: one hash standing for the whole record at a moment, computed from
  every segment's last record. See [The head manifest](#the-head-manifest).
- **H₀**: the head as it stood immediately before a given `seal` record was
  appended. A seal, and every receipt for it, names H₀.
- **Seal line**: a one-line text the author publishes outside their own control
  (an email, say), carrying H₀.
- **Impression**: eight words standing in for a head, so two copies can be
  compared by eye.
- **Receipt**: a public timekeeping service's signed statement that H₀ existed
  by a given moment.
- **Day**: the writer's **local** date, `YYYY-MM-DD`, as distinct from `ts`,
  which is UTC.

## Conformance

The key words MUST, MUST NOT, SHOULD and MAY are used here as in RFC 2119, and
only in this section. Each rule links to the section that explains it.

### A reader (a checker, or anything that reports on a record)

1. MUST compute each record's hash over its [canonical form](#the-canonical-form),
   never over the line as written.
2. MUST hash `ts` exactly as written, and MUST accept both `Z` and `+00:00`
   and any number of fractional-second digits. See [Timestamps](#timestamps-and-days).
3. MUST check a record's hash and chain links whatever its `version`, and MUST
   treat the payload of a `version` it does not know as it treats an unknown
   type. See [Unknown types and versions](#unknown-types-and-versions).
4. MUST skip a record `type` it does not know, rather than treat the chain as
   broken.
5. MUST keep checking after a break, resuming from the offending record. See
   [Checking a segment](#checking-a-segment).
6. MUST report a line that does not parse as an unreadable line, not as a chain
   break, and MUST keep reading the lines around it.
7. MUST NOT repair, rewrite or reorder anything it reads.
8. MUST accept a `blob` value only if it is exactly 64 lowercase hex digits,
   and a receipt filename only if it uses `[a-z0-9.-]`, before using either in
   a path. See [Blobs](#blobs) and [Dated receipts](#dated-receipts).
9. SHOULD name a blob that fails to decompress without quoting the
   decompressor's error message.
10. MUST tolerate a missing `day` on `provenance_enabled`,
    `provenance_suspended`, `provenance_resumed` and `run`, falling back to the
    date part of `ts`.
11. SHOULD still read a `snapshot` whose `reason` it does not know.
12. MUST treat a missing key in `attribution.words` as zero.
13. MUST NOT add `synced` runs to the other origins when totalling across
    devices. See [Synced runs](#synced-runs).
14. MUST let a later `attribution` for a path replace an earlier one, never add
    to it.
15. MUST apply a `rename` only to records after its own `ts`, and a folder
    rename by path prefix. See [Document identity and lineage](#document-identity-and-lineage).
16. MUST treat an `ai_run` whose `group` it does not know as `write`.
17. SHOULD measure acceptance of AI suggestions against `ai_offer.resolved`,
    not `offered`.
18. MUST treat an absent or `null` `scope` (on `export` and `seal`) as the
    whole project.
19. MUST ask *"is my device in `anchoring_devices`?"*, never *"is the list
    non-empty?"*
20. MUST say *"the chain is internally consistent"*, never that the record is
    authentic. See [What this does and does not establish](#what-this-does-and-does-not-establish).

### A writer (an app adding records)

1. MUST append only to its own device's segment, and MUST NOT modify any line
   already written.
2. MUST write a blob once and never change it.
3. MUST write file and output names only, never absolute paths, in
   `lineage.source` and `export.name`.
4. MUST NOT write a record type marked [reserved](#reserved-types).
5. SHOULD write lines with fields in reading order (`seq` first, `hash` last).

## Layout

```
<project>/.project/provenance.json      whether this project keeps a history
<project>/.project/provenance/          the store
    log/<device-id>.jsonl               one hash-chained segment per device
    blobs/<sha256>                      gzip-compressed whole-file snapshots
    receipts/<name>.tsq|.tsr|.pem|.ots  dated receipts, as files a checker takes
```

`provenance.json` sits *outside* the store folder so that a project which was
offered the feature and declined does not end up with a store containing nothing
but a refusal.

## `provenance.json`

```json
{
  "version": 1,
  "enabled": true,
  "offered": true,
  "enrolled_at": "2026-03-14T09:12:00Z",
  "baseline_words": 62000,
  "baseline_files": 47,
  "anchoring_devices": ["3f2a91c4-…"]
}
```

- `enabled`: whether records are being written right now.
- `offered`: whether the user has been asked. Set by a yes **and** by a no,
  which is what makes the offer one-time.
- `enrolled_at`: when the project was first enrolled; `null` if it never was.
  This is what distinguishes a first enable from a resume.
- `baseline_words` / `baseline_files`: the **unrecorded baseline**, meaning
  what the project already held when recording began. Captured once and never
  recomputed, because a total that pretends it started at zero is a lie.
- `anchoring_devices`: the device ids that have agreed to ask a public
  timekeeping service for a **dated receipt** when this project is sealed (see
  [Dated receipts](#dated-receipts)). Absent where none has.

  It is a list of installs rather than a flag **because this file travels with
  the project**. A folder handed to a collaborator carries whatever its sender
  agreed to, so a boolean here would be a consent given on the recipient's
  behalf: their network address would reach the service the first time they
  opened the project. It is also the right shape on its own terms. What the
  consent discloses is a network address and which days a person at a machine
  works, which is a fact about an install, so an author with a laptop and a
  desktop is asked once per machine.

The file says only whether recording is on. A checker does not need it: a
reader finding a `version` other than `1` here SHOULD still check the log.

## Log segments

One JSONL file per device, `log/<device-id>.jsonl`, where `<device-id>` is a v4
UUID identifying the *install*. **A device writes only its own segment and never
touches another's.** A single append-only file appended by a laptop and a
desktop in a Dropbox folder produces `log (conflicted copy 2).jsonl` and a
broken chain. Per-device segments mean there is no concurrent mutation for a
syncer to mangle.

One record per line, each line terminated by `\n`:

```json
{"seq":1,"ts":"2026-03-14T09:12:00Z","device_id":"7c1f…","prev_hash":"","type":"device_registered","version":1,"payload":{"name":"Studio iMac"},"hash":"9b21…"}
```

| Field | Type | Meaning |
|---|---|---|
| `seq` | integer | 1-based, contiguous within the segment |
| `ts` | string | RFC 3339, UTC; see [Timestamps](#timestamps-and-days) |
| `device_id` | string | the segment's own device; constant within a segment |
| `prev_hash` | string | the previous record's `hash`; `""` for `seq` 1 |
| `type` | string | see the [record reference](#record-reference) |
| `version` | integer | schema version of this record (currently `1`) |
| `payload` | object | type-specific |
| `hash` | string | lowercase hex sha256 of the canonical form below |

### The canonical form

The hash is **not** taken over the line as written. A line is written in reading
order (`seq` first, `hash` last) because a human opening the file is one of this
feature's obligations. The hash is taken over the same fields serialized as
**compact JSON with all object keys sorted, `hash` excluded**, so a verifier in
any language can reproduce it without knowing Garret's field order:

```
{"device_id":…,"payload":…,"prev_hash":…,"seq":…,"ts":…,"type":…,"version":…}
hash = sha256_hex(utf8(canonical))
```

The rules, all of which matter for byte-identical output:

- **Exactly these seven fields.** Any other top-level field on a line is left
  out of the hash.
- **Compact**: no whitespace between tokens.
- **Keys sorted at every depth**, by Unicode code point, which is the same as
  sorting their UTF-8 bytes. Nested payload objects are sorted too; arrays keep
  their order. Every key version 1 writes is ASCII, so code point, byte and
  UTF-16 order agree today, but a reader should not rely on that.
- **Strings as raw UTF-8.** Escape only what JSON requires: `\"`, `\\`, and
  characters below U+0020, as `\b \f \n \r \t` where one exists and otherwise
  `\u00XX` with lowercase hex. Never escape non-ASCII characters to `\uXXXX`,
  and never escape `/`.
- **Numbers are integers.** Version 1 writes no fractions and no exponents;
  serialize integers in plain decimal.
- `true`, `false` and `null` as themselves.

Python's `json.dumps(..., sort_keys=True, separators=(",", ":"),
ensure_ascii=False)` produces exactly this. Its default, `ensure_ascii=True`,
does not, and disagrees on any accented path or name.

### Timestamps and days

`ts` is RFC 3339 in UTC. Writers differ in how they spell it: Garret's desktop
app writes `+00:00` with a fractional second of variable length
(`2026-03-14T09:12:00.481263+00:00`), and other writers and the test vectors use
`Z` (`2026-03-14T09:12:00Z`). The hash is over the string as written, so a
reader MUST NOT normalize `ts` before hashing, and SHOULD parse it to an instant
before comparing two of them.

`day`, where a payload carries one, is the writer's **local** date
(`YYYY-MM-DD`), not derived from `ts`. A writer's day is local, and a
UTC-derived one puts a writer in UTC+13 on the wrong side of every boundary.

`day` was added to the three enrolment-lifecycle records after the first
implementation, and to `run` after that, so a reader must tolerate its absence
and fall back to the date part of `ts`.

### Unknown types and versions

**A reader must skip a `type` it does not know** rather than treat the chain as
broken. That rule is what makes the [reserved types](#reserved-types) worth
anything: an older install has to be able to check a chain a newer one wrote.

The same goes for `version`. The canonical form does not depend on it, so a
record of any `version` is hashed and chained exactly as above, and a reader
that does not know a record's `version` checks it and then ignores its payload.

Several fields and values were added within version 1 without a version change.
Each is called out where it is described, and every one of them is something a
reader can do without: a missing `day`, a missing `scope`, a missing key in
`attribution.words`, a `reason` or `origin` it has not seen.

## Checking a segment

1. Read the lines in order.
2. `seq` starts at 1 and increases by exactly 1.
3. `prev_hash` of each record equals the previous record's `hash`; the first is `""`.
4. Each record's `hash` equals the sha256 of its own canonical form.
5. `device_id` is the same throughout.

Three rules about *how* to report what you find:

- **A break does not end the check.** Resume from the offending record as if it
  were a fresh start (its own `seq` and `hash` become the expectation for the
  line after it), so a segment damaged in one place and sound on either side
  reads as two intact runs rather than as failure for everything after the
  damage. The sentence to aim for is *"intact from 2 March to 14 July, break at
  15 July, resumes 16 July"*: the resumption matters as much as the break.
- **A line that will not parse is not a chain break.** It is a line that is not
  a record at all: a torn write, a partial sync, corrupted bytes. Name it, and
  go on reading the lines around it. Dropping the whole segment over one line
  takes a device's months of history out of every total.
- **Never repair.** Report the break and leave the file exactly as you found
  it. A tool that quietly heals its own history is one that can be made to say
  anything.

In Python, following all three:

```python
import hashlib, json

FIELDS = ("device_id", "payload", "prev_hash", "seq", "ts", "type", "version")

def canonical(rec):
    fields = {k: rec[k] for k in FIELDS}
    return json.dumps(fields, sort_keys=True, separators=(",", ":"),
                      ensure_ascii=False).encode("utf-8")

def check_segment(path):
    prev, expected_seq, device = "", 1, None
    with open(path, encoding="utf-8") as f:
        for number, line in enumerate(f, 1):
            if not line.strip():
                continue
            try:
                rec = json.loads(line)
            except ValueError:
                print(f"line {number} will not parse")  # not a chain break
                continue
            problems = []
            if rec["seq"] != expected_seq:
                problems.append("seq")
            if rec["prev_hash"] != prev:
                problems.append("prev_hash")
            if rec["hash"] != hashlib.sha256(canonical(rec)).hexdigest():
                problems.append("hash")
            if device is not None and rec["device_id"] != device:
                problems.append("device_id")
            if problems:
                print(f"break at record {rec['seq']}: {', '.join(problems)}")
            # Resume from this record, broken or not.
            prev, expected_seq = rec["hash"], rec["seq"] + 1
            device = device or rec["device_id"]
    return prev  # this segment's head: the last line that parsed
```

The reference verifier does the same, and also tells a reader *which* records
held together, by date.

## Merging segments

Segments merge at read time by time: order records by the instant their `ts`
names, then by `seq`. Merging affects only reports and totals; the chain is
checked per segment, and nothing about a record's validity depends on where it
falls in the merge. (The reference verifier sorts by the `ts` string, then
`seq`, which agrees with this except between two records less than a second
apart written with different spellings of UTC.)

## The head manifest

The **head** of a record is one value standing for the whole of it: what a
notary service signs, and what a seal carries. It is **computed, never
stored**: a manifest kept on disk is a second thing to keep in sync with the
log, recomputable from the log at any moment, and able to disagree with it.

Take each device segment's **last line's `hash`**, keyed by device id (a device
with an empty segment contributes nothing), and serialize the map the same way
a record is serialized: compact JSON, keys sorted.

```
manifest = {"<device-id>":"<head hash>", …}          sorted, compact
head     = sha256_hex(utf8(manifest))
```

A segment with a torn line still has a head: it is the last line that
*parsed*, which is what a verifier reports too. A store with no records has the
manifest `{}`.

## Blobs

`blobs/<sha256>` where `<sha256>` is the hex digest of the stored content's
**uncompressed** bytes. The file itself is a gzip stream. So the store verifies
itself from a shell:

```sh
gunzip -c blobs/a3f2c9…8e | shasum -a 256   # prints a3f2c9…8e
```

Content addressing means a chapter saved unchanged on forty days costs one file,
which is why the format needs no delta chain. A blob is written once and never
mutated: the friendliest possible shape for a cloud syncer, and the reason an
embedded git repository was rejected.

gzip rather than zstd deliberately: `gzip.decompress` is in every language's
standard library and `gunzip` is on every machine.

**A `blob` value read out of a log is not a filename until you have checked
it.** The store you are reading was written by someone else (that is the whole
situation this format is for), and a hand-authored log can carry a perfectly
sealed chain whose snapshot payloads name `/etc/passwd` or
`../../../.ssh/id_rsa`. Path joins in most languages append `..` segments
happily and discard everything before an absolute path, so an unchecked name
steers your reads at any file on **your** machine, and whatever your tool then
prints discloses which of them exist. The only legal name is 64 lowercase hex
digits, which cannot contain a separator; refuse anything else and report it
rather than opening it.

For the same reason, when a blob fails to decompress, name the failure rather
than printing the decompressor's message: that message quotes the bytes it
choked on, and your report is going back to whoever handed you the store.

## Record reference

Every type version 1 writes, with its payload fields. "Optional" means the
field may be absent; "nullable" means it is present and may be `null`. Paths
are project-relative and POSIX-separated unless stated otherwise. Counts are
non-negative integers.

| `type` | Meaning |
|---|---|
| `device_registered` | Opens every segment; names the machine |
| `provenance_enabled` | The project was enrolled. Written once, ever |
| `provenance_suspended` | Recording was switched off |
| `provenance_resumed` | Recording was switched back on |
| `snapshot` | A whole-file snapshot |
| `run` | A coalesced stretch of same-origin text entering a document |
| `attribution` | A document's final-state map of text to origin |
| `annotation` | The author's own account of where some text came from |
| `rename` | A document or folder is now at a different path |
| `lineage` | One document became several, or a manuscript arrived from outside |
| `ai_run` | One AI provider call |
| `ai_offer` | How many of a model's suggestions were put to the author |
| `ai_response` | The author accepted or declined one suggestion |
| `export` | A copy of the manuscript left this computer |
| `seal` | A line the author placed outside their own control |
| `notary` | A public timekeeping service was asked to date the head a seal published |
| `notary_confirmed` | A pending commitment was folded into a public record |

### Enrolment

| Type | Field | Type | Notes |
|---|---|---|---|
| `device_registered` | `name` | string | The name the author gave the machine |
| `provenance_enabled` | `baseline_words`, `baseline_files` | count | The unrecorded baseline, as in `provenance.json` |
| | `day` | day, optional | |
| `provenance_suspended` | `day` | day, optional | |
| `provenance_resumed` | `day` | day, optional | |

### Text and documents

| Type | Field | Type | Notes |
|---|---|---|---|
| `snapshot` | `path` | path | |
| | `blob` | 64 hex | Validate before use; see [Blobs](#blobs) |
| | `bytes` | count | Uncompressed size |
| | `day` | day | |
| | `reason` | string | `save`, `synced` or `external`; see [Snapshots](#snapshots) |
| `run` | `path` | path | |
| | `origin` | string | One of the [origins](#text-attribution) |
| | `start_ts`, `end_ts` | RFC 3339 | When the run began and closed; equal for `outside` and `synced` |
| | `chars` | count | |
| | `words` | count | Estimated, except on `outside` and `synced` runs |
| | `day` | day, optional | The day the run was written |
| | `removed_words` | count, optional | Only on `outside` and `synced` runs |
| | `from` | string, optional | Only on `synced` runs; the other device's name |
| `attribution` | `path` | path | |
| | `text_hash` | 64 hex | sha256 of the document's plain text |
| | `doc_size` | count | In editor positions |
| | `runs` | `[[count, origin], …]` | Lengths sum to `doc_size` |
| | `words` | object | `{composed, moved, inserted, ai, synced, unknown}`; missing keys are 0 |
| | `ai_spans` | `[{words, text}, …]`, optional | Every stretch of `ai` text, verbatim |
| `annotation` | `target_device` | string | The device id of the `run` described |
| | `target_seq` | integer | That run's `seq` |
| | `text` | string | The author's note |
| `rename` | `from`, `to` | path | |
| | `kind` | string | `file` or `folder` |
| | `method` | string | `garret` or `inferred` |
| `lineage` | `kind` | string | `convert_to_folder`, `split`, `convert_to_markdown`, `import`, `join` or `carry` |
| | `parent` | path, nullable | |
| | `source` | string, nullable | A file name only, never a path |
| | `children` | `[path, …]` | At least one |
| | `day` | day | |

### AI use

| Type | Field | Type | Notes |
|---|---|---|---|
| `ai_run` | `group` | string | `write`, `read` or `tooling`; unknown means `write` |
| | `surface` | string | Which feature made the call |
| | `provider` | string | |
| | `model` | string, nullable | |
| | `path` | path, nullable | What the call read; may be a folder |
| | `messages` | count | A count; no transcript is stored |
| | `day` | day | |
| `ai_offer` | `surface` | string | |
| | `path` | path | |
| | `offered` | count | What the model produced |
| | `resolved` | count | How many could be located and were put to the author |
| | `day` | day | |
| `ai_response` | `response` | string | `accepted` or `declined` |
| | `path` | path | |
| | `words`, `chars` | count | Size of the span; never its text |
| | `day` | day | |

### Anchoring

| Type | Field | Type | Notes |
|---|---|---|---|
| `export` | `format` | string | `pdf`, `epub`, `docx`, `html` or `html-split` |
| | `name` | string | The output's name only, never a path |
| | `words`, `documents` | count | The exported body only |
| | `bytes` | count | |
| | `output` | 64 hex | sha256; what of depends on `output_kind` |
| | `output_kind` | string | `file` or `folder` |
| | `scope` | path, optional, nullable | Absent or `null` means the whole project |
| | `day` | day | |
| `seal` | `head` | 64 hex | H₀ |
| | `line` | string | The seal line, verbatim |
| | `documents`, `words` | count | |
| | `scope` | path, optional, nullable | Absent or `null` means the whole project |
| | `day` | day | |
| `notary` | `service` | string | `freetsa` or `opentimestamps` |
| | `head` | 64 hex | H₀ of the seal this receipt covers |
| | `request`, `reply`, `root` | filename or `""` | Files in `receipts/`; see the service table |
| | `service_time` | string, nullable | RFC 3161 `GeneralizedTime`, verbatim |
| | `day` | day | The day the receipt was filed |
| `notary_confirmed` | `service`, `head` | as on `notary` | Tie it to its `notary` record |
| | `reply` | filename | The upgraded `.ots` |
| | `block_height` | integer | |
| | `merkle_root` | 64 hex | In block-explorer byte order |
| | `day` | day | The day the confirmation was filed |

## What the records mean

### Snapshots

`reason` is `"save"` (Garret wrote it), `"synced"` (Garret's own sync service
brought it from another device; see [Synced runs](#synced-runs)) or
`"external"` (it changed some other way). `"synced"` was added after the other
two; a reader that does not know a reason should still read the snapshot.

### Text attribution

Three record types (`run`, `attribution`, `annotation`) describe **where a
document's text came from**. They were added within schema version 1, after the
types above; a store written before them simply contains none.

`origin` is one of seven strings:

| `origin` | Meaning |
|---|---|
| `composed` | Appeared incrementally, in real time, in a Garret editor: typing, dictation and IME composition alike |
| `moved` | Pasted or dropped, and already present in this project's own history |
| `inserted` | Pasted or dropped, and not previously seen. Carries no adjective: it is not a finding |
| `ai` | Suggested by an AI feature inside Garret and kept by the author |
| `outside` | Appeared in a file without passing through any Garret editor. Equally neutral |
| `synced` | Written on another of the project's devices and brought here by Garret's sync service |
| `unknown` | Text the record never watched arrive, most often a document predating enrolment |

#### Runs

A `run` is a **coalesced stretch**, never a keystroke: consecutive same-origin
text collapses into one record, closed when the origin changes, the writer
moves to another document, goes idle, or the run reaches a time cap. `chars` is
what the editor measured; `words` is estimated from it, and any report printing
that figure has to say so. Nothing writes a run whose `origin` is `unknown`.

A run's `day` is the local date the record was **written**. A run is closed at
a boundary, so a session that crosses midnight is filed on the day it was
flushed.

#### Outside runs

`outside` is the only origin an editor never produces. It is decided when a
file changes without Garret having written it, by comparing it against the text
Garret last wrote there or saw arrive (which the device keeps outside the
store, so it is not part of this format) or, where the device kept none,
against the file's last snapshot. It exists because every other mechanism here
is defeated by `>` and a shell prompt.

It is **not** a finding and carries no adjective: a co-author's sync, an author
with a Vim habit and a language model writing straight into a chapter all
produce the same line. An `outside` run's `words` is the only word figure in
the format that is **counted rather than estimated** (it comes from the diff,
in the units the manuscript itself is counted in), while its `chars` is the
estimate, which is the reverse of every other run. It carries two extra
fields: `removed_words`, and the local `day`, for the same reason a snapshot
carries one. Both of its timestamps are the instant the change was noticed: it
was seen at a single moment and cannot honestly claim a duration.

An `outside` run is written only where the record already holds a version of
that document to diff against, or where the document appeared **after** the
scan Garret makes of the whole project when a session starts. A document the
record is meeting for the first time is the unrecorded baseline, not text that
appeared from outside; calling it the second would accuse an author of
importing their own book on the day they enrolled.

#### Synced runs

A `synced` run is written by the device text **arrived on**, when Garret's sync
service writes it. It is shaped like an `outside` run (counted `words`,
estimated `chars`, `removed_words`, `day`, both timestamps the instant it
arrived), plus `from`: the name of the device that wrote it, as the sync server
reported it, and absent where the server gave none. A name, not an id: a device
can be renamed, and two can share a name, so `from` says who to ask, not which
segment to read. The diff is against the file as it stood just before, never
against the last snapshot, which can be hours older. A document new to this
device arrived whole. `synced` was added within schema version 1, as `ai` was;
a store written before it holds none.

**A reader adding up runs across devices must keep `synced` apart.** The
writing device records the same words in its own segment (as `composed`,
`inserted`, or whatever they were there), and both segments travel with the
project, so adding a `synced` run to the other origins counts those words
twice. A `synced` run says the words reached this device, not that anyone
wrote them twice.

#### Attribution maps

An `attribution` record carries a document's whole map at one moment:

- `runs` is a run-length cover, `[[length, origin], …]`, whose lengths sum to
  `doc_size`. The lengths are in the editor's internal document positions
  (which count structure as well as characters), so a reader outside Garret can
  check that they sum correctly but cannot map them onto the text.
- `words` is `{composed, moved, inserted, ai, synced, unknown}`: plain word
  counts, and the reason the redundancy is here at all. A format whose value is
  being checkable without Garret must not state its headline claim in units
  only Garret can interpret. `ai` was added with the AI ledger, and `synced`
  (painted where an open document takes text another device wrote, or where a
  sync conflict is settled by keeping the other device's side) with Garret's
  sync service; a store written before either carries no such key, and a
  reader should treat it as zero.
- `ai_spans` is `[{words, text}, …]`: every contiguous stretch of `ai` text the
  document holds, **verbatim**. It is the one place the format stores prose
  rather than measurements, and it does so because the words are already in the
  manuscript: a record listing them creates no exposure that handing over the
  book did not. Text that was suggested, accepted, and later cut is in no
  `ai_spans` list, because it is in no manuscript.
- `text_hash` is the sha256 of the document's **plain text** (text nodes
  joined, block boundaries as newlines), not of the file's bytes. It exists so
  a later session can tell whether the map still describes the document. It
  depends on how Garret's editor extracts text, so a third-party reader cannot
  recompute it from the file.
- A later record for the same `path` **replaces** an earlier one. Adding them
  would count a chapter's words once per afternoon it was edited.

#### Annotations

An `annotation` names the `run` record it describes by that record's own
`device_id` and `seq`. Its `ts` is **when the annotation was written**, which
is the substance of it: one dated the week of a paste reads very differently
from one dated the day before an accusation, and the format preserves that
difference rather than resolving it. Annotations are additive: a second one
about the same run is appended, never an edit of the first.

### The AI ledger

Three record types describe **Garret's own AI features**, split by what they
touched. The split is deliberate and a reader should preserve it: one figure
covering an accepted suggestion, a question asked about the manuscript, and a
generated export theme is a large number that means nothing.

`ai_run.group` is one of three strings:

| `group` | Meaning |
|---|---|
| `write` | Contributed, or offered to contribute, text to a document |
| `read` | Read the work and wrote nothing into it |
| `tooling` | Never touched prose: an export theme, a set of spreadsheet columns |

A reader that does not recognize a `surface` should still trust its `group`,
which is why the group travels in the record rather than in a table the reader
keeps. A record whose `group` is itself unrecognized should be treated as
`write`: over-stating AI involvement is checkable, and under-stating it is the
error this whole format exists to prevent.

`ai_run` is written **where a provider is actually invoked**, never inferred
from what a feature is called. Some of Garret's bundled automations are scripts
that call a model and others are scripts that call nothing; the first appear
here and the others appear nowhere, by construction rather than by a list.

`ai_run.path` names what the call read. A chat question about a whole
manuscript reads every document in it, so its `path` is that manuscript's
**folder** rather than a document; a reader scoping a report to a folder should
count a `path` equal to the folder as inside it.

`ai_run.messages` is a **count**, and no transcript is stored anywhere in this
format. Garret has a diary project type: a verbatim chat log there is a record
of someone's private questions about their own life, in a folder that gets
zipped and emailed by accident.

`ai_offer` carries both `offered` (what the model produced) and `resolved` (how
many of those could be located in the document and so were actually put to the
author). Acceptance is measured against the second. Suggestions that are notes
rather than proposed text are counted in neither.

`ai_response.response` is `"accepted"` or `"declined"`. Both carry the **size**
of the span and never its text. An accepted span's words are in the manuscript
and appear verbatim in that document's `ai_spans`; a declined span's words are
in no manuscript, and no record type adds them to the store on the strength of
having been declined. `words` is zero for a suggestion that only deletes the
author's own text: accepting one is still an accept, and it contributes nothing.

That claim is about these record types, not about the store as a whole. A
suggestion the author had not yet decided on was **in the document** while it
sat there, so a `snapshot` blob, or an `attribution` record's `ai_spans`
written before the decision, may hold it, exactly as they hold every other
version the documents have been through. A reader should not take "declined
text is not recorded" to mean a store can be searched to show a suggestion was
never seen.

There is **no separate switch** for these three types. A project either keeps a
writing history, in which case AI use is part of it, or it keeps none.

### Document identity and lineage

A document is identified by its path, and a path changes. Two record types keep
the record attached to the document rather than to the name it happened to have.

A `rename` says one thing is now somewhere else:

- `kind` is `"file"` or `"folder"`. A folder rename is recorded **once**, not
  expanded into a record per document inside it: renaming `Act 2/` is one thing
  the author did, and forty lines saying so would bury it. A reader resolves it
  by prefix: any recorded path beginning `<from>/` continues at
  `<to>/<the rest>`.
- `method` is `"garret"` when the application performed the rename and wrote
  down what it did, or `"inferred"` when it was worked out afterwards from a
  file appearing with the content of one that vanished. The two are kept apart
  on purpose: the first is an observation and the second is a conclusion, and a
  format that presented them identically would be claiming more than it knows.
- Renames apply **forward from their own `ts`**, never to the whole history. A
  path is not unique over a project's life (a chapter is renamed away and the
  name later reused), so replaying every rename against every record would drag
  one document's history onto whatever now bears its former name.

This matters more than it sounds. Garret renames files to renumber them, so
reordering a folder rewrites many paths at once; without these records, moving
chapter 12 to position 9 reads as twelve documents deleted and twelve created.

A `lineage` says one document became several, or that a manuscript arrived:

- `kind` is `convert_to_folder`, `split`, `convert_to_markdown`, `import`, `join`
  or `carry`. A `join` runs the other way: several documents became one, so it is
  written once per original, each `parent` an original and `children` the one
  joined file. A `carry` says words left `parent` for `children` and the parent
  lives on, where a `split` ends it.
- `parent` is the project-relative path the children came from, or `null`.
- `source` names an origin **outside** the project, such as an imported
  `.docx`, or is `null`. It is the file's name only, never a path: an absolute
  path from the author's machine names their home directory, and this store is
  meant to be shared.
- `children` are project-relative paths, and at least one is always present.

`import` is the one that matters in the other direction. A manuscript arriving
whole from a word processor is exactly the event a report has to show clearly
and date precisely, being the honest answer to *"where did 80,000 words come
from on day one."*

## Anchoring: exports, seals and dated receipts

The chain answers *"was this edited?"* It cannot answer *"did this exist in
March, or was it manufactured in June after the accusation?"* (see
[the last section](#what-this-does-and-does-not-establish)). These record types
exist so that a reader can check that second question against somebody other
than the author.

### Exports

An `export` says a copy left the machine:

- `format` is `pdf`, `epub`, `docx`, `html` or `html-split`.
- `name` is the output's **name only**, never a path. An absolute path from the
  author's machine names their home directory, and this store is meant to be
  shared: the same rule `lineage.source` follows.
- `words` and `documents` describe the exported **body**: front and back matter
  are not the manuscript.
- `scope` is the folder of the declared manuscript this was an export of, or
  absent/`null` for an export of the whole project. Every export recorded
  before this field existed is the latter, and reads as one, as does an export
  of a manuscript declared at the project root, whose subtree *is* the whole
  project. It is the same string a `seal` publishes, so a reader can see that
  an export and a seal cover the same book.
- `output` is a sha256 and `output_kind` says what of:
  - **`file`**: the plain sha256 of the file's bytes, which the recipient of an
    emailed copy reproduces with `shasum -a 256 <file>`.
  - **`folder`**: the sha256 of a canonical listing, one
    `<relative path>\t<sha256 of that file>` line per file (hidden files
    included), sorted by the paths' bytes, LF-terminated, paths
    POSIX-separated. From inside the folder:

    ```sh
    find . -type f | sed 's|^\./||' | LC_ALL=C sort | \
      while IFS= read -r f; do printf '%s\t%s\n' "$f" "$(shasum -a 256 "$f" | cut -d' ' -f1)"; done | \
      shasum -a 256
    ```

An export event is worth something only because **exports leave the machine**:
a PDF emailed to a beta reader in April sits in two mail providers' stores with
timestamps its author cannot edit, so this record plus that reader's copy is
third-party corroboration nobody had to build.

### Seals

A `seal` is that idea done deliberately.

- `line` is the seal line, stored **verbatim**. A reader holding the email
  compares two strings; recomposing the line from the fields beside it would
  make a later change to its wording read as a mismatch. The message the author
  published **contains** this line and does not replace it: the wrapper around
  it is presentation, worded by whatever version of Garret produced it, and
  putting prose in the chain would mean a copy-edit years later made every
  older seal print a differently worded artifact making the same claim. Its
  shape is:

  ```
  Garret Writing History seal | project: <name> | date: <YYYY-MM-DD> | documents: <n> | words: <n> | head-sha256: <64 hex>
  ```

  Numbers are unformatted and the delimiters are ASCII on purpose: this string
  is pasted into an email, read years later and compared character by
  character. A thousands separator is a locale, and a locale is a way for two
  copies of one seal to stop matching. A `|` or a control character in the
  project's name becomes a space.

- `scope` is a project-relative folder, and it is **absent or `null`** on a
  seal covering the whole manuscript, which is every seal written before it
  existed. A project is not necessarily a book: it may hold a short story in
  revision and a novel in progress, two histories the author wants anchored
  separately. When a seal covers one of them, the folder appears in the record
  *and* in the line, straight after the project:

  ```
  Garret Writing History seal | project: <name> | scope: <folder> | date: <YYYY-MM-DD> | …
  ```

  A folder rather than a title the author chose, because a reader handed the
  project folder can go and count what the seal covers. Two seals from one
  project on one day are then two checkable claims about two folders rather
  than two totals a reader cannot tell apart. Its `documents` and `words` cover
  the documents recorded under that folder and nothing else.

- `head` is H₀: the head manifest's hash **as it stood immediately before this
  record was appended**. Appending the seal advances the chain, so a seal
  cannot state its own head, and a reader who recomputes today's head and finds
  it different has found nothing wrong.

### The impression

Nobody compares 64 hex characters by eye, so a head also has a human form: its
**impression**, eight words that Garret prints in the published message and
beside the seal in the Authorship Record, so that the two can be compared at a
glance.

The derivation, in full:

- Take the **first eight bytes** of the head: its first sixteen hex characters,
  lower case. A prefix rather than a digest of the whole, so a reader can work
  it out by hand from the line in front of them.
- Word *i* is `WORDS[byte i]`, over the list in
  [the appendix](#appendix-the-impression-word-list). It has exactly 256
  entries, so every byte value selects a word and the mapping is total.
- The words carry no separator of their own. Garret sets them in capitals,
  separated by ` · ` in a message and by spaces on a terminal; that is
  presentation, and two impressions are the same impression however they are
  spaced or cased.

Sixty-four bits is far past what a forger could grind a chain to hit, and the
impression is **added to** the seal line, never substituted for it. The line
still carries the full `head-sha256`, which anyone can check with `shasum` and
no Garret. Eight words are only interpretable through the list, and the one
artifact that leaves the author's machine must not be the one part of the
format that needs Garret to read it.

`verify-writing-history.py` implements this and prints it, so the recipe here
has a reference implementation that is not Garret.

### Dated receipts

A `seal` is dated by whoever the author sent it to. A `notary` record is the
same idea with no recipient at all: a public timekeeping service signed a
statement that a value existed by a given moment, and nobody has to still be
reachable for a reader to check it.

**What it says is narrower than it looks.** A timestamp over a hash says *this
value existed by this date* and nothing whatsoever about who produced it: take
somebody else's manuscript, hash it, submit it, and the receipt is
byte-identical. What speaks to authorship is the trajectory the rest of this
log holds.

Neither a `notary` record nor anything else in this format is a signature by
the author, and the format has none. A signature by a key the subject controls
shows the subject made it, which nobody disputes, while *reading* as
authoritative to someone who cannot evaluate it.

- `service` names the timekeeping service. `freetsa` is an RFC 3161 service at
  `https://freetsa.org/tsr`; `opentimestamps` is the OpenTimestamps calendar
  set, which answers with a commitment rather than a date and is firmed up
  later by a separate `notary_confirmed` record. **A reader resolves the files'
  formats, and which of them exist at all, through this field**, so it is as
  load-bearing as a field name.
- `head` is **H₀**: the same value the `seal` this receipt covers carries in its
  published line. The receipt and the line therefore name **one string**, and a
  reader holding the author's email can set the two side by side. It is stated
  here rather than left to be recovered by replaying the log.
- `request`, `reply` and `root` are **filenames inside `receipts/`**, not blob
  names: the request as it was sent, the reply as it came back, and the
  service's own root certificate. The root is kept because checking a reply
  needs it and the service may not exist when the receipt is read (a receipt
  whose trust anchor cannot be obtained is not a receipt), and it is named for
  the service alone, so a year of receipts shares one copy. **A service may
  keep fewer than all three**, and writes an empty string for the ones it has
  no use for, rather than dropping the field, so a reader never has to tell
  *"this version did not write it"* from *"there is none"*.
- `service_time` is the instant the **service** says it stamped the request,
  verbatim, as an RFC 3161 `GeneralizedTime` (`20260918143018Z`), or `null`
  where the reply's shape was not one the writer could read. No other date is
  substituted: the only one available would come from the author's own
  computer, which is exactly what a receipt exists to replace. It is always
  `null` for `opentimestamps`, whose pending commitment carries no time at
  all; the date arrives with the block, in `notary_confirmed`.
- `day` is the local date the receipt was **filed**, which is the day it was
  asked for. A seal on the 14th anchored on the 17th carries both dates,
  separately, and the receipt never dates the seal.

**Receipts are files rather than blobs, and uncompressed, because the use of a
receipt is to be handed to something else.** FreeTSA's own checker takes a
`.tsq` and a `.tsr` through a web form; `openssl ts -verify` takes the same two
paths. Neither accepts a gzip stream, and neither a reader nor a form can do
much with a 64-character hash that has no extension. Content addressing buys
nothing here either: a receipt never repeats, so there is nothing to
deduplicate.

Names are composed as `<day>-<service>-<first 8 of head>`, plus `.tsq`,
`.tsr`, `.ots` or `-confirmed.ots`, and `<service>-root.pem` for the root. The
head prefix is not decoration: a project that declares two manuscripts seals
both in one press, so two receipts in one day from one service is ordinary, and
without it the second would overwrite the first. **A reader opening one of
these names must check it the way it checks a blob name**, since the store was
written by somebody else: the only legal alphabet is `[a-z0-9.-]`, which
cannot contain a separator.

| `service` | Files | Checked against |
|---|---|---|
| `freetsa` | `request` (`.tsq`), `reply` (`.tsr`), `root` (`.pem`) | the service's own root |
| `opentimestamps` | `reply` (`.ots`) only | a Bitcoin block |

#### Checking a FreeTSA receipt

`request` is a DER `TimeStampReq` and `reply` a DER `TimeStampResp`, both
RFC 3161, and `root` is a PEM certificate. To check one, give the `.tsq` and
the `.tsr` to freetsa.org's own checker in a browser, or hand all three to a
tool this format did not write:

```sh
openssl ts -verify -in <reply> -queryfile <request> -CAfile <root>
```

Two checks are worth making **before** that one, because they need nothing but
a standard library, and the second catches the only lie a store could tell with
no outside help: a genuine, signed receipt over some entirely different value,
filed under this head.

1. `head` equals the `head` of a `seal` record in this log.
2. The message imprint inside `request` equals the head's 32 bytes. A
   `TimeStampReq` is `SEQUENCE { INTEGER version, SEQUENCE { AlgorithmIdentifier,
   OCTET STRING hashedMessage }, … }`, so the imprint is four tag-length-value
   headers in.

`verify-writing-history.py` makes both and then prints the command above. It
deliberately does not check the signature: that needs DER parsing, an X.509
chain and RSA, none of which is in Python's standard library, and a hand-rolled
version would be the most silently-wrong code in a script whose whole value is
that you can read every line of it.

#### Checking an OpenTimestamps receipt

`reply` is a detached OpenTimestamps file (`.ots`) over the head's 32 bytes,
and `request` and `root` are empty: a calendar is asked with the head's own
bytes, which this record already states, and its answer is checked against a
Bitcoin block rather than a service root. The same two standard-library checks
apply, with the digest inside the `.ots` in place of the request's imprint: an
`.ots` file is a 31-byte magic string, a version varint, the file-hash
operation tag `0x08`, and then those 32 bytes.

To check the commitment itself, hand the `.ots` to the format's own tools,
which this format did not write:

```sh
ots verify -d <head> <reply>
```

**`-d` is not optional.** Without it the OpenTimestamps client works out what
was stamped by stripping `.ots` off the filename and opening the file it finds,
and what is stamped here is a chain head, not a file, so there is nothing of
that name. The digest form takes the head directly, which means the command
names the same string the seal line published.

For the same reason the drag-and-drop checker at <https://opentimestamps.org>
cannot finish the job for one of these: it checks a receipt against *the file
it stamps*, and there is no file. That site is where the tools live.

`verify-writing-history.py` reports both record types and then prints those
commands, and it deliberately walks neither format. An OpenTimestamps operation
path includes RIPEMD-160, which `hashlib` frequently cannot produce since
OpenSSL 3 moved it to the legacy provider, and reading the Bitcoin attestation
at the end of one needs a block header over the network. Stdlib-only and
offline both die there.

#### A commitment that firmed up

A calendar answers immediately with a **pending** commitment and folds it into a
Bitcoin transaction within the hour or so. That confirmation lands *after* the
`notary` record it belongs to, and this log only ever grows, so it cannot be a
field edited into that record: it is its own `notary_confirmed` record, which
makes the pending→confirmed transition itself dated and visible.

- `service` and `head` are the same values the `notary` record carries, and are
  what tie the two together.
- `reply` is the **upgraded** `.ots`, written beside the pending one rather than
  over it: the `notary` record still names the pending file, and a record must
  not describe bytes it never saw. Its name is the pending one's stem plus
  `-confirmed`.
- `block_height` is the Bitcoin block the commitment was folded into.
- `merkle_root` is that block's merkle root **in the byte order a block explorer
  displays**, which is the reverse of the order the `.ots` commits to. Bitcoin
  hashes internally in little-endian and every explorer shows the other;
  printing the internal order beside a link showing the reverse would invite a
  reader to compare two strings that can never match.
- `day` is the local date the confirmation was **filed**: the day it was asked
  for and answered, not the day the block was mined. A seal on the 14th whose
  commitment reached a block on the 17th carries all three dates separately.

**The height and the root are stated as text, and the text is the claim.** A
block explorer is a convenience beside them and nothing more: explorers die,
block heights do not, and a record read in 2040 cannot depend on any particular
website existing. Same rule as `head-sha256` in a seal line.

**A commitment that never confirms stays pending forever, and reads that way.**
There is no expiry and no tombstone: the `notary` record says a calendar was
asked on a given day, and the absence of a `notary_confirmed` beside it says the
answer never came. A reader meeting one beside a later commitment that *did*
confirm can see for themselves that the later one covers the earlier writing,
because the chain is cumulative.

## Reserved types

Declared here, and deliberately **not written by version 1**. They are reserved
so that adding them later is an addition rather than a format break, and so a
verifier written today already knows what they mean when it meets one.

| `type` | Payload | Meaning |
|---|---|---|
| `snapshot_forgotten` | `{blob, day}` | A snapshot's *content* was deleted; its entry stays in the chain |
| `steps` | *(undefined; a later version fixes it)* | A run of editor steps, for character-level playback |

`snapshot_forgotten` is the tombstone left behind when an author forgets a
snapshot. Reserving it is what lets a verifier tell a blob the author removed on
purpose (a stated, dated gap) from one that simply went missing, which is a
different fact about the record entirely.

`steps` is held for a later version for two reasons: replaying an editor step
stream needs a JavaScript runtime, ProseMirror and Garret's exact schema, which
is not independent verification, and it is a different privacy category
needing its own consent moment.

## The record bundle

Garret can write a **record bundle** (File ▸ Writing History ▸ Export Record
Bundle…): a folder holding the record and this format's reference verifier.

```
README.txt                  what the folder holds and how to check it
verify-writing-history.py   the reference verifier, as published
log/<device-id>.jsonl       the segments, copied byte for byte
blobs/<sha256>              the snapshots, copied byte for byte
receipts/<name>             the dated receipts, copied byte for byte, if any
```

The log, the blobs and the receipts are **copies, never re-serializations**. A
recipient runs the verifier against the folder they were given and gets the
same answer the author would get against the store itself; a segment rewritten
on the way out would change the bytes the chain hashes and report a break that
is not there.

Bundles written before Garret moved playback into the app also hold an
`index.html` film. It is a derived summary drawn from the record, not part of
this format, and the verifier ignores it.

A bundle is a copy of the **whole** store. It travels with every dated snapshot
the record holds, including text its author later deleted.

## Test vectors

`test-vectors.json`, published beside this document, holds the exact bytes that
Garret's own writers and the reference verifier are held to:

- `device_id` and `records`: a seven-record segment. Each record gives the
  `ts`, `type` and `payload` that went in and the `line` that came out, exactly
  as written, without its newline. Rebuilding each line from the ones before it
  must reproduce every `hash`.
- `canonical`: cases of a JSON value and its canonical string, including nested
  objects, arrays and non-ASCII text.
- `heads`: cases of a map of segment heads, its manifest string and its head
  hash, including the empty store.

If your checker reproduces every line, canonical string and head hash in that
file, its canonical form matches Garret's byte for byte.

## What this does and does not establish

The chain detects **modification in place** and **excision from the middle**. It
does **not** detect wholesale regeneration (the machine's owner can recompute
every hash) or fabrication from scratch. It answers *"was this edited?"* and
cannot answer *"did this exist in March, or was it manufactured in June?"*

That is a property of the architecture, not a gap to be closed with a
signature. Only a commitment made to a third party at the time can answer the
real question.

Two record types take that path, and neither closes the gap on its own. A
`seal` is a line the author published somewhere outside their own control,
dated by whoever delivered it. A `notary` record is a public timekeeping
service's signature over the same value, dated by that service. Both speak to
**when**, and neither speaks to **who**: a timestamp over a hash is
byte-identical whoever submitted it, so anyone can have anyone's work dated.
What speaks to authorship is the trajectory the rest of this log records. The
history speaks to authorship; the receipt speaks to date. Neither alone.

So a verifier says **"the chain is internally consistent"**, never *"this
record is authentic"*. The first is a claim the format supports; the second is
one no local mechanism can, and one that would be a hostage to the first forged
record. Garret's own user-facing text is held to the same rule.

## Appendix: the impression word list

The list is part of the derivation. It is Garret's own rather than the PGP word
list, whose virtue is phonetic distinctness for fingerprints spoken aloud
(which is not this use), and which carries proper nouns, place names and ethnic
terms that cannot appear in an author's correspondence with their agent, with
no way to suppress a hit after the fact. Every entry satisfies:

- a concrete, common English noun; no proper nouns, place names, brands or
  people, since the words are set in capitals where anything that could be a
  name reads as one;
- nothing pejorative, ethnic, medical or violent, since a stranger reads these
  in a professional context;
- four to nine lower-case letters, `a`-`z` only;
- no two words sharing a four-letter prefix, and no two words anagrams of each
  other: the failure mode here is *visual* confusion, not aural.

Alphabetical, and this order is the derivation: index 0 is `acorn`, index 255
is `zephyr`.

```
  acorn alcove almond amber anchor anvil apiary apple
  arbour archive attic autumn badger ballad bamboo barley
  basket beacon bellows birch blanket bonfire bramble bridge
  bronze brook bundle burrow cabin candle canvas carpet
  cavern cedar cellar chalk chapter chimney cistern clockwork
  clover cobble compass copper coral cottage cricket crystal
  cupboard curtain cushion cypress daisy diary dovecote drawer
  drizzle easel ember envelope equinox estuary fable falcon
  fathom feather ferry fiddle filament finch flint foghorn
  forest fountain foxglove frost furnace gable galley garden
  glacier glimmer globe granite gravel grotto harbour harvest
  hayloft hazel heather heron hinge hollow honey horizon
  icicle indigo inkwell island ivory jasmine jetty journal
  juniper kettle keystone kindling kitchen knoll ladder lagoon
  lantern larch lattice lavender ledger lemon lichen lilac
  linen locket lodge mallet maple marble marigold marsh
  meadow meridian midnight minnow mirror moorland mosaic moss
  mustard needle nettle nocturne nutmeg oasis obelisk ocean
  ochre orchard otter paddock palette pantry papyrus parlour
  pasture peach pebble pendant petal pewter pigment pillar
  pinecone pollen poplar porch portrait pottery prairie primrose
  pulley quarry quill quiver rafter raven ravine reef
  ribbon ridge robin rosemary rowan rudder saddle saffron
  sapling satchel schooner scroll sepia shale shingle shore
  shutter silver slate sleigh smithy solstice sonnet spindle
  spiral spruce squall stanza steeple stirrup sundial swallow
  sycamore tapestry tavern tempest tendril thicket thimble thistle
  thread thunder timber tinder topaz torrent tortoise tower
  trellis trinket trowel trumpet tulip tundra turret twilight
  umbrella unicorn valley vellum velvet vessel viaduct village
  vineyard violet walnut wardrobe warren waterfall weather whistle
  willow window winter wisteria woodland workshop yarrow zephyr
```
