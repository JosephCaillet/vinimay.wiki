In this document, we'll consider two users:

* Alice, using a server hosted at `vinimay-server1.com`
* Bob, using a server hosted at `vinimay-server2.com`

# Friend requests

This section will rather describe the protocol followed by Vinimay to create a friendly relationship between two server than the API used only, even though it will also be described along the way.

## Sending the request

To clarify all further explanation, in this part, we'll use a scenario in which Alice asks Bob to be her friend (and Bob is OK with that).

When Alice uses here client to send a friend request, the server retrieves the request, along with Alice's profile's description and send the following request to Bob's server:

```http
POST vinimay-server2.com/server/friends

{
	"from": "alice@vinimay-server1.com",
	"to": "bob@vinimay-server2.com",
	"description": "Hi, I'm Alice!",
	"tempToken": "b5aebeb0e9007e0ac856c06ab71581943d5cb1fe2b8f43eda9c1a3454050f32e"
}
```

The `token` field here is a temporary randomly-generated token used to identify the request and ensure someone won't try to act as Bob by accepting it (mandatory since the time frame between a request being sent and a request being accepted can be quite large).

*Note: from this moment on, if Bob tries to send a friend request to Alice, her server will reply with a `409 Conflict` HTTP error, telling Bob's server that a request is already ongoing.*

## Cancelling the request

Alice can cancel her request at any time. If she does so, her server will send the following request:

```http
DELETE vinimay-server2.com/server/friends

{
	"tempToken": "b5aebeb0e9007e0ac856c06ab71581943d5cb1fe2b8f43eda9c1a3454050f32e"
} 
```

## Refusing the request

Once Bob refused the request, its server will send this request to Alice's server:

```http
DELETE vinimay-server1.com/server/friends

{
	"tempToken": "b5aebeb0e9007e0ac856c06ab71581943d5cb1fe2b8f43eda9c1a3454050f32e"
}
```

For identification purposes, the temporary token Bob's server got from Alice's friend request has to be included in this request.

## Accepting the request

### Step 1: Token processing

