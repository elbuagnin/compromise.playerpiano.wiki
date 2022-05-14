# Sequence
## Files & Directories
#### Piano Player worker
```compromise.playerpiano/workers/sequencer.js```
#### Calling Module File Path
```project-home/sequencing-data/sequence.json```

## Purpose
The sequence.json file contains the main sequence of instructions for the Player Piano to execute.
Instructions can be sub-sequences, where instruction-sets are grouped by purpose in other files, thereby improving readability.
They can also directly manipulate the document or call a single file or suitable directory of files to execute.

### Example
```
{
  "Initial Document Processing": {
    "order": "1",
    "action": "sub-sequence",
    "payload": { "file": "pre-processing" }
  },

  "Initial Document Pattern Tagging": {
    "order": "2",
    "action": "tag",
    "parseBy": "pattern",
    "scope": "document",
    "source": "directory",
    "payload": { "directory": "pre-processing" }
  },

  "Compound Terms": {
    "order": "3",
    "action": "tag",
    "parseBy": "pattern",
    "scope": "document",
    "source": "directory",
    "payload": { "directory": "compound-terms" }
  },

  "Phrase Breaks": {
    "order": "4",
    "action": "tag",
    "parseBy": "pattern",
    "scope": "document",
    "source": "file",
    "payload": {
      "file": "phrase-breaks"
    }
  },

  "Infinitives": {
    "order": "5",
    "action": "sub-sequence",
    "payload": { "file": "infinitives" }
  },

  "Progressive Verbs & Verbals": {
    "order": "6",
    "action": "sub-sequence",
    "payload": { "file": "progressive-verbals" }
  },

  "Term Lists": {
    "order": "7",
    "action": "discern",
    "parseBy": "term",
    "scope": "phrase",
    "source": "directory",
    "payload": { "directory": "." }
  },

  "Clean up": {
    "order": "8",
    "action": "tag",
    "parseBy": "pattern",
    "scope": "document",
    "source": "file",
    "payload": { "file": "cleanup" }
  }
}
```
## Instruction Properties
* **order**: the order in which the instruction gets executed
* **action**: the action to be taken
* **parseBy**: the method used to parse the document
* **scope**: at what level do we break down the document for processing?
* **source**: source type of instruction details
* **payload**: container and name of what is delivering what

## Property Breakdown
### order
Any integer number. Numbers can be the same, but if so, the order they will execute in will be at the whim of the file server.
### action
The Actions that can be taken are:
* **sub-sequence**: run a subset of instructions
* **tag**: attempt to match a pattern and then apply a tag or remove a tag
* **process**: call a custom process script that directly manipulates the document
* **discern**: match a pattern and then run that match through several rules to determine whether the term is of any particular classification or not.

### parseBy 
What is the parsing method? 
* **pattern**: match a pattern using compromise match syntaxes
* **term**: use a list of terms and see if any are in the document, then act on those terms

### scope
How is the document divided for processing?
* **document**: process the whole document as one
* **sentence**: process sentence by sentence 
* **phrase**: process the document phrase by phrase using a #PhraseBreak tag

### source
What is the source of the parsing and pattern data?
* **directory**: Use all the files in this directory to process the document
* **file**: Use all the data in this file to process the document
* **payload**: Use this single data object contained within this instruction

### payload
This is an container object that contains the details needed to continue with the instruction. Depending on the source specified, it may contain the directory name, file name, or the actual processing data for single action.