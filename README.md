# www-mechanize

Walks through web sites from a [Strada](https://github.com/strada-lang/strada-lang) program: gets pages, follows links,
fills in and sends forms, uploads files, keeps cookies, logs in. After Perl's WWW::Mechanize. Good for tests of your own web
applications and for sites that have no API. Pure Strada, nothing to install.

```bash
pacco add www-mechanize
```

```strada
use lib "pacco_modules";
use WWW::Mechanize;
use IO::Socket::SSL;      # for https

func main(int $argc, array @argv) int {
    my $mech = WWW::Mechanize->new(timeout => 20);
    $mech->get($argv[1] // "http://localhost/");
    say($mech->title() // "(no title)");
    foreach my $link ($mech->links()) {
        say("  " . ($link->text() // $link->tag()) . " -> " . $link->url_abs());
    }
    return 0;
}
```

A login and a search:

```strada
use lib "pacco_modules";
use WWW::Mechanize;

func find_orders(str $site, str $user, str $password) array {
    my $mech = WWW::Mechanize->new();
    $mech->get($site);
    $mech->follow_link(text_regex => qr/log ?in/i);
    $mech->submit_form(with_fields => { user => $user, password => $password });
    $mech->submit_form(form_name => "search", fields => { q => "open", max => 50 });
    return map { $_->text(); } $mech->select_nodes("td.order");
}
```

What goes wrong (a page that is not found, a link or field that is not there) is thrown, unless you say
`autocheck => 0` for the pages.

The comments at the top of the modules are the reference (`stradadoc lib/WWW/Mechanize.strada`); they also list the differences from Perl.

## Limits

- No JavaScript.
- Basic login only, no Digest.
- It asks for uncompressed pages; HTTP/1.1 only.
- It does not read `robots.txt`; whether a site may be used like this is for you to find out.

## Tested against

Perl's WWW::Mechanize 2.18: links, pictures and forms of 180 HTML files from this machine's documentation, and
40 requests (forms, uploads, redirects, logins) compared as the server got them. The tests bring their own server.
