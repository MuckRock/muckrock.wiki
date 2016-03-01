Our current modeling of requests is basically just an extension of an email thread.  Now that we understand the problem domain better, lets model the data better.  The key problems to be solved are properly handling request composition (including multi-agency requests), handling requests that fork to multiple agencies, handling clone requests, and handling appeals.

# Request Composition
Core attributes:
* **Title**
* **Request Body** - This needs to be split up to accurately capture the documents actually being requested from the form letter language for cloning.  The basic UI will only allow editing of the documents, while showing the form letter language for the Header and Footer from the chosen Jurisdiction/Agency.  The advanced UI can allow users to edit those sections as well (this gets complicated (by complicated I mean doesn't work at all) when mixed with multiagency requests).
    * Header - This contains the pertinent law being filed under
    * Documents - The actual documents being requested
    * Footer - This includes fee waiver language, jurisdiction specific language, request for preferred formats, fee notice language, and jurisdiction specific mention of how many days they have under the law to reply

Mixins will allow further customization to these sections.  They are already customized per jurisdiction (this functionality could be subsumed by mixins).  Per agency mixins could be used to add notes after the documents to be sure to search certain databases, or other agency specific language that we find to help with requests.  Jurisdiction and Agency specific Mixins will be curated by staff and automatically applied to the appropriate requests.  Maybe allow pro users to make their own Jurisdiction and Agency mixins and make the best ones official?  There will also be user mixins which can include things like the user's journalistic credentials.  These can be always or selectively applied to requests.  There can also similarly be Organization wide mixins.  
* **Agency** - This will be a many to many field.  The UI may present this as a single choice for basic users, and have an option to enable a multiple choice widget for users who want to file multi-requests.

Optional Attributes:
These propagate to all requests created from the initial composition
* Embargo
* Tags
* Files - Can allow uploading multiple files which will be attached and sent with the request

Notable Omissions:
* **Jurisdiction** - This will be shown on the form in order to filter agencies, but never saved in the database.  Getting to any type of requests jurisdiction should always be through the agency

I feel like this lends itself to some sort of templated request (similar to the templates we used to have, can have fields for <name> or <date of death> for fbi files for example) and/or scheduled/recurring request (have fields for relative dates: all emails from <one week ago> to <today>)

Does a composition become a MetaRequest?  Does it just self destruct after being submitted?

# MetaRequest
MetaRequest's hold multiple related requests together (similar to how a request object hold's multiple communication objects together).  The "relationship" these requests can have include being filed together in a multi-request, being forked (agency forwards your request on to at least one other agency), or the appeal of a request.

All requests will have exactly one foreign key to a MetaRequest.

A request is not cloned, a MetaRequest is cloned (this creates a new MetaRequest which will have a foreign key back to the cloned MetaRequest)

* ** Title ** - match's the title of the request(s)
* ** Requested Docs** - The part of the request to be cloned, this is just the part of the request language for the documents you want, not the header/footer/mixins specifying jurisdiction, agency or user specific things.
* **Cloned From** - Nullable foreign key to another MetaRequest that this one was cloned from

Notable omissions:
These attributes change on requests as time goes on, and the MetaRequest cannot and has no need to track these for all of its children
* Agency
* Embargo
* Tags
* Files


# Request

# Communication

# File