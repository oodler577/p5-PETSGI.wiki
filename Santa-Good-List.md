# Santa's Good List (X16)

A festive persistent SQLite application for the 2026 conference.
[Client kit](http://89.40.31.51/downloads/PETSGI-SANTA.zip) |
[PRG](http://89.40.31.51/downloads/PETSGI-SANTA.PRG) |
[Actual emulator screenshots](http://89.40.31.51/downloads/PETSGI-SANTA-SCREENSHOTS.zip)

![Good List](http://89.40.31.51/downloads/santa/good-list.png)

Launch PETSGI-SANTA.PRG with matching x16net.bin, R49 serial/network
overlay, -serialcard, 65C02 at 8 MHz, 2 MiB banked RAM, writable device 8.
Press Return at the URL prompt. Default endpoint:
http://89.40.31.51/cgi-bin/x16/serialcard/santa.cgi

- Up/Down and Return select a child. A adds, E edits on the letter.
- Enter advances fields; DEL erases; HOME clears; ESC asks before discard.
- Y confirms save; on a child's letter C opens the next check. Each check
  is separately confirmed with Y and stored. A saved edit resets checks.
- Left/B returns to the highlighted child. N/P paginate the ledger,
  W opens the Workshop report, R refreshes, Q exits the ledger.
- Two optional toys maximum. No delete.
- Demo records are fictional, including Will. Do not enter private details
  or real children's information. Public plain HTTP, no authentication.

## Reusable interfaces

See [source and deployment guide](https://github.com/oodler577/p5-PETSGI/blob/main/docs/SANTA.md)
and the [Keywords POD](https://github.com/oodler577/p5-PETSGI/blob/main/lib/PETSGI/Manual/Keywords.pod).
PETSGI::Form exports form, field, submit, cancel. PETSGI::Widget exports
progress. App::Santa uses DBI/DBD::SQLite, parameterized SQL, revisions
and transactionally stored request receipts. Adapter::X16FormCGI is
opt-in and uses CGI::Tiny and Dispatch::Fu. The X16 form loader uses
the existing v4 interface plus X-PETSGI-Forms: 1 and a 254-byte
NUL-terminated POST body at $1EE0. GET/HEAD do not change records.
All successful application responses are executable tokenized BASIC.
The PET writable beta now maps its form submission to the original firmware sequential PUT protocol.

## Verified December 16

320 tests in 17 files passed. R49 serialcard emulator ran the ledger,
highlighted selections, all pages, add dialog, live POST create, two
independent checks, edit (with both checks reset), a fresh emulator run
retrieving the same revised record, both repeated checks, restored
selection, cancel confirmation and live Workshop statistics. The DB
integrity check passed; Tiny Tim remained in the demo with TRAIN and
BOOK, checked twice. Original downloads were left intact; a rebuilt
Christmas loader successfully loaded the Christmas hub. The existing
CGI endpoints were smoke tested.

## Handoff

Main source commit 723ff77. On DC VM: private DB
/var/www/petsgi/santa/good-list.sqlite; root-owned deployed Perl and CGI
under /var/www/petsgi/lib and /var/www/petsgi/cgi-bin/x16/serialcard.
Evidence /root/projects/petsgi-evidence/2026-12-16-santa includes PNGs,
emulator screen logs, test scripts, test output and SHA256SUMS.
No presentation changes were made. Physical PET work remains pending.

## PET 4032

A [read-only PET edition](PET-Applications) uses the same SQLite model, native 40-column reverse video, cursor navigation, paging and both toys/check state. A separate [writable PET edition](PET-Applications#writable-santa-beta-separate-from-the-read-only-edition) is deployed, using the same SQLite database. It requires the write-enabled VICE beta. The read-only edition remains unchanged.

[View Santa’s List](http://89.40.31.51/cgi-bin/web/santa.cgi) in a normal browser. This is a paginated, read-only view of the same fictional ledger. Use the [X16 connection guide](http://89.40.31.51/cgi-bin/x16/serialcard/santa.cgi) or [write-enabled PET guide](http://89.40.31.51/cgi-bin/pet40/petdisk-max/santa-write.cgi) to add or edit records. Neither browser endpoint nor demo database is intended for sensitive personal information.


## C64 and C128 (PETSGI 0.004)

See [Native IEC Forms](Native-IEC-Forms), [the application directory](https://petsgi.org/applications/), and [current capabilities](Capabilities-and-Tested-Platforms). The reference server now responds to inclusive single byte ranges. Stock VICE tests use local fixtures; physical S3 interoperability remains pending. No Meatloaf firmware changes.
