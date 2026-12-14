# Writing History

The published format of [Garret](https://writegarret.com)'s Writing History,
and a reference script that checks one without Garret.

A Writing History is an opt-in, append-only record of how a manuscript grew:
dated copies of each document, chained together so that an entry edited or
removed after the fact no longer fits. It is meant to be checked by the people
a writer shows it to: a publisher, an agent, a journalist. A record only the
app that wrote it can read proves nothing to them, so the format is ordinary
on purpose (JSONL, SHA-256 and gzip) and is documented here in full.

| File | What it is |
|---|---|
| [`writing-history-format.md`](writing-history-format.md) | The store format, version 1 |
| [`verify-writing-history.py`](verify-writing-history.py) | The reference verifier: Python 3, standard library only |

## Checking a record

You need Python 3. Garret, an account and a network connection are not needed.

```sh
python3 verify-writing-history.py /path/to/project-or-bundle
```

Run it against a Garret project folder, or against a record bundle a writer
sent you (File ▸ Writing History ▸ Export Record Bundle… in Garret). Every
bundle already includes a copy of the script.

The script reports whether each chain is internally consistent. It does not
claim the record is authentic: no local check can. The format document
explains what the chain does and does not establish.

## About this repository

This is a read-only mirror. The files are maintained alongside Garret and
copied here automatically whenever they change, so this repository does not
take issues or pull requests.

## Licence

- `writing-history-format.md` is licensed under
  [Creative Commons Attribution 4.0](LICENSE-CC-BY-4.0.txt).
- `verify-writing-history.py` is licensed under the [MIT License](LICENSE).
