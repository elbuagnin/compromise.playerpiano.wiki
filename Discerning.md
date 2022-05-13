# Discerning
## Files & Directories
#### Player Piano worker
```compromise.playerpiano/workers/discern.js```
#### Calling Module File Structure
```
sequencing-data
 --- [+] classifiers
      --- [+] classification-keys
      --- [+] classifications-by-terms
      --- [+] classifier-patterns
      --- [+] terms-by-classifications
```
* ```classification-keys```: contains files with classification terms and translations for abbreviations
* ```classifications-by-terms```: contains files with term lists - each term includes possible classifications
* ```classifier-patterns```: files of single classifications and matching tests that indicate the classification upon success
* ```terms-by-classifications```: files with a single classification and all the words that match the classification