# X16 readers

Unpack a ZIP into a writable folder, or download the PRG and the shared
[x16net.bin](http://89.40.31.51/downloads/x16net.bin) into that same folder.
Start the R49 serial-card emulator with the PRG and press Enter at the
default URL.

| PRG | ZIP with x16net.bin | Contents |
| --- | --- | --- |
| [PETSGI-WIKIPEDIA.PRG](http://89.40.31.51/downloads/PETSGI-WIKIPEDIA.PRG) | [PETSGI-WIKIPEDIA.zip](http://89.40.31.51/downloads/PETSGI-WIKIPEDIA.zip) | Live English Wikipedia, section contents, paging, and followable internal links. |
| [PERLDOC.PRG](http://89.40.31.51/downloads/PERLDOC.PRG) | [PERLDOC.zip](http://89.40.31.51/downloads/PERLDOC.zip) | Installed documentation for PETSGI, Dispatch::Fu, and Util::H2O::More. |
| [PETSGI-READINGS.PRG](http://89.40.31.51/downloads/PETSGI-READINGS.PRG) | [PETSGI-READINGS.zip](http://89.40.31.51/downloads/PETSGI-READINGS.zip) | Attributed readings and project commentary on Rerum Novarum and Magnifica Humanitas. |

Use Up and Down to select, Enter to open, and Left or B to return. Reader
pages also accept N, P, and C for Next, Previous, and Contents. Wikipedia
offers L for links in the current section and starts with three seed
articles. Its source section includes the article's revision, history,
and license.

The X16 loaders share protocol 4. Each build has its own default CGI URL.
They can stream data assets through a 4 KiB buffer to a 512 KiB file on
device 8. Small tokenized BASIC pages continue to execute immediately.

The Perl DSL uses reader, section, and preformatted for documents
independent of their input source. The X16 renderer lays out the screen
and preserves the case and indentation of code. The same app structure can
describe a document for another target renderer.

- [Build, deploy, DSL, and wire details](https://github.com/oodler577/p5-PETSGI/blob/main/docs/READERS.md)
- [Rerum Novarum](https://www.vatican.va/content/leo-xiii/en/encyclicals/documents/hf_l-xiii_enc_15051891_rerum-novarum.html)
- [Magnifica Humanitas](https://www.vatican.va/content/leo-xiv/en/encyclicals/documents/20260515-magnifica-humanitas.html)


## 80×60 layout

The protocol 4 readers use 78 columns and up to 54 rows for the page body.
Navigation sits on row 59. Long lists can show 54 choices at once.
The same PRGs and x16net.bin can open the new server-rendered pages.

- [Wikipedia long article](http://89.40.31.51/screenshots/wikipedia-fullscreen.png)
- [Wikipedia section links](http://89.40.31.51/screenshots/wikipedia-links.png)
- [POD code showing case and indentation](http://89.40.31.51/screenshots/pod-fullscreen.png)
