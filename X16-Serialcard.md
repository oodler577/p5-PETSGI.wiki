# Commander X16 serialcard

[Server connection guide and every CGI / ZIP / PRG](http://89.40.31.51/x16/serialcard/).

Use a physical Serial & ESP32 Network Card or the R49 serial-network overlay in [X16 For All Time](https://github.com/retrodores/x16-for-all-time/releases). Download [all X16 demo clients](http://89.40.31.51/downloads/PETSGI-X16-ALL.zip). Extract the desired app ZIP, start its PRG with the corresponding x16net.bin in a writable file root, and press Return at the welcome page. U permits changing the CGI endpoint. For command-line use:

    x16emu -rom rom.bin -serialcard -fsroot . -prg PETSGI-X16.PRG -run

The serial-card overlay is emulator tested. Physical card interoperability is a separate test. For self-hosting use plain HTTP and exact binary Content-Length. Only connect to trusted executable BASIC sources.
