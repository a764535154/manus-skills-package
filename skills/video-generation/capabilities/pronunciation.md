# Spoken pronunciation in generated video

Follow by default whenever generated video audio has dialogue or narration. Keep **display text** (canonical) for titles, captions, subtitles, and user scripts; put **spoken form** only in the video prompt dialogue.

- **Subtitles & duration**: Unless captions are requested, add `Do not burn subtitles or captions into the picture.` (Keep this separate from any visible text the shot requires: signs, labels, UI, logos.) Spelled-out words lengthen speech; budget shot duration for the expanded spoken line so the ending is not clipped.
- **Model syntax & exceptions** (user/session choice wins; use current schema IDs): On `minimax-h3`, wrap spoken lines in `<d>[Language, Accent] ...</d>` (both lines in one `<d>` when two-line, no English tags between). Gulf/Saudi Arabic prefers `minimax-h3` (`<d>[Arabic, Saudi Gulf accent] ...</d>`, original needs no rewrite); Korean on `seedance-2-5` uses standard spelling.
- **Two-line form** — Japanese, Arabic (except Gulf on `minimax-h3`), Korean on `minimax-h3`: outside the dialogue, state `Speak this line once. Pronounce it exactly as written on the first line; the second line is only for meaning and intonation.` On models without `<d>`, quote both lines as the speaker's dialogue. Line 1 = full phonetic + spoken expansion; Line 2 = original.
  - Japanese: kana only, particles as pronounced (`は→わ`, `へ→え`), phrase spaces, numbers/fractions spelled out (`1/3→さんぶんのいち`).
  - Arabic: full Tashkeel on every Arabic word + spoken words for amounts/currencies/dates/phones; keep standard English terms (`depth`, `keyframes`) in English.
  - Korean (`minimax-h3`): 발음 표기 (`종로→종노`, `같이→가치`, `국물→궁물`, `신라→실라`).
- **Single-line spoken expansion** — English, German, French, Spanish, Portuguese, Hindi, Russian, Mandarin, and others: rewrite only numbers, years, amounts/currencies, 24-hour times, serial/account numbers, and IPs as target-language words; leave ordinary words unchanged (`14:14→vierzehn Uhr vierzehn`, `₹2,50,000→ढाई लाख रुपये`, `8:30→восемь часов тридцать минут`, `192.168.0.1→one nine two dot one six eight dot zero dot one`; Hindi lakh/crore in Devanagari; Mandarin `2026年→二零二六年`, `128元→一百二十八元`, `007→零零七`, hyphenate acronyms `A-P-I`/`A-P-P`/`A-I`, ≤3 chars/s and 45–50 chars per 15s shot).

## Never use

Pinyin in parentheses in Chinese (`单(shàn)`); a whole line of Latin pinyin as line 1 for Chinese; IPA in parentheses (`word (/ipa/)`) in any language; Russian combining stress (`U+0301`); or a separate pronunciation glossary below the dialogue.
