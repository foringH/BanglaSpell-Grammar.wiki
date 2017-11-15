# Introduction
This class has three ArrayLists for principal vowel, non principal vowel & consonant. The letters are saved with their corresponding DEDM value here. The class also has a trimmer object.
## initializeLetterSet()
This method reads the text files named 'prinicipalVowel.txt', 'nonPrincipalVowel.txt' & 'consonant.txt' from project's 'dictionaries/DEDM' package inside 'src/main/resource/' folder & builds the arrayList.
The format for the text file is as this -
````
ক	75
খ	76
```` 
This method also reads the characters to be trimmed from the text file 'trimChars.txt' from project's 'dictionaries/DEDM' package inside 'src/main/resource/' folder & sets the regular expression for trimming characters in the trimmer with the following line.
````
trimmer.setRegexOfTrimmingChars( trimCharacterFileName );
````

