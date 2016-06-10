As Vinimay is a Cozy app, we'll base use [Cozy's DataSystem](https://dev.cozy.io/#architecture-and-components) to store our data.

This page will be updated as the development of the application continues, with the different document types used and their corresponding models.

# Connections document types

The application is structured as a master-slave architecture. Each instance can have multiple masters (instances to get data from) and slaves (instances which will request data). We need two doctypes: One containing the masters, and one containing the slaves.

We detail here the specificities of each doctype. Additional fields, such as an ID, are automatically included by Cozy's DataSystem.

## Masters

DocType: `vinimayMasters`
```
{
    domain: String,       // FQDN for the master Cozy
    token: String,        // Persistent communication token
    displayName: String   // Name displayed alongside the status updates coming from this master
}    
```

## Slaves

DocType: `vinimaySlaves`
```javascript
{
    domain: String,       // FQDN for the slave Cozy
    token: String,        // Persistent communication token
    displayName: String   // Name displayed in the slaves management panel
}
```