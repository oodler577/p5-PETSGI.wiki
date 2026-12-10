# Cursor menus

A cursor menu is a page widget shared by the Commodore BASIC renderers.
Use ordinary Perl subs to build reusable items.

    use PETSGI::Page qw(page text item cursor_menu go back);

    my $games = item(label => 'Games', to => go(page => 'games'));
    my $parent = item(label => 'Categories', to => back(page => 'categories'));
    my $description = page {
        text 'X16 FILES';
        cursor_menu({ selected => 1 }, $games, $parent);
    };

Up and Down move the selection on the machine. Enter activates the selected
row. Left Arrow and B activate the Back item. Use key to add a single
uppercase letter or digit as a shortcut. An item without a destination ends
the BASIC program. Lists can contain up to 16 items, with labels up to 37
printable ASCII characters. An empty list displays NO CHOICES and accepts
Enter or Q to exit. Use selected to set the one-based active row when
rendering a page, for example on return from a title's details.

The X16 target uses a reverse-video selection and the loader mailbox. A
list can supply previous and next destinations for arrow-key navigation
across groups of rows. PET40
and C64 render the same cursor interaction into BASIC at their respective
load addresses. Supply an action callback to their render methods. It
takes the destination name and returns BASIC statements that perform that
action for the app's transport. For a standalone test, use this action.

    action => sub { return qq{PRINT "SELECTED $_[0]":END} }

Templates add text to the same page as the menu. Use the optional
text_template keyword with a trusted Template Toolkit fragment and named
values. The fragment emits plain text through the normal page renderer.
The app owns the fragment and its path. Inline equivalent text generates
the same PRG.

## cPanel Perl Modules

Use CGI::Tiny, Dispatch::Fu, and Util::H2O::More for the base distribution.
Install Template to use text_template or enable the title-details fragment.
Install Archive::Zip where the catalog preparation command unpacks reviewed
ZIP packages. JSON::PP and Digest::SHA come with Perl. The CGI can serve a
prepared index and cached PRGs uploaded from a separate machine.

## Verified targets

The R49 X16 serial-card emulator exercised the catalog's complete
navigation and program launch. VICE C64 and PET 4032B ran the same
widget description with a local BASIC action and selected the second item
with Down and Enter. The PET40 and C64 checks exercise widget rendering
and input. Their catalog transport wiring is a separate integration.
