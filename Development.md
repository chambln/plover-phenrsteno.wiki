# Development

To-do:

  - \[x\] Use unicode IPA symbols for stroke notation
      - \[x\] If that works, convert my dictionaries to this new format
  - \[ \] Implement prefix keys
      - \[ \] Integrate with [prefix support](https://github.com/openstenoproject/plover/issues/974)
      - \[ \] Or use a Python dictionary as a workaround
  - \[ \] Combine `prefixes.json` and `suffixes.json` -\> `affixes.json` for simplicity
  - \[x\] Use `pypandoc` to have `setup.py` automatically convert `README.md` into rst

Ideas:

  - Use a corpus of word-to-IPA data to generate a fallback dictionary for perfectly phonetic translations
  - \[ \] Replace final t, d, and schwa with unique characters
      - \[ \] and so convert my dictionaries
