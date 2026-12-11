# PETSGI 0.001 beta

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
