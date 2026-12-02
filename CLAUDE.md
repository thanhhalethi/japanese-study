# Irodori Dialog to Anki Deck: Reusable Request

Copy everything below the line into a new chat, attach the Irodori lesson PDF, and fill in the three values in the "Request" section.

---

## Request

- Lesson file: [attach the Irodori PDF, for example IRODORI_62-80.pdf]
- Audio range: [for example 02-01 to 02-20]
- Audio source: [paste the link to the website page with the Irodori audio files]

## Task

1. Read the attached Irodori PDF, including scanned pages, by viewing the page images.
2. Find the 聴解スクリプト (listening script) section at the end of the lesson. This is where the full transcript of each audio track is printed.
3. Make one card for every audio track in the range that has a printed transcript. Skip tracks with no printed transcript, and tell me which ones were skipped. Do not guess what the audio says.
4. First, show me the full list of cards in the chat so I can review it. Do not build the Anki file until I approve.
5. After I approve, download the MP3 file for each card's audio track from the audio source link. If a track cannot be found or downloaded, tell me which one and build that card without audio. Never attach audio from a different track.
6. Then create:
   - an Anki file (.apkg) that I can import into Anki, with the audio files packed inside it
   - the deck name: **japanese**

## Card format

### Front of the card

The Japanese dialog only, exactly as written in the script. No pronunciation and no meaning.

```
A: 在留カード、見せてください。
B: すみません。よくわかりません。
A: えー、在留カード、レジデンスカードです。
B: あ、はい。
```

### Back of the card

Start the back with the audio player for the track, so I can play it while reading the answer. Do not put audio on the front.

```
[sound:irodori_02-01.mp3]
```

Then one single section. Under **each** dialog line, put its pronunciation (romaji) and then its English meaning. Do not split the dialog, pronunciation and meaning into separate sections. After the dialog, list the new words.

```
A: 在留カード、見せてください。
   Zairyuu kaado, misete kudasai.
   Please show me your residence card.
B: すみません。よくわかりません。
   Sumimasen. Yoku wakarimasen.
   I'm sorry. I don't really understand.
A: えー、在留カード、レジデンスカードです。
   Ee, zairyuu kaado, rejidensu kaado desu.
   Um, your zairyuu card, your residence card.
B: あ、はい。
   A, hai.
   Oh, yes.

New words:
在留カード zairyuu kaado (n) residence card
見せる miseru (v) to show
～てください te kudasai (exp) please do
すみません sumimasen (exp) excuse me, I'm sorry
よく yoku (adv) well
わかる wakaru (v) to understand
えー ee (interj) um, well
レジデンスカード rejidensu kaado (n) residence card (from English)
です desu (exp) is, am, are
あ a (interj) oh
はい hai (interj) yes
```

## Rules for the new words list

- List the key words on **every** card, even if they already appeared on an earlier card.
- One word per line, in this format: `kanji/kana romaji (type) English meaning`
- Give verbs in dictionary form, and note the form used in the dialog when it helps (for example, わかりました: past form of わかる).
- Word type labels:
  - (v) verb
  - (n) noun
  - (adv) adverb
  - (pron) pronoun
  - (particle) particle
  - (interj) interjection
  - (conj) conjunction
  - (exp) set expression

## Rules for pronunciation

- Use the romaji style printed in the Irodori book (long vowels written as double letters, for example "arigatoo", "eego", "menkyoshoo").
- Read room numbers and similar numbers digit by digit, as the book teaches (213 = ni ichi san).
- For lines in other languages (for example Chinese or Indonesian), keep the original on the front, and on the back give the romanization in brackets and its English meaning.

## Anki file settings

- Deck name: japanese
- Tags: irodori_starter, the lesson number (for example L2), and the audio ID (for example audio_02-01)
- Give each card a stable ID based on the audio ID, so that importing an updated file replaces the old card instead of creating a duplicate.
- Audio: name each file irodori_<audio ID>.mp3 (for example irodori_02-01.mp3), add it to the package media, and reference it on the back with [sound:irodori_02-01.mp3]. Using the same file name each time means a re-import updates the audio rather than adding a copy.
- Font: Aptos (fall back to a Japanese font for kanji), black text on a white background.
