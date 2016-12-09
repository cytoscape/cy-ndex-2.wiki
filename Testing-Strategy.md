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
UserMetaInfo

In principal, the testing space is defined by:

## Load
Source x NDExVisiblity x NDExOwnership x CommQuality x LogState x AttributeContent

## Store
Destination x NDExVisibility x NDExOwnership x CommQuality x LogState x AttributeContent
 ... where NDExVisibility, NDExOwnership are inherited from Load operation

# Additional test cases

Load
