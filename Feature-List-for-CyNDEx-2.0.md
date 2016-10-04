The following features describe the current behavior of CyNDEx v1.0 with one addition (see below) 

## Server Connection

### Create an NDEx Connection Configuration
* Defaults to www.ndexbio.org, anonymous user
* User can optionally add account credentials
* Stored NDEx connection configurations persist between sessions.
* This is particularly helpful for cytoscape users switching between NDEx user accounts - i.e. switching to be the admin user for your lab's NDEx account and uploading under those credentials.

### Make an NDEx connection configuration the "current NDEx"
* CyNDEx v1.0 checks the connection and authenticates the user when a new configuration becomes current.

### Search for Networks in the current NDEx
* Includes option to restrict search to networks _owned_ by the user
* Search results in table view.  
* Search results may be sorted by column. 

### Retrieve a Network from the current NDEx as a Collection
* The collection for a simple network from NDEx is a collection with only one view

### Retrieve a Neighborhood Query Result from a Network in the current NDEx as a Collection
* Not clear if this is a critical feature. If this poses any problems, we should discuss.

### Save Collection to current NDEx as new Network
* Not enabled for anonymous connections

### Save Collection to current NDEx as an update to the corresponding NDEx network. 
* Update in CyNDEx v1.0 requires that the network was _loaded_ from the current NDEx
* Possible improvement for CyNDEx 2.0: enable updating of a network immediately after saving as a new network. In v1.0, it is confusing that after saving a new network it cannot be updated without re-loading. CyNDEx v1.0 does not associate the returned UUID of the new network with the in-memory structure from which it was saved.

### Save Network View within Collection to current NDEx as a new Network
* Note that when the resulting network is loaded later, it will appear in Cytoscape as a network with a single view.

