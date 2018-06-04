
## Purpose 
A tool which, given a text, will search for misspelled words and will suggest alternative spellings.

## Modes
1. **Interactive Mode**

   Allows the user to interactively correct misspellings through user’s selection of possible suggestions for correction. 

2. **Batch Mode**

   Replaces all misspelled words with the best corrections possible given a text file through the command line. The process can be given more detail through several flags following the command line prompt.

## Method
#### Dictionary

Given a dictionary that is either pre-loaded into the Redis server or loaded from scratch, we must be able to determine if words are inside the dictionary. Thus, our definition of whether a word is spelled correctly is if it is contained inside the dictionary. The dictionary will be stored in a trie for efficiency.


#### Levenshtein Distance

[Levenshtein Distance](https://en.wikipedia.org/wiki/Levenshtein_distance) is a metric that computes the edit difference between two sequences. The smaller the edit distance between two words, the closer a word will be to another.
   
`cat -> hat    `: Levenshtein distance = 1

`cat -> apricot`: Levenshtein distance = 6


#### Calculating the Minimum Levenshtein Distance

   By finding the word with the smallest Levenshtein Distance from another word, we can predict that that word was the most likely word the user meant to type. Spellcheck will generate suggestions for a misspelled word by using the words in the dictionary as a list of possible words.


## Interface & Running the Program

### Interactive Mode

[![asciicast](https://asciinema.org/a/Byjb09NLIwhRLdgqbl75627km.png)](https://asciinema.org/a/Byjb09NLIwhRLdgqbl75627km)

If spellcheck is run without a file, it directs the user to the following screen:
```
$ ./spellcheck
```
```
------- Welcome to Spellcheck! -------
Please load a file into spellcheck to begin. Additionally, select mode and choose dictionary.

f [/path/file.txt]           : open file
d [/path/dictionary.txt]     : input custom dictionary file
m [number]                   : switch output mode - quiet (1) verbose (2) or interactive (3) 
h                            : help
q                            : quit program

spellcheck >
```

The interactive mode produces:
(1) An indication of the location of the error
```
Line 32:
and then the fox jomped over the fens
                 ^^^^^^
Edit the specified misspelling? [y/n] 
(You can press [r] to return to the home interface)
spellcheck >
```
If the user chooses to skip the detected misspelling (by typing [n]), spellcheck moves onto the next error.

(2) If the user chooses to edit the misspelling, possible alternative spellings follow.
```
Suggestions: [1] jumped, [2] jammed, [3] dumped

Type chosen correction (Type number to pick a suggestion, or type a different word):
spellcheck >
```

(3) If the user types a replacement not provided in the suggestions list, spellcheck provides a confirmation window:
```
You have typed: johmaped

Are you sure this is the right correction? [y/n]
spellcheck >
```

Interactive Mode continues this process until the end of the file. When finished, interactive mode moves onto the saving file page:
```
File editing successful!
File editing successful!

s               : save to existing file
c               : save to custom file
r               : return to home screen
q               : quit program
```

### Batch Mode

[![asciicast](https://asciinema.org/a/iPa44jfILASX61WEiCXP2eMb9.png)](https://asciinema.org/a/iPa44jfILASX61WEiCXP2eMb9)

The user can activate batch mode through the command line directly. The user runs:
```
$ ./spellcheck [~/path/file.txt] [-flag] 
```

Running batch mode edits the given text file through replacing every identified misspelled word with the best possible correction. The corrections are saved to the same file by default.

Furthermore, several flags can be utilized to customize the batch mode process through the command line. These are:
```
-q                     : Quiet mode - The program does not print any statements regarding the replacement process.
-v                     : Verbose mode - The program gives a more detailed summary of the replacement process.
-s [~path/file.txt]  : Saves the edited version to a new text file instead of modifying the original file.
```

If user chooses to utilize the verbose mode, spellcheck produces this list after the program finishes running. The first word on the suggestions list will be the replacement.
```
WORD          LOCATION          REPLACEMENT
jomped        32:18             jumped
fens          32:34             fence
...           ...               ...

Successfully replaced every misspelled word and saved the modifications
```