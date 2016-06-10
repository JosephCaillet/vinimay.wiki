One of Vinimay's main features is to be completely decentralised (exactly like Cozy is): each instance of the application is supposedly representing one user. Because of this, we need a protocol to initiate a relationship between two Vinimayers. We call this protocol the docking protocol, and this page aims at describing it.

We consider here two instances of Vinimay trying to "dock": a slave who wants to connect with a master. Keep in mind that each of them is a client-server application.

### Phase 1: Temporary token generation

As the very first action of the docking protocol, the master's client will have to send the following request to its server:

```http
GET docking/token
```

When the server gets this request, it generates a random code, which is then combined to the Cozy's FQDN and encoded in base32. These operations generate a authentication token.

```javascript
crypto = require('crypto');
base32 = require('base32');

var randCode = crypto.randomBytes(10).toString('hex');
var url = COZY_URL; // Obtained by a request to the DataSystem (from the CozyInstance doctype)
var authToken = base32.encode(temp_token + "@" + url);
```

This authentication token (`authToken`) is sent as the response to the `GET` request above, with a `200 OK` status code, and then displayed to the client.

In the meantime, this same authentication token is saved in an array stored in RAM (e.g. a simple variable, which will be reset when the application shuts down). This is because the authentication token is supposed to be used very soon after its generation.

The transmission of the token is to be made by the master Cozy's owner. We prefer two users first getting in touch outside of the app to an automatic scan of all the possible instances or to a connection request.