# Developing PETSGI CGI applications for Meatloaf

This guide assumes experience with Perl CGI/web programming and PETSGI.
The X16 Meatloaf integration is experimental. The current development
reference is official firmware **1.4.985e6f45** (S3 Pro build 20261219.00).
[Versioned firmware source](https://github.com/idolpx/meatloaf/tree/985e6f4545fc98289f36b081fef7cc0890d374c8) ·
[HTTP client guide](https://github.com/idolpx/meatloaf/blob/985e6f45/docs/http-full-client-features.md).

The full installable [PETSGI::Manual::Meatloaf POD](https://github.com/oodler577/p5-PETSGI/blob/main/lib/PETSGI/Manual/Meatloaf.pod)
is in the integration source. It includes a complete read-only CGI,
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
PETSGI domain model, form descriptions and renderers. Interactive native programs use the R49 IEC transfer helper to receive and run the next page. The serialcard loader's SYS 8192 and device 8 temporary-file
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

The branch contains [echo.cgi](https://github.com/oodler577/p5-PETSGI/blob/main/cgi-bin/x16/meatloaf/echo.cgi),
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
    60 PRINT#1,"STATUS":S$=""
    70 GET#1,A$:S$=S$+A$:IF ST=0 THEN 70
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
   and generated Meatloaf interactive PRGs to 8192 bytes (serialcard remains 4096).
4. Test transport failures where the transaction committed but the
   reply was lost. Preserve the original nonce and submission in
   the client and ensure retry returns the original receipt.
5. Keep database files, journals, secrets, fixture data and app
   caches outside the document root. Public demos are for fictional
   records and nicknames only. Real apps require access control,
   TLS and appropriate abuse prevention.

The [POD](https://github.com/oodler577/p5-PETSGI/blob/main/lib/PETSGI/Manual/Meatloaf.pod)
includes a Perl/CGI::Tiny worked example accepting a bounded POST and
calling App::Guestbook::mutate with validated form fields. The JSON
receipt can be inspected through full HTTP mode. The native page transport is provided separately by PETSGI::Target::X16::MeatloafForm.

## Santa and Guestbook: reusable native form examples

Both [Santa CGI](https://github.com/oodler577/p5-PETSGI/blob/main/cgi-bin/x16/meatloaf/santa.cgi)
and [Guestbook CGI](https://github.com/oodler577/p5-PETSGI/blob/main/cgi-bin/x16/meatloaf/guestbook.cgi)
reuse App::Santa, App::Guestbook and the existing native X16 field editor.
They resolve the same exact files as serialcard through
PETSGI_SANTA_DB and PETSGI_GUESTBOOK_DB. There is no replication or separate
database for IEC. Configure those paths only once and never seed the live
databases when installing another access method. The applications are
public fictional/demo records, not an authentication example.

    LOAD"HTTP://89.40.31.51/CGI-BIN/X16/MEATLOAF/SANTA.CGI",10
    RUN

    LOAD"HTTP://89.40.31.51/CGI-BIN/X16/MEATLOAF/GUESTBOOK.CGI",10
    RUN

If Meatloaf is device 8, append ?UNIT=8 to the app URL and use device 8
in LOAD. The renderer validates 8–15 and carries the unit forward.
For a different server configure PETSGI_MEATLOAF_URL to that CGI's
canonical lowercase HTTP(S) URL, not an untrusted Host header. The
default unit can also be configured by PETSGI_MEATLOAF_UNIT.

### Adapting an existing PETSGI X16 form model

Use a separate CGI entry point. For example, with an already initialized
test Guestbook SQLite database:

    use PETSGI::App::Guestbook;
    use PETSGI::Adapter::X16FormCGI;
    use PETSGI::Target::X16::Guestbook;

    my $app = PETSGI::App::Guestbook->new(
        db => '/private/demo/guestbook.sqlite',
    );
    my $url = 'http://example.test/cgi-bin/guestbook.cgi';

    PETSGI::Adapter::X16FormCGI->run(
        meatloaf => 1, unit => 10,
        get    => sub { $app->get(@_) },
        post   => sub { $app->mutate(@_) },
        render => sub {
            my ($page, $unit) = @_;
            PETSGI::Target::X16::Guestbook::render(
                $page, meatloaf => 1, url => $url, unit => $unit,
            );
        },
    );

The adapter has a bounded GET/HEAD/POST contract. A GET query page=menu
or page=sign_1 reads a page; POST page=sign accepts the encoded form.
Santa has page=add_1, page=save and page=check. PUT is supported by the
generic Meatloaf HTTP resource binding but not by these form endpoints.
HTTP 200 returns a native tokenized BASIC page, including model-level
error screens; malformed protocol requests use HTTP 4xx. Rendered pages
include the original shared nonce, revision and validation rules.

The native X16 renderer uses D$ for the page/action and P$ for the
URL-encoded submission. To add a renderer, use the same field editor
and pass its BASIC::Program into
MeatloafForm::transfer($program,$url,$unit). Reserve lines 900–999,
RAM bank 1 and $0400–$04ff; the helper uses RESTORE and assumes no
other DATA statements. Its continuous KERNAL TALK reads at most 8192
bytes, including the two-byte $0801 load address. The code checks the
links, line numbers, NUL terminators and exact end before installing
the next screen. No SD scratch file or SYS 8192 resident serial loader
is needed. Validate server-side with validate_prg($prg,'basic',5).
The R49 helper must be rebuilt and verified for any alternate BASIC
ROM. Structural validation is not a code sandbox.

### PETSCII and HTTP details that matter

- BASIC-generated ASCII lowercase names/nonce bytes ($61–$7a) must be
  emitted as PETSCII $41–$5a; ASCII uppercase values must be emitted
  as $c1–$da to preserve the HTTP case. The pinned Meatloaf firmware
  converts command strings to UTF-8. Raw response and simple SAVE
  bytes do not undergo this text conversion.
- B replaces the request body; B+ appends it. A BASIC string cannot
  exceed 255 characters; chunk long requests and retain the complete
  encoded payload for retries. The shipped forms accept up to 254
  bytes and a restricted alphabet; a general form needs percent
  encoding of literal plus, ampersand, percent, and other delimiters.
- S starts/delegates the request, and reading STATUS triggers any
  deferred transfer. Read through EOI; the final byte is valid.
  Select R-B for the raw response bytes, not JSON Pointer output
  or decoded text. Read and check ST immediately; close the logical
  file on success and failure.
- Verify method, exact content length and body with the private echo
  probe before using your own application. Use SQLite backups during
  integration, check the same data from serialcard and Meatloaf,
  simulate a lost receipt and reject stale revisions. Do not expose
  the raw test echo or a generic writable file root as a public service.

## Evidence and integration status (2026-12-19)

- Stock R49 native IEC: local and HTTP LOAD/SAVE, full-mode HTTP POST/PUT,
  response status and raw binary reads tested at 2 and 8 MHz.
- Santa and Guestbook: actual guest BASIC navigation and mutation at
  device 10/8 MHz and device 8/2 MHz using private backups; serialcard
  cross-transport visibility and idempotent retry covered by Perl tests.
- Conference live CGI HELLO.PRG loads; 1541/coexisting Meatloaf and both
  serial network cards verified with distinct programs.
- ROM-backed 1541 writeback is restricted to 2 MHz because stock R49
  produced a truncated file at 8 MHz; this is independent of native
  Meatloaf writes.
- Native compatibility is based on 1.4.985e6f45; actual ESP32 firmware
  emulation, representative physical hardware, general HTTP Range,
  full JSON Pointer and other firmware protocols remain unverified.

[Integration checkpoint](https://github.com/oodler577/p5-PETSGI/blob/main/docs/MEATLOAF-INTEGRATION.md).

## Executable root and new target profiles

See [Meatloaf IEC Lab](Meatloaf-IEC-Lab) for the opt-in executable root,
explicit directory prefix, bounded marker actions and evidence. The new
profiles share the BASIC token subset and Application resource model. No
new DSL keywords have been introduced.


[Download single-file CGI examples and deployment instructions](Single-File-Examples) — curated standalones for 0.003; includes the two file-service work-alikes.

[Meatloaf device overview](Meatloaf) — device context, protocol mapping, evidence and maintainer links.
