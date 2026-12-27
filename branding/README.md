# Text to Tube

![Text to Tube](banner.png)

The lime selection handles frame a play symbol. The mark uses violet `#5938ED`, lime `#DEFF65` and deep violet `#321DA0`. Keep the wordmark in English in every locale. The menu label describes the action in the browser’s language.

## Toolbar contrast

The 16, 32 and 48 px icons use a lavender rim (`#C4B9FF`) for dark surfaces and a violet interior for light surfaces. Chrome draws these directly from the manifest, including while the worker sleeps. Chromium [gates theme variants behind a Canary flag](https://github.com/chromium/chromium/blob/main/extensions/common/api/_manifest_features.json#L356). A page’s color preference can differ from the toolbar theme.

Run `npm run branding -- --icons-only` to regenerate just the icons.

## Assets

| Asset                                  | Use                                                                 |
| -------------------------------------- | ------------------------------------------------------------------- |
| [Vector mark](text-to-tube.svg)        | Source for the transparent PNG icons in [src/static](../src/static) |
| [Small tile](promo-440.png)            | Chrome Web Store, 440 × 280                                         |
| [Marquee](promo-1400.png)              | Chrome Web Store, 1400 × 560                                        |
| [English screenshot](screenshot.png)   | Native Chromium menu on a sample article, 1280 × 800                |
| [Arabic screenshot](screenshot-ar.png) | Native Chromium menu on the Arabic eclipse article, 1280 × 800      |
| [Banner](banner.png)                   | Repository header, 1440 × 460                                       |

Run `npm run branding` from the project root with Google Chrome installed to regenerate the icons, banner and promotional tiles. The banner uses Avenir Next with Arial as a fallback. The screenshots are separate browser captures. Use the matching screenshot for each store language. Only the icons ship inside the extension ZIP.

## Suggested Chrome Web Store copy

The localized titles and short descriptions live in [English](../src/_locales/en/messages.json), [Arabic](../src/_locales/ar/messages.json) and [German](../src/_locales/de/messages.json). Use the existing listing when publishing the update.

### English

Reading about a solar eclipse and want to see one? Highlight “solar eclipse” on the page, right-click, and choose “Search YouTube for ‘solar eclipse’”. Text to Tube opens YouTube results in a new tab. Your article stays open so you can pick up where you left off.

You can search for a single word, a phrase, or text in an editable field. The menu appears only when you select text.

Text to Tube sends your selection to YouTube only when you choose the search command. The extension doesn’t store your searches or track your browsing.

### Deutsch

Du liest gerade über eine Sonnenfinsternis und möchtest sehen, wie sie aussieht? Markiere „Sonnenfinsternis“, klicke mit der rechten Maustaste darauf und wähle „Auf YouTube nach ‚Sonnenfinsternis‘ suchen“. Text to Tube öffnet die Suchergebnisse in einem neuen Tab. Der Artikel bleibt geöffnet, damit du an derselben Stelle weiterlesen kannst.

Du kannst einzelne Wörter, ganze Sätze oder Text in einem Eingabefeld markieren. Der Suchbefehl erscheint nur dann im Kontextmenü, wenn du Text markiert hast.

Text to Tube sendet den markierten Text erst an YouTube, wenn du die Suche startest. Die Erweiterung speichert deine Suchanfragen nicht und verfolgt nicht, welche Seiten du besuchst.

### العربية

هل تقرأ عن كسوف الشمس وتريد مشاهدته؟ حدّد عبارة «كسوف الشمس» في الصفحة، وانقر بزر الماوس الأيمن، ثم اختر «ابحث في يوتيوب عن 'كسوف الشمس'». تُفتح نتائج البحث في علامة تبويب جديدة، وتبقى المقالة مفتوحة لتتابع القراءة من حيث توقفت.

يمكنك البحث عن كلمة أو عبارة أو نص داخل حقل قابل للتحرير. يظهر خيار البحث فقط عند تحديد نص.

لا تُرسل الإضافة النص المحدد إلى يوتيوب إلا عند اختيار أمر البحث، ولا تحفظ عمليات البحث أو تتتبّع تصفحك.
