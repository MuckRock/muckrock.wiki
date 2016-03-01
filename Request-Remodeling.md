Our current modeling of requests is basically just an extension of an email thread.  Now that we understand the problem domain better, lets model the data better.  The key problems to be solved are properly handling request composition (including multi-agency requests), handling requests that fork to multiple agencies, handling clone requests, and handling appeals.

# Models

## Request Composition

Core attributes:
* **Request Body** - This needs to be split up to accurately capture the documents actually being requested from the form letter language for cloning.  The basic UI will only allow editing of the documents, while showing the form letter language for the Header and Footer from the chosen Jurisdiction/Agency.  The advanced UI can allow users to edit those sections as well (this gets complicated (you can put content between sections, but not edit the actual jurisdiction or agency specific language) when mixed with multiagency requests).
    * Header - This contains the pertinent law being filed under
    * Documents - The actual documents being requested (This section can be saved under the corresponding meta request in order to not duplicate)
    * Footer - This includes fee waiver language, jurisdiction specific language, request for preferred formats, fee notice language, and jurisdiction specific mention of how many days they have under the law to reply

Mixins will allow further customization to these sections.  They are already customized per jurisdiction (this functionality could be subsumed by mixins).  Per agency mixins could be used to add notes after the documents to be sure to search certain databases, or other agency specific language that we find to help with requests.  Jurisdiction and Agency specific Mixins will be curated by staff and automatically applied to the appropriate requests.  Maybe allow pro users to make their own Jurisdiction and Agency mixins and make the best ones official?  There will also be user mixins which can include things like the user's journalistic credentials.  These can be always or selectively applied to requests.  There can also similarly be Organization wide mixins.  
* **Agency** - This will be a many to many field.  The UI may present this as a single choice for basic users, and have an option to enable a multiple choice widget for users who want to file multi-requests.
* **MetaRequest** - The meta request which will track the request(s) once submitted.  Holds the title, etc

Optional Attributes:
These propagate to all requests created from the initial composition
* Embargo
* Tags
* Files - Can allow uploading multiple files which will be attached and sent with the request (becomes FOIA files attached to initial communication)

Notable Omissions:
* **Jurisdiction** - This will be shown on the form in order to filter agencies, but never saved in the database.  Getting to any type of requests jurisdiction should always be through the agency

I feel like this lends itself to some sort of templated request (similar to the templates we used to have, can have fields for <name> or <date of death> for FBI files for example) and/or scheduled/recurring request (have fields for relative dates: all emails from <one week ago> to <today>)

_Right now I am leaning toward upon draft creation, creating the MetaRequest along with a composition object attached to it.  Upon submission, the composition object is deleted, the request and initial communication objects are created, and the MetaRequest tracks them.  Another possibility is Only creating the composition object upon draft creation, and creating the MetaRequest at the same time as the request and communication.  This would require more overlap among fields between the composition and metarequest models._

## MetaRequest
MetaRequest's hold multiple related requests together (similar to how a request object hold's multiple communication objects together).  The "relationship" these requests can have include being filed together in a multi-request, being forked (agency forwards your request on to at least one other agency), or the appeal of a request.

All requests will have exactly one foreign key to a MetaRequest.

A request is not cloned, a MetaRequest is cloned (this creates a new MetaRequest which will have a foreign key back to the cloned MetaRequest)

* **Title** - requests will not have their own title, it will just be shared from the metarequest
* **User** - The user who owns the MetaRequest (and hence all requests below it)
* **Requested Docs** - The part of the request to be cloned, this is just the part of the request language for the documents you want, not the header/footer/mixins specifying jurisdiction, agency or user specific things.
* **Cloned From** - Nullable foreign key to another MetaRequest that this one was cloned from
* **Type** - "Top level", Fork, Appeal (see diagram)  Only top level can be cloned (Trying to clone another type can go find the associated top level metarequest)
* **Request Parent** - Only for Fork/Appeal - request this was forked/appealed from

Notable omissions:
These attributes change on requests as time goes on, and the MetaRequest cannot and has no need to track these for all of its children
* Agency
* Embargo
* Tags

## Request

Request has a lot of fields...

### Fields Remaining
* Date Due / Days Until Due - When the request is due - date is for when it is waiting on the agency, days until due is for when it is waiting on user input (fix required, payment required) and is the number of days until it will be due from the point the user supplies the needed information.  (This probably needs rethinking and better documentation - how does it fit in with estimated completion date)
* Date Follow up / Disable auto follows - when to follow up (Can we get rid of the disabled field and set the date to null?)
* Date estimated completion - don't follow up before this date
* Embargo / Permanent Embargo / Date Embargo - Is this request embargoed and for how long?  Having a separate permanent field is confusing and error prone.  The way this works should be better documented and defined.
* Tracking ID - as Forks and Appeals now have their own request, the tracking ID should correspond one to one to requests
* Mail ID - each request still has its own random mail id email address.  However, how do we form the "Muckrock number" part of the address now?  It used to just be the ID of the request, but if we want to tie related requests together we will need to do something else
* Updated - request has updates not yet view by the owner (with collaborators should this become a M2M relation (keep track of who has seen which updates?))
* Email / Other Emails - official agency contacts who are a part of the ongoing conversation.  (Other emails being a comma separated list of emails is kind of gross, should really be a M2M relationship (having a DB of email addresses could have other uses))
* Block incoming - block all incoming messages from being automatically posted to the site
* Crowdfund - one to one field to a crowdfund
* Read / Edit collaborators - M2M relationships to users granting them read/write privileges
* Access key - Gives anonymous read access
* Tags

### Fields moved to MetaRequest
* Title
* User
* Requested Docs

### Fields Deleted
* Jurisdiction (get through agency)
* Description - as far as I can tell this is no longer used
* Tracker - no longer used
* Times viewed - no longer used
* Parent - this was for keeping track of clones, functionality moved into MetaRequests
* Location - this is going to markers right?

### Undecided
* Date submitted - can this just be the date of the first communication? (This would have performance consequences)  Should this be moved to the MetaRequest?
* Date updated - this is here only to be able to sort by date updated (redundant to date of last communication)
* Date done - this could also be inferred from communication dates and status (date done is null if request is not done, otherwise find the final (only?) communication with a completed status and use its date) (This would also have performance consequences)
* Date processing - date this request started being processed, used to get total number of days requests spend processing.  Should be derivable, but performance consequences
* Price - Does this belong on the request?  Should it be on the communication asking for payment?  Should it be broken out into a separate model that handles payments?
* Featured - used to show requests to clone when creating a new request - does this require a separate field?  Can we pick a random sampling of requests to show based on some heuristics? (Most cloned, etc)  This could be moved to MetaRequest if not removed, as that is the level requests are cloned.
* Side Bar HTML - can this be removed?

Do we want to change the URL structure of requests?

Eliminate the 'awaiting appeal' status and replace with requests being 'appeal' requests if their MetaRequest is marked as appeal

## Communication

* Create non-loginable user accounts for all agency email addresses? (other emails becomes M2M to these user accounts)

## File

# Situations

## Working on a draft

## Submitting a single request

## Submitting a multi request

## Appealing a request

## Forking a request