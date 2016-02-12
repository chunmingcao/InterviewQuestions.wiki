Main advantage is abstraction on top of pure mongo.

Many developers come from SQL database types, and feel very uncomfortable working with dynamic collections that have no any structure defined. So Schemas in first place helps with that.
Additionally to that it implements validation and other neat features in order to make sure your schema is well satisfied when inserting/updating/finding documents from collections.

It as well creates Model abstraction which makes it easier to work with, so it looks like you are working with just objects rather than pure data.

There is more concepts like middleware, plugins, population, validation and more, please check here: http://mongoosejs.com/docs/guide.html

Personally, I prefer mongo-native as it is more consistent with official 10gen mongo docs and does not creates abstractions that always cost of some limits and rules that you will have to follow.

http://stackoverflow.com/questions/18531696/why-do-we-need-what-advantages-to-use-mongoose