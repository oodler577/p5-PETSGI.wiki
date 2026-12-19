# Commander X16 / Meatloaf (native IEC emulator)

[Server connection guide and BASIC bootstraps](http://89.40.31.51/x16/meatloaf/).

The R49 native Meatloaf compatibility device implements standard IEC
LOAD/SAVE and an HTTP(S) client based on firmware 1.4.985e6f45. It is
not an ESP32 firmware emulator. Physical hardware interoperability is
still experimental.

    x16emu -rom rom.bin -meatloaf

Device 10 is the default. Keep SD/HostFS at 8, a ROM-backed 1541 at 9
and Meatloaf at 10. See [IEC options](https://github.com/oodler577/x16-emulator/blob/serial-network-iec-meatloaf/IEC.md)
for alternate unit IDs, local roots, initial URLs and read-only mode.

## Applications

    LOAD"HTTP://89.40.31.51/CGI-BIN/X16/MEATLOAF/CONFERENCE.CGI/HELLO.PRG",10
    RUN

    LOAD"HTTP://89.40.31.51/CGI-BIN/X16/MEATLOAF/SANTA.CGI",10
    RUN

    LOAD"HTTP://89.40.31.51/CGI-BIN/X16/MEATLOAF/GUESTBOOK.CGI",10
    RUN

Santa's Good List and the Christmas Guestbook use the same SQLite
databases as their serialcard and PET counterparts. On an alternate
unit, append ?UNIT=8 (or the chosen unit) to the form-app URL
and use that device in LOAD. App navigation carries the unit.

## Developer guide

[Developing Meatloaf CGI applications](Meatloaf-CGI-Development) covers
the pinned firmware's virtual-file and full HTTP interfaces, CGI::Tiny,
read-only and writable application patterns, a private stateless echo,
request encoding, bounded binary PRG validation and the shared form
model. The complete installable manual is
PETSGI::Manual::Meatloaf. Use test database copies for writes during
development and only trusted application URLs.
