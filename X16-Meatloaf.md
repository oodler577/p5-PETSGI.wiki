# Commander X16 / Meatloaf (experimental)

[Server connection guide](http://89.40.31.51/x16/meatloaf/). Only the existing [conference CGI](http://89.40.31.51/cgi-bin/x16/meatloaf/conference.cgi) is listed. The Perl protocol fixtures are tested; interactive emulator and physical IEC testing are pending. No other IEC machine applications are presented as supported. As emulator support becomes testable, add a machine/interface guide and actual verified application paths.

## Developer guide

[Developing Meatloaf CGI applications](Meatloaf-CGI-Development)
covers the pinned firmware's file and full HTTP interfaces, CGI::Tiny,
read-only and writable application patterns, a stateless echo probe,
and the planned shared-database form applications. The developer
manual is available in POD on the integration branch. The protocol
fixtures and isolated Apache tests passed; actual device/overlay
tests and native form navigation remain pending.
