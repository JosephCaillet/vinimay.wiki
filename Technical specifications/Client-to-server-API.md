- [Authentication](#authentication)
- [Un-authenticated requests](#un-authenticated-requests)
- [Local user](#local-user)
  * [Retrieval](#retrieval)
    + [Request](#request)
    + [Response](#response)
  * [Update](#update)
    + [Request](#request-1)
    + [Responses](#responses)
- [Posts](#posts)
  * [Creation](#creation)
    + [Request](#request-2)
    + [Response](#response-1)
  * [Retrieval](#retrieval-1)
    + [Retrieve several posts](#retrieve-several-posts)
      - [Request](#request-3)
      - [Response](#response-2)
    + [Retrieve one post](#retrieve-one-post)
      - [Request](#request-4)
      - [Response](#response-3)
  * [Update](#update-1)
    + [Request](#request-5)
    + [Response](#response-4)
  * [Deletion](#deletion)
    + [Request](#request-6)
    + [Response](#response-5)
- [Comments](#comments)
  * [Retrieval](#retrieval-2)
    + [Request](#request-7)
    + [Response](#response-6)
  * [Creation](#creation-1)
    + [Request](#request-8)
    + [Response](#response-7)
  * [Update](#update-2)
    + [Request](#request-9)
    + [Response](#response-8)
  * [Deletion](#deletion-1)
    + [Request](#request-10)
    + [Response](#response-9)
- [Reactions](#reactions)
  * [Creation](#creation-2)
    + [Request](#request-11)
    + [Response](#response-10)
  * [Deletion](#deletion-2)
    + [Request](#request-12)
    + [Response](#response-11)
  * [Retrieval](#retrieval-3)
    + [Request](#request-13)
    + [Response](#response-12)
- [Friend requests](#friend-requests)
  * [Retrieval](#retrieval-4)
    + [Request](#request-14)
    + [Response](#response-13)
  * [Creation](#creation-3)
    + [Request](#request-15)
    + [Response](#response-14)
  * [Acceptation / Refusal](#acceptation---refusal)
    + [Request](#request-16)
    + [Response](#response-15)
  * [Deletion](#deletion-3)
    + [Request](#request-17)
    + [Response](#response-16)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


# Authentication
A `POST` on `/v1/client/auth` will result in processing authentication data sent by the client and decide whether or not its credentials are valid.

```http
POST /v1/client/auth

{
	"username": "jdoe",
	"password": "h4ckm3"
}
```

# Un-authenticated requests

If an un-authenticated request is sent, what happens depends on the request:

* If the request is about retrieving data, only public content is sent
* If the request is about creating, updating or deleting data, a `401 Unauthorized` HTTP error is sent and the request isn't processed further

# Local user

## Retrieval

### Request

An user can get the necessary data about itself using the following request

```http
GET /v1/client/me
```

### Response

The response will look like this

```http
200 OK

{
	"username": "John Doe",
	"url": "johndoe.com",
	"description": "Hello world"
}
```

## Update

### Request

If an user wants to update any data about itself (only the description for now), it can do so using the following request:

```http
POST /v1/client/me

{
	"description": "Hello world!!!"
}
```

### Responses

The response will look like this:

```http
200 OK

{
	"username": "John Doe",
	"url": "johndoe.com",
	"description": "Hello world!!!"
}
```

# Posts

In all responses shown below, a post will be depicted as such:

```http
{
	"creationTs": 1483484400,
	"lastEditTs": 1483484400,
	"author": "jdoe@example.com",
	"content": "Hello world",
	"privacy": "public",
	"comments": 4,
	"reactions": 20
}
```

The first two fields are the creation date and the last edition date, as a timestamp. If the post was never edited, the last edition date will be the same as the creation date.

Other fields are the post's author (formatted as `username@instanceUrl`), content and privacy setting. The latest has three possible values:

* `public`: Everyone with an application using Vinimay's API can see the post and interact with it
* `friends`: Only the server's owner's friends can see the post and interact with it
* `private`: Only the server's owner can see the post and interact with it

Finally, the two last fields indicate how much comments and reactions have been created for this post.

## Creation

### Request

A post is created with a `POST` request on `/v1/client/posts` as such:

```http
POST /v1/client/posts

{
	"content": "Hello world!",
	"privacy": "public"
}
```

Post creation is allowed only from the server's owner.

### Response

If the post's creation was successful, the server will send the following response:

```http
201 Created

{
	"creationTs": 1483484400,
	"lastEditTs": 1483484400,
	"author": "jdoe@example.com",
	"content": "Hello world",
	"privacy": "public",
	"comments": 0,
	"reactions": 0
}
```

The object sent in this response describes the post created. The format is described below.

## Retrieval

### Retrieve several posts

#### Request

Retrieving a range of posts can be done using a `GET` request on `/v1/client/posts`, using request parameters to define the range:

```http
GET /v1/client/posts?from=1483484400&nb=10
```

This request will retrieve 10 posts that has been created after the given timestamp.
The `nb` parameter is optional. If omitted, all posts created after the given timestamp will be sent.
The `from` parameter is optional. If omitted, all posts will be sent.

#### Response

If the posts' retrieval was successful, the server will send a response looking like this:

```http
200 OK

{
	"authenticated": true,
	"posts": [
		{
			"creationTs": 1483484700,
			"lastEditTs": 1483484700,
			"author": "jdoe@example.com",
			"content": "Hello myself",
			"privacy": "private",
			"comments": 1,
			"reactions": 0
		},
		{
			"creationTs": 1483484600,
			"lastEditTs": 1483484600,
			"author": "jdoe@example.com",
			"content": "Hello my friends",
			"privacy": "friends",
			"comments": 5,
			"reactions": 17
		},
		{
			"creationTs": 1483484500,
			"lastEditTs": 1483484500,
			"author": "jdoe@example.com",
			"content": "This is a status",
			"privacy": "public",
			"comments": 2,
			"reactions": 30
		},
		{
			"creationTs": 1483484400,
			"lastEditTs": 1483484400,
			"author": "jdoe@example.com",
			"content": "Hello world",
			"privacy": "public",
			"comments": 6,
			"reactions": 10
		}
	]
}
```

The `authenticated` field indicates whether the user is authenticated.

### Retrieve one post

#### Request

One can retrieve a single post using its creation timestamp and its author's username :

```http
GET /v1/client/posts/[author]/[ts]
```

With `[ts]` being the post's timestamp and `[author]` being its author.

#### Response

If the post's exists, the server will send the following response:

```http
200 OK

{
	"authenticated": true,
	"creationTs": 1483484400,
	"lastEditTs": 1483484400,
	"author": "jdoe@example.com",
	"content": "Hello world",
	"privacy": "public",
	"comments": 4,
	"reactions": 20
}
```

## Update

### Request

An update on a post can be made using the post's timestamp ant its author's username, by specifying the fields to update and their new value:

```http
PUT /v1/client/posts/[author]/[ts]

{
	"content": "Hello world!"
}
```

### Response

The response is similar to the post's creation:

```http
200 OK

{
	"creationTs": 1483484400,
	"lastEditTs": 1483485400,
	"author": "jdoe@example.com",
	"content": "Hello world",
	"privacy": "public",
	"comments": 4,
	"reactions": 20
}
```

## Deletion

### Request

A post's deletion can be made using the post's timestamp and its author's username:

```http
DELETE /v1/client/posts/[author]/[ts]
```

### Response

The deletion is confirmed with a `204 No Content` response.


# Comments

In all responses shown below, a comment will be depicted as such:

```http
{
	"creationTs": "1483485400",
	"lastEditTs": "1483485400",
	"author": "jdoe@example.com",
	"content": "Hello world"
}
```

The two first fields are the author and the timestamp of the post the comment has been posted on.

The following two fields are the creation date and the last edition date, as a timestamp. If the comment was never edited, the last edition date will be the same as the creation date.

Other fields are the post's author (formatted as `username@instanceUrl`) and content.

## Retrieval

### Request

Retrieving a range of comments can be done using the post's timestamp and its author's username, and request parameters to define the range:

```http
GET /v1/client/posts/[author]/[ts]/comments?start=20&nb=10
```

This request will retrieve 10 comments between the 20th and the 30th most recents comments (10 comments starting from the 20th most recent) on a given post.

Additionnaly, retrieval of comments can be made using timestamps:

```http
GET /v1/client/posts/[author]/[ts]/comments?from=1483484400&to=1491213194
```

The `to` parameter is optional. If omitted, all comments created after a given timestamp will be sent.

### Response

If the comments' retrieval was successful, the server will send a response looking like this:

```http
200 OK

{
	"authenticated": true,
	"comments": [
		{
			"creationTs": 1483484700,
			"lastEditTs": 1483484700,
			"author": "jdoe@example.com",
			"content": "Another comment!"
		},
		{
			"creationTs": 1483484600,
			"lastEditTs": 1483484600,
			"author": "jdoe@example.com",
			"content": "This is a second comment"
		},
		{
			"creationTs": 1483484500,
			"lastEditTs": 1483484500,
			"author": "jdoe@example.com",
			"content": "This is a comment"
		},
		{
			"creationTs": "1483485400",
			"lastEditTs": "1483485400",
			"author": "jdoe@example.com",
			"content": "Hello world"
		}
	]
}
```


## Creation

### Request

A comment is created with a `POST` request as such:

```http
POST /v1/client/posts/[author]/[ts]/comments

{
	"content": "Hello world!"
}
```

Comment creation depends on the post's privacy: friends only for a "public" or "friends"-shared post, and only the server's owner for a "private" post.

### Response

If the comment's creation was successful, the server will send the following response:

```http
201 Created

{
	"creationTs": "1483485400",
	"lastEditTs": "1483485400",
	"author": "jdoe@example.com",
	"content": "Hello world!"
}
```

The object sent in this response describes the comment created. The format is described below.

## Update

### Request

An update on a comment can be made using the comment's timestamp, by specifying the new content:

```http
PUT /v1/client/posts/[author]/[postTs]/comments/[comment_ts]

{
	"content": "Hello world!"
}
```

### Response

The response is similar to the comment's creation:

```http
200 OK

{
	"creationTs": 1483484400,
	"lastEditTs": 1483485400,
	"author": "jdoe@example.com",
	"content": "Hello world!"
}
```

## Deletion

### Request

A comment's deletion can be made using the comment's timestamp:

```http
DELETE /v1/client/posts/[author]/[postTs]/comments/[comment_ts]
```

### Response

The deletion is confirmed with a `204 No Content` response.

# Reactions

In all responses shown below, a reaction will be depicted as such:

```json
{
	"author": "jdoe@example.com"
}
```

The two first fields are the author and the timestamp of the post the reaction has been posted on. The last field is the user (again, formatted as `username@instanceUrl`) the reaction is coming from.

## Creation

### Request

A reaction is created with a `POST` request as such:

```http
POST /v1/client/posts/[author]/[ts]/reactions
```

Reaction creation depends on the post's privacy: friends only for a "public" or "friends"-shared post, and only the server's owner for a "private" post.

### Response

If the reaction's creation was successful, the server will send the following response:

```http
201 Created

{
	"author": "jdoe@example.com"
}
```

The object sent in this response describes the reaction created. The format is described above.

## Deletion

### Request

A comment's deletion can be made using the reaction's timestamp:

```http
DELETE /v1/client/posts/[post_author]/[postTs]/reactions/[reaction_author]
```

### Response

The deletion is confirmed with a `204 No Content` response.

## Retrieval

### Request

Retrieving a range of reactions can be done using the post's timestamp and its author's username, and request parameters to define the range:

```http
GET /v1/client/posts/[author]/[ts]/comments?start=20&nb=10
```

This request will retrieve 10 reactions between the 20th and the 30th most recents reactions (10 comments starting from the 20th most recent) on a given post.

### Response

If the reactions' retrieval was successful, the server will send a response looking like this:

```http
200 OK

{
	"authenticated": true,
	"reactions": [
		"jdoe@example.com",
		"babolivier@vinimay.example.fr",
		"author": "jcaillet@example.com",
		"author": "fbar@example.com"
	]
}
```

# Friend requests

## Retrieval

### Request

```http
GET /v1/client/friends
```

### Response

```http
200 OK

{
	"accepted": [
		{
			"user": "Alice@alice.com",
			"description": "Hi! My name is Alice."
		},
		{
			"user": "Bob@bob.com",
			"description": "Can we do it? Yes, we can!"
		}
	],
	"incoming": [
		{
			"user": "Heenok@heenok.com",
			"description": "I am the king, t'endend?"
		}
	],
	"sent": [
		{
			"user": "Charlie@charlie.com",
			"status": "pending"
		},
		{
			"user": "Doug@doug.com",
			"status": "declined"
		}
	],
	"following": [
		{
			"user": "Alice@alice.com",
			"description": "Hi! My name is Alice."
		},
		{
			"user": "Bob@bob.com",
			"description": "Can we do it? Yes, we can!"
		}
	]
}
```

As this response contains sensitive information, it will become a `401 Unauthorized` (with no body) if the user isn't authenticated.

## Creation

### Request

To send a friend request, you need the url of your friend's server url:

```http
POST /v1/client/friends

{
	"to": "alice@alice.com",
	"requestType": "friend"
}
```

The `requestType` field details the nature of the request. It can have two values:

* `friend` will initiate a friend request process between this server and the server located at `alice.com`
* `following` will only follow the user. Following someone means that no friend request process is used, but each time Vinimay will retrieve friend's post, il will also retrieve followeds' public posts.

### Response

```http
202 Accepted
```

## Acceptation / Refusal

### Request

```http
PUT /v1/client/friends/[user]

{
	"accepted": true
}
```

With `user` formatted as `username@instanceUrl`

### Response

```http
202 Accepted
```

## Deletion

### Request

```http
DELETE /v1/client/friends/[user]
```

With `user` formatted as `username@instanceUrl`

### Response

```http
202 Accepted
```