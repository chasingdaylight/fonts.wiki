# Excluded fonts

Fonts and icon sets that were looked at for this repository and left out, with the reason for each. These are final conclusions as of 2026-12-22, decided by emanspeaks; the research behind them is in the closed issue [#3](https://github.com/chasingdaylight/fonts/issues/3). Everything that could be included lawfully from a confirmed source is in the repository; each folder's `PROVENANCE.md` says where its files came from.

## Left out because the license forbids redistribution

These are not added unless their author gives permission.

| Font | Author | Conclusion |
| --- | --- | --- |
| Meteocons | Alessio Atzeni | There was one release (May 2012), and its download has not changed since. Its `License.txt` and the font's name table say "You must not resell any icons or distribute them in any other way", and the author's site says the same. Fontello lists it as SIL OFL, but no statement of the author supports that; no earlier version under other terms exists. |
| Linecons | Designmodo | There was one release (February 2013), made for Smashing Magazine. The `readme.txt` in its download says "You may not redistribute or sell these icon set on any other website or source". The pages that announced it allow use in any project and name no license. Fontello lists it as CC BY, with no source found. |
| Modern Pictograms 2 and later | John Caserta | Modern Pictograms Pro (2013) is sold, and its license forbids redistributing the font. Version 1, under the SIL OFL, is included as `modern-pictograms-1`. |
| Remix Icon 4.9.0 and later | Remix Design | Since 4.9.0 (January 2026) it is under the Remix Icon License v1.0, which clearly allows use inside an application but not clearly hosting in a collection of fonts. The repository stays at 4.8.0, the last release under Apache 2.0, as `remix-icon`. The update check reports newer releases as a license change and does not take them. |

## Left out because a better source is included

| Font | Conclusion |
| --- | --- |
| The RAD Debugger's `icons.ttf` | A Fontello build with no notice of the licenses of its sources. It is not kept or redistributed. Its glyphs come from Font Awesome 4.7, Entypo 2.0, Typicons 2, Modern Pictograms 1, Iconic and Elusive Icons, all of which are included, plus six drawings of its own. |
| Entypo+ as repackaged by others | The npm package `entypo` (`hypermodules/entypo`), `@icon/entypo` and Fontello's `fontello/entypo` are copies made by others. `entypo-plus` and `entypo-2` hold the archives the author's own site served, taken from the Internet Archive because the site's download links are dead. |
| Typicons 2.0.2 | The version Fontello built from. The same drawings are in `typicons` (2.1.2) at renumbered code points, so a separate folder is not needed. |

## Left out for size, added when a project asks

| Font | Conclusion |
| --- | --- |
| The other IBM Plex families | Sans Condensed, Sans Arabic, Sans Devanagari, Sans Hebrew, Sans Thai, Sans Thai Looped, Sans JP, Sans KR, Sans SC, Sans TC, Math and the variable fonts. The CJK families are large (the release archive of Sans SC alone is 499 MB). Plex Sans, Serif and Mono are included. |
| The other files of the Nerd Fonts archives | Only the files that rgui and rstd name are kept, one style of each family. |
| Phosphor 1 | An older major version than the one included (2.1.2). |

## Included, with a note

These were questions once and are settled.

- Brand logos (in Font Awesome, the Nerd Fonts, Zocial, Brandico, Entypo's Social Extension and others) are kept; they are trademarks of their owners, and using one is each project's own responsibility.
- Elusive Icons is kept although its license is stated only in its readme.
- Ubuntu Nerd Font is included under the Ubuntu Font Licence.
- Font Awesome 7 and Material Design Icons 7 are included beside the earlier major versions.
- Entypo is included: Entypo+ as SVG files under CC BY-SA 4.0, and the classic Entypo 2.0 fonts with each source's license statement quoted in its `PROVENANCE.md`.
- Web Symbols, Modern Pictograms 1 and Typicons 1.0 are included from the Internet Archive's copies of the authors' own files, after their licenses were confirmed from the authors' pages and the files themselves.