Once Bob accepted the request, it will initiate two [Diffie-Hellman](https://en.wikipedia.org/wiki/Diffie%E2%80%93Hellman_key_exchange) exchanges: one to compute the identification token, the other to compute the token use for signing next requests.

As both servers are already communicating over a secure (HTTPS) channel, we don't need to add more security to the exchanges.

Bob's server will compute two generators and prime numbers and send them both to Alice's server, along with its own intermediary values (called "mod" since they're both processed using modulos):

```http
POST vinimay-server1.com/server/friends

{
	"step": 1,
	"tempToken": "b5aebeb0e9007e0ac856c06ab71581943d5cb1fe2b8f43eda9c1a3454050f32e",
	"idTokenDh": {
		"generator": "02",
		"prime": "dbd625c7de95d68bc229a63016a506cff4ff44ee5fe11aca8666ca2c0b490a5b",
		"mod": "99e95fd7f9afe480c5983e9725fd65c51e10d5edf9f75cfd82805b3a0ce17e17"
	},
	"sigTokenDh": {
		"generator": "02",
		"prime": "88225ed5ae660b1d6d3d0f75f7916296875fe8e31d26ea229e87805e41bdb34b",
		"mod": "836166128b49ad25feae9c6465bee7af7b90e023a08c2f72fb7673ebf4b6909a"
	}
}
```

For identification purposes, the temporary token Bob's server got from Alice's friend request has to be included in this request.

Alice will then use these two packages to compute her two intermediary values and send them in the HTTP response:

```http
202 Accepted

{
	"idTokenMod": "732639488b9a88f518c20c8c6052de45547cc3e4db84cb056626e11bf039abce",
	"sigTokenMod": "59cda028ac0d1a8d1f894a139570919ed535b28f794259b7df984142db811a54"
}
```

### Step 2: Confirming tokens have been processed

Now both servers have the necessary data to compute both tokens. As the last verification, and so that Alice's server is informed that the friendship is going on, Bob's server will send it a final request, containing Bob's profile's description:

```http
POST vinimay-server1.com/server/friends

{
	"step": 2,
	"tempToken": "b5aebeb0e9007e0ac856c06ab71581943d5cb1fe2b8f43eda9c1a3454050f32e",
	"idToken": "225dd21ced92fe1b965bfc69091e0439793dccaa995ee59ab7bad69728aa2433",
	"description": "Hi, I'm Bob",
	"signature": "23b6b2d64c78e6f829f7479dc07d9d6c8ca379b71ff226aa8b10dc648bcd1159"
}
```

Alice's server will check if the identification token matches its computed value and will also check the request's signature (signing a request is described below). If everything is matching, it will reply with a `204 No Content` HTTP status, and a `417 Expectation failed` error if one of the tokens doesn't match.

# Signing request

Authenticated requests much include two elements:

* An identification token identifying the user who made the request
* A signature to ensure the request's integrity

To compute a signature, we format all of the parameters in one single-line string, replace all commas (",") with ampersand ("&"), replace all colons (":") with equals signs ("="), add the request URL (domain + path) and HTTP verb at the begining of the string (still using ampersands as separators), encode it as a URI component, and compute a SHA256 checksum of the result.

Let's take our previous request as an example. Here's what it looks like without a signature:

```http
POST vinimay-server1.com/server/friends

{
	"step": 2,
	"tempToken": "b5aebeb0e9007e0ac856c06ab71581943d5cb1fe2b8f43eda9c1a3454050f32e",
	"idToken": "225dd21ced92fe1b965bfc69091e0439793dccaa995ee59ab7bad69728aa2433",
	"description": "Hi, I'm Bob"
}
```

Converted into a single-line string and process all of the replacements, it results in this string:

`POST&vinimay-server1.com/server/friends&step=2&tempToken=b5aebeb0e9007e0ac856c06ab71581943d5cb1fe2b8f43eda9c1a3454050f32e&idToken=225dd21ced92fe1b965bfc69091e0439793dccaa995ee59ab7bad69728aa2433&description=Hi, I\'m Bob`

Which, once encoded, will give this string:

`POST%26vinimay-server1.com%2Fserver%2Ffriends%26step%3D2%26tempToken%3Db5aebeb0e9007e0ac856c06ab71581943d5cb1fe2b8f43eda9c1a3454050f32e%26idToken%3D225dd21ced92fe1b965bfc69091e0439793dccaa995ee59ab7bad69728aa2433%26description%3DHi%2C%20I\'m%20Bob`

*Note: if the request is a GET, the parameters will be within the URL. For example, `GET vinimay-server1.com/server/posts?token=hello` will result in `GET&vinimay-server1.com/server/posts&token=hello`, which gets encoded into `GET%26vinimay-server1.com%2Fserver%2Fposts%26token%3Dhello`*

Now we'll compute the signature by using a HMAC hashing function using the SHA256 algorithm and passing it the signing token and the string we previously created. In Node.js, this will translate as:

```node
var crypto = require("crypto");

var str = "POST%26vinimay-server1.com%2Fserver%2Ffriends%26step%3D2%26tempToken%3Db5aebeb0e9007e0ac856c06ab71581943d5cb1fe2b8f43eda9c1a3454050f32e%26idToken%3D225dd21ced92fe1b965bfc69091e0439793dccaa995ee59ab7bad69728aa2433%26description%3DHi%2C%20I\'m%20Bob";
var sigToken = "6f1a9a8f8b04338112109b3c950cde7197cb1173652e12da98ee81941e509516";

var signature = crypto.createHmac("sha256", sigToken).update(str).digest("hex");

```

With this example, our signature should look like something like this:

`23b6b2d64c78e6f829f7479dc07d9d6c8ca379b71ff226aa8b10dc648bcd1159`

And include it into the body to sign the request:

```http
POST vinimay-server1.com/server/friends

{
	"step": 2,
	"tempToken": "b5aebeb0e9007e0ac856c06ab71581943d5cb1fe2b8f43eda9c1a3454050f32e",
	"idToken": "225dd21ced92fe1b965bfc69091e0439793dccaa995ee59ab7bad69728aa2433",
	"description": "Hi, I'm Bob",
	"signature": "23b6b2d64c78e6f829f7479dc07d9d6c8ca379b71ff226aa8b10dc648bcd1159"
}
```

# Posts

## Retrieve several posts

For Bob to retrieve Alice's post, her server must send the following request:

```http
GET vinimay-server1.com/server/posts?start=20&nb=10&idToken=[identification_token]&signature=[signature]
```

The `start` and `nb` parameters are used the same way as in the [client to server API](https://github.com/JosephCaillet/vinimay/wiki/Client-to-server-API#retrieve-several-posts).

In the same way, Bob's server can retrieve from a given time frame:

```http
GET vinimay-server1.com/server/posts?from=1483484400&to=1491213194&idToken=[identification_token]&signature=[signature]
```

These requests will result in a response looking like this:

```http
200 OK

[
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
```

## Retrieve one post

Bob's server can retrieve a single post from Alice's using the post's timestamp:

```http
GET vinimay-server1.com/server/posts/[ts]?idToken=[identification_token]&signature=[signature]
```

The response will look like this:

```http
200 OK

[{
	"creationTs": 1483484600,
	"lastEditTs": 1483484600,
	"author": "jdoe@example.com",
	"content": "Hello my friends",
	"privacy": "friends",
	"comments": 5,
	"reactions": 17
}]
```
## Privacy notice

In no case such requests will respond with posts for which the privacy setting is set to `private`. If a token and a signature from a valid friend is provided, Alice's server will send back the posts shared with a `friends` or `public` privacy setting.

If the token or the signature (or both) is omitted, or if it doesn't match with one of Alice's friends, only the public posts will be sent in the response.

# Comments

## Retrieving comments on a post

Bob can retrieve comments on one of Alice's posts only if he can retrieve the said post.

If the post's privacy is `friends`, Alice's server will serve the comments only if both a token and a signature from a valid friend are provided. If not, Alice's server will respond with a `401 Unauthorized` HTTP response.

If the token or the signature (or both) is omitted, or if it doesn't match with one of Alice's friends, Alice's server will respond with the comments only if the post's privacy is `public`. Else, it will respond with a `401 Unauthorized` HTTP response.

```http
GET vinimay-server1.com/server/posts/[ts]/comments?start=20&nb=10&idToken=[identification_token]&signature=[signature]
GET vinimay-server1.com/server/posts/[ts]/comments?from=1483484400&to=1491213194&idToken=[identification_token]&signature=[signature]
```

These requests work the same way as in the [client to server API](https://github.com/JosephCaillet/vinimay/wiki/Client-to-server-API#retrieval-1).

If Bob's server can retrieve the comments it requested, the response will look like this:

```http
200 OK

[
	{
		"postAuthor": "fbar@example.com",
		"postTs": 1483484400,
		"creationTs": 1483484700,
		"lastEditTs": 1483484700,
		"author": "jdoe@example.com",
		"content": "Another comment!"
	},
	{
		"postAuthor": "fbar@example.com",
		"postTs": 1483484400,
		"creationTs": 1483484600,
		"lastEditTs": 1483484600,
		"author": "jdoe@example.com",
		"content": "This is a second comment"
	},
	{
		"postAuthor": "fbar@example.com",
		"postTs": 1483484400,
		"creationTs": 1483484500,
		"lastEditTs": 1483484500,
		"author": "jdoe@example.com",
		"content": "This is a comment"
	},
	{
		"postAuthor": "fbar@example.com",
		"postTs": 1483484400,
		"creationTs": "1483485400",
		"lastEditTs": "1483485400",
		"author": "jdoe@example.com",
		"content": "Hello world"
	}
]
```

## Post a comment

If Bob wants to comment on Alice's post, his server will issue the following request:

```http
POST vinimay-server1.com/server/posts/[ts]/comments

{
	"idToken": [identification_token],
	"content": "Hello Alice",
	"signature": [signature]
}
```

The rules stating whether Bob can post a comment on Alice's post are the same as retrieving comments on the said post, and are listed in the previous section.

If Bob can send a comment on this post, his server will issue the following response:

```http
201 Created

[{
	"postAuthor": "alice@vinimay-server1.com",
	"postTs": 1483484400,
	"creationTs": "1483485400",
	"lastEditTs": "1483485400",
	"author": "bob@vinimay-server2.com",
	"content": "Hello Alice"
}]
```

## Update a comment

Bob can only update its own comments. If the comment is on one of Alice's posts, its server will issue the following request (using the comments's timestamp):

```http
PUT vinimay-server1.com/server/posts/[post_ts]/comments/[comment_ts]

{
	"idToken": [identification_token],
	"content": "Hello, I'm Bob",
	"signature": [signature]
}
```

This will result in the following response:

```http
200 OK

[{
	"postAuthor": "alice@vinimay-server1.com",
	"postTs": 1483484400,
	"creationTs": "1483485400",
	"lastEditTs": "1483486400",
	"author": "bob@vinimay-server2.com",
	"content": "Hello Alice"
}]
```

However, if the comment isn't Bob's, the server will respond with a `401 Unauthorized` status.

## Delete a comment

Bob's server can only delete its own comments. If the comment is on one of Alice's posts, its server will issue the following request (using the comments's timestamp):

```http
DELETE vinimay-server1.com/server/posts/[post_ts]/comments/[comment_ts]
```

This will result in the following response:

```http
200 OK
```

However, if the comment isn't Bob's, the server will respond with a `401 Unauthorized` status.

# Reactions

## Retrieve reactions

The rules for Bob to retrieve reactions to one of Alice's post are the same as for retrieving the said post, and are described above.

To retrieve all reactions on one of Alice's posts, Bob's server will issue the following request (using the post's timestamp):

```http
GET vinimay-server1.com/server/posts/[ts]/reactions?idToken=[identification_token]&signature=[signature]
```

If Bob isn't authorised to retrieve these reactions, Alice's server will respond with a `401 Unauthorized` status. Else, the response will look like this:

```http
200 OK

[
	{
		"postAuthor": "alice@vinimay-server1.com",
		"postTs": 1483484400,
		"author": "charlie@vinimay-server3.com"
	},
	{
		"postAuthor": "alice@vinimay-server1.com",
		"postTs": 1483484400,
		"author": "babolivier@vinimay.example.fr"
	},
	{
		"postAuthor": "alice@vinimay-server1.com",
		"postTs": 1483484400,
		"author": "jcaillet@example.com"
	}
	{
		"postAuthor": "alice@vinimay-server1.com",
		"postTs": 1483484400,
		"author": "fbar@example.com"
	}
]

```

## Add a reaction

The rules for Bob to be able to react to one of Alice's post are the same as for him to see the reactions to the said posts.

He can react by sending the following request:

```http
POST vinimay-server1.com/server/posts/[ts]/reactions

{
	"idToken": [identification_token],
	"signature": [signature]
}
```

If Bob isn't authorised to add this reactions, Alice's server will respond with a `401 Unauthorized` status. Else, the response will look like this:

```http
200 OK

[{
	"postAuthor": "alice@vinimay-server1.com",
	"postTs": 1483484400,
	"author": "charlie@vinimay-server3.com"
}]
```

## Remove a reaction

Bob can only remove a reaction he added.

To do so, his server will send the following request:

```http
DELETE vinimay-server1.com/server/posts/[ts]/reactions

{
	"idToken": [identification_token],
	"signature": [signature]
}
```

If Bob isn't authorised to remove this reactions, Alice's server will respond with a `401 Unauthorized` status. Else, the response will look like this:

```http
200 OK
```