# Design Document for Spellcheck
## Purpose 
A tool which, given a text, will search for misspelled words and will suggest alternative spellings.

## Modes
1. **Interactive**

   Takes in a file and allows the user to interactively correct misspellings through user’s selection of possible suggestions for correction. 

2. **Batch Mode**

   Takes in a file and replace all misspelled word with the best corrections possible

## Method
#### Dictionary

Given a dictionary, we must be able to determine if words are inside the dictionary, and thus our definition of whether a word is spelled correctly is if it is contained inside the dictionary. the dictionary will be stored in a trie for efficiency.


#### Levenshtein Distance

[Levenshtein Distance](https://en.wikipedia.org/wiki/Levenshtein_distance) is a metric that computes the edit difference between two sequences. The smaller the edit distance between two words, the closer a word will be to another.
   
`cat -> hat    `: Levenshtein distance = 1

`cat -> apricot`: Levenshtein distance = 6


#### Calculating the Minimum Levenshtein Distance

   By finding the word with the smallest Levenshtein Distance from another word, we can predict that that word was the most likely word the user meant to type. This will allow generating suggestions for a misspelled word by using the words in the dictionary as a list of possible words.


## Interface
**TODO** Flesh out interface

_placeholder information below_
### Interactive mode
The user runs

`./spell-check file.txt`

and receives output

`and then the fox jomped over the fens
                  ^^^^^^`

and then possible alternative spellings follow (jumped, jammed, dumped...).
