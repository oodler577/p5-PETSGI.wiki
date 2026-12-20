# Page DSL and Response Sources

| Perl keyword | Meaning |
| --- | --- |
| `page { ... }` | Build one page description for a target renderer |
| `text STRING` | Append a line. The current builder accepts up to 70 printable ASCII characters |
| `text_file(PATH, NAME => VALUE)` | Append each line from a local text file, replacing named `{{NAME}}` fields |
| `menu(KEY => [LABEL, DESTINATION], ...)` | Show a keyboard menu. Keys are uppercase letters or digits. An item with just a label ends the BASIC page |
| `go(page => NAME)` | Name the next executable page at the current CGI |
| `back(page => NAME)` | Return to the specified parent. Use it as the destination of the B menu item. The X16 page accepts both B and cursor-left. |

    page {
        text 'PETSGI PROGRAM CATALOG';
        menu(
            '1' => ['X16 FILES - SYSTEMS', go(page => 'systems')],
            'Q' => ['QUIT'],
        );
    }

The catalog uses the existing keywords for category, directory, program choice,
and Back. A page handler can instead return the bytes from
`PETSGI::Target::X16::prg_file(PATH)` to serve a vetted prebuilt BASIC PRG.
This is a target API. The `basic_stub` response is handled by the X16 CGI and
loader so the application DSL can keep expressing destinations as pages.


## Numbered BASIC heredocs (0.003)

For native BASIC, obtain the target's program builder via
`$ctx->basic_program`. Consecutive numbered statements can be written
directly as a single-quoted heredoc:

```perl
my $p = $ctx->basic_program;
$p->lines(<<'ENDBASIC');
10 PRINT "HELLO FROM PERL"
20 GET K$:IF K$="" THEN 20
30 END
ENDBASIC
return $p;
```

Quote the delimiter to preserve BASIC dollar signs. Use a closing delimiter
at column one for Perl 5.16 compatibility. Blank lines, indentation, LF
and CRLF are accepted. Each nonblank record needs an explicit line number
and separator; duplicate or invalid numbers and malformed records reject the
whole block before insertion. Use `line()` for individual dynamically
generated statements, and `sprintf <<'ENDBASIC', ...` for validated values
in longer trusted templates. `lines()` without arguments remains an array
accessor; the legacy array-reference setter also remains. This is not a
full BASIC syntax validator or a new dialect.

The 0.003 refactor preserves old generated PRG bytes across 33 deterministic
fixtures spanning PET, IEC and X16 serialcard/Meatloaf applications.
