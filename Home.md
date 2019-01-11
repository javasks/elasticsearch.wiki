Elastic search -> Open source, search and analytics engine, written in java built on Apache Lucene. 

Distributed : Scale to thousands of node.
High Availability: Multiple copies of data 
Restful API:  CRUD monitoring and other

# Most Relevant Document for search terms:

 ###  Step 1:
 
Know of the document's existence : Web crawler (Basically crawl across all the page following links as it sees them in order to create a massive corpus of all the documents that exists. 

 ### Step 2: 

Index the document for lookup : Every document found by web crawler is indexed that is it is parsed and tokenized,the individual terms extracted and stored in a data structure called inverted index. Inverted index is a mapping from a term to the document where that term is found. Its inverted because it goes from the search term to the web page of that document. 

 ### Step 3: 

Know how the relevant the document is: Based on what a user search for, every document in corpus will have an associated score called relevant score. Document have to be scored before the results are returned so that those document with highest score are shown on top of the search result.The highest scoring document are the most relevant for those particular search terms. Relevance is the function of search term, as well as of the document itself.

 ### Step 4: 

Retrieve ranked by relevance:  finally we have the process of search itself, it looks up documents in the inverted index, find the most relevant ones, return those at the top of the search result.

### Inverted Index: 

The DS at the heart of any search algorithm. All documents in any corpus have content. Lets assume that we have 3 documents
Doc 1: House Stark --> Winter is coming (content)
Doc 2: House Baratheon --> ours is the fury (Content)
Doc 3: House Tyrell --> Growing Strong (Content)

Tokenize text into words: 

Words-Frequency-Documents
-------------------------------------
* Winter -1 - Stark
* is -2- Stark, Baratheon 
* coming- 1- Stark
* ours -1- Baratheon 
* the-1- Baratheon 
* fury -1- Baratheon 
* Growing -1- Tyrell 
* Strong -1- Tyrell 

Inverted index contains the source document in which those words were found. Every word here inverted index is mapped to one or more source document.Every word with frequency will called as dictionary. Dictionary will be sorted so lookup would be easy. Sometimes we call posting list to inverted index. We can also combine words with Boolean operations.Lets say we are searching 
"coming" or "Strong" -> We will have 2 result Stark and Tyrell.
"Furry" and "Strong" -> Since We don't have Furry and Strong in any of the document. So there wont be any search result.
Find all words ending with "ong" -> 
Strong -gnorts.
In this case we can reverse all words that are present in our inverted index and map them to the same posting or the same source document. Strong would be map with gnorts which is the word strong with character reverse. Than a lookup with all words ending with "ong" will simply be search for all words starting with "ong"
