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

***

## EXPORTING TO THE NDEx SERVER
### Save Cytoscape collection to current NDEx as New Network
* Not enabled for anonymous connections

### Save Cytoscape collection to current NDEx as an _Update_ to the corresponding NDEx Network. 
* Update in CyNDEx v1.3 requires that the network was _loaded_ from the current NDEx

### Save Network View within Cytoscape collection to current NDEx as a New Network
* Note that when the resulting network is loaded later, it will appear in Cytoscape as a collection with a single view.

***

### Notes and Questions

**Rudi: Will the following user story work?**
- I export a network with 1 view to NDEx **as New Network**.
- Then, I re-import that network in Cytoscape and add an additional view to the Cytoscape collection
- I **update** the NDEx network **as a Collection**
- OR vice-versa I save the Cytoscape collection as a new network, then later I update it as a collection.

**Possible minor improvement for CyNDEx 2.0: enable updating of a network immediately after saving as a new network.** 

- In v1.3, it is confusing that after saving a new network it cannot be updated without re-loading it from NDEx. 
- This is because CyNDEx v1.3 does not immediately associate the returned UUID of the new network with the network in Cytoscape, whereas it does associate the UUID when a network is loaded from NDEx.

**NOTE: Retrieve a Neighborhood Query Result from a Network in the current NDEx as a Collection is DISABLED and is not a requirement.**

- Rudi: _I remember we disabled this feature because there was a security problem (maybe exposing private networks when run by an anonymous user?)_
