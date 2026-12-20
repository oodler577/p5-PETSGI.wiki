# Human-directed, agent-assisted application development

PETSGI is intended to make agent-assisted application development
productive while retaining human control. A human describes the user
experience, platform, data, requirements, and acceptance conditions.
The agent tackles tedious Perl, native program generation, validation,
tests and deployment. Source should remain clear and modifiable by
humans. No AI runtime service is required.

## What agents should read first

- [AGENTS.md](https://github.com/oodler577/p5-PETSGI/blob/main/AGENTS.md):
  workflow, layer boundaries and acceptance checklist.
- [QuickStart](https://github.com/oodler577/p5-PETSGI/blob/main/lib/PETSGI/Manual/QuickStart.pod),
  [Keywords](https://github.com/oodler577/p5-PETSGI/blob/main/lib/PETSGI/Manual/Keywords.pod),
  [Cookbook](https://github.com/oodler577/p5-PETSGI/blob/main/lib/PETSGI/Manual/Cookbook.pod),
  [Deployment](https://github.com/oodler577/p5-PETSGI/blob/main/lib/PETSGI/Manual/Deployment.pod),
  [Extending](https://github.com/oodler577/p5-PETSGI/blob/main/lib/PETSGI/Manual/Extending.pod),
  [AgenticDevelopment](https://github.com/oodler577/p5-PETSGI/blob/main/lib/PETSGI/Manual/AgenticDevelopment.pod).
- [[Platforms and Access]], [[Capabilities and Tested Platforms]],
  [[CGI and Wire Specification]], and [[Conference Handoff]].
- Read source and tests for the checked-out revision, not just a wiki
  description. Treat beta APIs and setup as subject to change.

## Choose a working example

| Application kind | Example | Reusable concepts |
|---|---|---|
| Native executable page/virtual disk | [[Conference Disk]] | Resource registration, directories, templates, target-specific BASIC, byte/range reads |
| Text proxy or documentation | [[X16 Readers]] | reader, section, preformatted, pagination, content menus |
| Catalog/loader | [[X16 Files]] | Filtered catalog, existing program bytes, audited downloads |
| Themed app and assets | [[Christmas Edition]] | Native theme, cursor menu, multi-file manifest, progress |
| Guestbook / append-only shared records | [[Christmas Guestbook]] | Bounded form, cursor list, POST, SQLite and retry idempotency |
| Editable records | [[Santa Good List]] | Forms, POST, validation, SQLite, two checks, no deletion |
| Slide deck or guided tour | [[Conference Talk]] | Editable JSON, linear navigation, TOC, native presentation screen |

## Prompt to give your agent

```
Using the checked-out PETSGI repository, read AGENTS.md, current POD,
the relevant CGI example, target renderer, access binding, loader and
tests. I will state the exact desired UX and target/access combination.
Make a small plan and acceptance criteria before coding.

Keep the CGI entry point recognizable as a Perl application, use
existing DSL keywords and keep presentation, response sources,
platform-specific rendering and access method separate. New general
keywords require documented semantics, test coverage, and an explicit
list of supported targets. Use only necessary dependencies that are
reasonable for a shared-hosting Perl user.

Keep application code and data understandable and editable by a human.
Confirm real HTTP headers, Content-Length, PRG start/line linkage,
memory limits, navigation and rendering in the actual target emulator.
Do not claim untested hardware compatibility. Supply a runnable ZIP
with matching driver, default URL, app-specific welcome screen,
install/run instructions, tests,
limitations and evidence. Update repo POD/AGENTS.md and wiki, and
create a handoff checkpoint. Ask before deploying unless authorized.
```

The programmer reviews the result and makes decisions; an agent should
ask about ambiguity rather than inventing requirements. Plan for other
targets by separating their semantic models from concrete renderers.

## Build an app-specific X16 welcome screen

See [[Application Anatomy]] for the client ZIP/CGI pairing. Add a profile
in client/x16/serialcard/configure-loader.pl and a Makefile target,
reusing loader.p8. Choose title, descriptions, motif and palette with the
human. The default points to the matching CGI. Native pages after Enter
are generated server-side; do not bake app logic into the splash.
Test Return, U (editable HTTP destination), Q/Escape and subsequent
navigation; preserve the selected transport's tested limits. Distribute
a new matching ZIP when the local welcome changes. Do not assume this
X16 client UI is available on PET or IEC devices.

New CGI entry points in the distribution use the MIT notice from the existing scripts. Preserve third-party notices and the framework license.


For PETSGI 0.003 and later, use `$p->lines(<<'ENDBASIC')` to append
numbered BASIC blocks (see [Page DSL and Response Sources](Page-DSL-and-Response-Sources)).
Use explicit `sprintf` arguments for validated dynamic data. Prefer the
higher-level Page DSL where it expresses the intended application, and
verify byte equivalence when converting an existing native renderer.
