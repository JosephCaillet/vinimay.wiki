One of Vinimay's main features is to be completely decentralised (exactly like Cozy is): each instance of the application is supposedly representing one user. Because of this, we need a protocol to initiate a relationship between two Vinimayers. We call this protocol the docking protocol, and this page aims at describing it.

We consider here two instances of Vinimay trying to "dock": a slave who wants to connect with a master. Keep in mind that each of them is a client-server application.

### Phase 1: Temporary token generation

As the very first action of the docking protocol, the master's client will have to send the following request to its server:

```http
GET docking/token
```

When the server gets this request, it generates a random code, which is then combined to the Cozy's FQDN and encoded in base32. These operations generate a token.

```javascript
var crypto = require('crypto'),
    base32 = require('base32');

var authToken = crypto.randomBytes(5).toString('hex');
var fqdn = COZY_FQDN; // Stored in the CozyInstance doctype
var tempToken = base32.encode(temp_token + "@" + url);
```

This temporary token (`tempToken`) is sent as the response to the `GET` request above, with a `200 OK` status code, and then displayed to the client.

In the meantime, the authentication token (`authToken`) is saved in an array stored in RAM (e.g. a global variable, which will be reset when the application shuts down). This is because the temporary token is supposed to be used very soon after its generation.

The transmission of the temporary token is to be made by the master Cozy's owner. We prefer two users first getting in touch outside of the app to an automatic scan of all the possible instances or to a connection request.

### Phase 2: Docking

The slave Cozy's owner will then have to input the given token in its own app's client. This will trigger a request to the server containing the temporary token (`TMP_TOKEN`).
```http
POST docking/token { "token": "TMP_TOKEN" }
```

When receiving this request, the server will decode the token (`TMP_TOKEN`), and extract the authentication token and the master's FQDN.

```javascript
var base32 = require('thirty-two');

var decodedToken = base32.decode(TMP_TOKEN);
var authToken    = decodedToken.split("@")[0];
var masterFQDN   = decodedToken.split("@")[1];
```

After that, the slave's server will send a docking request to the master's server (using the master's FQDN previously decoded, `MASTER`), using Cozy's public routes. This request will contain the authentication token (`AUTH_TOKEN`), alongside the slave's owner name (as configured in Cozy, `OWNER_NAME`).

```http
PUT https://MASTER/public/vinimay/docking
{
    "token": "AUTH_TOKEN",
    "name": "OWNER_NAME"
}
```

### Phase 3: Synchronisation

The master's server will then compare the given token with the ones it has stored in RAM.

If the token doesn't exist in the array, the master's server will respond with a `401 Unauthorized` status code.

However, if the server finds the token in the said array, a few operation will happen. First, it will generate a persistent token to authenticate the slave during further requests.

```javascript
var crypto = require('crypto');

var authToken = crypto.randomBytes(10).toString('hex');
```

Then, it will create a new entry in Cozy's DataSystem, under the `vinimayConnections` doctype (please refer to the [Database structure](https://github.com/JosephCaillet/cozy-vinimay/wiki/Database-structure) page), extracting the slave's FQDN from the previous request, and use the persistent authentication token generated above. 
If no error happened during the process, the server will then remove the authentication token from the temporary array.

Finally, the server will respond to the slave's `PUT` request with a `200 OK` status code, and the following body.

```json
{
    "perm_token": "AUTH_TOKEN",
    "name": "OWNER_NAME"
}
```

That way, the slave knows its final and persistent authentication token (`AUTH_TOKEN`), as long as the master's owner name (`OWNER_NAME`), which will appear alongside the status updates produced from this master. From these data, and the master's FQDN extracted from the initial base32-encoded token, the slave save these data in a new entry of its own `vinimayConnections` in its Cozy's DataSystem.