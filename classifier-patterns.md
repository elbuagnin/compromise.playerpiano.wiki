# Classifier Patterns
## Files & Directories
#### Player Piano Worker
`compromise.playerpiano/workers/discern.js`
#### Calling Module Directory Path
`project-home/sequencing-data/classifiers/classifier-patterns`

## Purpose
The classifier patterns files contain a battery of patterns that are applied to the surrounding text of a term in question to ascertain what classification a term might be given that it could serve many classifications. Each file holds test patterns for a single classification. The patterns within a file use negative, improbable, probable, and positive tests. After all the patterns have been applied, the classification will be assigned a score. The `discern.js` worker will then chose the classification with the highest score to assign to the term.

## Example
```
{
  "adverb negative 1": {
    "classification": "adverb",
    "type": "negative",
    "pattern": "%word% #Noun",
    "scope": "phrase"
  },
  "adverb negative 1": {
    "classification": "adverb",
    "type": "negative",
    "pattern": "%word% #Pronoun",
    "scope": "phrase"
  },
  "adverb negative 1": {
    "classification": "adverb",
    "type": "negative",
    "pattern": "%word% #Preposition",
    "scope": "phrase"
  },
  "adverb negative 1": {
    "classification": "adverb",
    "type": "negative",
    "pattern": "%word% #Noun",
    "scope": "phrase"
  },
  "adverb negative 1": {
    "classification": "adverb",
    "type": "negative",
    "pattern": "#Adjective %word%",
    "scope": "phrase"
  },
  "adverb negative 1": {
    "classification": "adverb",
    "type": "negative",
    "pattern": "!#Adverb #Conjunction %word%",
    "scope": "phrase"
  },
  "adverb negative 1": {
    "classification": "adverb",
    "type": "negative",
    "pattern": "%word% #Conjunction #Adverb",
    "scope": "phrase"
  },

  "adverb probable 1": {
    "classification": "adverb",
    "type": "probable",
    "pattern": "%word% #Verb",
    "scope": "phrase"
  },
  "adverb probable 1": {
    "classification": "adverb",
    "type": "probable",
    "pattern": "%word% #Adjective",
    "scope": "phrase"
  },
  "adverb probable 1": {
    "classification": "adverb",
    "type": "probable",
    "pattern": "%word% #Adverb",
    "scope": "phrase"
  },
  "adverb probable 1": {
    "classification": "adverb",
    "type": "probable",
    "pattern": "[#PastTense|#PresentTense|#FuturePerfect|#PerfectTense] %word%",
    "scope": "phrase"
  },

  "adverb positive 1": {
    "classification": "adverb",
    "type": "positive",
    "pattern": "%word% #Conjunction #Adverb",
    "scope": "phrase"
  },
  "adverb positive 1": {
    "classification": "adverb",
    "type": "positive",
    "pattern": "#Adverb #Conjunction %word%",
    "scope": "phrase"
  }
}

```