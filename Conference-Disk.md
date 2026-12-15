# Conference Disk (PCC Winter 2026)

The same Perl application registers HELLO, ABOUT, NOW, PCCDEMO and STATUS.
PETdisk MAX uses DIRECTORY, STAT and ranged READ operations. The X16
serialcard loader maps page requests to DIRECTORY and READ. The target
selects the BASIC load address. Static programs reside in separate trusted
target-specific roots. ABOUT uses a text_file template.

## Try it
- [PET 4032 kit](http://89.40.31.51/downloads/PETSGI-PET4032-PCC.zip)
- [X16 client kit](http://89.40.31.51/downloads/PETSGI-FILES.zip)

PET configuration: device 10, host/path
89.40.31.51/cgi-bin/pet40/petdisk-max/conference.cgi
(use your own Wi-Fi settings). Try LOAD"$",10 followed by LIST;
LOAD"HELLO",10 and RUN. Try full .PRG filename if necessary.

X16: extract the ZIP to a writable folder, launch with -serialcard and
run PETSGI-FILES.PRG. Press Return for default URL. Use arrows and Return,
R for refresh, Q for quit. Relaunch the loader after standalone programs.

## Evidence
HTTP length and 512-byte ranged reads reconstructed every PET program,
with matching byte counts and exact historical PRG bytes; NOW regenerated
after a later STAT. Physical PET hardware remains unverified.
X16 loader built and its server menu returned a 1449-byte PRG. End-to-end
emulator checking is in progress. Third-party programs are curated,
not a comprehensive catalog; CASCADE and HISTORY are from the 1983
Commodore Canada public-domain archive at
https://www.zimmers.net/anonftp/pub/cbm/pet/edu/Canada/misc/index.html.

## Source map
PETSGI::App::Conference, PETSGI::App::Demo, PETSGI::Application,
PETSGI::Context, PETSGI::Target::PET40, PETSGI::Target::X16,
PETSGI::Binding::PETdiskMax, PETSGI::Adapter::X16Files.

## Verification checkpoint (Dec 15)

204 tests in 14 files pass. VICE PET 4032 executed HELLO, ABOUT, NOW,
CASCADE and HISTORY from the HTTP-reconstructed files with the 4032 ROMs.
X16 R49 serialcard actual emulator ran the shared ABOUT and new
BIRTHDAY resource, cursor-highlight selection, Matrix from the curated
static root, STATUS.SEQ, and Left-arrow return to the directory.
Pagination tested in Perl with over 54 entries. The long-directory
emulator case still needs testing. Static programs can take over memory;
relaunch the specialized loader when finished.

The live X16 catalog source had 227 records and 16 qualifying direct
PRG entries on Dec 15. This demo uses two curated programs. Source and
license details: [SOURCES.md](https://github.com/oodler577/p5-PETSGI/blob/main/server/conference/SOURCES.md).

MEATLOAF BONUS: the X16-targeted Perl CGI is deployed at
http://89.40.31.51/cgi-bin/x16/meatloaf/conference.cgi/ .
A GET with MEATLOAF/1.0 returned a 370-byte directory with $0401 load
address and $0101 dummy links (same framing as the 662-byte reference
response from https://x16files.com/ml/). A GET for HELLO.PRG returned a
valid $0801 BASIC PRG. Actual IEC operation and HEAD handling remain
unverified. Do not use this as evidence of physical Meatloaf compatibility.

## Application authors and agents

Start with [AGENTS.md](https://github.com/oodler577/p5-PETSGI/blob/main/AGENTS.md).
See the [QuickStart](https://github.com/oodler577/p5-PETSGI/blob/main/lib/PETSGI/Manual/QuickStart.pod),
[Extending](https://github.com/oodler577/p5-PETSGI/blob/main/lib/PETSGI/Manual/Extending.pod),
[AgenticDevelopment](https://github.com/oodler577/p5-PETSGI/blob/main/lib/PETSGI/Manual/AgenticDevelopment.pod)
and [Deployment](https://github.com/oodler577/p5-PETSGI/blob/main/lib/PETSGI/Manual/Deployment.pod).
The public-interface walkthrough added BIRTHDAY.PRG in one shared
application declaration, verified the PET PRG and ran it on X16.
This was a documented-interface walkthrough, not an independent agent
trial. The code uses no AI runtime.

## Presentation

[Editable 25-slide draft](https://chatgpt.com/space/page_cb057f87b4588191a79e612e460e1209)
with speaker notes, application code, architecture and screenshots.
Export PowerPoint from the presentation UI for Google Slides import.

## Final rehearsal checkpoint

207 tests pass both from the source checkout and a fresh Dist::Zilla
scratch build. Apache configtest passed and all six existing X16 CGI
applications returned successful responses after deployment.
BIRTHDAY and the updated PCCDEMO were also run on emulated PET 4032.
The 66-resource X16 test disk exercised the 54-row asset-backed menu,
next-page navigation, previous-page navigation and R refresh via the
actual serialcard emulator. The temporary test endpoint was removed.
Meatloaf HEAD now resolves both files and directories: HELLO length 70,
directory length 370, matching the GET lengths. The actual IEC demo
still requires compatible hardware/emulator support.

[Fallback screenshots and transcripts ZIP](http://89.40.31.51/downloads/PETSGI-PCC-FALLBACK.zip).

## Conference rehearsal checklist

1. Verify network access from the presentation machine to the public IP.
2. Run PETSGI-FILES.PRG on X16 with x16net.bin, Return for default URL.
3. Select ABOUT, rerun loader, select MATRIX, then BIRTHDAY.
4. On PET, back up the original config, configure device 10, confirm
   Wi-Fi and list the directory. LOAD HELLO, NOW, CASCADE, BIRTHDAY.
   Reload NOW for a new timestamp. If necessary use full .PRG names.
5. Prepare fallback ZIP and slide deck offline before the talk.
6. Mark physical PET verification and any discovered hardware limitations
   in the wiki and slides. No claim of IEC verification yet.
