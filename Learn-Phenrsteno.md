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

- ["Trash"][wt-trash] is pronounced /traʃ/, so its stroke is `traʃ`

![stroke-trash]

- ["Send"][wt-send] is pronounced /sεnd/, so its stroke is `send` (the `e` key is used for the /ε/ phoneme).

![stroke-send]

- ["Tetris"][wt-Tetris] has two syllables: /tε trɪs/, so its strokes are `te/trɪf` (`-f` is also used for the /v/ and /s/ phonemes).

![stroke-Tetris]

- ["Race"][wt-race] (/reɪs/) and ["raise"][wt-raise] (/reɪz/) are distinguished only by their last phoneme. Their strokes are `reɪf` and `reɪz`, respectively.

![stroke-race] ![stroke-raise]

- ["Strange"][wt-strange] is pronounced /streɪndʒ/, so its stroke is `streɪndʃ` (since `-ʃ` is also used for /ʒ/).

![stroke-strange]

- For a word like ["bidding"][wt-bidding] we can use `-g` to append the '-ing' suffix: `bɪd` for 'bid', but `bɪdg` for 'bidding' (otherwise it would be two syllables: `bɪ/dɪng` for /bɪ dɪŋ/).

![stroke-bid] ![stroke-bidding]

- ["Piled"][wt-piled] is pronounced /paɪld/, so its stroke is `paɪdl` (the `-d` key acts as the `{^ed}` suffix in this case, despite occuring before `-l`).

![stroke-piled]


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