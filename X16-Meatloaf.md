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

    LOAD"ML:X16HELLO",10
    RUN

    LOAD"ML:X16PETSGI",10
    RUN

    LOAD"ML:X16SANTA",10
    RUN

    LOAD"ML:X16GUESTBOOK",10
    RUN

X16PETSGI loads the executable conference menu. Its previous root
was a directory listing, causing SYNTAX ERROR IN 0 when RUN. For the
old read-only directory mount, use the explicit URL
`http://89.40.31.51/cgi-bin/x16/meatloaf/conference.cgi/DISK/`.
Named program URLs are retained. The launcher "Conference disk" preset
must use that explicit path for LIST rather than RUN. Use the
[IEC test bench](Meatloaf-IEC-Lab) and [connection guide](http://89.40.31.51/x16/meatloaf/)
for status, bounded sequential read/write probe and direct URL examples.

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

[Meatloaf device overview](Meatloaf) — device context, protocol mapping, evidence and maintainer links.
