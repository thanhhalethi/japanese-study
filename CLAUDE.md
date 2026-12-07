# Prompt: Irodori Dialog Cards for My Anki Deck

Copy everything below the line into a new chat. Attach the Irodori lesson PDF and fill in the values in the "Request" section.

---

## Request

- Lesson file: [attach the Irodori PDF, for example IRODORI_62-80.pdf]
- Lesson number: [for example 3]
- Audio range: [for example 03-01 to 03-20]

## What to do

1. Read the attached PDF, including scanned pages, by viewing the page images.
2. Find the 聴解スクリプト (listening script) section at the end of the lesson. It has the full transcript of each audio track.
3. Make one card for every audio track in the range that has a printed transcript. Skip tracks with no printed transcript, and tell me which ones you skipped. Never guess what the audio says.
4. Open the audio page and get the exact MP3 address for each track.
5. Show me the full list of cards in the chat first. Do not build the Anki file until I approve.
6. After I approve, build an .apkg file that matches my existing Anki setup exactly (see "Anki setup" below), so it merges into my deck and note type without creating new ones.

## Card content

### Front field

The Japanese dialog only, exactly as printed in the script. Speaker letter, colon, line. Lines joined with `<br>`. No pronunciation, no meaning.

```
A: 在留カード、見せてください。<br>B: すみません。よくわかりません。<br>A: えー、在留カード、レジデンスカードです。<br>B: あ、はい。
```

### Audio field

Pre-add the following html

```html
<audio controls src="https://www.irodori.jpf.go.jp"></audio>
```

The folder (`02`) is the lesson number with two digits. Copy the end of the file name (for example `kiku1`, `hanasu2`) from the audio page, because it changes from track to track.

### Back field

One single section. For each dialog line, a block with the Japanese line, then its romaji, then its English meaning. After the dialog, a "New words" list. Use this exact HTML structure:

```html
<div class="line"><div class="jp">A: 在留カード、見せてください。</div><div class="sub">Zairyuu kaado, misete kudasai.</div><div class="sub">Please show me your residence card.</div></div>
<div class="line"><div class="jp">B: すみません。よくわかりません。</div><div class="sub">Sumimasen. Yoku wakarimasen.</div><div class="sub">I'm sorry. I don't really understand.</div></div>
<div class="vocab"><b>New words:</b><br>在留カード zairyuu kaado (n) residence card<br>見せる miseru (v) to show<br>すみません sumimasen (exp) excuse me, I'm sorry</div>
```

(In the real file, write the whole Back field on one line with no line breaks between the blocks.)

### Audio ID field

The track number only, for example `02-01`.

## Rules for the new words list

- List the key words on **every** card, even if they already appeared on an earlier card.
- One word per line, in this format: `kanji/kana romaji (type) English meaning`
- Give verbs in dictionary form. Note the form used in the dialog when it helps, for example `わかりました wakarimashita (v) understood (past form of わかる)`.
- Word type labels: (v) verb, (n) noun, (adv) adverb, (pron) pronoun, (particle) particle, (interj) interjection, (conj) conjunction, (exp) set expression.

## Rules for pronunciation and meaning

- Use the romaji style printed in the Irodori book. Write long vowels as double letters, for example `arigatoo`, `eego`, `menkyoshoo`.
- Read room numbers and similar numbers digit by digit, as the book does (213 = ni ichi san).
- For lines in another language (for example Chinese or Indonesian), keep the original on the front. On the back, put its romanization in brackets and say what it means, for example `(In Chinese: Can I help you?)`.
- Write natural, simple English meanings.

## Anki setup (must match exactly)

**Deck:** `Language::Japanese` (the Japanese subdeck inside my Language deck)

**Tag:** do not add any tags

**Note type name:** `Japanese Dialog (JP front, full back)`, note type ID `1789234501`

**Fields, in this order:**
1. Front
2. Audio
3. Back
4. Audio ID

**Front template:**

```html
<div class="front">{{Front}}</div>
<div style='font-family: "Arial"; font-size: 20px;'>{{Audio}}</div>
```

**Back template** (it does not use `{{FrontSide}}`, because the Back field already repeats every Japanese line):

```html
<div style='font-family: "Arial"; font-size: 20px;'>{{Audio}}</div>
<div class="small">Audio {{Audio ID}}</div>
{{Back}}
```

**Styling (CSS):**

```css
.card{font-family:Aptos,'Hiragino Sans','Noto Sans JP',sans-serif;font-size:20px;text-align:left;color:black;background:white;line-height:1.5;}
.front{font-size:24px;line-height:1.8;}
.line{margin-bottom:12px;}
.jp{font-size:22px;}
.sub{margin-left:2.2em;}
.vocab{margin-top:18px;}
.small{font-size:14px;margin-bottom:10px;}
```

**Card IDs:** give each note a stable ID based on the audio track (for example with genanki `guid_for("irodori-starter", "02-01")`), so importing an updated file replaces the old card instead of making a duplicate.
