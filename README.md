# michaelpick.net

A personal site in one self-contained file. HTML, CSS and JavaScript together; the only
outside dependency is the Fraunces variable font from Google Fonts.

Concept, design, and development by [Joao Miranda](https://tudotype.com/). Every sentence is lit a
word at a time by the scroll, the letters of "Michael Pick" form a small figure who can be
walked about, and the hazards he jumps are words from an AI-slop banlist.

Without JavaScript it degrades to five large, readable paragraphs.

## Publishing

Hosted on [Spacefast](https://spacefast.com). To publish a change:

```bash
sf publish . --space michaelpick --wait
```

The domain is registered at GoDaddy, DNS is served by GoDaddy's nameservers, and mail is
Google Workspace. The apex serves; `www` answers a 308 to it.
