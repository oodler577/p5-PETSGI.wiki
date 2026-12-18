# Handoff checkpoint 1 - Dec 15, 2026

Deadline Wednesday evening Dec 16; PET setup Wednesday noon target.
No CPAN release. DC VM /root/projects/p5-PETSGI main and wiki checkout
/root/projects/p5-PETSGI.wiki master; deploy /var/www/petsgi.
Use Remote Desktop Commander device 62fb2876-6dc0-4e77-abff-35f1c9d17cb4.
Baseline 188 tests passed. Conference application deployed, PET HTTP
reconstruction passed including fresh NOW and static equality.
X16 files loader built and published. See [[Conference Disk]].

Next: inspect /tmp/pcc-x16-run.log and /tmp/pcc-pet-rehearsal screenshots,
finish X16 selection/refresh/program execution tests; agent-ready POD,
AGENTS.md, deployment instructions, birthday walkthrough, presentation
draft and speaker notes. Meatloaf is bonus; target is now configurable.
Reference https://x16files.com/ml/ (Brett owns it).
Do not claim physical hardware or actual IEC testing until performed.

# Handoff checkpoint 2 - Dec 15, 2026

Main commit 8ef0606 includes updated framework, agent and extension PODs,
BIRTHDAY.PRG, X16 Meatloaf CGI and generated PRG validation utility.
204 tests pass. Dist::Zilla built a scratch distribution without upload.
Existing 0.001 release archive and tag remain untouched.
See Conference Disk for exact results, links and limitations.

Emulator evidence on DC VM:
- /tmp/pcc-pet-rehearsal/{hello,about,cascade,history,now}.png
- /tmp/pcc-x16-live/{menu,about,matrix,birthday,status-back}.png
- /tmp/pcc-x16-live/{birthday,matrix,status}.log
- /tmp/pcc-live/ contains HTTP-reconstructed PRGs and config.
- /tmp/pcc-meatloaf-reference.prg, /tmp/pcc-ml-petsgi-dir.prg

Draft presentation: https://chatgpt.com/space/page_cb057f87b4588191a79e612e460e1209
Next: Brett physical PET setup, record exact firmware and commands;
confirm external reachability from Brett's network; test X16 long-list
pagination in emulator and refresh after changes; test physical PET
BIRTHDAY, update talk screenshots and claims. Meatloaf HEAD and real IEC
remain bonus, timebox. Do not alter the live X16Files reference server.

# Handoff checkpoint 3 - Dec 15, 2026

Main fc5ac2b, wiki updated. 207 source and distribution tests pass.
Actual X16 long-list next, previous and R refresh requests observed;
test fixture removed from public CGI. PET BIRTHDAY and updated PCCDEMO
ran in VICE. Meatloaf HEAD length verified (file and directory).
Fallback evidence: http://89.40.31.51/downloads/PETSGI-PCC-FALLBACK.zip
Draft presentation saved; 25 editable slides with screenshots/notes.
No CPAN release was published. Physical PET and actual X16 IEC are
the outstanding hardware-dependent items. Independent external
reachability from Brett's machine remains to be confirmed.


## X16 Files loader-4 repair (December 15)

