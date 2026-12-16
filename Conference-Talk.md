# Conference talk (on the X16!)

The December 18, 2026 presentation is itself a PETSGI application:
26 slides, text and Perl/BASIC examples only, including the Santa Good
List slide and three bonus access-method slides. No AI runtime or images.

**[Download PETSGI-TALK.zip](http://89.40.31.51/downloads/PETSGI-TALK.zip)**.
Extract both PRG and matching x16net.bin into a writable directory.
Use R49 serial/network overlay with -serialcard, 8 MHz and 2 MiB banked
RAM. Start PETSGI-TALK.PRG and press Return to accept the default
[CGI URL](http://89.40.31.51/cgi-bin/x16/serialcard/talk.cgi).

- N next, P/B/Left previous; T table of contents, Q quit.
- Contents: Up/Down highlight, Return opens, B/Left back, Q quit.
- The deck uses 40x30 native text for legibility and an 80x60 TOC.
- Each navigation loads and immediately runs server-generated BASIC.
  TOC uses a 2,834-byte text-label/route asset; no pictures.

Source: [talk.cgi](https://github.com/oodler577/p5-PETSGI/blob/main/cgi-bin/x16/serialcard/talk.cgi),
[editable slides.json](https://github.com/oodler577/p5-PETSGI/blob/main/server/x16/apps/talk/slides.json),
[adaptation guide](https://github.com/oodler577/p5-PETSGI/blob/main/docs/TALK.md).
The reader DSL's new deck_screen helper uses reader, section,
preformatted, reader_menu and the existing X16 CGI transport.
Limit 54 slides and 26 body/heading rows per screen; overflow is an
explicit error. It is X16 loader-4 only; other targets are future work.

All 26 HTTP slide responses checked for correct BASIC load address and
linked lines. Tests cover every slide's navigation and TOC focus.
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
