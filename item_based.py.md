Over here we are talking about [item_based.py](https://github.com/git-ankit/MovieRecommender/blob/master/Code/prediction_scripts/item_based.py) code. 
There is only one function over here:

### recommendForNewUser(user_rating)

#### input: 
user_rating: a string in a form of "{X*}" where X is 'title':'%s', 'rating':%f}' where %s and %f are string, which is a movie name and %f is the rating from 1.0 to 5.0.

#### output: 
A list of strings. The strings are recommended movies. The length of the string is 201.
