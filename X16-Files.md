# X16 Files

Download and unpack [PETSGI-X16FILES.zip](http://89.40.31.51/downloads/PETSGI-X16FILES.zip).
Unpack into a fresh writable directory when upgrading from loader 3.
The current ZIP contains loader 4. Keep `PETSGI-X16FILES.PRG` beside
`x16net.bin`. Run it with the R49 serial-card
emulator and press Enter at the URL prompt. The loader defaults to the
[X16 Files CGI](http://89.40.31.51/cgi-bin/x16/serialcard/x16files.cgi).

Choose **All direct PRGs** or **By category**. Up and Down move the highlight
and cross page boundaries at 15 titles per page. Enter opens the highlighted
choice. Left Arrow or B returns to the originating title or category and
restores the highlight. If a page load fails, press R to retry or Left Arrow
to go back. If the catalog snapshot changes, **Open current catalog** returns
to the current list.

## Feed and cache

[launcher.json](https://x16files.com/directory/data/launcher.json) supplies
the catalog metadata. An explicit packages array takes precedence even when
empty. A missing or null array falls back to package. The menu requires at
least one package with format prg and an absolute HTTP(S) download URL with
a host and no credentials. An extensionless URL qualifies. Categories and
the all-title view use the same filtered set. Titles sort by name, then appid.

On the DC VM, cron checks the HTTPS feed every 15 minutes with Last-Modified
revalidation. The refresh script locks the output directory, validates the
feed and publishes index.json by atomic replacement. A fingerprint of the
local review, audit and preparation policy also forces a rebuild when those
change, even if the upstream feed has not changed. If refresh fails, the
CGI continues using the previous index. Menus are emitted as tokenized BASIC.
The CGI only reads the cache and verified binaries, so it runs without write
access to either.

Run refresh from a cPanel cron job or manually using the same Perl environment
as the CGI. The HTTPS refresh needs HTTP::Tiny, a working Perl TLS stack and
the host's CA certificates. The index preparation uses JSON::PP and URI.
The output directory belongs outside the document root and must contain the
reviewed files referenced by the manifest.

    perl server/x16/apps/x16files/refresh-x16files.pl /path/to/cache /path/to/reviewed.json /path/to/audited.json

To prepare from a saved launcher feed or rebuild after changing the review or
audit records, run the following from the directory containing the reviewed
PRGs. The audit file is optional and keyed by exact download URL.

    perl server/x16/apps/x16files/prepare-x16files.pl launcher.json reviewed.json /path/to/cache audited.json

Point PETSGI_X16FILES_ROOT at the output directory. It defaults to x16files
alongside cgi-bin. PETSGI_X16FILES_TT enables the optional details template.

## Emulator verification — December 15, 2026

The R49 serialcard emulator used the exact published loader-4 ZIP and
default CGI. From All direct PRGs, Down selected Rail Gunner, Enter opened
its details, and Enter downloaded and launched it. The 35,006-byte
`PETSGI-TMP.PRG` matched the original release SHA-256
`16a4fd028cbe4bdb94b6048b86908f7bab7a0596ce2d6ac834690e5cb99d742f`.
The title screenshot was identical to the directly loaded release in the
isolated test; Space started gameplay. See the published
[title screen](http://89.40.31.51/catalog/evidence/railgunner-loader4-title.png)
and [gameplay](http://89.40.31.51/catalog/evidence/railgunner-loader4-playing.png).
Seven newly reviewed PRGs were transferred through the test CGI and reached
their native screens. This establishes R49 emulator startup, not exhaustive
application functionality or real serial-card hardware interoperability.

Earlier loader-3 tests verified paging, back navigation and Matrix's
changing frames. The loader-3 request for a reviewed large PRG now returns
a small upgrade page. Loader 4 receives the original bytes plus the
`X-PETSGI-Launch: basic-stub` header. An isolated fault-injection test
closed the connection after 8192 of 35006 promised bytes. The loader
reported LOAD FAILED, discarded the partial file and kept the prior
staged page without running it.

## Launch status

The deployed snapshot has 16 direct-PRG titles, ten reviewed for launch.
The following list includes the previous three reviewed programs and seven
newly verified larger ones. Menus calculate counts from the current feed.

| Program | PRG bytes | Upstream and license/source |
| --- | ---: | --- |
| BASLOAD | 3,934 | [Release](https://github.com/stefan-b-jakobsson/basload/releases/tag/0.2.6) · [BSD 2-Clause](http://89.40.31.51/catalog/basload-license.txt) |
| Conway's Game of Life Screensaver | 810 | [Release](https://github.com/Hechelion/cx16_conwayslifegame/releases/tag/v1.0.1-R43) · [MIT](http://89.40.31.51/catalog/conway-license.txt) |
| Matrix-style Digital Rain Screensaver | 1,560 | [Upstream](https://github.com/markjreed/commander-x16/tree/6a56fa53cb704cba0a1cede975fed8d6c344cef1/matrix) · [BSD 2-Clause](http://89.40.31.51/catalog/matrix-license.txt) |
| Rail Gunner v1.1.0 | 35,006 | [Release](https://github.com/p8ug/rail-gunner/releases/tag/v1.1.0) · [MIT](http://89.40.31.51/catalog/rail-gunner.txt) |
| 6502 Fart B*mbs! | 7,848 | [Upstream](https://github.com/CommodoreSam/6502_Fart_Bombs) · [MIT](http://89.40.31.51/catalog/6502_Fart_Bombs.txt) |
| Melodius | 23,331 | [Release](https://github.com/mooinglemur/melodius/releases/tag/v20250410) · [MIT](http://89.40.31.51/catalog/melodius.txt); music files required to play music |
| Petaxian | 19,430 | [Release](https://github.com/cyborgar/Petaxian/releases/tag/0.5.1) · [GPLv3](http://89.40.31.51/catalog/petaxian-license.txt) · [Corresponding tagged source](http://89.40.31.51/catalog/petaxian-0.5.1-source.tar.gz) |
| X16Cell | 24,166 | [Release](https://github.com/TediusTimmy/X16Cell/releases/tag/v2.0.0) · [BSD 3-Clause](http://89.40.31.51/catalog/X16Cell.txt) |
| X16 Edit | 17,791 | [Release](https://github.com/stefan-b-jakobsson/x16-edit/releases/tag/0.8.3) · [BSD 2-Clause](http://89.40.31.51/catalog/x16-edit.txt) |
| XVI 2.0 RC-0 | 16,274 | [Release](https://github.com/retrodores/XVI/releases/tag/2.0.rc-0); Brett Estrade's program identifies itself as freely distributable |

Remaining status entries: X16HXD fits the stub profile but its tagged
source has no verified redistribution terms. PETSCIIPEDE and FSIM16 are
large linked BASIC programs, outside the current standalone single-SYS
profile. Three upstream URLs previously returned HTTP 403. ZIP package
browsing with companion assets and image search remain planned.

## Launch boundary

`reviewed-direct.json` ties approval to appid, package ordinal, exact URL,
launch type and SHA-256. Preparation and the CGI use the same X16
validator. A valid single-SYS stub contains its load address ($0801),
one linked SYS BASIC line and machine code entered by that SYS. Loader 4
accepts at most 38,657 bytes including the two-byte load address, ending
before I/O at $9F00. Loader 3 and resident pages remain limited to 4096
bytes. The 512 KiB data profile never executes as BASIC.

The loader already streams a known-length HTTP response through a 4096-byte
buffer to a temporary device-8 file. On success, it closes and renames it,
disconnects, restores BASIC memory and hands control to the new program
using normal BASIC LOAD. Downloaded games can overwrite PETSGI's resident
code. Restart PETSGI to browse again. No HTTP transfer-encoding chunking
or new driver is required for the demonstrated programs.

- [X16 Files catalog and data-use terms](https://github.com/retrodores/x16files.com#data-use)
- [Cursor menus](Cursor-Menus)
