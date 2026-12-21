# PETSGI beta — 0.003

See [MetaCPAN](https://metacpan.org/dist/PETSGI) for the latest published
release. Version 0.002 is the post-conference CPAN release; 0.003 adds
native Meatloaf experiments, numbered BASIC heredocs, curated standalone
CGIs and shareable device overviews. Beta interfaces and application
setup may change between releases.

| Manual | Read it locally |
| --- | --- |
| Framework introduction | `perldoc PETSGI` |
| Offline program and upload-only starter | `perldoc PETSGI::Manual::QuickStart` |
| Page, navigation and reader keywords | `perldoc PETSGI::Manual::Keywords` |
| Recipes | `perldoc PETSGI::Manual::Cookbook` |
| Deployment | `perldoc PETSGI::Manual::Deployment` |
| Meatloaf wire protocol and applications | `perldoc PETSGI::Manual::Meatloaf` |
| Extension points | `perldoc PETSGI::Manual::Extending` |
| Human-directed development | `perldoc PETSGI::Manual::AgenticDevelopment` |

The source distribution includes CGI scripts, supporting data, client
sources, dist.ini, cpanfile, MANIFEST.SKIP, HTML and templates, device
catalog and application inventory, tests, and developer handoffs.
Live databases, caches, emulator runtime ZIPs and Wi-Fi credentials
are not part of it. DBI and SQLite remain optional.

See [Network Devices](Network-Devices) and [Application Directory](Application-Directory)
for downloads and native evidence, and [Single-File Examples](Single-File-Examples)
for 28 reviewed upload-only applications and their reproducible builder.
The general-purpose single-file generator is planned, not released.

From the Git checkout, `make test` runs the Perl suite. Install the
author dependencies reported by `dzil authordeps --missing` before
running `make prepare`, which tests and stages the archive under
releases/. The release maintainer handles tagging and PAUSE upload;
use MetaCPAN to determine publication status.
