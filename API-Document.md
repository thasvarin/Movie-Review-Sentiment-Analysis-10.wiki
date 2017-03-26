# **API Document**
## UML - Class Diagram
![](https://github.com/thasvarin/Movie-Review-Sentiment-Analysis-10/blob/master/17409631_1354508757939345_951941723_n.png)
### **WordEntry:**

**Class attribute list**
* word : String
	
      Define ‘word’ as String —>  collect word that enter to the program
* score : int 
	
      Define ‘score’ as integers data types —> keep the score word-by-word
* numAppearances : int 
	
      Define ‘numAppearances’ as integers data types —> keep tracking on the number of times this word appears.
* totalScore : int 
	
      Define ‘totalScore’ as integers data types —> keep the last updated score of word
**Class attribute list**
* WordEntry (text : String, score : int)

	   —> keep the ‘word’ attribute and ‘score’ attribute

	   —> check that is ‘Is this word already exists in HashTable?’

	   —> if word already exists in the hash table, update the score and number of appearances to the record 
* addNewAppearance (s : int) : void

	   —> if word didn’t appear in our program before

	   —> add this new word into hash table
* getWord() : String

	   —> get ‘word’ attribute
* getAverage() : double

	   —> calculate average score by ‘totalScore’ attribute

***

_to be continued..._