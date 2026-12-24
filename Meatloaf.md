# Meatloaf
[Shareable device overview](http://petsgi.org/devices/meatloaf/) · [All network devices](Network-Devices)

Meatloaf, by Jaime Idolpx, presents network resources to Commodore IEC clients as disk-like files. PETSGI takes a direct URL or named file request and returns generated BASIC, data, or a native directory listing.

## Why PETSGI uses this device
Like PETdisk MAX, Meatloaf makes disk I/O a natural HTTP gateway without requiring a modem protocol or machine-specific HTTP client in every BASIC application. PETSGI preserves the device-specific wire contract, while sharing application models with other interfaces.

```text
BASIC LOAD / IEC channel → Meatloaf → HTTP → Perl CGI → native PRG / SEQ / directory
```

## What crosses the HTTP boundary
| Client operation | HTTP request | Response |
| --- | --- | --- |
| LOAD "HTTP://…/hello.cgi",10 | GET (may be preceded by HEAD) | Target-specific PRG |
| Directory or named file URL | GET directory or resource | Disk listing or file bytes |
| SAVE or sequential output channel | POST (buffered until close) | Raw bytes; bounded application action |
| Explicit full HTTP client | Method, headers and body; e.g. POST or PUT | Status and response; client validates a returned PRG |

## Try it
Use native Meatloaf in X16 For All Time (device 10 by default), or a compatible physical IEC device with its actual unit. The four registered X16 shortcodes belong to the reference service; use direct URLs for your own CGI. Other IEC profiles use unit 8 in examples; see each machine guide.

```
LOAD"ML:X16HELLO",10
RUN
```

[Try the live CGI](http://petsgi.org/cgi-bin/x16/meatloaf/hello.cgi)

### Machine-specific guides
- [Commander X16](http://petsgi.org/x16/meatloaf/) — Native IEC emulator tested.
- [Commodore VIC-20](http://petsgi.org/vic20/meatloaf/) — Experimental · HTTP/PRG tests only.
- [Commodore 64](http://petsgi.org/c64/meatloaf/) — Experimental · HTTP/PRG tests only.
- [Commodore 64 Ultimate](http://petsgi.org/c64u/meatloaf/) — Experimental · HTTP/PRG tests only.
- [Commodore 128](http://petsgi.org/c128/meatloaf/) — Experimental · HTTP/PRG tests only.

## What has been verified
The R49 native Meatloaf compatibility device ran X16 LOAD/RUN and Santa/Guestbook forms using isolated SQLite copies. The author also verified the standalone Hello over HTTPS on independent shared hosting. VIC-20, C64, C64 Ultimate and native 40-column C128 endpoints have server/PRG tests only. The emulator is not the ESP32 firmware runtime; physical firmware interoperability remains unverified.

## Run your own CGI
[Read-only Meatloaf file-service CGI](http://petsgi.org/downloads/standalone/meatloaf-files.cgi) · [Shared-hosting setup](Single-File-Examples).
The standalone file service requires a dedicated approved directory and defaults to read-only. Do not expose private files.

## Upstream and developer resources
- [Original Meatloaf project](https://meatloaf.cc/)
- [Upstream firmware and documentation](https://github.com/idolpx/meatloaf)
- [PETSGI Meatloaf CGI developer guide](https://github.com/oodler577/p5-PETSGI/wiki/Meatloaf-CGI-Development)
- [IEC lab and test evidence](https://github.com/oodler577/p5-PETSGI/blob/main/docs/IEC-LAB.md)
- [X16 For All Time](https://github.com/retrodores/x16-for-all-time/releases)

## Technical notes for device maintainers

PETSGI::Binding::Meatloaf maps a GET/HEAD URL to RESOLVE by default.
A registered named executable resource supplies PRG bytes; an optional
entrypoint makes the bare CGI executable. The conference CGI additionally
exposes its original directory at /DISK/. Directory listings use the
firmware-compatible $0401 listing header and dummy links; target PRGs
use their own load address and valid BASIC links (X16 and C64 $0801,
unexpanded VIC-20 $1001, native C128 $1C01). The URL alone cannot mean
both the executable and directory for the same request.

Normal disk writes send raw bytes, not form fields. POST and PUT map
to CREATE by default; explicit query operations may select APPEND or
UPDATE. A registered application action can accept a fixed bounded
payload without storing any file. The binding rejects conflicting
method/operation queries, repeated query parameters and truncated
write bodies. Full HTTP mode is useful for true form POST with response
status and body. X16 native IEC forms share the Santa and Guestbook
models rather than duplicating their database; the bounded PRG is
validated and staged in banked RAM, not SD.

The pinned firmware reference in the current guide is official
Meatloaf 1.4.985e6f45 (S3 Pro build 20261219.00, commit
985e6f4545fc98289f36b081fef7cc0890d374c8).
[Full HTTP client protocol](https://github.com/idolpx/meatloaf/blob/985e6f45/docs/http-full-client-features.md)
documents explicit methods and response retrieval. The R49 overlay
implements a native compatibility device, not the actual ESP32 binary.
See [Meatloaf CGI Development](Meatloaf-CGI-Development) for details
of application resources, HTTP mode, body limits and status handling,
and [Meatloaf IEC Lab](Meatloaf-IEC-Lab) for the per-platform tests.
The current adapter does not implement general HTTP Range responses.

### Reproduce the server side independently of the IEC device

```sh
CGI=http://petsgi.org/cgi-bin/x16/meatloaf
curl -I "$CGI/hello.cgi"
curl -fsS "$CGI/hello.cgi?download=1" -o HELLO.PRG
curl -i "$CGI/diagnostics.cgi/PROBE.SEQ"
curl -i -X POST --data-binary PETSGI-OK "$CGI/diagnostics.cgi/PROBE.SEQ"
```

The diagnostic action accepts only a fixed marker (optionally followed
by CR), rejects invalid input, and persists nothing. This demonstrates
both disk-style read and write without a shared disk or a BBS.
[The four X16 shortcodes and direct LOAD commands](X16-Meatloaf) are
available separately from this technical overview; use direct URLs
when testing a different host.

The later IEC SRQ experiment will first verify polling and then test
an opt-in indication that data is available; SRQ is not a data
transport. Scheduled chat is also future work, not a public service
in this release.

Feedback from Meatloaf maintainers and test users: include device/board,
exact firmware revision, platform and memory configuration, actual IEC
unit, requested URI, HTTP trace (method/status/length and relevant
headers, no credentials), and native BASIC output. Report observations
on the [PETSGI issue tracker](https://github.com/oodler577/p5-PETSGI/issues).

- [Perl128 0.03 for C128](Perl128-Distribution) — independent native Perl suite, verified releases, 40/80-column menu and complete 1571/1581 development kits.


## Range compatibility (PETSGI 0.004)

See [Native IEC Forms](Native-IEC-Forms), [the application directory](https://petsgi.org/applications/), and [current capabilities](Capabilities-and-Tested-Platforms). The reference server now responds to inclusive single byte ranges. Stock VICE tests use local fixtures; physical S3 interoperability remains pending. No Meatloaf firmware changes.

For the native C128 BASIC 7 and read-only 1764 experiments, see [C128 BASIC 7 and 1764](C128-BASIC-7-and-1764). No REU is necessary to use PETSGI applications and no Meatloaf firmware changes are required.

For PETSGI 0.006, see the [optional native C128 1764 cross-LOAD cache](C128-REU-Cache). Ordinary clients remain REU-independent.
