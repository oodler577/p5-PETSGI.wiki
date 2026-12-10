# Platforms and access methods

A platform identifies the machine family. A model can refine it where
needed. A rendering profile describes BASIC and screen capabilities.
An access method describes how that client reaches the service.

| Platform | Model or profile | Access method |
| --- | --- | --- |
| Commander X16 | X16 | serialcard, using x16net |
| Commander X16 | X16 | calypsocard, a future implementation |
| Commodore 64 | C64 | Meatloaf |
| Commodore PET | 4032 / PET40 | PETdisk MAX |

Shared page and widget data lives under lib/PETSGI. Target-specific
rendering lives under lib/PETSGI/Target. The X16 Files interface and
its template live under server/x16/apps/x16files. A thin CGI in
cgi-bin/x16/serialcard selects the implementation. The loader sources
under client/x16/serialcard build the Hello, catalog, and X16 Files PRGs.

Keep app code and data outside cgi-bin. The old flat CGI URLs execute the
same installed entry points as the new paths, supporting existing loaders
without an HTTP redirect.
