# Trimmer
This is a public abstract class. It has one String attribute named regexForCharsTobeTrimmed. This variable keeps the regular expression containing all the characters we want to trim from our words.
## setRegexOfTrimmingChars
This is a public method which takes a String as input i.e. the name of the file. It reads trimming characters from the given file, construct a regular expression for them and set the attribute 'regexForCharsToBeTrimmed' to this derived regular expression.
## getTrimmedWord
This is a public method. it takes the word we want to trim as input. Then gives the trimmed word as output. The words are in String form.
##  getMapOfActualToTrimmedWord
It is a public abstract method. It takes a String as input i.e. a word or a filename containing a list of words.
It gives a mapping of actual to trimmed word as output in the form of a Hashmap<String, String>.