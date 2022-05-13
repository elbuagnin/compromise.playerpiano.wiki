# Sub-Sequences
## Files & Directories
#### Player Piano worker
```compromise.playerpiano/workers/sequencer.js```
#### Calling Module Data File
```project-home/sequencing-data/sub-sequences/```

## Purpose
Sub-sequences are sets of instructions just like the main Sequence. They exist in order to keep all the instructions as a whole neat, readable, and organized. Typically, a sub-sequence will be a set of related actions with a shared purpose. For instance, a sub-sequence may contain a set of actions that work together to detect and tag all the verbals in a document. This way, in the main sequence, only a single instruction is needed that indicates verbal tagging is occurring at this step.

## Example
### Calling Instruction in sequence.json
```
"Progressive Verbs & Verbals": {
    "order": "6",
    "action": "sub-sequence",
    "payload": { "file": "progressive-verbals" }
  },
```
### Sub-Sequence: "file": "progressive-verbals"
```
{
  "Tag words ending in 'ing' that are Progressive Verbs & Verbals": {
    "order": "1",
    "action": "process",
    "parseBy": "process",
    "scope": "document",
    "source": "payload",
    "payload": { "process": "ing-verbals" }
  },

  "Disambiguate tagged Progressive Verbals": {
    "order": "2",
    "action": "discern",
    "parseBy": "pattern",
    "scope": "phrase",
    "source": "payload",
    "payload": {
      "pattern": "#ProgressiveVerbal",
      "classifications": [
        "verbalNoun",
        "presentProgressive",
        "presentParticiple",
        "gerund"
      ]
    }
  },

  "Post Assignment Impacts": {
    "order": "3",
    "action": "tag",
    "parseBy": "pattern",
    "scope": "phrase",
    "source": "file",
    "payload": {
      "file": "progressive-verbals-pai"
    }
  },

  "Untag disambiguated ProgressiveVerbals": {
    "order": "4",
    "action": "tag",
    "parseBy": "pattern",
    "scope": "document",
    "source": "file",
    "payload": { "file": "remove-progressiveVerbals" }
  }
}
```

## Structure and Trait Breakdown
Sub-sequences are identical to the structure of the main sequence:
[Main Sequence Structure](https://github.com/elbuagnin/compromise.playerpiano/wiki/Sequence#instruction-structure)
