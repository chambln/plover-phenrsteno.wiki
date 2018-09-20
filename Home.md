# Installation guide

[See the readme for instructions.](https://github.com/contrum/phenrsteno#installation)

# What is Phenrsteno?

Phenrsteno is a truly phonetic stenotype system for [Plover](https://github.com/openstenoproject/plover "GitHub repository for Plover"). It’s designed for non-rhotic accents such as Received Pronunciation, but really anyone might like to use it or adapt it to their dialect.

![Stenotype layout for Phenrsteno](./png/layout.png)

The symbols printed on the keys are [IPA](https://en.wikipedia.org/wiki/IPA) symbols, and they represent [phonemes](https://en.wikipedia.org/wiki/Phoneme)—the elementary units of sound that make up words. This allows Phenrsteno to be completely phonetic and independent of spelling.

To see more, continue to \[\[Learn Phenrsteno\]\].

## Etymology

Phenrsteno (/ˌfεnə'stεnəʊ/) is a very aggressive portmanteau of PHonemic English Non-Rhotic STENOgraphy.

# Development

To-do:

  - \[ \] Support for popular steno machines
  - \[ \] Have the plugin provide this repo's dictionaries to the user on installation
  - \[ \] Implement prefix keys
      - \[ \] Integrate with [prefix support](https://github.com/openstenoproject/plover/issues/974)
      - \[ \] Or use a Python dictionary as a workaround

Ideas:

  - Use a corpus of corresponding word-IPA data to generate a fallback dictionary for exact phonetic translations
