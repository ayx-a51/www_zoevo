# zoevo.io

The website of **zoevo**, a habit, focus and routine tracker for Android
([Google Play](https://play.google.com/store/apps/details?id=io.a51.zoevo))
and for iPhone and iPad ([the App Store](https://apps.apple.com/app/id6835465962),
from version 1.4.5, live there since 21 December 2026).

It is a static site served by GitHub Pages: no build step, no frameworks and
nothing loaded from other servers.

```
index.html          home page (also the App Store listing's marketing and support URL)
manual.html         user manual for Android, iPhone and iPad: key concepts and how-tos
privacy.html        privacy policy (linked from the Play and App Store listings and the app)
data_deletion.html  account and data deletion (linked from the Play listing)
404.html            not-found page (links the home page in every language)
de/ fr/ es/         the same four pages in German, French and Spanish
css/  js/           styles and the manual's small script
fonts/              Roboto (Apache License 2.0, see fonts/LICENSE-Roboto.txt)
img/                screenshots, app tiles, icons and the share image
```

## Languages

The site speaks the app's four languages (`kSupportedLanguageCodes` in the
app's `lib/config/locales.dart`): English at the root, German, French and
Spanish in folders of their own, with slugs in each language as on
vivevo.net:

| | English | German | French | Spanish |
|---|---|---|---|---|
| home | `/` | `/de/` | `/fr/` | `/es/` |
| manual | `manual.html` | `de/handbuch.html` | `fr/manuel.html` | `es/manual.html` |
| privacy | `privacy.html` | `de/datenschutz.html` | `fr/confidentialite.html` | `es/privacidad.html` |
| deletion | `data_deletion.html` | `de/datenloeschung.html` | `fr/suppression-donnees.html` | `es/eliminacion-datos.html` |

Every page carries `hreflang` alternates for all four languages and
`x-default` (the English page), `og:locale` with the other three as
`og:locale:alternate`, and the EN / DE / FR / ES switcher (`.langs` in
`css/zoevo.css`: in the bar from 960px, a row of its own above it below
that). `sitemap.xml` lists all sixteen pages, each with the same
alternates. Play links carry `&hl=` with the page's language. The manual's
script takes its two back-link labels from the contents box
(`data-back-top`, `data-back-toc`).

The words are the app's own in each language (`assets/translations/*.json`
in the app repo, the iOS `Localizable.xcstrings` and `AppShortcuts.xcstrings`,
and the localized store listings): German with *du* and ß, French with
*vous*, Spanish with *tú*. Where the manual quotes a button, a screen title
or a Siri phrase, it is the app's string in that language, even where the
prose uses a plainer word (the German app titles its screens "Daily" and
"Tally"; the pages say Tagesziel and Zähler around them). The legal pages
don't say which language prevails. Screenshots and the share image
(`img/og.png`) are still the English ones; their alt texts are translated.

**Keeping them in step.** A change to an English page is a change to its
three translations in the same commit: the same facts, the same version
numbers and app labels, and on the legal pages the same "last updated"
date, written each language's way (`18 December 2026`, `18. Dezember 2026`,
`18 décembre 2026`, `18 de diciembre de 2026`). Then set the four pages'
`<lastmod>` in `sitemap.xml` to the day of the change. The translations of
`manual.html` and `privacy.html` are of the zoevo 1.5.0 text (28 December
2026: sign-in with email), and so are the home page's and the deletion
page's lines about signing in; the rest of those two is of the text on
`main` as of 18 December 2026.

Every page uses a strict Content-Security-Policy: no inline scripts or styles,
no third-party requests, no cookies.

To preview locally, run `python -m http.server 8080` in this folder and open
<http://localhost:8080/>.

Questions: [hi@zoevo.io](mailto:hi@zoevo.io). © [A51](https://a51.io)
