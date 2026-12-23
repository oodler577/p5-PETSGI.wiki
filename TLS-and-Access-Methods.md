# HTTPS / TLS access-method audit — December 16, 2026

This is a source audit, not a claim that the PETSGI HTTPS client has been
implemented or tested on physical hardware.

| Access method | Observed implementation | Server authentication |
| --- | --- | --- |
| R49 serial/network overlay | ATDS"host:port" through libcurl CONNECT_ONLY; AT&G supports https URL downloads | libcurl's normal certificate checks, X16_SERIAL_CA_FILE or Windows bundle |
| TexElec ESP32 ZiModem | TLS flag in compatible firmware; documented ATCS mode in Veranda | current upstream WiFiClientSecure calls setInsecure; check installed firmware and exact command |
| Calypso | LOAD"HTTPS://EXAMPLE.COM/HELLO.PRG",8; HTTP(S) virtual files | built-in CA bundle; rejects expired/self-signed certificates |
| Meatloaf | LOAD"HTTPS://EXAMPLE.COM/HELLO.PRG",8 via IEC | current source enables CA bundle and hostname check unless configured insecure |

Source snapshot:
* [R49 overlay 749c777](https://github.com/oodler577/x16-emulator/tree/749c777)
  src/netcard.c and src/net_socket.c.
* [ZiModem a534e51](https://github.com/bozimmerman/Zimodem/blob/a534e51/zimodem/wificlientnode.h).
  Physical firmware build and exact TLS dialing compatibility not yet verified.
* [Calypso 1105252](https://github.com/fletto2/x16-esp-fw/tree/1105252)
  README: Files from HTTP and HTTPS servers.
* [Meatloaf 12eb5ea](https://github.com/idolpx/meatloaf/blob/12eb5ea/lib/meatloaf/network/http.cpp);
  current development source. No claim about exact latest web-flasher binary.

Current PETSGI serialcard loader and x16net.bin use plain HTTP/TCP only;
as of December 23, 2026, the DC VM serves HTTPS for petsgi.org using a public Let’s Encrypt certificate, while retaining port 80 with no redirect. Client TLS support must be tested separately. Future work should keep URI
scheme selection within the access-method driver, not the application DSL,
and use a publicly trusted certificate covering the server hostname/IP.
Test valid HTTPS, rejection of mismatched/expired certificates, and binary
PRG identity; do not treat encryption without peer authentication as safe
for downloading executable pages or transmitting credentials.
