# X16 program catalog

Press Enter in the catalog loader to open
http://89.40.31.51/cgi-bin/catalog.cgi. Use B or the Left arrow to return from
a submenu. The root has no parent. The standard loader accepts the catalog URL
at its prompt.

| Menu path | Program |
| --- | --- |
| X16 Files → Systems | Matrix Digital Rain by Mark Reed |
| SD Card → Demos | PETSGI Hello |
| SD Card → Demos | PETSGI Countdown |

The server generates each menu as tokenized BASIC. Selecting a title serves
the original PRG bytes through the same CGI. After a standalone program
takes over, start the catalog loader again to browse.

## Adding programs

Edit the server's catalog.json, a JSON array of sections. Each section has
an id, a root-menu label, a screen title, and a programs array. Each program
has an id, title, file relative to PETSGI_CATALOG_ROOT, and launch type.
Record its source and include a sha256 for a pinned upstream binary. Use
basic for tokenized BASIC and basic-stub for supported machine-language
programs with a single BASIC SYS launch line. A missing file, invalid PRG
header, oversize file, or digest mismatch shows an unavailable page with
Back. IDs are stable CGI page names used in the page query parameter.
The catalog example supports up to nine sections and nine titles per section,
subject to each generated menu fitting within the loader's 4 KiB response
limit.

Install catalog.json alongside catalog.cgi, or set PETSGI_CATALOG_MANIFEST
to an absolute path. Store the PRGs under the catalog-programs directory
sibling to cgi-bin, or set PETSGI_CATALOG_ROOT. The CGI reads local files.
Build the two bundled BASIC demos with build-catalog-hello.pl and
build-catalog-countdown.pl, writing the raw output to DEMOS/HELLO.PRG and
DEMOS/COUNTDOWN.PRG respectively.

## Starter Kit inventory

Run this from the PETSGI repo against a local checkout of the SD Card
Starter Kit containing the pinned revision.

    perl examples/inventory-sd-demos.pl /path/to/sdcard 8a1714629180df40bd3267fb9ed7acb209756653

It prints the original filenames in BASIC-DEMOS with sizes, digests and
source URLs. The pinned directory contains 16 PRGs, nine within 4 KiB.
A size match is the first check. Use a standalone emulator run to confirm
the entry type and that the program can run on its own. Confirm permission
for each file before serving it publicly. The catalog manifest is the
publish list.

### Private emulator results

The R49 serial-card emulator browsed the pinned BASIC-DEMOS directory
through a loopback-only catalog CGI. The staged bytes matched the pinned
PRG in all three tests.

| Starter Kit file | Bytes | Result |
| --- | ---: | --- |
| JULIA2.PRG | 500 | Began drawing its image |
| STARFIELD.PRG | 815 | Displayed the starfield |
| COLORCYCLE.PRG | 3801 | Reported OUT OF MEMORY IN 5 through PETSGI and started normally when run directly |

The current BASIC page launch reserves memory for the resident loader.
COLORCYCLE.PRG is a concrete test case for a standalone BASIC launch that
releases that reservation. The Starter Kit programs were used privately
and are absent from the public publish list.

- [Catalog CGI source](https://github.com/oodler577/p5-PETSGI/blob/main/examples/catalog.cgi)
- [Example manifest](https://github.com/oodler577/p5-PETSGI/blob/main/examples/catalog.json)
- [Pinned Starter Kit directory](https://github.com/cx16forum/sdcard/tree/8a1714629180df40bd3267fb9ed7acb209756653/sdcard_root/BASIC-DEMOS)
- [Starter Kit license](https://github.com/cx16forum/sdcard/blob/main/LICENSE)
- [Matrix redistribution notice](http://89.40.31.51/catalog/matrix-license.txt)
