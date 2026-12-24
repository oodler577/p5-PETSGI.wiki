# Christmas Guestbook

A working X16 serialcard application with festive native text-cell screens,
cursor highlighting, page navigation and a two-line greeting form. The
CGI is the application boundary and all subsequent screens are tokenized BASIC.

[Download PETSGI-GUESTBOOK.zip](http://89.40.31.51/downloads/PETSGI-GUESTBOOK.zip).
Use R49 serial/network overlay, -serialcard, 65C02 at 8 MHz and 2 MiB.
Return enters; A signs; Up/Down and Return read; N/P page; R refresh; Q quit.
The CGI is http://89.40.31.51/cgi-bin/x16/serialcard/guestbook.cgi.

Use a nickname plus up to two lines (24 characters each); letters,
digits, spaces, period, apostrophe and dash. First line required.
Y confirms. Newest first, eight entries per page, 250-entry cap.
This is a public demo; no private information, authentication, TLS,
automated moderation, anti-spam or public delete. The initial clearly
labeled demo greetings and one PCC DEMO test entry are fictional.
Operators may inspect the private SQLite DB or disable the CGI.

The short MIT-licensed CGI connects App::Guestbook to
Target::X16::Guestbook. The app reuses Form DSL and X16FormCGI with
idempotent nonce, parameterized SQL and transactions. All 17
distributed CGI examples now carry complete MIT notices, while the
framework retains its Perl_5 license.

[Deployment and build](https://github.com/oodler577/p5-PETSGI/blob/main/docs/GUESTBOOK.md).
The SQLite database is writable only by the CGI account and outside
the web document root. Deploy with base dependencies plus DBI and
DBD::SQLite. No new general keyword or Apache configuration was required.

## Screenshots from actual R49

- [Welcome](http://89.40.31.51/downloads/guestbook/welcome.png)
- [Guestbook list](http://89.40.31.51/downloads/guestbook/signed-list.png)
- [Form](http://89.40.31.51/downloads/guestbook/form.png)
- [Saved postcard](http://89.40.31.51/downloads/guestbook/saved.png)

Main 5ed5f25. Actual emulator verified Return, highlight, view, signing,
confirmation, durable SQLite save, list refresh and Q. Unit tests cover
pagination, max lengths, invalid characters, idempotent retry and cap.
All 795 tests passed; Windows acceptance and physical hardware are pending.

[View Guest Book](http://89.40.31.51/cgi-bin/web/guestbook.cgi) in a browser. [Sign Guest Book on X16](http://89.40.31.51/cgi-bin/x16/serialcard/guestbook.cgi) or [Sign Guest Book on PET](http://89.40.31.51/cgi-bin/pet40/petdisk-max/guestbook.cgi) opens native connection instructions with downloads, PRG and CGI URL. The browser page remains read-only. Both native clients submit to the same SQLite database. See [PET Guestbook](PET-Guestbook).


## Automatic client profile (PETSGI 0.004)

See [Native IEC Forms](Native-IEC-Forms), [the application directory](https://petsgi.org/applications/), and [current capabilities](Capabilities-and-Tested-Platforms). The reference server now responds to inclusive single byte ranges. Stock VICE tests use local fixtures; physical S3 interoperability remains pending. No Meatloaf firmware changes.

Each new entry is stamped with the server-selected platform/interface (X16 serialcard or Meatloaf; PETdisk MAX; C64/GO64 or native C128 Meatloaf). Historical entries remain Unknown and nonce retries retain the original origin. Browser views are read-only.
