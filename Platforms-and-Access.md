# Platforms and access methods

A platform identifies the machine family. A model can refine it where
needed. A rendering profile describes BASIC and screen capabilities.
An access method describes how that client reaches the service.

| Platform | Model or profile | Access method |
| --- | --- | --- |
| Commander X16 | X16 | serialcard, using x16net |
| Commander X16 | X16 | calypsocard, a future implementation |
| Commander X16 | X16 | [Meatloaf](X16-Meatloaf), experimental |
| Commodore VIC-20 | Unexpanded VIC-20 | Meatloaf test endpoints |
| Commodore 64 | Native C64 BASIC | Meatloaf test endpoints |
| Commodore 64 Ultimate | C64 BASIC mode | Meatloaf test endpoints |
| Commodore 128 | Native 40-column BASIC 7 | Meatloaf test endpoints |
| Commodore PET | 4032 / PET40 | PETdisk MAX |

Shared page and widget data lives under lib/PETSGI. Target-specific
rendering lives under lib/PETSGI/Target. The X16 Files interface and
its template live under server/x16/apps/x16files. A thin CGI in
cgi-bin/x16/serialcard selects the implementation. The loader sources
under client/x16/serialcard build the Hello, catalog, and X16 Files PRGs.

Keep app code and data outside cgi-bin. The old flat CGI URLs execute the
same installed entry points as the new paths, supporting existing loaders
without an HTTP redirect.

## Currently listed live profiles

| Machine and interface | Connection guide |
| --- | --- |
| Commander X16 / serialcard | [Server guide](http://89.40.31.51/x16/serialcard/) · [Wiki](X16-Serialcard) |
| PET 4032 / PETdisk MAX | [Server guide](http://89.40.31.51/pet40/petdisk-max/) · [Wiki](PETdisk-MAX-File-Service) |
| Commander X16 / Meatloaf (experimental) | [Server guide](http://89.40.31.51/x16/meatloaf/) · [Wiki](X16-Meatloaf) |
| VIC-20 / Meatloaf | [Server guide](http://89.40.31.51/vic20/meatloaf/) |
| C64 / Meatloaf | [Server guide](http://89.40.31.51/c64/meatloaf/) |
| C64 Ultimate / Meatloaf | [Server guide](http://89.40.31.51/c64u/meatloaf/) |
| C128 / Meatloaf | [Server guide](http://89.40.31.51/c128/meatloaf/) |

The additional IEC platforms are implemented server/PRG tests, not claims
of hardware or firmware interoperability. See [Meatloaf IEC Lab](Meatloaf-IEC-Lab).

[Network devices](Network-Devices) — shareable website overviews and deeper technical notes for PETdisk MAX, Meatloaf and the X16 serial/network card.
