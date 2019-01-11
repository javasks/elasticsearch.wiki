# Most Relevant Document for search terms:

 ###  Step 1: Know of the document's existence : Web crawler (Basically crawl across all the page following links as it sees them in order to create a massive corpus of all the documents that exists. 

 ### Step 2: Index the document for lookup : Every document found by web crawler is indexed that is it is parsed and tokenized,the individual terms extracted and stored in a data structure called inverted index. Inverted index is a mapping from a term to the document where that term is found. Its inverted because it goes from the search term to the web page of that document. 

 ### Step 3: Know how the relevant the document is: Based on what a user search for, every document in corpus will have an associated score called relevant score. Document have to be scored before the results are returned so that those document with highest score are shown on top of the search result.The highest scoring document are the most relevant for those particular search terms. Relevance is the function of search term, as well as of the document itself.

 ### Step 4: Retrieve ranked by relevance:  finally we have the process of search itself, it looks up documents in the inverted index, find the most relevant ones, return those at the top of the search result.

### Inverted Index: 

The DS at the heart of any search algorithm. All documents in any corpus have content. Lets assume that we have 3 do