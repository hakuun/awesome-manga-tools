# Awesome Raw Manga Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of tools, browser extensions, open-source OCR/inpainting pipelines, comic readers, dictionaries, and official publishers for reading raw Japanese manga, Korean manhwa/webtoons, and Chinese manhua.

## Contents

- [Browser Extensions (In-Place Translators)](#browser-extensions-in-place-translators)
- [Online & Archive (CBZ/ZIP) Translators](#online--archive-cbzzip-translators)
- [Open-Source & Local Translators](#open-source--local-translators)
- [Comic Readers & Self-Hosted Servers](#comic-readers--self-hosted-servers)
- [Language Learning & Dictionaries](#language-learning--dictionaries)
- [Official Raw Publishers](#official-raw-publishers)
- [Choosing the Right Workflow](#choosing-the-right-workflow)
- [Contributing](#contributing)

---

## Browser Extensions (In-Place Translators)

Translate speech bubbles directly inside the browser tab while reading online chapters.

- [MangaFluent](https://mangafluent.com) — Whole-page visual-context (VLM) manga, manhwa, and webtoon translator extension for Chrome, Edge, Firefox, and Opera. Features AOT background inpainting, zero watermarks, 26 target languages, cloud-synced series glossaries, Hold-`O` instant raw peek, and native support for encrypted official readers. *(Freemium — 20 free trial pages on install + 10/week)*
- [Immersive Translate](https://immersivetranslate.com) — Popular bilingual web, PDF, subtitle, and manga translation extension supporting multiple LLM/MT backends. *(Freemium)*
- [Ichigo Reader](https://ichigoreader.com) — Browser extension for translating Japanese, Korean, and Chinese manga bubbles in-place with multiple model tiers. *(Freemium)*
- [Torii Image Translator](https://toriitranslate.com) — Browser extension and image translator focused on Japanese/Korean/Chinese comics and general web images. *(Freemium)*

---

## Online & Archive (CBZ/ZIP) Translators

Zero-install web tools for translating individual manga pages, long vertical webtoon strips, or downloaded `.cbz`/`.zip` chapters.

- [MangaFluent Online Translator](https://mangafluent.com/online-manga-translator) — Browser-based manga and webtoon image translator (up to 60 pages per batch, zero watermarks).
- [MangaFluent CBZ/ZIP Translator](https://mangafluent.com/translate-cbz-manga) — Translates `.cbz` and `.zip` comic archives directly in the browser with local extraction and re-packaging.

---

## Open-Source & Local Translators

Self-hosted and desktop pipelines for users with a local GPU or custom scanlation workflows.

- [manga-image-translator](https://github.com/zyddnys/manga-image-translator) — Widely used open-source pipeline for detecting, OCRing, translating, and inpainting Japanese, Chinese, and Korean manga images locally.
- [BallonsTranslator](https://github.com/dmMaze/BallonsTranslator) — Deep-learning-assisted desktop manga translation and typesetting studio with interactive editing for scanlators.
- [Mokuro](https://github.com/kha-white/mokuro) — Generates selectable HTML text overlays over manga pages so you can read raw volumes in a browser with pop-up dictionaries like Yomitan.
- [Manga OCR](https://github.com/kha-white/manga-ocr) — High-accuracy open-source OCR model specifically trained on Japanese manga text (vertical text, furigana, varied fonts).
- [Poricom](https://github.com/bluaxees/Poricom) — Lightweight desktop GUI wrapper around `manga-ocr` for quick area-selection OCR while reading raw manga.

---

## Comic Readers & Self-Hosted Servers

Apps and media servers for organizing and reading downloaded `.cbz`, `.cbr`, and image-folder libraries.

- [Mihon](https://mihon.app) — Free, open-source manga reader for Android (community successor to Tachiyomi).
- [Kotatsu](https://kotatsu.app) — Open-source Android manga reader with clean UI, library tracking, and offline reading.
- [Suwayomi](https://github.com/Suwayomi/Suwayomi-Server) — Free and open-source manga reader server that runs Tachiyomi-compatible extensions on desktop and web.
- [Komga](https://komga.org) — Free, open-source media server for comics, manga, BDs, magazines, and eBooks with a web reader and OPDS support.
- [Kavita](https://www.kavitareader.com) — Fast, cross-platform, self-hosted reading server for manga, comics, and light novels.
- [YACReader](https://www.yacreader.com) — Cross-platform comic reader and library manager for Windows, macOS, Linux, and iOS.
- [Yomi](https://github.com/hmodymac8-droid/yomi-manga-manhwa-reader) — Desktop manga, manhwa, and manhua reader for Windows and Linux that combines many sites in one catalog, with offline downloads, CBZ export, and optional in-place speech bubble translation. *(Free for noncommercial use, source available)*

---

## Language Learning & Dictionaries

Essential tools for readers using raw Japanese or Korean manga as immersion material.

- [Yomitan](https://yomitan.wiki) — Powerful browser pop-up dictionary for Japanese (and other languages) with instant Anki card mining. Pairs exceptionally well with Mokuro.
- [Jisho](https://jisho.org) — Fast Japanese-English dictionary with radical, kanji, and sentence lookup.
- [Ichiran](https://ichi.moe) — Japanese morphological analyzer and sentence breakdown tool for tricky colloquial manga dialogue.
- [Anki](https://apps.ankiweb.net) — Spaced-repetition flashcard app widely used for mining vocabulary directly from raw manga chapters.

---

## Official Raw Publishers

Legal, official Japanese and Korean platforms publishing ongoing raw chapters directly from publishers.

- [Shonen Jump+](https://shonenjumpplus.com) — Shueisha's official Japanese web manga platform (GigaViewer).
- [Comic DAYS](https://comic-days.com) — Kodansha's official manga web platform.
- [Tonari no Young Jump](https://tonarinoyj.jp) — Shueisha's Young Jump web manga portal.
- [Sunday Webry](https://www.sunday-webry.com) — Shogakukan's official web manga platform.
- [Kurage Bunch](https://kuragebunch.com) — Shinchosha's web manga magazine.
- [ComicWalker / KADOKOMI](https://comic-walker.com) — Kadokawa's official online manga platform.
- [Yanmaga Web](https://yanmaga.jp) — Kodansha's Young Magazine web reader.
- [Naver Webtoon](https://comic.naver.com) — South Korea's largest official webtoon platform.
- [Lezhin Comics](https://www.lezhin.com) — Official Korean and global webtoon publisher.

---

## Choosing the Right Workflow

| Use Case | Best Fit | Notes |
| :--- | :--- | :--- |
| **Read ongoing raw chapters in browser (zero setup)** | Browser Extension (`MangaFluent`, `Immersive Translate`, `Ichigo Reader`) | Fastest way to read on official sites without downloading files |
| **Translate downloaded `.cbz` / `.zip` chapters online** | Web Archive Translator (`MangaFluent CBZ/ZIP`) | No local GPU or Python environment needed |
| **Learn Japanese while reading raw volumes** | `Mokuro` + `Yomitan` + `Anki` (or `MangaFluent` Hold-`O` raw peek) | Keeps original Japanese text accessible for vocabulary lookup |
| **Batch-translate full libraries on your own GPU** | `manga-image-translator` or `BallonsTranslator` | Free & open-source; requires local Python + CUDA GPU |
| **Organize & stream personal `.cbz` collections** | `Komga`, `Kavita`, or `Suwayomi` | Self-hosted reading progress sync across devices |

---

## Contributing

Contributions are welcome! If you know a great tool, open-source project, or official reader for raw manga/manhwa/webtoon fans:

1. Fork this repository.
2. Add your entry in the appropriate section with a concise, neutral one-line description.
3. Open a Pull Request.

*Disclosure: This list is maintained by the creator of MangaFluent. All listed tools are curated for genuine usefulness to raw manga readers, and PRs for competing or complementary tools are always welcome.*
