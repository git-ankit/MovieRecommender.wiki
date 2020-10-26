Over here we are talking about [search.py](https://github.com/git-ankit/MovieRecommender/tree/master/Code/recommenderapp) code.

There is only one class in search.py, name Search. Here are the following methods in the class:

### 1. startsWith(self, word)

#### input: 
word: It is a string, where users can write the name of the movie.

#### output: 
Returns a list of movies, which starts with the given word.


### 2. anywhere(self, word, visitedWords)

#### input: 
word: It is a string, where users can write the name of the movie.

visitedWords: a set (unordered hash-map) of movies, which should not be the part of the output.

#### output: 
Returns a list of movies, which have the input word anywhere in its title.


### 3. results(self, word)

#### input: 
word: It is a string, where users can write the name of the movie.

#### output: 
Returns a list of movies, where the first few movies will be the movies that start with the input word, followed by the movies which have the input word anywhere in its title.

### 4. resultsTop10(self, word)

#### input: 
word: It is a string, where users can write the name of the movie.

#### output: 
Returns the first 10 results from the method `results`.