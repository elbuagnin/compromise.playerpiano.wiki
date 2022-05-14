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

## Purpose
The worker `discern.js` is used to make a fuzzy decision on whether any given term is one classification or another. First, it requires a list of classifications given by files in the directory `classification-keys`. Then it searches the document for any terms listed in any file called upon in the `classifications-by-terms` directory. These lists of terms include possible classifications for each term. Then the worker will inspect the contextual terms around the term in question by using the files located in the `classifier-patterns` directory. These files deal with one classification per file, and apply many patterns against the term and its context, resulting in a score for that classification applied to the term being examined. Finally, the worker will compare all the scores form all the classifications and pick the highest scoring classification to tag the term with.

### Process Flow
1. Define classifications using files in the `classification-keys` directory.
2. Look for terms in the document that are listed in the `classifications-by-terms` files.
3. Create a list of possible classifications for the term.
4. For each classification, use a file from `classifier-patterns` to test the term and its surrounding words against. 
5. Assign a score to each possible classification.
6. Choose the classification with the highest score.
7. If indicated by the sequence instruction, remove the old tags.
8. Tag the term with the winning classification.
