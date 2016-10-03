The following features describe the current behavior of CyNDEx v1.0 with one addition (see below) 

### Configure an NDEx connection
* Defaults to www.ndexbio.org, anonymous user
* User can optionally add account credentials
* Stored NDEx connection configurations persist between sessions.
* This is particularly helpful for cytoscape users switching between NDEx user accounts - i.e. switching to be the admin user for your lab's NDEx account and uploading under those credentials.

### Select an NDEx connection to make "current"

### Search for Networks in the current NDEx
* Includes option to restrict search to networks owned by the user

### Retrieve a Network from the current NDEx as a Collection
* The collection for a simple network from NDEx is a collection with only one view

### Save Collection to current NDEx as new Network

### Save Collection to current NDEx as an update, changing the network at the UUID specified when the collection was retrieved
* Update in CyNDEx v1.0 requires that the network was _loaded_ from the current NDEx
* Possible improvement for CyNDEx 2.0: enable updating of a network immediately after saving as a new network. In v1.0, it is confusing that after saving a new network it cannot be updated without re-loading. CyNDEx v1.0 does not associate the returned UUID of the new network with the in-memory structure from which it was saved.

### Save Network View within Collection to current NDEx as a new Network
* Note that when the resulting network is loaded later, it will appear in Cytoscape as a network with a single view.

