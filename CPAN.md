# PETSGI beta — 0.002 release candidate

The module POD explains the PETSGI name and the beta status. The keywords,
their semantics, and application setup may change between releases.

| Manual | Read it locally |
| --- | --- |
| Framework overview and X16 Hello World | `perldoc PETSGI` |
| Page, navigation and reader keywords | `perldoc PETSGI::Manual::Keywords` |
| Recipes for executable pages, menus and readers | `perldoc PETSGI::Manual::Cookbook` |
| Shared hosting, Apache and dependency requirements | `perldoc PETSGI::Manual::Deployment` |

The distribution bundles the CGI examples, their support files, and the X16
loader source. See [Quick Start](Quick-Start) and [X16 Readers](X16-Readers)
for the serial-card emulator and client downloads.

From the Git checkout, `make test` runs the Perl suite. Install the author
dependencies reported by `dzil authordeps --missing` before running
`make prepare`. That target tests, builds and stages the archive in
`releases/`. The release maintainer handles publication to CPAN.

## 0.002 candidate

The post-conference candidate includes 28 CGI scripts (including examples and compatibility entry points), dist.ini, cpanfile, MANIFEST.SKIP, Markdown developer/agent handoffs, HTML and templates, static portal files, client source, and tests. [Candidate tarball](https://raw.githubusercontent.com/oodler577/p5-PETSGI/cpan-0.002/releases/PETSGI-0.002.tar.gz). The release maintainer performs the PAUSE upload. Do not confuse this candidate with the latest published CPAN distribution.

The live database, cache files and emulator bundles are not part of the distribution. For downloads and test instructions see [Application Directory](Application-Directory). See [Shared Hosting](Shared-Hosting) for the manual installation layout and the next release's deployment automation plan.


[Download single-file CGI examples and deployment instructions](Single-File-Examples) — curated standalones for 0.003; includes the two file-service work-alikes.
