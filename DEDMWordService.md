This class has a DEDMWordRepository & WordProcessor member variable autowired in it.
## createDEDMWord
This method takes a string a argument & returns a DEDMWord.
## save
This method takes a DEDMWord as the argument, saves in the mongo repository & returns the saved DEDMWord.
## findByValue
This method takes a string as input, searches the mongo repository for the value & returns the DEDMWord if it exists in the repository.
## findById
This method takes an object id as input, searches the mongo repository for the id & returns the DEDMWord if it exists in the repository.
## delete
This method takes a DEDMWord as argument & deletes it from the mongo repository if it exists there.
## deleteById
This method takes an object id as input, searches the mongo repository for the id & deletes the corresponding DEDMWord if it exists in the repository.

