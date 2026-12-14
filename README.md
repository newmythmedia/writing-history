# Checking a Garret Writing History

A writer has sent you an **Authorship Record** from [Garret](https://writegarret.com), or a folder called a **record bundle**, to show how their manuscript was written. This page explains what you're looking at and how to check it yourself. You don't need Garret, an account, or any technical background.

## What a Writing History is

Garret is a writing app. When a writer turns on Writing History, Garret keeps a diary of the manuscript as it grows: what was added each day, what was pasted in from elsewhere, and where AI was used. It also keeps a dated copy of each document along the way.

Each entry in that diary is linked to the one before it, like a chain. If anyone changes or removes an entry later, that link no longer fits, and the break shows up wherever the chain is checked.

- **The Authorship Record** is a PDF summary of that history, meant to be read like any other document.
- **The record bundle** is the history itself: a folder holding every entry, every dated copy, and a small checking program.

## What checking tells you, and what it doesn't

Checking answers one question: **has this history been edited since it was written?**

If the chain is unbroken, nothing in the history was changed or removed after the fact. If something was, the check shows you exactly where.

Checking can't tell you everything:

- **It can't tell you when the history was made.** The history lives on the writer's own computer. Someone determined enough could make a whole history in one go. Some records include **dated receipts** from an outside timekeeping service, or **seals** the writer published as they went. Those show the history existed by a certain date, and the PDF's appendices explain how to check them.
- **It can't tell you who did the typing.** No record can. What it gives you is the shape of the work: drafts that grew day by day over months read very differently from a finished book that appeared in an afternoon.

Garret never puts a score or a "human written" badge on a record. You're looking at dated facts, and the judgement is yours.

## How to check a record bundle

You'll need the record bundle folder, which you get from the writer. Then follow the steps for your computer. It takes about five minutes the first time.

Checking doesn't send anything anywhere, and it doesn't change the folder. It only reads it.

### On a Mac

1. **Get Python, if you don't already have it.** Open **Terminal**: press Command and Space, type *Terminal*, and press Return. Type `python3 --version` and press Return.
   - If you see something like `Python 3.12.1`, you're ready.
   - If your Mac offers to install "command line developer tools", click **Install** and wait for it to finish. You can also install Python from [python.org/downloads](https://www.python.org/downloads/).
2. **Go to the bundle folder.** In Terminal, type `cd` followed by a space. Don't press Return yet. Drag the bundle folder from Finder onto the Terminal window, then press Return.
3. **Run the check.** Type the following and press Return:

   ```
   python3 verify-writing-history.py .
   ```

   (The full stop at the end means "this folder".)

### On Windows

1. **Install Python, if you don't already have it.** Download it from [python.org/downloads](https://www.python.org/downloads/) and run the installer with its usual settings.
2. **Open the bundle folder in File Explorer.** Click the address bar at the top of the window, type `cmd`, and press Enter. A black Command Prompt window opens, already pointed at the folder.
3. **Run the check.** Type the following and press Enter:

   ```
   py verify-writing-history.py .
   ```

## Reading the result

The program lists what it found, section by section, and ends with a plain summary.

- **"intact from … to …"** shows each stretch of the history that holds together, with its dates. A writer who works on more than one computer has one stretch per computer.
- **"BREAK at record …"** marks a spot where the chain doesn't fit, with the date. A break doesn't always mean tampering. Damaged copies, interrupted syncing and restoring from a backup can cause one too. It's worth asking the writer about.
- **"Recording was switched off"** lists the dates when the writer paused Writing History. These are gaps the writer chose, and they're shown openly.
- **"MISSING"** means a dated copy the history mentions isn't in the folder.
- **"Head"** is a long code that sums up the whole history. **Compare it with the Head printed in the Authorship Record's appendix.** If they match, the PDF and the folder describe the same history.

The last lines read either **"The chain is internally consistent"** or **"The chain is NOT internally consistent"**, followed by what that does and doesn't mean.

## If you get stuck

- **"command not found" or "'python3' is not recognized"**: Python isn't installed yet, or on Windows you typed `python3` instead of `py`. Go back to step 1.
- **"can't open file 'verify-writing-history.py'"**: the window isn't pointed at the bundle folder. Go back to step 2.
- **"No writing history store found"**: the folder isn't a record bundle. Ask the writer to make one in Garret with **File ▸ Writing History ▸ Export Record Bundle…**.

## For technical readers

You don't have to rely on Garret's program. The [format document](writing-history-format.md) describes the history in full: plain text, one line per entry, SHA-256 and gzip. You can write your own checker in an afternoon. [`verify-writing-history.py`](verify-writing-history.py) is the reference checker. It uses only Python's standard library and makes no network connections, so you can read every line of it first.

[`test-vectors.json`](test-vectors.json) holds exact inputs and outputs to test your own checker against: a short sample history with every line as Garret wrote it, canonical-form cases, and head hashes. If your checker reproduces all of them, it hashes records exactly as Garret does. The format document's "Test vectors" section explains the file.

This repository is a read-only copy. The files are maintained with Garret and updated here automatically, so it doesn't take issues or pull requests.

## Licence

- The format document, `writing-history-format.md`, and its test vectors, `test-vectors.json`, are licensed under [Creative Commons Attribution 4.0](LICENSE-CC-BY-4.0.txt).
- The checking program, `verify-writing-history.py`, is licensed under the [MIT License](LICENSE).
