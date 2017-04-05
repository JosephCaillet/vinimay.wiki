Vinimay will use a client-server architecture. This means it'll be made of two components:

* A server interacting with the database and managing the data. Its role is to define data models within the application, to process data creation, edition and deletion coming from the client, and retrieving data as requested by the client.
* A client, displaying in the user's web browser, passing to the server all data creation, edition and deletion resulting from the user's actions, and requesting necessary data from the server.

An user action process in Vinimay will be made of the following steps:

* The user makes an action (most of the time this will be a click on a specific element, or a request on a specific URI)
* The client catches the action and translate it into an HTTP request which is sent to the server
* The server receives the request and interact with the database to perform the required process
* The server sends a result (HTTP response with a status code, and a body when required)
* The client receives the response from the server and edits the current display (with content or an informative status box)
* The user gets a feedback on the action's processing

Additionally, server-to-server interactions will occur on special occasions, for example on a relationship creation between two users.

Client-server, server-server APIs, and other technical information are described in the pages linked below:

- [Technologies used](https://github.com/JosephCaillet/vinimay/wiki/Technologies-used)
- [Database (data model)](https://github.com/JosephCaillet/vinimay/wiki/Database)
- [Client to server API](https://github.com/JosephCaillet/vinimay/wiki/Client-to-server-API)
- [Server to server API](https://github.com/JosephCaillet/vinimay/wiki/Server-to-server-API)