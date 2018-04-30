
## Purpose 
A tool which, given a text, will search for misspelled words and will suggest alternative spellings.

## Modes
1. **Interactive Mode**

   Allows the user to interactively correct misspellings through user’s selection of possible suggestions for correction. 

2. **Batch Mode**

   Replaces all misspelled words with the best corrections possible, or takes a text file with a list of words and produces a list of misspelled words with suggested corrections.

## Method
#### Dictionary

Given a dictionary that is either pre-loaded into the Redis server or loaded from scratch, we must be able to determine if words are inside the dictionary. Thus, our definition of whether a word is spelled correctly is if it is contained inside the dictionary. The dictionary will be stored in a trie for efficiency.


#### Levenshtein Distance

[Levenshtein Distance](https://en.wikipedia.org/wiki/Levenshtein_distance) is a metric that computes the edit difference between two sequences. The smaller the edit distance between two words, the closer a word will be to another.
   
`cat -> hat    `: Levenshtein distance = 1

`cat -> apricot`: Levenshtein distance = 6


#### Calculating the Minimum Levenshtein Distance

   By finding the word with the smallest Levenshtein Distance from another word, we can predict that that word was the most likely word the user meant to type. Spellcheck will generate suggestions for a misspelled word by using the words in the dictionary as a list of possible words.


## Interface
### Running the Program

On the terminal, the user can run spellcheck with the option of two command line arguments:
```
./spell-check -[mode] [file.txt]
```

If spell-check is run without a file or specified mode, then it directs a user to a page requesting this information, or help:
```
------- Welcome to Spellcheck! -------
Please load a file into spellcheck to begin. Additionally, select mode and choose dictionary.

h          : help
r [file]   : read a file into spellcheck
m [i/b]    : enter mode - interactive or batch
d [file]   : read dictionary file into spellcheck
q          : quit

spellcheck >
```

### Interactive Mode

<a href="https://asciinema.org/a/V5lAOcpZvvTI43m1U17Y0X8j8" target="_blank"><img src="https://asciinema.org/a/V5lAOcpZvvTI43m1U17Y0X8j8.png" /></a>

The user can activate interactive mode through the home interface. To access it directly, the user runs
```
$ ./spell-check -i file.txt
```

Running interactive mode produces:
(1) An indication of the location of the error
```
Line 32:
and then the fox jomped over the fens
                 ^^^^^^
fix? [y/n]
press [q] to return to home interface
spellcheck >
```
If the user chooses to skip the detected error, spellcheck moves on to the next error.

(2) If the user chooses to edit, possible alternative spellings follow (jumped, jammed, dumped...).
```
Suggestions: jumped, jammed, dumped

Type chosen correction:
spellcheck >
```

(3) If the user's suggestion is not in the dictionary due to a typo or at user's discretion, spellcheck asks:
```
You have typed: johmaped

Are you sure this is the right correction? [y/n]
spellcheck >
```

Interactive Mode continues this process until the end of the file. At the end of the file, interactive mode moves on to the saving file page:

### Batch Mode

[![asciicast](https://asciinema.org/a/u4jMTBI4lQqGjJ65Dea7vsybI.png)](https://asciinema.org/a/u4jMTBI4lQqGjJ65Dea7vsybI)

The user can activate batch mode through the home interface. To access it directly, the user runs:
```
$ ./spell-check -b file.txt
```

Running batch mode produces:
```
File successfully parsed!
r          : replace with best possible replacements
v          : view misspelled words with replacements
q          : return to home interface

spellcheck > 
```

(1) If user chooses to view misspelled words, spellcheck produces this list. The first word on the suggestions list will be the replacement.
```
WORD          LOCATION(line:char)     SUGGESTION      OTHER SUGGESTIONS
jomped        32:8                    jumped          jammed, dumped...
...           ...                     ...             ...

Move to save? [y/n]
spellcheck >
```

(2) If user chooses to replace the words without viewing them, batch mode moves immediately to the saving file page

### Saving File
At the file saving phase, user can either save the file with corrections or save to a new file at a different path.
```
File editing successful!
s                     : save file with corrections
a [~path/name.txt]    : save corrections into new file
r [i/b]               : return
q                     : return to home

spellcheck >
```

Spellcheck will return to the home interface page after saving the file, at which point a new file may be loaded into spellcheck.