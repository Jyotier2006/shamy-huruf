# Changelog

## 0.1.0

- `fold` reduces the alef forms, alef maqsura, the hamza seats, ta marbuta, the ligatures, the
  diacritics, the tatweel and the Arabic and Persian digits to one shape, with flags for the
  two distinctions worth keeping.
- `remove_diacritics` strips the marks and the tatweel only.
- `search_key` builds the key to index or compare on, `same` compares two of them.
- `dedupe` keeps the first spelling of each key in order; `duplicates` reports the pairs it
  would drop.
- `collapse_whitespace` and `has_arabic` helpers.
- A command line for all of it.
