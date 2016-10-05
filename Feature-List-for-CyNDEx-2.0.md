The following features describe the current behavior of CyNDEx v1.0 with one addition (see below) 

## CONNECTING TO THE NDEx SERVER
### Create an NDEx Connection Configuration
* Defaults to www.ndexbio.org (Public), anonymous user.
* User can optionally add account credentials.
* User can store NDEx connection configurations (i.e. for use of accounts on different NDEx servers or multiple accounts on the same server).

### Make an NDEx connection configuration the "current NDEx".
* CyNDEx v1.3 checks the connection and authenticates the user when a new configuration becomes current.
* CyNDEx v1.3 returns an error if either connection or authentication fail.

***


##IMPORTING FROM THE NDEx SERVER
### Search for Networks in the "current NDEx"
* Includes option to restrict search to networks _owned_ by the user
* Search results in table view.  
* Search results may be sorted by column.
* The interface provides a warning message about file formats and a link to the CyNDEx Tutorial page. 

### Retrieve a Network from the current NDEx as a Collection
* The collection for a simple network from NDEx is a collection with only one view

### **(Disabled)** Retrieve a Neighborhood Query Result from a Network in the current NDEx as a Collection 
* Not clear if this is a critical feature. If this poses any problems, we should discuss.
* Rudi- _I remember we disabled this feature because there was a security problem (maybe exposing private networks when run by an anonymous user?)_

***

## EXPORTING TO THE NDEx SERVER
### Save Cytoscape collection to current NDEx as New Network
* Not enabled for anonymous connections

### Save Cytoscape collection to current NDEx as an _Update_ to the corresponding NDEx Network. 
* Update in CyNDEx v1.3 requires that the network was _loaded_ from the current NDEx
* Possible improvement for CyNDEx 2.0: enable updating of a network immediately after saving as a new network. In v1.3, it is confusing that after saving a new network it cannot be updated without re-loading. CyNDEx v1.3 does not associate the returned UUID of the new network with the in-memory structure from which it was saved.

### Save Network View within Cytoscape collection to current NDEx as a New Network
* Note that when the resulting network is loaded later, it will appear in Cytoscape as a collection with a single view.
* Rudi- _Let's consider this use case: 1) I export a network with 1 view to NDEx **as New Network**. 2) Then, I re-import that network in Cytoscape and add an additional view to the collection. 3) Now I export again to NDEx **as Collection** and want to UPDATE the existing network... Is this going to work?_ 

***
