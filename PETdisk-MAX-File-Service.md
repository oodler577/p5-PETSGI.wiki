# PET 4032 / PETdisk MAX

[Server guide and complete CFG files](http://89.40.31.51/pet40/petdisk-max/). See [PET Applications](PET-Applications) for the native apps, and [Bitfixer's original petdisk.php](https://github.com/bitfixer/petdisk-max/blob/main/www/petdisk.php) for the upstream file server.

Use [modified VICE beta 2](https://github.com/oodler577/vice-petdisk-max/releases/tag/petdisk-max-0.1.0-beta.2) or physical PETdisk MAX. Fill in Wi-Fi placeholders for physical hardware. The emulator supports units 8–11. Replace the unit 8 mapping with 8,SD0 on physical hardware to use a local SD card instead of the network file service. The emulator ignores them. Unit 8 maps to [petdisk.cgi](http://89.40.31.51/cgi-bin/pet40/petdisk-max/petdisk.cgi). It is read-only on the reference server.

    LOAD"$",8
    LIST
    LOAD"HELLO",8
    RUN

The Perl service supplies flat PRG, SEQ and D64 files, case-insensitive length queries, paged/unpaged directory reads, ranged reads, TIME, and optional PUT create/append/update. It passed 17 exact body/status tests against the original PHP, with TIME-format and resulting-file checks. It intentionally restricts paths and methods more than upstream. Keep files outside document root; use PETSGI_PETDISK_ROOT. Only set PETSGI_PETDISK_WRITE=1 on a controlled private instance; the wire protocol has no authentication. Do not expose the CGI or database directory as a virtual disk. Physical hardware testing is separate.

The corrected complete CFG was tested with the firmware-backed Linux VICE PET 4032. `LOAD"HELLO",8` and `RUN` fetched the 57-byte PRG from the public CGI. The actual emulated screen displayed HELLO FROM THE PETSGI FILE DISK and READY. The HTTP access log confirmed the firmware's length and byte-range requests.

The separate [Guestbook setup](PET-Guestbook) temporarily assigns unit 8
to the writable Guestbook CGI instead. The generic file-service endpoint and
original CFG files continue to work.


[Download single-file CGI examples and deployment instructions](Single-File-Examples) — curated standalones for 0.003; includes the two file-service work-alikes.

[PETdisk MAX device overview](PETdisk-MAX) — device context, protocol mapping, evidence and maintainer links.
