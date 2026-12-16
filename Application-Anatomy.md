# Anatomy of a PETSGI application

The X16 serialcard demos are each a client package and a CGI application,
not a universal browser or one general client UI.

1. Extract the client ZIP containing the app's PRG and matching x16net.bin
   into a fresh writable run directory. Run it on the R49 serial/network
   overlay (65C02 at 8 MHz, 2 MiB, -serialcard).
2. The local welcome screen introduces the app, shows its HTTP destination
   and offers Return (Enter), U (edit URL), Q/Escape (quit before any
   connection). Blank Return or Escape during editing keeps the previous URL.
3. The corresponding CGI processes the request via the existing CGI::Tiny
   and Dispatch::Fu integration, and returns native tokenized BASIC (or
   compatible program bytes); the loader loads and executes the page.
   The CGI owns the application's UX, data and subsequent navigation.
   Assets are delivered via the existing access-specific mechanisms.

Santa's Good List is a useful example: PETSGI-SANTA.zip contains
PETSGI-SANTA.PRG and x16net.bin. santa.cgi reads and updates private
SQLite records; the response contains executable native forms/pages.
There is no AI service required at runtime.

## Current packages and endpoints

| Client ZIP | CGI filename under /cgi-bin/x16/serialcard/ |
|---|---|
| [PETSGI-X16.zip](http://89.40.31.51/downloads/PETSGI-X16.zip) | hello-world.cgi |
| [PETSGI-CATALOG.zip](http://89.40.31.51/downloads/PETSGI-CATALOG.zip) | catalog.cgi |
| [PETSGI-X16FILES.zip](http://89.40.31.51/downloads/PETSGI-X16FILES.zip) | x16files.cgi |
| [PETSGI-WIKIPEDIA.zip](http://89.40.31.51/downloads/PETSGI-WIKIPEDIA.zip) | wikipedia.cgi |
| [PERLDOC.zip](http://89.40.31.51/downloads/PERLDOC.zip) | pod.cgi |
| [PETSGI-READINGS.zip](http://89.40.31.51/downloads/PETSGI-READINGS.zip) | readings.cgi |
| [PETSGI-FILES.zip](http://89.40.31.51/downloads/PETSGI-FILES.zip) | conference.cgi |
| [PETSGI-CHRISTMAS.zip](http://89.40.31.51/downloads/PETSGI-CHRISTMAS.zip) | christmas.cgi |
| [PETSGI-SANTA.zip](http://89.40.31.51/downloads/PETSGI-SANTA.zip) | santa.cgi |
| [PETSGI-GUESTBOOK.zip](http://89.40.31.51/downloads/PETSGI-GUESTBOOK.zip) | guestbook.cgi |
| [PETSGI-TALK.zip](http://89.40.31.51/downloads/PETSGI-TALK.zip) | talk.cgi |

## Extending the client

Common code lives in client/x16/serialcard/loader.p8; the Perl build-time
profile table configure-loader.pl sets title, two descriptive lines,
decorative motif, palette, app-specific CGI filename and optional form
or initialization switches. Profile strings fit 38 ASCII characters.
Add an explicit Makefile target. Prog8 and 64tass build the corresponding
PRG, and make launchers builds the eleven current profiles. Use existing
transport and renderer APIs; refer to the repository README and AGENTS.md.
Local splash updates require a new client ZIP; CGI page updates do not.
The shared code does not mean all targets share an executable or driver.
PETdisk MAX and Meatloaf use distinct disk/access mechanisms.

## Actual emulator screenshots and evidence

- [Santa welcome](http://89.40.31.51/downloads/welcome/santa.png)
- [Christmas welcome](http://89.40.31.51/downloads/welcome/christmas.png)
- [Talk welcome](http://89.40.31.51/downloads/welcome/talk.png)
- [Application anatomy slide](http://89.40.31.51/downloads/welcome/anatomy.png)

Dec 16, 2026: source 57ee52b. All ten rebuilt profiles reached the matching
applications in R49 serialcard with 2 MiB of banked RAM, including Santa
form entry/cancel and TOC selection of slide 14. Separate launcher checks
verified Q returns to BASIC without staging a response, alternate URL
editing and successful execution. ZIP integrity and served bytes checked
from the DC VM; 667 assertions passed. Physical hardware and Brett's
Windows launcher acceptance remain separate. Historical fallback bundles
were preserved.

The eleventh launcher is the Christmas Guestbook; see [[Christmas Guestbook]]. MIT notices now accompany all 17 distributed CGI scripts, while the framework remains Perl_5 licensed.
