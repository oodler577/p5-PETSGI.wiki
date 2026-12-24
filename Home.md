# PETSGI

PETSGI serves executable BASIC pages from a Perl CGI. The active demos use Commander X16 with the R49 serial-network overlay and Commodore PET 4032 with modified VICE PETdisk MAX firmware support.

- [Quick Start](Quick-Start)
- [Capabilities and Tested Platforms](Capabilities-and-Tested-Platforms)
- [CGI and Wire Specification](CGI-and-Wire-Specification)
- [Page DSL and Response Sources](Page-DSL-and-Response-Sources)
- [Examples and Readings](Examples-and-Readings)
- [Catalog Pilot](Catalog-Pilot)
- [Source repository](https://github.com/oodler577/p5-PETSGI)

- [X16 Files browser](X16-Files)
- [X16 Wikipedia, POD, and Readings](X16-Readers)
- [Portable cursor menu widgets](Cursor-Menus)

- [Platforms and access methods](Platforms-and-Access)
- [CPAN release preparation](CPAN)

- [[Conference Disk]] — PCC demo, downloads, results and developer guidance.
- [[Conference Handoff]] — Recovery checkpoints and remaining work.

- [[Christmas Edition]] — native festive X16 hub, music and multi-file package launch.

- [[Santa Good List]] — a festive writable SQLite application with form and progress widgets.

- [[Conference Talk]] — the talk delivered as a native X16 application.
- [[Agent Assisted Application Development|Agent-Assisted-Application-Development]] — how humans direct agents to build and verify applications using PETSGI.

- [[Application Anatomy]] — app-specific client packages, CGI entries, native launch screens and verification.

- [[Christmas Guestbook]] — native X16 public greeting book using SQLite and reusable POST forms.

## PET 4032 network applications

- [PET Applications](PET-Applications): emulated PETdisk MAX, native LOAD menus, typed input and opt-in writable Santa SQLite views.

- [Browser Information Pages](Browser-Information-Pages): experimenters can open the bare CGI URL in a browser for emulator and client setup instructions, without altering the binary transport.

## Live application directory

- [Demo server](http://petsgi.org/) — full CGI directory and download links.
- [Application Directory](Application-Directory)
- [X16 Serialcard](X16-Serialcard)
- [PETdisk MAX File Service](PETdisk-MAX-File-Service)
- [X16 Meatloaf](X16-Meatloaf) — native IEC emulator tested; physical firmware experimental.
- [Meatloaf IEC test bench](Meatloaf-IEC-Lab) — initial VIC-20, C64, C64 Ultimate and C128 profiles, native X16 probes and shortcode fixes.
- [Meatloaf CGI development](Meatloaf-CGI-Development) — read and write applications, protocol tests, and Perl developer manual.
- [Shared Hosting](Shared-Hosting) — upload a standalone CGI without shell or CPAN; [live setup guide](http://petsgi.org/shared-hosting/).
- [View Santa’s List](http://petsgi.org/cgi-bin/web/santa.cgi) and [View Guest Book](http://petsgi.org/cgi-bin/web/guestbook.cgi) — read-only browser views. Use native apps to edit and sign.

The [PET Christmas Guestbook](PET-Guestbook) shares the X16 guestbook.
[Sign on PET](http://petsgi.org/cgi-bin/pet40/petdisk-max/guestbook.cgi) or
[sign on X16](http://petsgi.org/cgi-bin/x16/serialcard/guestbook.cgi).


[Download single-file CGI examples and deployment instructions](Single-File-Examples) — curated standalones for 0.003; includes the two file-service work-alikes.

[Network devices](Network-Devices) — shareable website overviews and deeper technical notes for PETdisk MAX, Meatloaf and the X16 serial/network card.

- [Perl128 0.03 for C128](Perl128-Distribution) — independent native Perl suite, verified releases, 40/80-column menu and complete 1571/1581 development kits.

## PETSGI 0.004 release candidate

- [App-first directory](https://petsgi.org/applications/) — filter by app or computer.
- [Develop with PETSGI](https://petsgi.org/develop/) — source, documentation and hosting guides.
- [Native IEC Forms](Native-IEC-Forms) — C64/GO64 and native C128 Santa and Guestbook, actual device commands and S3 acceptance checklist.
- [Live guestbook](https://petsgi.org/cgi-bin/web/guestbook.cgi) — new messages display the submitting client profile and network interface; older entries remain Unknown.

- [Native C128 BASIC 7 and 1764](C128-BASIC-7-and-1764) — 40/80-column cached forms, local search, benchmarks and optional read-only DMA.
- [Optional 1764 cross-LOAD cache (0.006)](C128-REU-Cache) — native Santa and Guestbook, explicit opt-in, diagnostics and physical tests.
