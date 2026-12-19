# Developing PETSGI CGI applications for Meatloaf

This guide assumes experience with Perl CGI/web programming and PETSGI.
The X16 Meatloaf integration is experimental. The current development
reference is official firmware **1.4.985e6f45** (S3 Pro build 20261219.00).
[Versioned firmware source](https://github.com/idolpx/meatloaf/tree/985e6f4545fc98289f36b081fef7cc0890d374c8) ·
[HTTP client guide](https://github.com/idolpx/meatloaf/blob/985e6f45/docs/http-full-client-features.md).

The full installable [PETSGI::Manual::Meatloaf POD](https://github.com/oodler577/p5-PETSGI/blob/x16-meatloaf/lib/PETSGI/Manual/Meatloaf.pod)
is on the integration branch. It includes a complete read-only CGI,
sample resource and form handling, a private Guestbook model submission
example, CGI::Tiny input checks, and hosting guidance. After installing
that development version, read it with:

    perldoc PETSGI::Manual::Meatloaf

## Two ways to build a CGI

**Virtual disk.** Register named PRG and SEQ resources and use
PETSGI::Binding::Meatloaf to translate URL paths into operations.
A directory request returns a Commodore listing. A file request returns
program or data bytes. Application::view accepts a callback that produces
a text-only Page, BASIC::Program or compiled bytes. Application::action
consumes a bounded write to a registered resource. A successful action
returns an empty acknowledgement; use a separate receipt resource or a
dedicated adapter if the response must contain application status or
executable bytes.

**Explicit HTTP application.** Open a read/write IEC channel and set
HTTP method, headers and body explicitly. A server can decode traditional
URL-encoded form data or JSON using ordinary Perl CGI APIs. Reuse the
PETSGI domain model, form descriptions and renderers. Interactive native
programs require a verified IEC transfer routine to receive and run the
next page. The serialcard loader's SYS 8192 and device 8 temporary-file
convention must not be assumed on Meatloaf.

## Wire mapping

| IEC action | HTTP behavior in pinned firmware |
| --- | --- |
| Simple LOAD | GET |
| Metadata/preflight | HEAD where applicable |
| Simple SAVE/output stream | POST buffered file bytes at close |
| Full-mode M POST / M PUT | Explicit HTTP method |
| H / H+ | Set / append headers |
| B / B+ | Set / append body; no implicit newline for append |
| S | Queue request; first read executes it |
| STATUS / R-H / R-B | Read status / headers / response body |

For a raw PRG write, the normal BASIC load address is part of the
byte stream. Do not parse raw SAVE data as HTML form data. The firmware
converts full-mode command text from PETSCII to UTF-8. Compare exact case
and encoding with the probe before trusting case-sensitive URL fields
or nonces. Read until EOI (ST bit 6), detect IEC errors (ST bit 7), and
close the logical file.

The PETSGI binding maps GET/HEAD to RESOLVE by default and POST/PUT
to CREATE by default. A write query can explicitly choose APPEND
or UPDATE. CREATE is a normalized operation; the application decides
whether replacement is permitted. The integration branch rejects
mutating GET/HEAD, conflicting method and op combinations, duplicate
query parameters, and truncated write bodies. Read-only Meatloaf file
roots report 405 on writes. Do not expose a generic writable file root
publicly.

## Read-only CGI

Specify the X16 target on both the application and the binding. The
directory load address follows the existing compatibility listing
format ($0401); the X16 executable view uses $0801 and valid BASIC links.
The following uses an administrator-owned private directory that
must already exist.

    #!/usr/bin/perl
    use strict;
    use warnings;
    use PETSGI;
    use PETSGI::Application;
    use PETSGI::App::Files;
    use PETSGI::Binding::Meatloaf;
    use PETSGI::Target::X16;
    use PETSGI::Page qw(page text);

    my $app = PETSGI::Application->new(
        target => PETSGI::Target::X16->new,
        fallback => PETSGI::App::Files->new(
            root => '/home/ACCOUNT/private/x16-programs',
            profile => 'meatloaf', read_only => 1,
        ),
    );
    $app->view(name => 'HELLO.PRG', render => sub {
        page { text 'HELLO FROM PERL'; };
    });
    PETSGI->run(app => $app,
        binding => PETSGI::Binding::Meatloaf->new(
            target => 'x16', base_path => $ENV{SCRIPT_NAME} || '',
        ),
        body_limit => 512,
    );

Enable Perl CGI and PATH_INFO. Check the bare CGI URL for the directory
and append /HELLO.PRG for the executable. Check binary Content-Type,
Content-Length and initial bytes with curl. Keep diagnostics off
response stdout.

## Test explicit HTTP writes first

The branch contains [echo.cgi](https://github.com/oodler577/p5-PETSGI/blob/x16-meatloaf/cgi-bin/x16/meatloaf/echo.cgi),
a bounded nonpersistent probe for a private test CGI host.
It returns JSON describing the method, path, raw query,
selected headers, byte length, hex and SHA-256 of a body up to 512 bytes.
It does not reflect credentials or the entire CGI environment.
Use synthetic inputs only; it reflects the supplied query and data.

    curl -fsS -H 'Content-Type: application/x-www-form-urlencoded' \
      --data 'name=HOLLY&toy1=TRAIN' http://example.test/cgi-bin/echo.cgi
    printf '\001\010\000\377' > payload.bin
    curl -fsS -X PUT -H 'Content-Type: application/octet-stream' \
      --data-binary @payload.bin http://example.test/cgi-bin/echo.cgi

The last request should report length 4 and hex 010800ff.
The diagnostic CGI is not yet deployed publicly. Once the device
is configured, use its selected unit (10 here) and its URL in U$:

    10 OPEN 1,10,2,U$
    20 PRINT#1,"M POST"
    30 PRINT#1,"H CONTENT-TYPE: APPLICATION/X-WWW-FORM-URLENCODED"
    40 PRINT#1,"B NAME=HOLLY&TOY1=TRAIN"
    50 PRINT#1,"S"
    60 PRINT#1,"STATUS"
    70 S$="":GET#1,A$:S$=S$+A$:IF ST=0 THEN 70
    80 PRINT S$
    90 PRINT#1,"R-B"
    100 GET#1,A$:IF A$<>"" THEN PRINT A$;
    110 IF ST=0 THEN 100
    120 CLOSE 1

This is a protocol probe excerpt, not a complete form loader.
Read the status and verify the actual received body; then implement
error detection, bounded reception and retry in the client.

## Build application writes around a model

1. Separate read-only GET/HEAD from POST/PUT. With CGI::Tiny use
   content_type and content_length, set a request limit before reading,
   reject duplicate/unknown fields with body_param_array, and check
   the raw byte count. Keep the query selector distinct from the body.
2. Use the shared model and have the server validate input. Put data
   changes and submission receipts in one SQL transaction. Use
   parameterized SQL, a nonce for idempotent retries and a revision
   for concurrent edits. The nonce is not authorization.
3. Return an accurate status, binary type/length or a receipt, with
   Cache-Control: no-store for fresh forms/receipts. The existing
   X16 form contract limits the URL-encoded request to 254 bytes
   and generated interactive PRGs to 4096 bytes.
4. Test transport failures where the transaction committed but the
   reply was lost. Preserve the original nonce and submission in
   the client and ensure retry returns the original receipt.
5. Keep database files, journals, secrets, fixture data and app
   caches outside the document root. Public demos are for fictional
   records and nicknames only. Real apps require access control,
   TLS and appropriate abuse prevention.

The [POD](https://github.com/oodler577/p5-PETSGI/blob/x16-meatloaf/lib/PETSGI/Manual/Meatloaf.pod)
includes a Perl/CGI::Tiny worked example accepting a bounded POST and
calling App::Guestbook::mutate with validated form fields. The JSON
receipt can be inspected through full HTTP mode. Native page transport
will be implemented separately.

## Santa and Guestbook

The planned X16 Meatloaf CGIs will reuse App::Santa, App::Guestbook
and the common X16 field editor. They will share each app's existing
SQLite database with serialcard and use the same configuration variables
PETSGI_SANTA_DB and PETSGI_GUESTBOOK_DB. No production database is
duplicated or reseeded. Test on private database copies first,
including Meatloaf-to-serialcard and serialcard-to-Meatloaf visibility,
a stale Santa edit, the two checks and a Guestbook retry after a lost
receipt.

The current [Santa](Santa-Good-List) and [Guestbook](Christmas-Guestbook)
serialcard guides remain the working entry points. The Meatloaf
application endpoints and IEC form client are pending implementation.

## Evidence and integration status (2026-12-19)

- Server-side GET/HEAD/POST/PUT and binding fixtures: **31 test files,
  1,279 passing tests** on the integration branch.
- Isolated loopback Apache CGI test: exact form POST and binary POST/PUT,
  successful HEAD, method/size errors, directory and X16 HELLO.PRG,
  rejection of conference writes and mutating GET.
- POD checked; the manual, echo CGI and tests are included in dist build.
- Real X16/firmware application navigation, write fidelity, timing
  and HTTP Range interoperability are still unverified.

[Integration checkpoint](https://github.com/oodler577/p5-PETSGI/blob/x16-meatloaf/docs/MEATLOAF-INTEGRATION.md).
