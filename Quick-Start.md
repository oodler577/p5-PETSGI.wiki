# Quick Start

Install the Perl dependencies in the source tree's cpanfile, then run
`perl Makefile.PL` and `make test`. See the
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
