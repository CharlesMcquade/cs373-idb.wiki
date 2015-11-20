To make searching our website and database simple and intuitive we decided to make the search criteria non-restrictive. We want to give users the freedom of not providing search strings that comprehensively include words related to database information, making searching easier. We also want to make room for error by following a dwimmy (do what I mean) style of searching to account for possible misspelled words.

***
##FuzzyWuzzy
The search capabilities of MurikinMade.us revolve around the fuzzywuzzy python module. Fuzzywuzzy allows us to do word comparison in a variety of ways; direct comparison, partial comparison, or comparing multiple words in sorted order or as an unordered set. String comparison with fuzzywuzzy's ratio methods take in two strings to compare and return a calculated ratio of similarity. Depending on the type of comparison you choose, results may vary drastically. 
<br><br>
We agreed to use the fuzz.token_set_ratio because it will give a 100 percent ratio match if the words of one string exists anywhere within another string. It does so by tokenizing the strings and comparing each word to the other string, no matter the order. This is very useful for us in cases where users provide one word of input which would normally be stored in a larger string in the database, but is enough to find distinguishing results.
<br><br>
For example, a user may provide the string 'detroit' as input. Our database contains multiple instances of the string 'Detroit, Michigan' as the headquarter location for various automobile manufacturers. The fuzz.ratio method would give the comparison of the two strings a meager 67 percent match, while the fuzz.token_set_ratio function returns a ratio of 100 percent match, which closely models the loose bounded search capabilities we want to implement. 
<br><br>

***
##The FrontEnd Connection
We were able to add a search bar to the navigation bar that will pass all search strings to 'search_func' in views.py. From here we use the search.py function 'query' to return a list of results ans pass these to the search.html page which implements jinja to loop over the results and display them in a table. The tables are tabbed by their associated database model name so that a user can easily see the results only associated with a specific database model, such as all Make results, or all Engine results. 
<br><br>

***
##The Database Connection
Since we are not using any kind of text indexing we had to design our database search with optimization in mind. 
To begin searching the database, keeping in mind that we will need to perform what seems to be two searches for AND and OR results, we tokenize the user input string. The tokens will be compared separately to information in the database, the string is never used as a whole. Since we will inevitably have to use multiple loops to iterate over database information, our tokenization method allows us to produce both AND and OR search results in one iteration of each database model. This effectively cut our search time in half, reducing workload on our server and improving the user experience. 
<br><br>
To build both AND and OR results simultaneously using only one iteration over each database model we perform a simple set of comparisons, if not every token of user input matches something in this database table row, it is invalid as an AND result, but if at least one matched, we have a valid OR result. For a comparison to count as a match we set a ratio limit, from fuzz.token_set_ratio, of fifty percent, allowing for the proper amount of flexibility we require. And because this flexibility can also lead to undesired results, we sort the results based on the ratio so that the results most likely considered to be correct are at the front. 
<br><br>
To keep results for each database model separate we initialized distinct lists for each, providing us with ten lists total, two for each of five database models. The final step is to combine each set of lists into one list for each model and to place that into a dictionary using the model name as a key. We then return this dictionary to the front end to be used as a json object. 
<br><br>
Previous Page: [[Front End]]  |  Next Page: [[User Stories]]