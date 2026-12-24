# Capabilities and Tested Platforms

| Platform or profile | Status |
| --- | --- |
| Commander X16 with R49 ROM, serial-network overlay 0.2.1, and x16net ABI 1 | Emulator tested for the hello menu, About, both readings, B and Left-arrow Back, the server clock, and launching catalog PRGs |
| Physical X16 serial card | Hardware verification pending |
| Commodore PET 40-column and PETdisk MAX | Firmware-backed modified VICE tested with native LOAD and writable Santa sequential PUT; physical write interoperability pending |
| Commander X16 and Meatloaf | Native R49 LOAD/RUN and sequential GET/POST verified at 2 and 8 MHz; private SQLite form tests previously passed; physical firmware unverified |
| VIC-20 and C64 Ultimate / Meatloaf | Initial hello/conference/status/diagnostics live CGI, binary PRG and HTTP checks; physical tests pending |
| C64/GO64 and native C128 / Meatloaf | Native 40/80 rendering, sequential form bytes and receipt chainload verified in stock VICE local-disk test; public HTTP range replay verified. Physical S3 read/write acceptance pending. |

The common code describes pages and serializes BASIC program records. The X16
target owns the $0801 address, display text, keyboard menu code, and resident
loader calls. PET 40-column and C64 profiles remain separate. A binding owns
delivery and request mechanics. The
[original PETdisk specification](https://github.com/retrodores/PETSGI/blob/master/docs/PETDISK-PROTOCOL.md)
explains length and ranged reads for that binding.

The reference server is Apache CGI with CGI::Tiny and Dispatch::Fu. Follow
the [commits on main](https://github.com/oodler577/p5-PETSGI/commits/main/)
for feature changes.

The catalog pilot was also verified on the R49 serial-network emulator. It
launched the prebuilt BASIC greeting and animated Matrix Digital Rain using
the original 1,560-byte upstream PRG. All 140 Perl tests passed at
[14f36d0](https://github.com/oodler577/p5-PETSGI/commit/14f36d09f674cb6bc911f78cee070947e5ee01f9).

The post-conference [live directory](http://89.40.31.51/) exposes these current applications. The PETdisk file-service comparison matched 17 upstream PHP wire responses on disposable files; see [PETdisk MAX File Service](PETdisk-MAX-File-Service). The browser views are read-only and share the existing public demo data.

The PET 4032 native Guestbook now passes an actual firmware-backed Linux VICE
signing test, including the firmware PUT, shared SQLite commit and server-confirmed
receipt screen. Physical sequential writes remain pending. See [PET Guestbook](PET-Guestbook).

## Native C128 0.005

Stock VICE 3.7.1 verified 40/80-column local previews, two-page navigation, name/nickname search, sequential guestbook form bytes, receipt and transfer checks. The 256 KiB isolated REU fixture read distinct markers in four banks; absent REU reported no repeatable DMA. Neither result is physical acceptance or proof of write capability. [C128 BASIC 7 and 1764](C128-BASIC-7-and-1764).
