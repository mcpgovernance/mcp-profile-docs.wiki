# Assumptions

* We will work with the ISO19115-1 standard (new ISO19115) and the ISO19115-3 schemas (new 19139) - if we extend the schemas to add data parameters then we will do that in this space.
* Any schemas, crosswalks or utilities will be kept in the mcpgovernance organisation on github - repositories will be created as/if it becomes more obvious where we should go
* We would like to implement whatever we come up with here (you can guess at the what the vehicle will be for that!)

# The options

* Extend ISO19115-1 to add data parameters elements from MCP-2.0 with changes to suit ISO19115-3 schemas, provide a crosswalk XSLT to transform MCP data parameters to O&M and vice versa
* Map MCP-2.0 data parameters elements to O&M and extend ISO19115-1 with these elements
* Adopt O&M as the core schema for describing scientific data, continue to use ISO19115-1 for discovery metadata only (as per SeaDataNet?)
* Stuff the data parameters into the existing elements of ISO19115-1 (MD_ContentInformation), abandon MCP extensions entirely
