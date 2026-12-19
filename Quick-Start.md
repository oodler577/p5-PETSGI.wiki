# Quick Start

Start at the [live app directory](http://89.40.31.51/). There is a guide for each implemented machine/interface. For an offline Perl example, install PETSGI and run `perldoc PETSGI::Manual::QuickStart`. To install an unpacked distribution, use `cpanm .` or install dependencies and run `perl Makefile.PL` and `make test`. From Git use `cpanm --installdeps .` and `make test`. See the
[X16 loader README](https://github.com/oodler577/p5-PETSGI/blob/main/client/x16/serialcard/README.md)
for Prog8, 64tass, x16net, and the serial-network overlay.

From a writable folder containing PETSGI-X16.PRG, x16net.bin, and your R49 ROM:

    x16emu -rom rom.bin -serialcard -fsroot . -prg PETSGI-X16.PRG -run

From the URL prompt, Enter opens the hello-world demo in the standard build or the catalog in the catalog build. Choose A for the readings
or 1 for a fresh server timestamp. To try the catalog pilot, enter
`http://89.40.31.51/cgi-bin/catalog.cgi` with loader protocol 3.

To self-host, put the CGI in cgi-bin, put its readings beside hello-world.cgi,
and install the project Perl modules in the sibling lib directory. Apache must
allow CGI and deliver the exact binary Content-Length without compression.

For the X16 choose [X16 Serialcard](X16-Serialcard) and download the appropriate ZIP, or [all demo PRGs and drivers](http://89.40.31.51/downloads/PETSGI-X16-ALL.zip). For PET use the [PETdisk MAX guide](http://89.40.31.51/pet40/petdisk-max/) and its two complete CFG examples. The read-only and write-enabled Santa examples use unit 9. The conference and pilot demos use 10 and 11. The new read-only file service uses 8.

For the PET guestbook, extract the [complete Windows ZIP](http://89.40.31.51/downloads/PETSGI-PET-GUESTBOOK.zip)
into a writable directory and start PETSGI-GUESTBOOK.bat. It bundles VICE beta 2 and its runtime dependencies. At BASIC READY type
`LOAD"GUESTBOOK",8` then `RUN`. This config replaces the generic file server
on 8 and retains writable Santa, conference and pilot on 9–11.
