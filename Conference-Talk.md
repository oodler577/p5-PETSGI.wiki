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
