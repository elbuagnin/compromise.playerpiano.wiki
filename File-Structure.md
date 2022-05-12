
# Sequencing File Structure
Under your root project directory, create a folder titled ```sequencing-data```. All the data files for compromise.playerpiano will go under this folder. The sub-folders are set so that Player Piano knows where to look for any particular directions.

## File Structure
```
[+] sequencing-data
 --- [+] classifiers
      --- [+] classification-keys
      --- [+] classifications-by-terms
      --- [+] classifier-patterns
      --- [+] terms-by-classifications
          remove-old-tag-exception.list
 --- [+] doc-processors
 --- [+] sub-sequences
 --- [+] tag-by-patterns
 --- [+] world-initialization
      --- [+] tags
      --- [+] words
     sequence.json
```

## Directories & Purpose
* **classifiers**: directories & files for discerning between multiple classifications
  * **classification-keys**: list of classifications as well as conversions for abbreviations
  * **classifications-by-terms**: lists of terms with at least two classifications to choose between
  * **classifier-patterns**: groups of matching patterns to test terms against to fuzzy-guess between classifications
  * **terms-by-classifications** lists of terms belonging grouped in files by classification
* **doc-processors**: custom node.js files to be dynamically included and ran as indicated from sequence instructions
* **sub-sequences**: sequence files of instructions
* **tag-by-patterns** **pattern matching and tagging file**
* **world-initialization**: Two directories of JSON files for assigning words & tags to the nlp world object.
  * **tags**: JSON files of all additional tags to be placed on the world object.
  * **words**: JSON files of all additional words to be placed on the world object.

## Files & Purpose
* **sequence.json**: The main sequence of instructions
* **remove-old-tag-exceptions.list**: A list of terms that are excluded from being untagged when tagged in a conflicting way.

