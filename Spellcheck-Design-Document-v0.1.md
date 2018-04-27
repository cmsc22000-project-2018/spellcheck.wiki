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


# Class Breakdown
### Class: Word
#### Data Types:
+ is_misspelled: bool
+ has_suggestion: bool

#### Functions:
+ parse(string): Word

   Takes an input and turns it into a word

+ is_prefix(word, word): Bool

   Checks whether the word can have a prefix

+ word_contains(string, string): Bool

   Checks whether the word is contained in the dictionary

+ parse_file(file): *words

   Walks through a file and generates a list of words

### Class: Dictionary
#### Data Type:
+ dict: trie

#### Functions:
+ valid_word(string, dict): bool

   Takes in a word and returns true if the word is contained in the dictionary

+ add_word(string): word

   Add the specified word into the dictionary

+ parse_dictionary(file): dict

   Takes a file containing a list of words to make up a dictionary, then creates a trie containing the dictionary of those words


### Class: Word_Suggestion
#### Data Types:
+ correct_word: string
+ misspelled_word: string
+ min_lev_distance: int
+ max_no_suggestions: int
+ trie

#### Functions:
+ remove_punctuation(string):void

   Strips a string of any punctuation

+ find_lev_distance(string, string): int

   finds the levenshtein distance between the misspelled word and words from the trie

+ generate_suggestions(string, trie): *word

   Generates a list of suggestions for a misspelled word 

+ shave_word(string): string

   Generates different combinations of a misspelled word to find similar words


### Class: Interface
#### Data Types:
+ full_text_search: string

#### Functions:
+ highlight_word(string): void

   Highlights or identifies the misspelled word

+ save_file(file): file

   An option to save the file automatically after a correction

+ save_as_another(file): file

   An option to save the corrections as a new file after a correction


### Class: Interactive
#### Data Types:
+ file: file

#### Functions:
+ parse_file(file): string

   Takes in a file and goes through each word int the file

+ ignore_word(string): void

   Allows the user to ignore a word suggestion they do not prefer

+ replace_word(string):string

   Replaces the misspelled word with the correct word

+ alternate_spelling(string, spelling): string

   Allows the user to specify an alternate spelling for a misspelled word


### Class: Batch_mode
#### Data Structures: 
+ suggested_words_list: *string

#### Functions:
+ generate_replacement(file):file

   Generates a file similar to the input file, except all misspelled words are replaced with their closest suggestions

+ generate_misspelled_words(file):file

   Generates a file containing a list of all misspelled words from the input file and their closest replacements


