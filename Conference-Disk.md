# Conference Disk (PCC Winter 2026)

The same Perl application registers HELLO, ABOUT, NOW, PCCDEMO and STATUS.
PETdisk MAX uses DIRECTORY, STAT and ranged READ operations. The X16
serialcard loader maps page requests to DIRECTORY and READ. The target
selects the BASIC load address. Static programs reside in separate trusted
target-specific roots. ABOUT uses a text_file template.

## Try it
- [PET 4032 kit](http://89.40.31.51/downloads/PETSGI-PET4032-PCC.zip)
- [X16 client kit](http://89.40.31.51/downloads/PETSGI-FILES.zip)

PET configuration: device 10, host/path
89.40.31.51/cgi-bin/pet40/petdisk-max/conference.cgi
(use your own Wi-Fi settings). Try LOAD"$",10 followed by LIST;
LOAD"HELLO",10 and RUN. Try full .PRG filename if necessary.

X16: extract the ZIP to a writable folder, launch with -serialcard and
run PETSGI-FILES.PRG. Press Return for default URL. Use arrows and Return,
R for refresh, Q for quit. Relaunch the loader after standalone programs.

## Evidence
HTTP length and 512-byte ranged reads reconstructed every PET program,
with matching byte counts and exact historical PRG bytes; NOW regenerated
after a later STAT. Physical PET hardware remains unverified.
X16 loader built and its server menu returned a 1449-byte PRG. End-to-end
emulator checking is in progress. Third-party programs are curated,
not a comprehensive catalog; CASCADE and HISTORY are from the 1983
Commodore Canada public-domain archive at
https://www.zimmers.net/anonftp/pub/cbm/pet/edu/Canada/misc/index.html.

## Source map
PETSGI::App::Conference, PETSGI::App::Demo, PETSGI::Application,
PETSGI::Context, PETSGI::Target::PET40, PETSGI::Target::X16,
PETSGI::Binding::PETdiskMax, PETSGI::Adapter::X16Files.
