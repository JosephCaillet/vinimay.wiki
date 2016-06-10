As Vinimay is a Cozy app, we'll base use [Cozy's DataSystem](https://dev.cozy.io/#architecture-and-components) to store our data.

This page will be updated as the development of the application continues, with the different document types used and their corresponding models.

### Connections document type

In order to be able to know where to gather data, and who can gather data from us, we need to store each connection made after each successful occurrence of the [docking protocol](https://github.com/JosephCaillet/cozy-vinimay/wiki/Docking-protocol).

DocType: `vinimayConnections`
```javascript
{
    domain: String,       // Cozy's FQDN
    token: String,        // Persistent communication token
    displayName: String   // Name displayed alongside the master's updates
}    
```
