## TODO items for the first public release

* NDEx Save
  * Major UI update &rarr; Wait until Eric finishes it: DONE
  * Use NDEx standard metadata instead of custom ones: DONE
  * Update existing NDEx entry if:
    * Cytoscape has an entry (NDEx ID) in the network table 
    * Entry is already a collection :DONE
  * Remove hacky workaround for saving root-level properties (see the item in cx-support): DONE

* cx-support
  * Allow root-level property &rarr; This is relatively large change to the reader, so we need to start early...  : DONE
 
* NDEx Valet
  * ?

* Window Management
  * Windows version: Avoid force to grab focus.  It causes lots of problems: DONE

* Software Distribution
  * Option 1: Gigantic JAR - Put everything in one JAR (~250MB) :THIS WILL BE USED FOR v1
  * Option 2: One jar per platform: Mac, Windows, and Linux (50 to 100M)
  * Option 3: Silent download from Github release
    * When user install the app from the Store, it downloads platform dependent zip from Github release

  * Dependencies:
    * New version of cx-support
    * AND cyREST supporting CX

## Testing