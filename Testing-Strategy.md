# Testing space

    Source: {NDEx, Local} 
    Destination: {NDEx, Local}
    NDExVisibility: {Public, Private}
    NDExOwnership: {Personal, Group}
    WriteMode: {Overwrite, New}
    CytoMember: {Collection, Subnet}
    CommQuality: {Fast, Slow, Flakey, None}
    LogState: {LoggedIn, LoggedOut}
    Operations: {Load, Store}
    AttributeContent: {ASCII, UTF-8}
    UserMetaInfo: {Title, Author, Organism, Disease, Tissue, RightsHolder, Reference, Description}
    NetSize: {nil, Small100, Medium1000, Large50000, TooLarge}
    Server: {v1.3, v2.0}

In principal, the testing space is defined by:

## Load
    Source x NDExVisiblity x NDExOwnership x CommQuality x LogState x AttributeContent x UserMetaInfo x NetSize x Server
 ... verified by inspection in Cytoscape

## Store
    Destination x NDExVisibility x NDExOwnership x CommQuality x LogState x AttributeContent x UserMetaInfo x NetSize x Server
 ... where NDExVisibility, NDExOwnership are inherited from Load operation

 ... verified by error message in Save dialog and by inspection in NDExBio

Clearly, the test space is too large to exhaustively test. We will choose slices judiciously, and then add back in points of particular interest or risk.

# Additional test cases

## Store
    CytoMember == null
    CytoMember = multiple collections, multiple subnetworks from different collections

    LogState changed between Load and Store

    UserMetaInfo changed between Load and Store

    UserMetaInfo, AttributeContent contain invalid NDEx or Cytoscape characters

    Store aborted part way through

## Load
    Load aborted part way through (varying |Cytomember| from 1..n)

    Load aborted because network was too large ... must be graceful

The list of test cases is at: https://docs.google.com/spreadsheets/d/1PoIZuS2MIAvuyz3tfR3ulcm7Zum2Ryf6lJAdpaMWs0w/edit?usp=sharing
