# Perl128 0.03 for the Commodore 128

[Live software distribution](https://petsgi.org/perl128.cgi) ·
[Official Perl128 0.03 release](https://github.com/oodler577/perl128/releases/tag/v0.03) ·
[Perl128 wiki](https://github.com/oodler577/perl128/wiki) ·
[p8vi upstream](https://github.com/p8ug/p8vi)

PETSGI distributes files, not remotely executed Perl. The independent
Perl128 source interpreter, POD viewer and TAP runner execute natively on
the C128. p8vi 0.7.0 is an optional independent editor. No change to
Meatloaf firmware or PETSGI protocols is needed.

## Native Meatloaf menu and downloads

Start in native C128 BASIC (normally 40 columns; the menu supports the
current 40/80 selection). For Meatloaf on device 8:

```basic
LOAD"HTTP://PETSGI.ORG/PERL128.CGI",8
RUN
```

The menu offers Perl128, perldoc, prove, the two editors, setup help and
editor instructions. Use D to change the IEC unit; substitute your actual
Meatloaf device number in every direct LOAD. For a particular PRG, choose
one of these commands and then RUN:

```basic
LOAD"HTTP://PETSGI.ORG/PERL128.CGI/PERL128.PRG",8,1
LOAD"HTTP://PETSGI.ORG/PERL128.CGI/PERLDOC128.PRG",8,1
LOAD"HTTP://PETSGI.ORG/PERL128.CGI/PROVE128.PRG",8,1
LOAD"HTTP://PETSGI.ORG/PERL128.CGI/P8VI-C128.PRG",8,1
LOAD"HTTP://PETSGI.ORG/PERL128.CGI/P8VI-C128X.PRG",8,1
```

HTTPS is available at the public server with a trusted certificate; HTTP
is retained without redirect for vintage clients. The examples use HTTP
for maximum compatibility. Only load executable code from trusted URLs.
Verified shortcodes are listed live on the catalog; do not assume an
unregistered shortcut works.

## Complete development environment

| Download | Contents |
|---|---|
| [kit.d71](https://petsgi.org/perl128.cgi/kit.d71) | Complete 1571 disk including p8vi and supporting font |
| [kit.d81](https://petsgi.org/perl128.cgi/kit.d81) | Complete 1581 disk including p8vi and supporting font |
| [perl128.d71](https://petsgi.org/perl128.cgi/perl128.d71) | Unmodified official 1571 image |
| [perl128.d81](https://petsgi.org/perl128.cgi/perl128.d81) | Unmodified official 1581 image |
| [perl128-kit.zip](https://petsgi.org/perl128.cgi/perl128-kit.zip) | Both kits, original upstream release ZIP, standalone downloads and notices |
| [SHA256SUMS](https://petsgi.org/perl128.cgi/SHA256SUMS) | PETSGI distribution file digests |
| [perl128-SHA256SUMS](https://petsgi.org/perl128.cgi/perl128-SHA256SUMS) | Unmodified upstream release checksums |

Use a writable copy on Meatloaf's local storage, VICE x128, or transfer the
disk image to real media with your disk-image transfer hardware/software.
For example, with an OpenCBM-compatible IEC adapter such as ZoomFloppy,
[imgcopy](https://opencbm.trikaliotis.net/opencbm-23.html) can write a
disk image to the corresponding physical drive. Run only the appropriate
line on your PC; **this overwrites the disk at unit 8**. Use blank/spare
media and verify the selected device:

```sh
imgcopy kit.d71 8
imgcopy kit.d81 8
```

For p8vi 0.7.0, put the writable local kit on unit 8 and Meatloaf on a
different unit (e.g. 10). In native C128 BASIC:

```basic
LOAD"PERL128.PRG",8,1
RUN
```

At the perl128> prompt:

```text
perl -v
perl -e 'print 42;'
perl demo.pl Brett
perldoc -f print
prove -v basic.t
screen 80
screen 40
quit
```

The 0.03 chainloader uses ABI 3. Keep all three exact matching canonical
names PERL128.PRG, PERLDOC128.PRG and PROVE128.PRG on the boot disk;
renaming old executables does not work. A directly loaded PRG is not a
complete installation. The original boot drive stays the executable
source for chainloading. Only basic.t, args.t and version.t are the
positive TAP examples; other fixtures deliberately exercise failure paths.

## Edit ASCII Perl source with p8vi

After quitting Perl128, from the same writable local disk:

```basic
LOAD"P8VI-C128.PRG",8,1
RUN
```

Use P8VI-C128X.PRG for the bank-1 editor, with oscii.fnt on disk. The
hardware 40/80 DISPLAY key selects the screen. Press the physical ESC
key for normal mode. Use the dedicated unshifted colon key (not the PC
Shift+semicolon combination). Type each command in lowercase and press RETURN:

```text
:e hello.pl
:set ascii
:set lf
```

Press i, type print 42;, then press ESC to leave insert mode. Confirm
the INSERT indicator disappears. RUN/STOP is an alternate escape key in
p8vi; normal physical ESC behavior is documented upstream. Save with :w
and wait for filename/byte-count confirmation, then quit with :q.
The smaller C128 build also supports :@$ to inspect the disk directory;
C128x omits it. In BASIC, DIRECTORY should show hello.pl as SEQ.
Keep free space for p8vi.tmp. Never run Perl128 over unsaved editor data;
both can use bank 1. Source is ASCII SEQ, with LF or other supported line
endings, no PRG header or BOM, up to 8191 bytes.

Load Perl128 from the kit again and enter perl hello.pl. The terminating
semicolon is required in this release; say is not yet supported.

For more editor commands see the [official quickstart](https://github.com/p8ug/p8vi/blob/v0.7.0/docs/QUICKSTART.md).
The official C128/C128x release contains PRGs and OSCII font; no separate
configuration file is required.

## Provenance and evidence

The catalog lists file sizes, full SHA-256 hashes and license notices.
Perl128 is Artistic-1.0-Perl OR GPL-1.0-or-later, with cc65 notices.
p8vi 0.7.0 is 0BSD. The original ZIP, individual PRGs and original disk
images match the official v0.03 upstream hashes. The enhanced kits
contain identical native programs and their original documentation and
TAP fixtures, with the editor files and two additional ASCII examples.

The PETSGI [source/reproducibility guide](https://github.com/oodler577/p5-PETSGI/blob/main/docs/PERL128-DISTRIBUTION.md)
describes the pinned fetch, disk verification and deployment tools.
Plain HTTP and TLS response integrity can be tested independently from
emulator execution. Physical C128/Meatloaf behavior remains for hardware
verification. No custom ROM or emulator is required to use local disks.

On December 23, 2026, all 42 public downloads passed GET, HEAD and
range/hash checks on both HTTP and HTTPS. Stock VICE x128 verified 40/80
menu navigation, chainloading, standalone utilities and cross-device
source access. The host replay of Meatloaf's range reads verified all
files' data sectors in both official and enhanced disk formats. At that
time PERL128MENU, PERL128 and P8VI128 were the verified ML: aliases;
the catalog's list is authoritative for subsequent verification.
