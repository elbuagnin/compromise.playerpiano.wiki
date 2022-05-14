# Classifier Keys
## Files & Directories
#### Player Piano worker
```sequencing-data/classifiers/classification-keys```
#### Calling Module File Structure
```project-home/sequencing-data/classifiers/classification-keys/```

All files in this directory will be loaded.

## Purpose
This file contains and defines all the classifications that the module will be using. It also is a translation table between the abbreviation of a classification and its full name. Abbreviations were included since some potential term files could easily be in the tens of thousands and load-up times would benefit from not spelling every word out. Take the WordNet files, for instance.

## JSON Structure
`_label_: { "fullname": _name_, "abbreviation": _abbr_}`

## Example
```
{
  "Adjectives": { "fullname": "adjective", "abbreviation": "jj" },
  "Adverbs": { "fullname": "adverb", "abbreviation": "rb" },
  "Conjunctions": { "fullname": "conjunction", "abbreviation": "cn" },
  "Coordinating Conjunctions": {
    "fullname": "coordinatingConjunction",
    "abbreviation": "co"
  },
  "Subordinating Conjunctions": {
    "fullname": "subordinatingConjunction",
    "abbreviation": "sub"
  },
  "Determiners": { "fullname": "determiner", "abbreviation": "dt" },
  "Gerunds": { "fullname": "gerund", "abbreviation": "vlg" },
  "Infinitives": { "fullname": "infinitive", "abbreviation": "vli" },
  "Nouns": { "fullname": "noun", "abbreviation": "nn" },
  "Past Participles": { "fullname": "pastParticiple", "abbreviation": "vlpp" },
  "Present Participles": {
    "fullname": "presentParticiple",
    "abbreviation": "vlpr"
  },
  "Prepositions": { "fullname": "preposition", "abbreviation": "in" },
  "Indefinite Pronouns": {
    "fullname": "indefinitePronoun",
    "abbreviation": "pi"
  },
  "Verbs": { "fullname": "verb", "abbreviation": "vv" },
  "Verbal Nouns": { "fullname": "verbalNoun", "abbreviation": "vlnn" },
  "Present Progressive Verbs": {
    "fullname": "presentProgressive",
    "abbreviation": "vvp"
  }
}
```