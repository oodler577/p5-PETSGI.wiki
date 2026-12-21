# X16 Serial & ESP32 Network Card
[Shareable device overview](http://petsgi.org/devices/x16-serialcard/) · [All network devices](Network-Devices)

TexElec's X16 serial/network expansion card gives the Commander X16 a serial connection to an ESP32 network modem. PETSGI's x16net-based BASIC loader uses that connection to request executable pages from Perl CGIs.

## Why PETSGI uses this device
Unlike PETdisk MAX and Meatloaf, this transport does not map native DOS disk requests to HTTP. The PETSGI client explicitly fetches an HTTP URL through x16net and loads the response, demonstrating the same server-side application patterns without an IEC network disk.

```text
X16 app-specific loader → x16net / serial card → HTTP → Perl CGI → native X16 PRG
```

## What crosses the HTTP boundary
| Client operation | HTTP request | Response |
| --- | --- | --- |
| Return / menu selection | HTTP GET of page selector | Tokenized BASIC PRG; loader stages and runs it |
| Form submission (form-enabled loader) | Bounded HTTP POST | Next page or validation result |
| Catalog / asset download (loader 4) | HTTP GET | Reviewed standalone PRG or data asset; data is not executed |

## Try it
Extract an application-specific ZIP with its matching x16net.bin into a writable folder, select the R49 serial/network overlay in X16 For All Time, start the PRG, and press Return. U changes the CGI URL. Use the physical card's firmware setup on hardware. This loader uses plain HTTP.

```
x16emu -rom rom.bin -serialcard -fsroot . -prg PETSGI-X16.PRG -run
```

[Try the live CGI](http://petsgi.org/cgi-bin/x16/serialcard/hello-world.cgi)

### Machine-specific guides
- [Commander X16](http://petsgi.org/x16/serialcard/) — Emulator tested.

## What has been verified
PETSGI applications were exercised in the R49 serial/network emulator overlay. Physical serial card interoperability remains a separate hardware test. Interactive pages are bounded to 4,096 bytes; responses require an exact Content-Length, uncompressed binary bodies and the correct loader ABI.

## Run your own CGI
[Standalone Serialcard Hello World CGI](http://petsgi.org/downloads/standalone/x16-serial-hello-world.cgi) · [Shared-hosting setup](Single-File-Examples).

## Upstream and developer resources
- [TexElec card and hardware information](https://texelec.com/product/commander-x16-serial-network-card/)
- [x16net driver project](https://github.com/retrodores/x16net)
- [X16 For All Time](https://github.com/retrodores/x16-for-all-time/releases)
- [Loader source and ABI notes](https://github.com/oodler577/p5-PETSGI/blob/main/client/x16/serialcard/README.md)
- [All X16 demo clients](http://petsgi.org/downloads/PETSGI-X16-ALL.zip)

## Technical notes

The app-specific launcher contains the destination and palette and
loads the matching x16net.bin. PETSGI::Adapter::X16CGI translates
the page selector into a server callback; the X16 target renders
native tokenized BASIC at $0801. This differs from a virtual disk.
The serialcard loader stages a successful program as PETSGI-TMP.PRG
on writable device 8, then loads and runs it. The matching form-enabled
loader can submit a bounded 254-byte URL-encoded body. Loader 4
also supports separately saved data assets up to 512 KiB; they are
not runnable responses. Keep loader and driver versions paired.

The server needs plain HTTP and exact binary Content-Length; no gzip.
Application forms use separate opt-in adapter logic and preserve
GET/HEAD read-only semantics. The native Meatloaf transport does
not use the serialcard loader ABI or device 8 temporary file.

See [Application Anatomy](Application-Anatomy), [X16 Readers](X16-Readers),
and [the loader README](https://github.com/oodler577/p5-PETSGI/blob/main/client/x16/serialcard/README.md)
for builds, form ABI and limits. Physical owners should record the
card revision, modem firmware, x16net version, network settings (no
credentials), requested URL, HTTP status/length and emulator versus
hardware outcome when providing feedback.