The previously published catalog ZIP contained loader 3 and a stale
4 KiB catalog restriction. Loader 4 was rebuilt and deployed. The
catalog's review preparation and runtime share X16 validation and
honor loader version. A changed review now triggers index refresh.
The [current ZIP](http://89.40.31.51/downloads/PETSGI-X16FILES.zip)
and [X16 Files wiki](X16-Files) document the new behavior. The exact
catalog version of Rail Gunner (35,006 bytes) runs from the public CGI
through the new loader, with an exact staged SHA-256 match and title/game
screens. Ten direct titles are reviewed (seven new).

DC VM checkout: /root/projects/p5-PETSGI. Evidence and predeployment
backup: /root/projects/petsgi-evidence/2026-12-15-x16files-loader4. The next catalog
work is contiguous standalone BASIC beyond 4 KiB, ZIP packages and
assets, and any later physical serial-card checks. The conference
PETdisk MAX and Meatloaf demonstrations are otherwise unchanged.

# Handoff checkpoint — Dec 16, 2026 (Christmas Edition)

Main 106dd57, 261 tests pass. Christmas edition deployed and published:
http://89.40.31.51/downloads/PETSGI-CHRISTMAS.zip.
See [[Christmas Edition]] for capabilities, testing and constraints.
All 39 Pinball and five Carol audition files matched their manifests
and ran in R49 with 2 MiB; Jingle Bells finished and returned to hub.
Fixed the MEMTOP bank count bug in the shared bootstrap source.
Evidence and deployment backup are in
/root/projects/petsgi-evidence/2026-12-16-christmas.
The public conference and other prior client downloads remain available.
Next: Brett's physical PET setup and conference slide update tomorrow.
Do not describe physical PET or real IEC tests as complete.

# Handoff checkpoint — Dec 16, 2026 (Christmas R2 fixes)

Main 2e6ddab; 268 tests. User reported flicker and scratchy audio.
Root cause of video flicker was CHROUT ISO mode switches on each
resident loader request, which cleared the display. Fixed and visually
verified during an actual 39-file installation; all hashes matched
and Pinball reached PLAY READY. The newly generated Jingle and Carol
triangle-wave melodies reduce high-frequency energy; original rock
audition remains selectable, unchanged. User confirmed R49 overlay,
8 MHz and 2 MiB. Native audio playback on the user's Windows emulator
still needs testing. Christmas hub retains Luke reading; extra
philosophical labels were removed. R2:
http://89.40.31.51/downloads/PETSGI-CHRISTMAS-R2.zip
Evidence: /root/projects/petsgi-evidence/2026-12-16-christmas-r2.


### December 16 audio update

User confirmed Pinball loaded and game music is clean. R3 is an audio-only
CGI update; R2 ZIP remains the client. Both standalone music routines now
poll clocks instead of WAI. Actual R49 playback, navigation, rock install
and Q return passed locally; 271 assertions passed. User listening test
on Windows still pending. Repo commit 6186af4. See Christmas-Edition.

# Handoff checkpoint — Dec 16, 2026 (conference talk and agent guidance)

Brett confirmed Santa's Good List and its screenshot; the editable
conference deck now includes it as slide 22. The 26-slide text-only
version is deployed at /cgi-bin/x16/serialcard/talk.cgi and available
as http://89.40.31.51/downloads/PETSGI-TALK.zip. Source is the JSON and
CGI documented in [[Conference Talk]], with a reusable deck_screen
reader helper. New loader differs only in its default CGI URL.
Tested all slide PRGs for proper load addresses/link chains and complete
navigation model; full suite 587 assertions. See
/root/projects/petsgi-evidence/2026-12-16-talk for evidence and backup.
The project now explicitly documents human-directed AI-assisted app
development in AGENTS.md, AgenticDevelopment POD and
[[Agent Assisted Application Development|Agent-Assisted-Application-Development]].
Hardware PET/IEC checks remain distinct from emulator checks.

Final checkpoint: main 9cf98b2, live application and ZIP verified in
R49 serialcard with larger 40x30 slide text and an 80x60 highlighted
TOC. Final evidence in the talk checkpoint's final/ directory;
test-talk-result is 0 and test-talk.log says PASS. Existing loaders
were not altered. The editable deck is the PETSGI presentation in
ChatGPT (26 slides, slide 22 Santa screenshot). The text transcription
is in server/x16/apps/talk/slides.json; keep both synchronized if the
human changes the talk.

### Dec 16 — syntax-highlighted presentation
Main 08bb566: preformatted gained optional Perl/BASIC language metadata,
a small semantic display lexer and X16 palette. Nine code examples
highlighted, with all 26 slide responses checked and 607 assertions
passing. Actual R49 screenshots and successful navigation/quit
transcript in /root/projects/petsgi-evidence/2026-12-16-talk-highlight.
Live CGI updated; no client rebuild required. See [[Conference Talk]].

### Dec 16 — application anatomy and app-specific welcome screens
Main 57ee52b. Both talks are now 27 slides; slide 14 explains the client
ZIP/CGI pairs, slide 23 is Santa. All ten native launchers rebuilt from
common loader.p8 and configure-loader.pl: Enter/URL edit/Quit, local
intro/title/motif/palette, no splash on later page requests. All ten
reached their default CGI in actual R49, TOC selected slide 14; Q without
staging a response and alternate HTTP URL execution verified.
667 assertions passed. All current ZIPs and PRGs republished and
byte-compared over HTTP from DC VM; older fallback bundles preserved.
See [[Application Anatomy]] for links and agent guidance.
Durable logs, screenshots, package script and previous download backups:
 /root/projects/petsgi-evidence/2026-12-16-welcome
No additional Apache settings required. Windows acceptance and physical
PET/IEC testing remain open.

### Dec 16 — synchronized talk for live switching
The editable conventional talk was saved with numbers 01/27–27/27 and
nine syntax-highlighted Perl/BASIC examples using the same lexer roles
as the X16. Compared all 27 titles, text, code and numbers against
slides.json, and confirmed the deployed JSON matches the repo SHA-256.
The conventional cover includes the X16 cover author/date; the Santa
screenshot remains conventional-only. The X16 277-assertion talk test
passed. Use T and numbered TOC on X16, or type the slide number in
PowerPoint presentation mode. No loader or server changes necessary.

### Dec 16 — guestbook, CGI licensing, payload and asset slides

Main 5ed5f25; new public [[Christmas Guestbook]] client/CGI using the
existing form-capable loader with native festive UI and SQLite. Actual
R49 successful signed request with returned postcard and list reload.
All 17 distributed CGI scripts have complete MIT headers; library and
third-party asset licenses remain unchanged. Dist::Zilla build inspected,
all 17 included; no new CPAN release or upload.
Both conference decks now 29 slides; payload and package workflow are
15 and 16, X16 demo 24 includes guestbook, Santa screenshot 25.
Compared every title/text/code/number, 29 live valid PRGs, real X16
selection and rendering of the two added slides. All 795 assertions
passed. Guestbook ZIP and screenshots published, previous clients
untouched. Evidence and backups: /root/projects/petsgi-evidence/2026-12-16-guestbook.
Windows acceptance and physical PET/IEC testing remain open.


### Dec 18 — final 50-minute presentation

Both decks now have 39 corresponding slides, with slides 23–38 optional and slide 39 listing 16 direct CGI links. The X16 text deck is deployed; photos and actual CGI landing-page captures remain in the conventional presentation. The writable PET Santa Windows beta 0.1.0-beta.2 passed CI; physical PETdisk MAX writes remain unverified. Full suite: 1,051 assertions passed. See [[Conference Talk]].
