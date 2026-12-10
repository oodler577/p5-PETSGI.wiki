# Catalog Pilot

Press Enter in the catalog loader build to open
`http://89.40.31.51/cgi-bin/catalog.cgi`. The standard loader also accepts
this URL when typed at the prompt.

| Menu path | Program |
| --- | --- |
| X16 Files → Systems | Matrix Digital Rain by Mark Reed, selected from the public catalog and obtained from the upstream project |
| SD Card → DEMOS | A prebuilt PETSGI Hello PRG in the demo directory |

The pilot is a curated menu with one program in each section. It uses
server-owned files and stable page names. Automatic feed integration,
pagination across the full catalog, an external SD catalog import, programs
larger than 4 KiB, and raw machine-code entry without a BASIC SYS stub are
future work. The X16 Files feed has its own data-use policy. This example uses
a hand-selected entry and the upstream program bytes.

- [Catalog CGI source](https://github.com/oodler577/p5-PETSGI/blob/main/examples/catalog.cgi)
- [Matrix upstream source](https://github.com/markjreed/commander-x16/tree/6a56fa53cb704cba0a1cede975fed8d6c344cef1/matrix)
- [Matrix redistribution notice](http://89.40.31.51/catalog/matrix-license.txt)
