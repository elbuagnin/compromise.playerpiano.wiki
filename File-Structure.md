# Sequencing File Structure
Under your root project directory, create a folder titled ```sequencing-data```. All the data files for compromise.playerpiano will go under this folder. The sub-folders are set so that Player Piano knows where to look for any particular directions.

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