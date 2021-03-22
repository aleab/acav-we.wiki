### The `Locale` property

In the most common scenario you won't need to use this, since the `Show Seconds` and `24H` properties will be enough to adjust the formatting of the clock's time to your liking. If you want the clock to use a different numeral system, e.g. thai numerals (๖๙), that's when the `Locale` property is necessary.

The property expects a [BCP 47 language tag](https://en.wikipedia.org/wiki/IETF_language_tag#Syntax_of_language_tags); the documentation of the specific formatting function used is [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#Syntax).

#### Examples

| Language Tag | Time | Localized Output | Description |
|:------------:|:----:|:----------------:|-------------|
| `en-CA` | 08:35:49 PM | 08:35:49 p.m. | Use the default time format of the English language (`en`) as used in Canada (`CA`). |
| `ar‑SA` | 08:35:49 PM | ٠٨:٣٥:٤٩ م | Use the default time format of the Arabic language as used in Saudi Arabia. |
| `th‑TH` | 08:35:49 PM | 20:35:49 | Use the default time format of the Thai language as used in Thailand |
| `th‑TH‑u‑nu‑thai‑hc‑h12` | 08:35:49 PM | ๐๘:๓๕:๔๙ หลัง&#8288;เที่ยง | Use the default time format of the Thai language as used in Thailand, with thai numerals (`nu‑thai`) and a 12-hour cycle (`hc‑h12`). |
| `bn‑IN‑u‑hc‑h24` | 08:35:49 PM | ২০:৩৫:৪৯ | Use the default time format for the Bengali language as used in India, with a 24-hour cycle. |

<ins><strong>Note</strong></ins>: The language tags used above contain non-breaking hyphens instead of regular hyphens, so they won't work if you copy‑paste them.