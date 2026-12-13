<img width="1774" height="887" alt="image" src="https://github.com/user-attachments/assets/12a16f56-b001-4b41-aac4-c460da486b01" />

# quran-database

Thai translations of the Quran from the [Open Thai Quran Project](https://quran.in.th), published as
plain, versioned data files. This is a data-only repository: the only code in it is the converter
to other formats.

- **One canonical CSV per surah and translation.** Every verse and footnote, with the text exactly
  as stored. Each release's assets also have the whole translation as a single CSV.
- **Every release is a git tag** (`vYYYY.MM.DD`), so any change to the text shows up in `git diff`,
  and `git log` on one surah file lists every release that changed that surah.
- **Release notes** separate plain spelling fixes from changes that alter wording, which are
  listed verse by verse.
- **A converter** produces QuranEnc, Tanzil, Quran.com and JSON formats from the canonical files.
- **Human-reviewed text.** The translations are the publishers' own work, and a person decides
  every correction. No translation text is machine-generated or machine-translated. See
  [How the text is reviewed](#how-the-text-is-reviewed).
- **Ayah themes and a spelling glossary.** Thai section titles for ranges of ayahs, based on
  [QUL](https://qul.tarteel.ai) by Tarteel, and the project's list of Thai spellings for Arabic
  terms. These are separate from the translations, and the Thai titles are written by the project
  team. See [Ayah themes](#ayah-themes) and
  [Transliteration glossary](#transliteration-glossary).

## Translations

| Slug | Source id | Translation | Verses | Footnotes |
|------|-----------|-------------|--------|-----------|
| `king-fahd` | 3 | King Fahd Complex for the Printing of the Holy Quran, Thai translation with footnotes | 6236 | 7287 |
| `al-mukhtasar` | 4 | Al-Mukhtasar fi Tafsir al-Quran, Tafsir Center for Quranic Studies | 6236 | none |

## Repository layout

```
data/<slug>/NNN.csv      canonical translation, one file per surah (001.csv … 114.csv)
data/<slug>.meta.json    source info, version, counts, checksum, known data issues
changes/<version>.csv    every row changed in that release, old and new text
releases/<version>.md    release notes for that release
CHANGELOG.md             one short section per release, newest first
scripts/convert.mjs      converts the canonical files into other formats
scripts/bundle.mjs       rebuilds the whole translation as one CSV per source (the release asset)
ayah-themes/ayah-themes.csv   Thai and English section titles for ranges of ayahs
ayah-themes/meta.json         source, credit, licence status and coverage of the themes
glossary/transliteration.csv  the project's Thai spelling for Arabic names and terms
```

## Following changes

Each verse is one line of its surah file, so git shows a change as that line, and a word-level
diff shows the exact characters:

```sh
git log --oneline -- data/al-mukhtasar/094.csv                       # releases that changed surah 94
git log -p --word-diff-regex=. -- data/al-mukhtasar/094.csv          # and what changed, letter by letter
git diff --word-diff-regex=. v2026.11.14 v2026.11.16.2 -- data/al-mukhtasar
```

`changes/<version>.csv` and `releases/<version>.md` list the same changes per release.

## Data schemas

### `data/<slug>/NNN.csv`

| Column | Type | Description |
|--------|------|-------------|
| `surah` | integer, 1–114 | Surah number |
| `ayah` | integer | Verse number within the surah |
| `footnote` | integer or empty | Empty for the verse text; the footnote number (1, 2, …) for a footnote row |
| `text` | string | The translation text, or the footnote text |

```csv
surah,ayah,footnote,text
2,2,,คัมภีร์นี้ ไม่มีความสงสัยใด ๆ ในนั้น เป็นคำแนะนำสำหรับบรรดาผู้ยำเกรงเท่านั้น
2,3,,คือบรรดาผู้ศรัทธาต่อสิ่งเร้นลับ(*1*) และดำรงไว้ซึ่งการละหมาด ...
2,3,1,หมายถึงสิ่งที่พ้นญาณวิสัยของมนุษย์ ...
```

- **Order:** rows follow the mushaf order: surah, then verse. Each verse row comes first, followed
  directly by its footnote rows in ascending order. Each file holds one surah, named by its
  zero-padded number; together the 114 files have 6236 verse rows.
- **Footnote markers:** `(*n*)` in a verse text points to footnote `n` of that verse. Numbering
  starts at 1 in every verse.
- **No Arabic text:** there is no Arabic column. Join the rows to your own Arabic text on
  `(surah, ayah)`.

### `data/<slug>.meta.json`

| Field | Description |
|-------|-------------|
| `source` | `id`, `slug`, `name`, `shortName`, `author`, `language` |
| `version`, `previousVersion` | This release and the one before it (`null` for the first) |
| `verseCount`, `footnoteCount` | Row counts in the CSV |
| `sha256` | Checksum of the whole translation as one CSV: the header once, then the rows of `001.csv` … `114.csv` in order |
| `emptyTranslations` | Verses published with empty text |
| `footnoteMismatches` | Verses whose `(*n*)` markers and footnotes do not match |
| `embeddedLineBreaks` | Rows whose text contains a line break (`surah:ayah`, or `surah:ayah:n` for a footnote) |

### `changes/<version>.csv`

| Column | Description |
|--------|-------------|
| `source` | Translation slug |
| `surah`, `ayah`, `footnote` | The row that changed (an empty `footnote` means the verse text) |
| `old`, `new` | Full text before and after. An empty `old` means the row was added; an empty `new` means it was removed. |

### `releases/<version>.md`

The release notes count the changes for each translation by class:

- spelling;
- punctuation;
- footnote marker;
- word changed, words added, words removed;
- row added, row removed.

Every change that is not a plain spelling fix is listed explicitly, with the verse reference and an
old and a new excerpt.

## Encoding

- UTF-8 without a BOM, LF line endings, and a newline at the end of every file.
- CSV follows RFC 4180. A field is quoted when it contains a comma, a double quote or a line break,
  or when it starts or ends with whitespace. Quotes inside a field are doubled.
- A few texts contain line breaks inside a quoted field. Use a CSV reader that supports this, for
  example Python's `csv` module (`open(path, newline='', encoding='utf-8')`) or `csv-parse` in Node.
- Text is byte-exact: nothing is trimmed, normalized or re-spelled on export.
  The converter's `--plain` option is the only exception: it removes the footnote markers.
- No timestamps inside data files. The release version appears only in `meta.json`,
  `CHANGELOG.md` and the release notes.

## One CSV for the whole translation

Every release on GitHub has a zip asset, `quran-database-<version>.zip`, holding
`data/<slug>.csv` (all 114 surahs in one file, the same columns) and `data/<slug>.meta.json`. Its
checksum is the `sha256` in `meta.json`. To build it from a checkout:

```sh
node scripts/bundle.mjs    # writes out/quran-database-<version>/data/<slug>.csv and .meta.json
```

## Converting to other formats

The data files need no tools: read the CSV with any RFC 4180 reader. To get another format, use the
converter. It needs Node.js 20 or later and has no dependencies.

```sh
git clone https://github.com/quran-th/quran-database.git
cd quran-database
npm run convert    # every format for every translation into ./out (git-ignored)
```

Convert one translation to one format:

```sh
node scripts/convert.mjs --to tanzil --source king-fahd
# --to quranenc | tanzil | qurancom | json | all
# --plain     drop the (*n*) footnote markers from the verse text
```

| `--to` | Output |
|--------|--------|
| `quranenc` | `out/<slug>/quranenc/<slug>.csv` |
| `tanzil` | `out/<slug>/tanzil/th.<slug>.txt` |
| `qurancom` | `out/<slug>/quran-com/<slug>.json` |
| `json` | `out/<slug>/json/<slug>.json` |

### Plain text without footnote markers

Add `--plain` to get the verse text without its `(*n*)` footnote markers:

```sh
node scripts/convert.mjs --to json --source king-fahd --plain
# writes out/king-fahd/json/king-fahd.plain.json
```

- Every marker is removed, from the verse text and from footnote texts. When a marker stands on its own between spaces or at the end of the
  text, its leading space goes with it, so no double space is left behind.
- Nothing else in the text changes. Footnotes are still listed in the formats that carry them
  (QuranEnc, Quran.com, JSON), but the text no longer points to them. Quran.com output has no
  `<sup>` tags.
- Plain files get a `.plain` suffix before the extension, for example
  `out/<slug>/quranenc/<slug>.plain.csv`, so they never overwrite the default output.
- Tanzil output is already marker-free, so `--to tanzil --plain` gives the same text as
  `--to tanzil`.

The output is deterministic: the same canonical files always give the same bytes. For Tanzil, the
converter prints the verses it adjusted.

## Ayah themes

`ayah-themes/ayah-themes.csv` gives each range of consecutive ayahs a short title, such as a
section heading in a reader. There are 1049 themes, and they cover 6200 of the 6236 ayahs.

### Credit

The ranges and English titles come from the **Ayah theme** dataset of
[QUL (Quranic Universal Library) by Tarteel](https://qul.tarteel.ai/resources/ayah-theme/ayah-theme).
Thanks to Tarteel and the QUL contributors for publishing it. When you use this file, credit QUL by
Tarteel for the ranges and English titles, and the Open Thai Quran Project for the Thai titles.

QUL's page for this dataset states its licence as **"Not yet confirmed"**, and QUL asks users to
check each resource's licence. The repository's MIT licence covers the Thai titles and this
repository's own work. It does not cover QUL's English titles: their licence is whatever QUL
confirms.

### Columns

| Column | Type | Description |
|--------|------|-------------|
| `surah` | integer, 1–114 | Surah number |
| `ayah_from` | integer | First ayah of the range |
| `ayah_to` | integer | Last ayah of the range, inclusive |
| `theme_th` | string | Thai title, written by the project |
| `theme_en` | string | English title, exactly as QUL publishes it |
| `status` | `ai-draft` or `reviewed` | `reviewed` once a person has accepted the Thai title |

```csv
surah,ayah_from,ayah_to,theme_th,theme_en,status
1,1,7,การสรรเสริญอัลลอฮฺและการขอทางที่เที่ยงตรง,Supplication to Allah for guidance taught by Allah Himself,ai-draft
```

- **Order and ranges:** rows are sorted by surah, then `ayah_from`. Ranges never overlap.
- **Uncovered ayahs:** 2:134, 40:61, 54:45–55 and 55:56–78 have no theme in the QUL data. They are
  left without one and not filled in. `meta.json` lists them.
- **Changes from the QUL file:** every QUL row appears twice in its download, so the duplicates are
  removed. QUL's `keywords` column holds cut-off word stems (for example `Supplic`), so it is
  dropped, and its `total_ayahs` column follows from the range.

### How the Thai titles were written

> ชื่อหัวข้อภาษาไทยเรียบเรียงโดยทีมโครงการ ส่วนช่วงอายะห์อ้างอิงจาก Quranic Universal Library (QUL)
> ไม่ใช่คำแปลอัลกุรอานหรือตัฟซีร

- **Written from the verses, without QUL's English.** In December 2026 every title was rewritten
  from the Arabic text and the Thai Al-Mukhtasar tafsir. The writers did not see QUL's English
  titles or the earlier Thai drafts, and Sahih International was used only to check the meaning.
  QUL supplies the ayah ranges.
- **Tafsir checks.** 353 ranges with disputed readings, rulings, unclear story details, Allah's
  attributes or several topics were checked against Tafsir Ibn Kathir, Tafsir al-Sa'di, Tafsir
  al-Qurtubi and Al-Mukhtasar. Where they read a verse differently, the title stays neutral, unless
  the team chose the reading of the majority. The quotes and page references are kept in the
  project's review notes.
- **Conventions.** Titles are headings, not summaries. Commands are written as คำสั่งให้… and
  prohibitions as การห้าม…. Prophets are named with นบี, and Prophet Muhammad without his name is
  ท่านนบี. Allah's speech is ทรงตรัส, and no title uses other palace words or names an attribute of
  Allah. A separate review checked every title against these conventions, and the project team
  chose the final wording of the titles it questioned.
- **Status.** No title has been marked `reviewed` yet, so every row is `ai-draft`. Reviewers check
  the titles in the proofing tool at [contribute.quran.in.th](https://contribute.quran.in.th), and
  each accepted title becomes `reviewed`.
- **Spelling** follows the [transliteration glossary](#transliteration-glossary).

### `ayah-themes/meta.json`

| Field | Description |
|-------|-------------|
| `source` | QUL dataset name, publisher, URL, download date, QUL's last update and its stated licence |
| `thai` | How the Thai titles are written and reviewed, and where they are edited |
| `themeCount`, `ayahsCovered` | Number of themes and number of ayahs they cover |
| `ayahsUncovered` | Ayahs without a theme, as `surah:ayah` or `surah:from-to` |

## Transliteration glossary

`glossary/transliteration.csv` is the project's single list of how Arabic names and terms are
written in Thai, for example อัลลอฮฺ, เราะซูล and มักกะฮฺ. It applies to text the project writes
itself, such as the ayah themes. The two translations under `data/` keep their publishers'
spelling, so the glossary does not change them.

- **Style:** it follows the Al-Mukhtasar translation, with pinthu (ฺ) on final Arabic consonants
  (ฮฺ, อฺ, บฺ). The one exception is เราะซูล for the Messenger. Thai words are preferred over
  transliteration where Al-Mukhtasar uses them: ผู้ตั้งภาคี, not มุชริกีน, and ปรโลก, not
  อาคิเราะฮฺ.
- **One spelling for each term.** A variant spelling is listed as a mistake to avoid. Pinthu (ฺ,
  U+0E3A) and the silent mark (์, U+0E4C) are different characters, so อัลลอฮ์ is a variant of
  อัลลอฮฺ.

| Column | Description |
|--------|-------------|
| `thai` | The spelling to use |
| `arabic` | The Arabic term (`\|`-separated when several map to one Thai word) |
| `english` | English names and spellings, `\|`-separated |
| `variants` | Spellings not to use, `\|`-separated |
| `kind` | `transliteration`: the Arabic word written in Thai. `preferred-thai`: a Thai word used instead of a transliteration |
| `category` | Grouping, such as `prophet`, `place`, `worship` or `law` |
| `note` | Why this form was chosen, and how each source spells it |

**Changing an entry.** Terms are edited in the glossary page at
[contribute.quran.in.th](https://contribute.quran.in.th) and exported here, so propose new terms or
changes there, or in an issue.

## How the text is reviewed

This section covers the translations in `data/`. The ayah themes are reviewed separately; see
[How the Thai titles were written](#how-the-thai-titles-were-written).

> ข้อความคำแปลทั้งหมดใน `data/` เป็นงานแปลของมนุษย์ และทุกการแก้ไขผ่านการตรวจและตัดสินโดยมนุษย์
> ไม่มีข้อความใดสร้างหรือแปลด้วยเครื่อง

- **The base text is a human translation.** Each translation is its publisher's Thai text, published
  as it is apart from the corrections listed in the release notes.
- **No machine text.** No wording in `data/` was generated or translated by software or AI.
- **A person decides every correction.** Candidate fixes come from checking the text against the
  printed King Fahd edition (source 3) and the official Mukhtasar (source 4). Software and AI tools
  help find these candidates, such as possible misspellings, but they never decide a change. A
  reviewer accepts or rejects each one, today in the proofing tool at
  [contribute.quran.in.th](https://contribute.quran.in.th), and only accepted fixes reach the data.
- **Every change is public.** Each release lists its changes in `changes/<version>.csv` and
  `releases/<version>.md`, and `git log` shows them per surah, so any correction can be checked
  against the text before it.
- **Proofreading is ongoing.** Not every juz has been fully re-checked yet. Corrections arrive with
  each release.

## Contributing

**Translation corrections.** The data here is generated from the project's database. Don't edit
the files under `data/` by hand. Report a correction in either of two ways:

- open an issue with the verse reference (for example `2:255`, or `2:255 footnote 1`), the
  current text and the suggested fix;
- if you are a reviewer, propose it in the proofing tool at
  [contribute.quran.in.th](https://contribute.quran.in.th).

Approved corrections reach this repository with the next release, and they are listed in its
release notes.

**Converter and documentation.** Fixes to the converter and this README are welcome as pull
requests.

**Releases.** The project's release tooling writes the data, change lists and release notes
from the production database, outside this repository. Each release is one commit and a
`vYYYY.MM.DD` tag.

## License

[MIT](LICENSE) © Open Thai Quran Project.

The translations are the work of their publishers, the King Fahd Complex for the Printing of the
Holy Quran and the Tafsir Center for Quranic Studies. When you use or republish the texts, credit
the publisher of each one.

The ayah ranges and English titles in `ayah-themes/` are from
[QUL by Tarteel](https://qul.tarteel.ai/resources/ayah-theme/ayah-theme). Their licence is as QUL
states it, currently "Not yet confirmed", and not MIT. Credit QUL by Tarteel when you use them.
