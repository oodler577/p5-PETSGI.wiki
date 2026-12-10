# X16 Files

Build the catalog-specific loader with make x16files in client/x16/serialcard.
Keep PETSGI-X16FILES.PRG beside x16net.bin. Start the serial-card emulator
and press Enter at the loader prompt to open the configured x16files CGI.

On the CGI, press Up and Down to select a category or title and Enter to
open it. The list shows verified standalone PRGs. Up and Down cross the boundaries
between groups of 15 titles. Left Arrow or B goes back and restores the
highlight. If a page load fails, press R to retry or Left Arrow to dismiss
the failure and keep browsing.

## Prepare the index

Download the authorized X16 Files launcher.json to a local file. The
preparation command takes a schema-1 feed, an operator review JSON file,
and an existing output directory.

    perl server/x16/apps/x16files/prepare-x16files.pl launcher.json reviewed.json /path/to/x16files

Use an empty JSON object for a metadata-only index. Reviews are keyed by
appid and one-based package number. A review can supply a display label
and a status such as Requires assets. To publish a reviewed package,
provide its exact feed url, local file path, expected sha256 of the PRG,
and launch type (basic or basic-stub). For a ZIP without a feed startup
hint, the operator can supply the exact case-sensitive member path.
A ZIP with just one PRG can be resolved automatically. Put the selected
PRG through an emulator test with an empty working directory before
marking it runnable. A runnable binary must have distribution permission.

The command reads a single selected member and writes only its verified
bytes. It writes the index last so a failed review leaves the previous
index available. The CGI needs the index.json file and digest-named PRGs
under PETSGI_X16FILES_ROOT, which defaults to x16files alongside cgi-bin.
Use the fragment under server/x16/apps/x16files and enable it via
PETSGI_X16FILES_TT. The default uses inline page text.

- [X16 Files catalog and data-use terms](https://github.com/retrodores/x16files.com#data-use)
- [Cursor menus](Cursor-Menus)

## Public example

The live browser follows the launcher feed's explicit PRG format.
Publication also requires a launch test with PETSGI and a verified
redistribution license. The December 10 feed listed 16 direct PRGs.
Three passed with the current loader, ten downloads exceeded 4 KiB,
and three upstream downloads returned HTTP 403.

| Category | Verified program | Upstream and license |
| --- | --- | --- |
| Programming | BASLOAD 0.2.6 | [Release](https://github.com/stefan-b-jakobsson/basload/releases/tag/0.2.6) · [BSD 2-Clause](http://89.40.31.51/catalog/basload-license.txt) |
| Systems | Conway's Game of Life Screensaver v1.0.1 | [Release](https://github.com/Hechelion/cx16_conwayslifegame/releases/tag/v1.0.1-R43) · [MIT](http://89.40.31.51/catalog/conway-license.txt) |
| Systems | Matrix-style Digital Rain Screensaver | [Upstream](https://github.com/markjreed/commander-x16/tree/6a56fa53cb704cba0a1cede975fed8d6c344cef1/matrix) · [BSD 2-Clause](http://89.40.31.51/catalog/matrix-license.txt) |

The checked-in reviewed-direct.json records the upstream URL and digest
for each tested binary. When using this review file, run preparation
from the directory that contains the verified PRGs, named by digest.
The CGI also supports reviewed ZIP members. Countdown exercised that
path in the private test catalog.

- [PETSGI-X16FILES.zip](http://89.40.31.51/downloads/PETSGI-X16FILES.zip)
- [X16 Files CGI](http://89.40.31.51/cgi-bin/x16/serialcard/x16files.cgi)

The scrolling test used a private 32-title fixture. It crossed the first
group boundary in both directions, restored the selected row on Back,
and launched Countdown. A simulated HTTP 503 left a retry prompt on
screen, and Retry successfully reopened the selected category.

The scrolling test used a private 32-title fixture. It crossed the first
group boundary in both directions, restored the selected row on Back,
and launched Countdown. A simulated HTTP 503 left a retry prompt on
screen, and Retry successfully reopened the selected category.
