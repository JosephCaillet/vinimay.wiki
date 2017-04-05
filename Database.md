# Database
Datas are stored in a relational database management system. The following data are stored:

* Post : a content posted by a user, to share something with other users, as defined by the post privacy (public, friend, private).
* Comment : a short text, posted in reaction to a comment.
* Reaction : a simple information, in reaction to a comment.
* Profile : represents a user, that have a particular relationship with an other user (Often seen as "friend" in other services).

## Conceptual data model
![](https://raw.githubusercontent.com/JosephCaillet/vinimay/dev/doc/db/mcd.jpg)

## Physical data model
![](https://raw.githubusercontent.com/JosephCaillet/vinimay/dev/doc/db/mpd.jpg)

## Storage location
* A post will be stored on his author's server. All content related to it, such as comments and reactions, are stored on the author's post server. Even though they are not stored on their server, comments and reactions authors' keep the right to edit or delete their content.
* A user will store his friends profile on his server. That means that if Alice and Bob are friends, each of them will have the other's profile saved on his server.