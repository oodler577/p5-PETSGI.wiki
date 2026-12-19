# Christmas Guestbook on PET 4032

The PET client shares the same public SQLite guestbook as the X16.

- [Native PET connection guide](http://89.40.31.51/cgi-bin/pet40/petdisk-max/guestbook.cgi)
- [PET setup ZIP](http://89.40.31.51/downloads/PETSGI-PET-GUESTBOOK.zip)
- [View Guest Book in a browser](http://89.40.31.51/cgi-bin/web/guestbook.cgi)
- [X16 version](http://89.40.31.51/cgi-bin/x16/serialcard/guestbook.cgi)
- [All PET applications](http://89.40.31.51/pet40/petdisk-max/)

The complete PET Guestbook ZIP includes the firmware-enabled modified [VICE beta 2](https://github.com/oodler577/vice-petdisk-max/releases/tag/petdisk-max-0.1.0-beta.2) Windows x64 runtime, all upstream DLLs, ROMs, assets and licenses. Extract the entire ZIP into a writable directory and run PETSGI-GUESTBOOK.bat. No separate VICE installation is required.
Its CFG maps Guestbook to unit 8 (in place of the generic read-only file
service), retains writable Santa on 9, conference on 10 and pilot on 11.
Writes are explicitly enabled on 8 and 9.

    LOAD"GUESTBOOK",8
    RUN

Up/down and Return read a greeting; A signs, N/P turn pages, R reloads and Q
quits. Enter a public nickname and one or two greeting lines (24 characters
each). Return finishes a field, DEL erases and left-arrow cancels. Press Y
to sign. The PET displays the saved greeting receipt.

The server uses the same validation, capacity and duplicate nonce guard as
the X16. It receives a bounded sequential PETGUEST.SEQ PUT CREATE, normalizes
PETSCII uppercase, commits the shared entry and serves a receipt PRG. GET
and append cannot create a greeting. Verified in actual Linux VICE with a
disposable SQLite database, firmware HTTP requests, one successful PUT and the
saved receipt screen. The source includes an optional emulator test and
the PET client bootstrap generator. Physical writes and the Windows BAT
have not been tested on hardware/Windows respectively.
