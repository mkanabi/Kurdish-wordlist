# Kurdish Wordlist · لیستی وشەی کوردی

**About 12,000 Kurdish (Sorani) words in plain text files, sorted by length and by topic.**

Free to use in games, spell checkers, keyboards, language-learning apps and NLP projects. Each file has one word per line, in Arabic-based Kurdish script, UTF-8.

## What's inside

### By length

| File | Words |
| --- | ---: |
| `3_letter_words.txt` | 933 |
| `4_letter_words.txt` | 1,779 |
| `5_letter_words.txt` | 2,051 |
| `6_letter_words.txt` | 2,012 |
| `7_letter_words.txt` | 1,559 |
| `8_letter_words.txt` | 995 |
| `9_letter_words.txt` | 569 |
| `10_letter_words.txt` | 279 |
| `11_letter_words.txt` | 117 |
| `12_letter_words.txt` | 69 |
| `13_letter_words.txt` | 29 |
| `14_letter_words.txt` | 16 |
| `16_letter_words.txt` | 3 |
| `18_letter_words.txt` | 1 |

### By topic

| File | Words |
| --- | ---: |
| `Animal Names.txt` | 325 |
| `Bird Names.txt` | 178 |
| `Farm Animals.txt` | 29 |
| `Country Names.txt` | 193 |
| `Currencies.txt` | 155 |
| `Emotions.txt` | 433 |
| `Fruit Names.txt` | 34 |
| `Vegtables Names.txt` | 33 |
| `Herbs and Spices Names.txt` | 35 |
| `Plants Names.txt` | 47 |
| `School Related Words.txt` | 104 |
| `Summer Olympic Sports.txt` | 58 |
| `Winter Olympic Sports.txt` | 12 |

## Usage

Download a single file, or clone the whole repo:

```bash
git clone https://github.com/mkanabi/Kurdish-wordlist.git
```

Read a list in Python:

```python
with open("5_letter_words.txt", encoding="utf-8") as f:
    words = [line.strip() for line in f if line.strip()]
```

Or in JavaScript:

```js
const words = (await fetch(
  "https://raw.githubusercontent.com/mkanabi/Kurdish-wordlist/main/5_letter_words.txt"
).then(r => r.text())).split("\n").map(w => w.trim()).filter(Boolean);
```

Letter counts are counted in Kurdish letters, so a word like `ڕۆژ` counts as 3.

## Contributing

The list is a work in progress, and help is welcome:

- Add missing words, or a new topic file.
- Fix spelling mistakes, or remove words that don't belong.
- Keep one word per line, UTF-8, with no extra spaces.

Open a pull request, or an issue if you'd rather just send a list of words.
