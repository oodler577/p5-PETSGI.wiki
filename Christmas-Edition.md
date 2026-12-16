# Christmas Edition 2026

[Download PETSGI-CHRISTMAS.zip](http://89.40.31.51/downloads/PETSGI-CHRISTMAS.zip)
or [PETSGI-CHRISTMAS.PRG](http://89.40.31.51/downloads/PETSGI-CHRISTMAS.PRG)
with the matching [x16net.bin](http://89.40.31.51/downloads/x16net.bin).

Use X16 For All Time, R49 networking overlay, -serialcard, 65C02 at 8 MHz,
2048 KiB banked RAM. Extract into a new writable folder and Run once.
Press Enter at the URL prompt. Up/Down, Enter; Left/B returns when available.

[Christmas menu in R49](http://89.40.31.51/catalog/evidence/christmas-menu.png) |
[Pinball running in R49](http://89.40.31.51/catalog/evidence/christmas-pinball.png) |
[Jingle Bells in R49](http://89.40.31.51/catalog/evidence/christmas-music.png)

## What works

- Christmas 80x60 native BASIC menu, red/green header, yellow highlight,
  green tree, Christmas greeting and Luke 2:10-14.
- Space CmdrX16 Christmas Pinball: 39 files, 742,538 bytes total, including
  the unaltered 35,242-byte startup PRG and original notices. All files
  matched SHA-256 after installation from the live CGI. Game reported
  PLAY READY; F2 and Space exercised. Z and / flip, M toggles music, Q/Esc exits.
- Jingle Bells: rendered from Perl as tokenized R49 PSGPLAY BASIC.
  Completed playback with captured nonzero audio; Left returned to home.
- Carol of the Bells: existing native rock audition, five files, 91,993
  bytes total, exact digest matches, PLAY and DONE observed. Q returns to BASIC.
- Rail Gunner and catalog pages reuse reviewed direct PRG handlers.
- Nativity paraphrase, Rerum Novarum and Magnifica Humanitas references.

Tests ran against the live DC VM Apache CGI using the actual networking
emulator from the DC VM. External reachability from a separate network
still depends on Brett's test. The Pinball transfer took roughly 2–3 minutes,
and the emulator screen was black during parts of the file transfer.
After a standalone game, restart PETSGI from the original directory.
The package is installed in a new directory on writable device 8.

## Framework and shared hosting

The new keywords in PETSGI::Page are theme, heading, rule and status.
They provide optional presentation roles with ordinary printable text
fallback on PET and C64. The opt-in festive X16 cursor-menu renderer
consumes them; old renderers retain their existing behavior. Music is
an X16-specific application renderer, not a cross-target sound keyword.

PETSGI::App::X16Catalog exposes reusable query-parameter handlers and
PETSGI::App::X16Package provides a reviewed manifest-based flat package
installer. Each immutable request selects one allowlisted asset or
startup PRG, checked against a SHA-256 digest. The loader stages files with
DOS status checks, and releases its reserved basic space before starting
a reviewed standalone program. An important fix preserves both X and Y
and A (bank count) across R49 KERNAL MEMTOP calls; earlier published
conference loaders are left intact. New Christmas ZIP includes this fix.

CGI/Apache setup and core dependencies are unchanged. Archive::Zip is
optional for offline package preparation, not a CGI runtime dependency.
No general ZIP catalog crawling, nested directories, resume across
restarts, or automatic return from standalone programs. Per asset limit
512 KiB, interactive page limit 4 KiB, reviewed stub limit 38,657 bytes.

Source and preparation:
[docs/CHRISTMAS.md](https://github.com/oodler577/p5-PETSGI/blob/main/docs/CHRISTMAS.md).
See also the Perl keyword and cookbook POD. No release uploaded to CPAN.
