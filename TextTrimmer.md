This is a public class extending Trimmer class. It overrides abstract method 'getMapOfActualToTrimmedWord' from Trimmer classs.
## getMapOfActualToTrimmedWord
It takes a String i.e a filename as input. It finds out the trimmed words for each of the words in the given file. It gives a mapping from actual word to trimmed word as output. The output is in the form of a Hashmap<String, String>.
## getWordListFromFile
This is a private method. It takes a String i.e. filename as input. Then makes a 'List< String >' of all the words of that file. Then gives the List as output.