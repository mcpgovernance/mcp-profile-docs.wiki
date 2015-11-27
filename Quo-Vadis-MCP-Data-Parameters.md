# Introduction

On this page you will find the workings and thoughts of the MCP governance committee working group on data parameters.

The goal of this working group is to develop options for handling data parameters in the next version of the MCP (3.0) which will be based on ISO19115-1 and use the ISO19115-3 XML schemas. 

We are expected to report on progress at the next meeting of the MCP Governance Committee - scheduled for June 2016. According to the rules/terms of reference of that committee, we will need to put our final options to the full committee at least 4 weeks before the meeting.

# Assumptions

* We will work with the ISO19115-1 standard (new ISO19115) and the ISO19115-3 schemas (new 19139) - if we extend the schemas to add data parameters then we will do that in this space.
* Any schemas, crosswalks or utilities will be kept in the mcpgovernance organisation on github - repositories will be created as/if it becomes more obvious where we should go
* We would like to implement whatever we come up with here (you can guess at the what the vehicle will be for that!)

# The options (from the committee meeting on November 27, 2015)

* **Extend and crosswalk**: Extend ISO19115-1 to add data parameters elements from MCP-2.0 with changes to suit ISO19115-3 schemas, provide a crosswalk XSLT to transform MCP data parameters to O&M and vice versa
* **Extend with O&M**: Map MCP-2.0 data parameters elements to O&M and extend ISO19115-1 with O&M elements
* **Use O&M**: Adopt O&M as the core schema for describing scientific data, continue to use ISO19115-1 for discovery metadata only (as per SeaDataNet?)
* **Use ISO19115-1 Elements**: Stuff the data parameters into the existing elements of ISO19115-1 (MD_ContentInformation), abandon MCP extensions entirely
