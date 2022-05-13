# Tagging
## Files & Directories
#### Player Piano worker:
```compromise.playerpiano/workers/tagger.js```
#### Calling Module Instructions Directory:
```project-home/sequencing-data/tag-by-patterns/```
## Purpose
The tagger looks for patterns in the document using Compromise matching syntax and then tags or untags them.
## Example
```
{
  "Commas": {
    "order": "1",
    "term": ".",
    "pattern": "#Comma",
    "tag": "#PhraseBreak",
    "disambiguate": false
  },

  "Subordinating Conjunctions": {
    "order": "2",
    "term": "^.",
    "pattern": ". #SubordinatingConjunction+",
    "tag": "#PhraseBreak",
    "disambiguate": false
  },

  "Relative Pronouns": {
    "order": "2",
    "term": "^.",
    "pattern": ". #RelativePronoun+",
    "tag": "#PhraseBreak",
    "disambiguate": false
  }
}
```
## Instruction Structure
* **order**: The order to execute the instructions. Numbers may be the same, but the executed order will be up to the whim of the file system.
* **term**: This term within the matched pattern will be tagged or untagged accordingly.
* **pattern**: This is the pattern to match withing the document. It uses [Compromise match syntax](https://observablehq.com/@spencermountain/compromise-match-syntax).
* **tag**: This tag will be applied to the term.
* **untag**: This tag will be removed from the term.
* **disambiguate**: [true|false] If true, the tagger will remove any prior tags that are not in the exception list.