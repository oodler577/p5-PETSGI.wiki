# PETdisk MAX
[Shareable device overview](http://petsgi.org/devices/petdisk-max/) · [All network devices](Network-Devices)

Bitfixer's PETdisk MAX allows a PET to use network-hosted files as a disk. PETSGI uses that capability as an application interface: a disk request can return a Perl-generated BASIC program instead of a pre-existing file.

## Why PETSGI uses this device
PETdisk MAX and Meatloaf were the original impetus for PETSGI: turn familiar Commodore disk operations into requests to a Perl CGI on ordinary web hosting. The PET firmware-facing Perl service implements the petdisk.php wire contract independently, so no PHP interpreter is needed.

```text
PET BASIC LOAD / OPEN → IEEE-488 → PETdisk MAX → HTTP → Perl CGI → native PET BASIC / data
```

## What crosses the HTTP boundary
| Client operation | HTTP request | Response |
| --- | --- | --- |
| LOAD "$",8 / LIST | GET ?d=1&p=N | Paged file names |
| LOAD "HELLO",8 | GET ?file=HELLO.PRG&l=1, then s/e byte ranges | Length, then exact program bytes |
| OPEN / PRINT# / CLOSE (opt-in sequential writes) | PUT with f, n, or u and range parameters | A bounded write; application chooses the meaning |

## Try it
Use the PET 4032 connection guide's PETDISK.CFG. Unit 8 points to the read-only sample file service; unit 9 Santa, 10 conference, and 11 Christmas Pilot. On real hardware use your own Wi-Fi details; VICE ignores Wi-Fi entries. For the guestbook configuration, unit 8 is reassigned.

```
LOAD"$",8
LIST
LOAD"HELLO",8
RUN
```

[Try the live CGI](http://petsgi.org/cgi-bin/pet40/petdisk-max/petdisk.cgi)

### Machine-specific guides
- [Commodore PET 4032](http://petsgi.org/pet40/petdisk-max/) — Firmware-backed VICE tested.

## What has been verified
Modified VICE PET 4032 with integrated PETdisk MAX firmware (beta 2) exercised native LOAD, stat/range reads, and opt-in sequential form submissions. Physical hardware writes and general BASIC SAVE are not certified. The Perl/PHP comparison covered 17 valid request cases and resulting file bytes, not every possible firmware behavior.

## Run your own CGI
[Read-only PETdisk MAX file-service CGI](http://petsgi.org/downloads/standalone/petdisk-files.cgi) · [Shared-hosting setup](Single-File-Examples).
The standalone file service requires a dedicated approved directory and defaults to read-only. Do not expose private files.

## Upstream and developer resources
- [Original project, firmware and schematics](https://github.com/bitfixer/petdisk-max)
- [Original petdisk.php](https://github.com/bitfixer/petdisk-max/blob/main/www/petdisk.php)
- [PETSGI firmware-backed VICE fork](https://github.com/oodler577/vice-petdisk-max)
- [File service implementation and comparison tests](https://github.com/oodler577/p5-PETSGI/blob/main/docs/PETDISK-FILE-SERVICE.md)

## Technical notes for device maintainers

The device's normal disk command is the client interface. It need not
understand Perl, HTML or a special RPC protocol. PETSGI::Binding::PETdiskMax
normalizes stock petdisk.php requests into DIRECTORY, STAT, READ, CREATE,
APPEND and UPDATE operations. Directory pages contain newline-delimited
names (a lone newline marks the end); stat reports size and reads use
byte ranges. Materialization can retain generated PRG bytes across
successive range requests. The target renderer emits PET BASIC 4.0
with a $0401 load address. A dynamic response must be stable across
the device's reads. PUT accepts the firmware's raw or base64-marked
payload according to the wire contract; the public file service refuses
writes. Application forms use a specifically enabled sequential
transaction and a receipt rather than arbitrary public filesystem access.

### Reproduce the server side independently of the PET

```sh
CGI=http://petsgi.org/cgi-bin/pet40/petdisk-max/petdisk.cgi
curl -i "$CGI?d=1&p=0"
curl -i "$CGI?file=HELLO.PRG&l=1"
curl -sS "$CGI?file=HELLO.PRG&s=0&e=64" -o HELLO.PRG
```

Compare the length, bytes and status with the firmware requests. The
upstream comparison uses the original PHP script in a disposable
container, not the production files. See [PETdisk MAX File Service](PETdisk-MAX-File-Service)
for the specific reference SHA-256, exact comparisons and security
policy. [PET Applications](PET-Applications) and [PET Guestbook](PET-Guestbook)
cover firmware-backed VICE and the opt-in write transactions. The
[firmware-backed emulator wiki](https://github.com/oodler577/vice-petdisk-max/wiki)
describes device installation, CFG and write enable flags.

Feedback from hardware owners is especially valuable: record actual
PET model, firmware/build, configured device number, BASIC command,
HTTP method/query/status and byte length, observed BASIC outcome, and
whether the read or write was to a disposable file or database. Do not
publish real Wi-Fi credentials. Report issues or test observations on
the [PETSGI issue tracker](https://github.com/oodler577/p5-PETSGI/issues).
