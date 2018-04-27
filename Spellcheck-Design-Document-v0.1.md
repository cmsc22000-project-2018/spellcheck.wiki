# Design Document for Spellcheck
## Purpose 
A tool which, given a text, will search for misspelled words and will suggest alternative spellings.

## Modes
1. **Interactive**

   Takes in a file and allows the user to interactively correct misspellings through user’s selection of possible suggestions for correction. 

2. **Batch Mode**

   Takes in a file and replace all misspelled word with the best corrections possible

## Program Overview
### Class: Word
#### Data Types:
+ is_misspelled: bool
+ has_suggestion: bool

#### Functions:
+ parse(string): Word

   Takes an input and turns it into a word
+ is_prefix(word, word): Bool

   checks whether the word can have a prefix
+ word_contains(string, string): Bool
+ parse_file(file): *words

### Class: Dictionary
#### Data Type:
+ dict: trie

#### Functions:
+ valid_word(string, dict): bool
+ add_word(string): word
+ parse_dictionary(file): dict

### Class: Word_Suggestion
#### Data Types:
+ correct_word: string
+ misspelled_word: string
+ min_lev_distance: int
+ max_no_suggestions: int
+ trie

#### Functions:
+ remove_punctuation(string):void
+ find_lev_distance(string, string): int
+ generate_suggestions(string, trie): *word
+ shave_word(string): string

### Class: Interface
#### Data Types:
+ full_text_search: string

#### Functions:
+ highlight_word(string): void
+ save_file(file): file
+ save_as_another(file): file

### Class: Interactive
#### Data Types:
+ file: file

#### Functions:
+ parse_file(file): string
+ ignore_word(string): void
+ replace_word(string):string
+ alternate_spelling(string, spelling): string

### Class: Batch_mode
#### Data Structures: 
+ suggested_words_list: *string

#### Functions:
+ generate_replacement(file):file
+ generate_misspelled_words(file):file


Specifications For Functions
+ parse(string): Word
//inputs a string from a user and turns it into a word

+ is_prefix(word, word): Bool
//checks whether the word can have a prefix

+ word_contains(string, string): Bool
//checks whether the word is contained in the dictionary


+ valid_word(string, dict): bool 
//takes in a word structure and returns true if it is a part of the dictionary

 + add_word(string): word
//inputs the corrected word

+ parse_dictionary(file): dict
//takes in a file and puts it into a trie

+ remove_punctuation(string):void
//removes the punctiotion attached next to the word so that the word can be copared correctly for misspellings

+ find_lev_distance(word, word): int
//finds the levenshtein distance between the misspelled word and words from the trie
https://en.wikipedia.org/wiki/Levenshtein_distance

+ generate_suggestions(string, trie): *word
//Generates suggestions for word if it was previously misspelled 

+ shave_word(string): string
//generates different combinations of a misspelled word to find similar words

+ highlight_word(string): void
//highlights the misspelled word

+ save_file(file): file
//option to save the file automatically after a correction
+ save_as_another(file): file
//option to save the file as another file after a correction

+ parse_file(file): string
//takes in a file and goes through each string

+ ignore_word(string): void
//enables the user to ignore a word suggestion they do not prefer

+ replace_word(string):string
//replaces the incorrect word with the correct word

+ alternate_spelling(string, spelling): string
//produces possibilities for different spelling in correcting the wrong word

+ generate_replacement(file):file
//produces a file containing  all the replacements that can be done to correct the wrong words

+ generate_misspelled_words(file):file
//produces a file in which all the misspelled words are contained

+ change_min_lev_distance(): void
//changes the min_lev_distance field in the dictionary class, which determines the number of possible replacements

