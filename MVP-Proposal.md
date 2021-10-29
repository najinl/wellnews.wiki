## What problem are you trying to solve?

The negative mental health effects of consuming sentimentally imbalanced amounts of news.

### Who is your audience?

News consumers feeling overwhelmed, positively or negatively, as a result of consuming news, but still want to stay informed

### Describe your MVP. What will the user see? What will the user be able to do?

**MVP**: The user will see a news feed of articles pulled from the NYT’s Top Stories API. (We may switch to another API if rate limiting becomes an obstacle.) When the user visits the app, they will be asked to select an emoji representing their current generalized emotional affect: negative, neutral, or positive. With the user’s affect serving as a starting point, the app will keep track of and update the session’s affect score based on the affect of the headlines of the articles that the user subsequently reads.

In the background, all of the articles’ headlines will be processed by Dandelion’s Sentiment Analysis API and each given a negative, neutral, or positive score.The user will see the articles sorted to give precedence to those that would balance the user’s initial affect. The user will select an article from the feed and be taken to that article’s page.

**Extra**: After reading the article and returning to the newsfeed, the articles will again be sorted based on the session’s sentiment score. Reading a positive article will lead to negative articles being given precedence and vice versa. 

If at any point the sentiment average falls within the neutral range and the next article read is also neutral, then the sorting of articles following the neutral article will be randomized between positive and negative, excluding neutral. 

For example, assuming the user always selects the article at the top of the sorted feed, the sentiment scores of a series of articles might be negative (user’s initial affect), positive (first article’s affect), neutral (second article’s), positive (third article’s ), negative (fourth article’s), neutral (fifth article’s), and so on.

### Possible Extensions

* Add APIs for additional new sources
* Emotional quiz to sort articles
* Filter by topic
* Save articles
* Sharing articles
* GSAP
