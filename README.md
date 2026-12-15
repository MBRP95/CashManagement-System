# Cash Management

A console program for the daily cash routine of a point of sale: open the float, close it against the expected amount, record a bank deposit, and keep a text ledger and a report.

This is an introductory C++ exercise around that procedure. It is **not** production software. Two defects in the published source are listed under Limitations.

The prompts are in Italian, as in the source.

Portfolio: https://mbrp95.github.io/

## Problem

Opening and closing a till is a reconciliation, not only a count. The operator needs the float from yesterday, today’s takings, envelopes and external amounts, and a clear difference when the counted cash does not match. The record has to survive until the next morning without a separate database.

## Solution

One C++ program, `GestioneCassa.cpp`, keeps the ledger in `cassa.txt`. The menu is four operations plus quit:

| Key | Operation | What it checks |
| --- | --- | --- |
| `a` | Apertura (opening) | Refuses to open if the previous day was not closed. Compares the counted float with yesterday’s closing float. Writes `cassaBackup.txt` first. |
| `c` | Chiusura (closing) | Refuses to close if the day was not opened. Expected float is opening float + takings − envelopes + external amounts. |
| `v` | Versamento (deposit) | Suggests an amount from takings and the residual not yet deposited. Appends `versamenti.txt`. |
| `s` | Stampa (status) | Prints the current float, envelopes, takings and residual. |
| `f` | Fine | Leaves the menu. |

`report.txt` is appended at each closing.

## Main features

- Opening and closing with a confirmation step before the numbers are accepted.
- A printed difference when the count does not match the expected float, in either direction.
- Persistence in `cassa.txt` (one value per line).
- A backup file written at opening.
- A deposit log and a closing report.

The status line mentions “fondo su Hyera”. That text is in the source. An integration with a product of that name was not verified beyond the label.

## How it works

`cassa.txt` is a fixed sequence of lines: last deposit date, previous working date, current date, opening float, closing float, yesterday’s closing float, external amounts, envelopes, takings, residual not deposited, recorded error, last operation text, open flag (`1` open, `0` closed) and deposit counter.

On closing, the expected float is:

```text
opening float + takings − envelopes + external amounts
```

If the operator confirms a different count, the program stores the counted value. See the limitation below: the error total is not updated correctly in that branch.

```text
Operator
  └─ GestioneCassa (console)
        ├─ cassa.txt          current ledger
        ├─ cassaBackup.txt    copy taken at opening
        ├─ report.txt         one block per closing
        └─ versamenti.txt     one block per deposit
```

There is no network, no database and no user account.

## Technologies

C++17 is sufficient to compile the file. The source uses `iostream`, `fstream`, `sstream` and `iomanip`. It is a single translation unit.

## Screenshot

![Console TEST DATA from a local run of GestioneCassa.cpp](docs/console-test-data.webp)

The figures in the image are synthetic. They are not operational cash records.

## Sample input and output

**TEST DATA.** The transcript below is from a local run of the published `GestioneCassa.cpp`, compiled with `g++ -std=c++17`, using synthetic amounts. These figures are not operational cash records. The program does not echo keystrokes, so the typed input and the captured output are shown separately.

Starter `cassa.txt` (synthetic, day already closed, float 200):

```text
1
1
26
13
12
26
13
12
26
200
200
200
0
0
0
0
0
Initialized synthetic ledger
0
1
```

Typed input: open 14/12/2026 with a counted float of 200, confirm, then close with counted float 1050, takings 850, envelopes 0, external amounts 0, confirm, then print and quit.

```text
a
14
12
26
200
1
c
1050
850
0
0
1
s
f
```

Program output included `Apertura ok`, `Chiusura ok` and `Report ok.` The report file was:

```text
14/12/26 - Fondo apertura: 200.00€, Fondo chiusura: 1050.00€, Esterni: 0.00€, Incasso: 850.00€, Buste: 0.00€.
Totale fondo: 1050.00€, Totale buste: 0.00€, Totale incasso: 850.00€, Totale esterni: 0.00€.
Incasso errato: 0.00€.
```

A second local run closed a day where the expected float was 1050 and the counted float was 1000. The console printed that there were 50.00 euro less than expected. After the operator confirmed the count, `report.txt` still contained `Incasso errato: 0.00€.`

## Build

Requires a C++ compiler. No other libraries.

```bash
g++ -std=c++17 -o gestione-cassa GestioneCassa.cpp
./gestione-cassa
```

Run it in a directory that already contains a complete `cassa.txt`, or paste the starter file above. There is no installer. The program expects numeric lines only in `cassa.txt`; do not add comments to that file.

## Limitations

Verified by reading the source and by the local runs:

- Starting with no `cassa.txt` did not return. `newFile()` loops on end-of-file in a way that does not treat a missing file as a new ledger.
- The first-time setup path does not initialise every numeric field before writing the file. A later read then aborted with `std::out_of_range` / `std::invalid_argument`.
- When a mismatched closing count is accepted, the code adds the difference after `fondoC` has already been replaced by the counted value, so the stored error increases by zero. The console message is right; the saved error total is not.
- Non-numeric input is not validated and can abort the program.
- One ledger file, one till. No multi-store support.

These are limits of the published program. This documentation does not change the source.

## Role

The useful part of this project is the procedure: what opening must compare, what closing must explain, and which totals the report must keep. The program is a small console exercise around that procedure, written with assistance, not a claim of professional C++ practice.
