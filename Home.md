# Installation guide

[See the readme for instructions](https://github.com/contrum/phenrsteno#installation).

# What is Phenrsteno?

Phenrsteno is a machine shorthand theory implemented as a system for [Plover](https://github.com/openstenoproject/plover "GitHub repository for Plover"). It's designed for [non-rhotic](https://en.wikipedia.org/wiki/Rhoticity_in_English) accents—British English in particular—but really anyone might like to use it or adapt it to their own [idiolect](https://en.wiktionary.org/wiki/idiolect).

![Stenotype layout for Phenrsteno](./png/layout.png)

The symbols printed on the keys are [IPA](https://en.wikipedia.org/wiki/IPA) symbols, and they represent [phonemes](https://en.wikipedia.org/wiki/Phoneme)—the elementary units of sound that make up words. This allows Phenrsteno to be completely phonetic and independent of spelling.

To see more, continue to \[\[Lesson 1: Phonemes\]\].

## History

Theories like StenEd and Phoenix are largely phonetic. Many words can be stroked phonetically to produce the written counterpart, and this is one technique that helps stenographers to surpass real-time speeds. To maximise this effect, I wanted to design a theory that equates sound with text in an intuitive way. To me that meant aligning steno strokes with proper phonetic theory.

Why non-rhotic? Well, I'm from the East Midlands in the UK, and here we don't pronounce our r's unless they're followed by a vowel. American theories like StenEd mean I have to subvocalise with an American accent, which creates mental friction when writing. I made this theory so that my fingers could turn the voice in my head into text on-screen as smoothly as possible.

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
  - Create a 2-key combo table like [this one](https://redd.it/78ei3n)