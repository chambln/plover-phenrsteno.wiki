# Phonemes

Theories like StenEd and Phoenix are largely phonetic. Many words can be stroked phonetically to produce the written counterpart, and this is one technique that helps stenographers to surpass real-time speeds. Phenrsteno borrows from that, but implements it in a way that consistently agrees with proper phonetic theory.

Linguists use the word **[phoneme](https://en.wikipedia.org/wiki/Phoneme)** to describe a language’s fundamental units of sound. For example, the words /sɪt/ (sit) and /bɪt/ (bit) each have three phonemes, but only two in common: /ɪ/ and /t/. They are distinguished strictly by their first phoneme. Other examples of English phonemes are /k/, /g/, /θ/, /ə/, /ɑː/, and /iː/. The symbols used to represent these phonemes are part of the [International Phonetic Alphabet (IPA)](https://en.wikipedia.org/wiki/International_Phonetic_Alphabet).

# The layout

The Phenrsteno layout is built to transcribe phonemes, so printed on the keys are the IPA symbols that represent those phonemes. Below is a **simplified** diagram of the layout.

![Phenrsteno layout with simple legends](./png/layout-simple.png)

To transcribe a word, first split it into syllables, then for each syllable think about:

1.  How the syllable is **pronounced**
2.  The sequence of **phonemes** that describe its pronunciation
3.  The steno **stroke** for each phoneme

Step (1) you already know. Then there are some resources to help you with step (2) if you get stuck:

  - Look it up in [this chart on Wikipedia](https://en.wikipedia.org/wiki/International_Phonetic_Alphabet_chart_for_English_dialects)
  - Look up your word on [Wiktionary](https://en.wiktionary.org/wiki/Wiktionary:Main_Page) and see if it has an IPA transcription

For step (3) you should memorise the information in the diagrams and tables in this article.

## Worked examples

- ["Trash"][wt-trash] is pronounced /traʃ/, so its stroke is [`traʃ`][stroke-trash].
- ["Send"][wt-send] is pronounced /sεnd/, so its stroke is [`send`][stroke-send] (the `e` key is used for the /ε/ phoneme).
- ["Tetris"][wt-Tetris] has two syllables: /tε trɪs/, so its strokes are [`te/trɪf`][stroke-Tetris] (`-f` is also used for the /v/ and /s/ phonemes).
- ["Race"][wt-race] (/reɪs/) and ["raise"][wt-raise] (/reɪz/) are distinguished only by their last phoneme. Their strokes are [`reɪf`][stroke-race] and [`reɪz`,][stroke-raise] respectively.
- ["Strange"][wt-strange] is pronounced /streɪndʒ/, so its stroke is [`streɪndʃ`][stroke-strange] (since `-ʃ` is also used for /ʒ/).
- For a word like ["bidding"][wt-bidding] we can use `-g` to append the '-ing' suffix: [`bɪd`][stroke-bid] for 'bid', but [`bɪdg`][stroke-bidding] for 'bidding' (otherwise it would be two syllables: `bɪ/dɪng` for /bɪ dɪŋ/).
- ["Piled"][wt-piled] is pronounced /paɪld/, so its stroke is [`paɪdl`][stroke-piled] (the `-d` key acts as the `{^ed}` suffix in this case, despite occuring before `-l`).

# Chorded phonemes

This sections describes how you can transcribe phonemes other than those printed on the keys.

Linguists divide syllables into three parts: onset, nucleus, and coda. The onset is the initial consonant sound or sounds, the nucleus is the vowel sound in the middle, and the coda is the final consonant sound or sounds.

## Onset (initial consonants)

![Phenrsteno onset](./png/layout-onset.png)

Chorded phonemes under the left hand:

| Initial consonant | Left-hand stroke |
| :---------------- | :--------------- |
| /f/               | `sb`             |
| /v/               | `sd`             |
| /k/               | `pb`             |
| /l/               | `td`             |
| /j/               | `wr`             |
| /tʃ/, /tj/        | `twr`            |
| /dʒ/, /dj/        | `dwr`            |
| /ʃ/               | `swr`            |
| /g/               | `pt`             |
| /h/               | `ptw`            |
| /n/               | `bd`             |
| /m/               | `bdr`            |
| /θ/, /ð/          | `bt`             |

## Nucleus (vowels)

![Phenrsteno nucleus](./png/layout-nucleus.png)

Some secondary vowel sounds are shown in the diagram above. Diphthongs like /aɪ/ and /eɪ/ arise naturally from the layout, whereas strokes for the other vowel sounds are in the table below. Notice that when transcribing /ə/ you’re not pressing any vowel keys at all.

| Stroke                 | Vowel                 |
| :--------------------- | :-------------------- |
| `ae`                   | /ɒ/                   |
| `ɪʊ`                   | /iː/                  |
| `eʊ`                   | /uː/                  |
| `aɪʊ` or sometimes `a` | /ɑː/                  |
| `aeɪʊ`                 | /ɔː/                  |
| `aeʊ`                  | /əʊ/ or /oʊ/          |
| `eɪʊ`                  | stressed /əː/ or /ɜː/ |
| `-`                    | unstressed /ə/        |

`eɪʊ` is used to differentiate between, for example, unstressed verb 'has' (/həz/) and stressed pronoun 'hers' (/həːz/). The former has a *short, unstressed* /ə/ sound, so no vowel keys are pressed; whereas the latter has a *longer, drawn out* sound /əː/ and so `eɪʊ` is used instead.

## Coda (final consonants)

![Phenrsteno coda](./png/layout-coda.png)

Chorded phonemes under the right hand's fingers:

| Final consonant | Right-hand stroke |
| :-------------- | :---------------- |
| /p/             | `-ft`             |
elif 'e' in 
| /b/             | `-ftʃ`            |
| /k/             | `-td`             |
| /θ/, /ð/        | `-tdʃ`            |
| /ŋ/             | `-ng`             |
| /m/             | `-ftnd`           |

# Put it all together

Here is the fulo diagram for reference:

![Full Phenrsteno layout](./png/layout.png)


[wt-trash]:   https://en.wiktionary.org/wiki/trash#Pronunciation
[wt-send]:    https://en.wiktionary.org/wiki/send#Pronunciation
[wt-Tetris]:  https://en.wiktionary.org/wiki/Tetris#Pronunciation
[wt-race]:    https://en.wiktionary.org/wiki/race#Pronunciation
[wt-raise]:   https://en.wiktionary.org/wiki/raise#Pronunciation
[wt-strange]: https://en.wiktionary.org/wiki/strange#Pronunciation
[wt-bidding]: https://en.wiktionary.org/wiki/bidding#Pronunciation
[wt-piled]:   https://en.wiktionary.org/wiki/piled#Pronunciation

[stroke-trash]:   ./png/example/trash.png
[stroke-send]:    ./png/example/send.png
[stroke-Tetris]:  ./png/example/Tetris.png
[stroke-race]:    ./png/example/race.png
[stroke-raise]:   ./png/example/raise.png
[stroke-strange]: ./png/example/strange.png
[stroke-bid]:     ./png/example/bid.png
[stroke-bidding]: ./png/example/bidding.png
[stroke-piled]:   ./png/example/piled.png
