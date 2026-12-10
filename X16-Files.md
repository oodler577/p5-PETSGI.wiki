# X16 Files

Download and unpack [PETSGI-X16FILES.zip](http://89.40.31.51/downloads/PETSGI-X16FILES.zip).
Keep `PETSGI-X16FILES.PRG` beside `x16net.bin`. Run it with the R49 serial-card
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
feed and publishes index.json by atomic replacement. If refresh fails, the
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

## Emulator verification

The published loader opened the live 16-title index. Down moved from XTRAIN
at the bottom of page 1 to XVI2 on page 2. Up returned to XTRAIN, and Left
restored the selected title after opening its status. The Systems menu
launched Matrix from the published PRG. The staged file matched the verified
bytes and the emulator displayed changing frames.

## Launch status

The December 10 live feed listed 227 titles, including 16 direct PRGs. Three
passed launch tests with the current loader, ten audited downloads exceeded its
4 KiB limit, and three upstream downloads returned HTTP 403. Menu counts are
calculated from the current snapshot. **Run** launches a reviewed standalone
PRG. **Status** shows the recorded download or compatibility result. Status
checks use the audit record and do not initiate new upstream downloads.

The checked-in reviewed-direct.json ties a launch review to an appid, package
number and exact URL, with a verified SHA-256 and basic or basic-stub launch
type. The public binaries have verified redistribution permission. Larger PRGs,
ZIP package browsing with companion assets, and image search remain planned.


| Category | Verified program | Upstream and license |
| --- | --- | --- |
| Programming | BASLOAD 0.2.6 | [Release](https://github.com/stefan-b-jakobsson/basload/releases/tag/0.2.6) · [BSD 2-Clause](http://89.40.31.51/catalog/basload-license.txt) |
| Systems | Conway's Game of Life Screensaver v1.0.1 | [Release](https://github.com/Hechelion/cx16_conwayslifegame/releases/tag/v1.0.1-R43) · [MIT](http://89.40.31.51/catalog/conway-license.txt) |
| Systems | Matrix-style Digital Rain Screensaver | [Upstream](https://github.com/markjreed/commander-x16/tree/6a56fa53cb704cba0a1cede975fed8d6c344cef1/matrix) · [BSD 2-Clause](http://89.40.31.51/catalog/matrix-license.txt) |

- [X16 Files catalog and data-use terms](https://github.com/retrodores/x16files.com#data-use)
- [Cursor menus](Cursor-Menus)
