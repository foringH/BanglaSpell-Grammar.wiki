# Introduction
This class has three ArrayLists for principal vowel, non principal vowel & consonant. The letters are saved with their corresponding DEDM value here. The class also has a trimmer member variable in the class.
## initializeLetterSet
This method reads the text files named 'prinicipalVowel.txt', 'nonPrincipalVowel.txt' & 'consonant.txt' from project's 'dictionaries/DEDM' package inside 'src/main/resource/' folder & builds the arrayList. It uses the 'buildLetterSet' method.
The format for the text file is as this -
````
ক	75
খ	76
```` 
This method also reads the characters to be trimmed from the text file 'trimChars.txt' from project's 'dictionaries/DEDM' package inside 'src/main/resource/' folder & sets the regular expression for trimming characters in the trimmer with the following line.
````
trimmer.setRegexOfTrimmingChars( trimCharacterFileName );
````
## buildLetterSet
It takes a fileName & the arrayList of LetterWithDEDM as argument. Reads the file & saves the value of characters & their DEDM value in the ArrayList of LetterWithDEDM.
## getTrimmedWord
It takes a word as argument & returns a trimmed, simplified word.
## getWSum
This method takes as argument a simplified string & outputs the WSum value of it in integer.
## getDedmValForWord
This takes a word as argument & returns the DEDM value of the word in integer.
## printLetterList
This method takes an arrayList of letterWithDEDM as argument & prints it.
