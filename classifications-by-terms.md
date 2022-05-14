# Classifications by Terms
## Files & Directories
#### Player Piano Worker
`compromise.playerpiano/workers/discern.js`
#### Calling Module Directory Path
`project-home/sequencing-data/classifiers/classifications-by-terms/`

## Purpose
The JSON files holds a list of terms and the different possible classifications that the term can serve in text. The Discern process will use this base information to search for these terms in the text and then run a set of rules to determine which classification the term actually serves in this text based off of context.

## Example
```
{
  "after": {
    "list": "subordinating-conjunctions",
    "term": { "word": "after", "classifications": ["sub", "in"] }
  },
  "before": {
    "list": "subordinating-conjunctions",
    "term": { "word": "before", "classifications": ["sub", "in"] }
  },
  "once": {
    "list": "subordinating-conjunctions",
    "term": { "word": "once", "classifications": ["jj", "sub", "nn", "rb"] }
  },
  "since": {
    "list": "subordinating-conjunctions",
    "term": { "word": "since", "classifications": ["sub", "in", "rb"] }
  },
  "so": {
    "list": "subordinating-conjunctions",
    "term": { "word": "so", "classifications": ["sub", "pn", "rb"] }
  },
  "that": {
    "list": "subordinating-conjunctions",
    "term": { "word": "that", "classifications": ["sub", "jj", "pn", "rb"] }
  },
  "until": {
    "list": "subordinating-conjunctions",
    "term": { "word": "until", "classifications": ["sub", "in"] }
  }
}
```