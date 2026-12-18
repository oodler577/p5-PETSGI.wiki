# Conference talk (on the X16!)

The December 18, 2026 presentation is itself a PETSGI application:
39 slides, text and Perl/BASIC examples only, with timed hardware and emulator demos, application anatomy, payload and package limits, and direct CGI references. No AI runtime or images.

**[Download PETSGI-TALK.zip](http://89.40.31.51/downloads/PETSGI-TALK.zip)**.
Extract both PRG and matching x16net.bin into a writable directory.
Use R49 serial/network overlay with -serialcard, 8 MHz and 2 MiB banked
RAM. Start PETSGI-TALK.PRG and press Return on the application welcome to Enter the default
[CGI URL](http://89.40.31.51/cgi-bin/x16/serialcard/talk.cgi).

- Welcome: Return Enter, U edit the URL, Q/Escape quit before connecting.
- N next, P/B/Left previous; T table of contents, Q quit.
- Contents: Up/Down highlight, Return opens, B/Left back, Q quit.
- The deck uses 40x30 native text for legibility and an 80x60 TOC.
- Each navigation loads and immediately runs server-generated BASIC.
  TOC uses a 4,251-byte text-label/route asset; no pictures.

Source: [talk.cgi](https://github.com/oodler577/p5-PETSGI/blob/main/cgi-bin/x16/serialcard/talk.cgi),
[editable slides.json](https://github.com/oodler577/p5-PETSGI/blob/main/server/x16/apps/talk/slides.json),
[adaptation guide](https://github.com/oodler577/p5-PETSGI/blob/main/docs/TALK.md).
The reader DSL's new deck_screen helper uses reader, section,
preformatted, reader_menu and the existing X16 CGI transport.
Limit 54 slides and 26 body/heading rows per screen; overflow is an
explicit error. It is X16 loader-4 only; other targets are future work.

All 39 current slide renderings passed size, load-address, layout, navigation and TOC focus tests. Earlier live HTTP and emulator checks are recorded below.
The presentation screenshot used in the conventional deck was confirmed
by Brett. The text-only deck contains no screenshot data. See
[[Agent Assisted Application Development|Agent-Assisted-Application-Development]] and [[Conference Handoff]].

## Evidence (December 16)

Main commit 9cf98b2. The actual R49 emulator (8 MHz, 2 MiB, serialcard)
ran the new ZIP. Verified cover, next twice, previous, TOC focus, selected
slide, TOC jump to Santa, left back and Q returning to READY. Captured
the final 40x30 slide and 80x60 color-highlighted TOC screenshots in
/root/projects/petsgi-evidence/2026-12-16-talk/final. Full suite passed
587 assertions; focused deck/reader suite passed 283 assertions after
the final screen-mode adjustment. The Windows launcher and real hardware
remain for Brett's own acceptance. No existing downloadable PRG was
replaced, and no Apache configuration change was needed.

## Native syntax highlighting

The nine Perl and BASIC examples are now syntax-highlighted on the
native black screen: cyan keywords/API names, green strings, light-blue
variables, yellow numbers and light-gray comments. Source characters,
indentation and wrapped spans are preserved. Annotate a JSON code block
with "language": "perl" or "language": "basic"; the Perl DSL equivalent
is preformatted($code, language => 'perl'). Unannotated data, raw bytes
and HTTP examples remain plain. The simple display lexer produces
semantic spans; only the X16 deck renderer currently colors them. It is
not a full Perl or BASIC parser.

[Actual BASIC screenshot](http://89.40.31.51/downloads/talk/basic.png)
and [actual Perl screenshot](http://89.40.31.51/downloads/talk/perl.png).
Verified live in R49; all 26 PRG responses still pass link-chain checks,
and the full suite passed 607 assertions. The original ZIP is unchanged.

## Application anatomy and new welcome (December 16, 2026)

Slide 14 in both the conventional deck and X16 deck explains the client
ZIP and corresponding CGI using Santa's Good List. The new talk ZIP
contains its app-specific native welcome screen; download it again.
The Santa screenshot in the conventional deck is now slide 23.
The title/description and destination are local to the launcher, while
the subsequent 27 slides remain server-generated.
[Welcome screenshot](http://89.40.31.51/downloads/welcome/talk.png),
[actual slide 14](http://89.40.31.51/downloads/welcome/anatomy.png).
See [[Application Anatomy]]. Main 57ee52b; the 27-item TOC was traversed
using the actual R49 emulator to select and display slide 14. All ten
launchers opened their default apps; 667 assertions passed.

## Switching presentations during the talk

The conventional presentation now displays the matching 01/27 to 27/27
slide numbers and syntax-highlighted, editable dark code panels. Its
content, including the cover author/date, matches the 27 X16 slides.
The conventional Santa screenshot is intentionally absent from the
text-only X16 version. On X16 press T for contents, select the matching
number and press Return; use N/P to continue. In PowerPoint slideshow
mode type the matching number and press Enter. This is manual switching,
not automatic synchronization of playback position. No new client ZIP
is needed for this update.

## Previous 29-slide conference deck (December 16)

Immediately after slide 14 (application anatomy):
- Slide 15, How Big Can a Response Be? Current loader 4 budgets:
  4,096-byte resident BASIC, 38,657-byte reviewed standalone stub,
  524,288 bytes per data asset, 254-byte encoded form body.
- Slide 16, When a PRG Needs More Files: reviewed manifest, native installer,
  device-8 transfers, progress and entrypoint launch. The 39-file Christmas
  Pinball package illustrates the workflow.
- Slide 24 includes the [[Christmas Guestbook]] demo; Santa is now slide 25.

Both presentations have matching 01/29–29/29 numbers and identical text,
titles, and code, with the conventional Santa screenshot retained only in
the conventional deck. Press T for the numbered X16 TOC, select the matching
number, Return, and N/P to move. The same client ZIP works; no new loader is
needed. All 29 live PRGs checked; native emulator selected slides 15/16.
[Payload limits](http://89.40.31.51/downloads/talk/payload.png) |
[Multi-file packages](http://89.40.31.51/downloads/talk/assets.png) |
[29-slide contents](http://89.40.31.51/downloads/talk/toc-29.png).


## Current 39-slide conference deck (December 18)

The [conventional presentation](https://chatgpt.com/space/page_034a19fd6800819195dd34c7abdc5657) and X16 text companion have corresponding titles and numbering. The conventional deck contains actual browser landing-page screenshots and hardware photos; the X16 version substitutes compact text and direct URLs.

- Slides 1–17: overview; 18–19: X16 serialcard and Santa; 20: PET 4032/PETdisk MAX and integrated modified VICE device; 21: direct CGI browser demo; 22: Q&A.
- Slides 23–38: optional technical and browser reference; 39: all 16 CGI links.
- Plan: 20 minutes overview, 10 X16, 10 PET, 5 browser, 5 Q&A/contingency.
- Use existing PETSGI-TALK.zip; no new loader needed. The updated server-side slide source is deployed.
- Version 0.1.0-beta.2 of modified VICE provides the writable PET Santa demo via PETSGI-SANTA-WRITE.bat. Physical PETdisk MAX writes are not yet verified.

Deck tests: 397 assertions; full suite: 1,051 assertions passed. Branch pet-santa-writes, commit 202fb31.
