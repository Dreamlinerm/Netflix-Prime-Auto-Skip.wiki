## Why TMDB, not IMDB?

IMDB is only free for 1000 requests per day, while TMDB is completely free. 
Here is the pricing of IMDB, it is a minimum of 150$ plus api usage costs. 

![image](https://github.com/user-attachments/assets/9c157c7b-53d6-4840-80da-de9059306a1f)

Here you can see the TMDB usage statistics:

![image](https://github.com/user-attachments/assets/daf0dd28-ee41-4b21-8d5c-67ee1ab662d2)


## Information

Click on Rating to go to the TMDB page of the movie.

The ratings are gathered from the TMDB API. Ratings are refreshed every month.
If there is no score they are refreshed once per day. If the movie is newer than 50 days and has less than 100 votes it will get refreshed every 3 days.

| Rating | Explanation |
| --- | --- |
| ? | Title not found |
| <img src="docs/Logos/greyBox.svg" height="20px"> | ? or less than 30 votes |
| <img src="docs/Logos/redBox.svg" height="20px"> | <= 5.5 stars|
| <img src="docs/Logos/yellowBox.svg" height="20px"> | <= 7 stars|
| <img src="docs/Logos/greenBox.svg" height="20px"> | >7 stars|