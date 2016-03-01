Our current modeling of requests is basically just an extension of an email thread.  Now that we understand the problem domain better, lets model the data better.  The key problems to be solved are properly handling request composition (including multi-agency requests), handling requests that fork to multiple agencies, handling clone requests, and handling appeals.

# Request Composition
Core attributes:
* **Title**
* **Request Body** - This needs to be split up to accurately capture the documents actually being requested from the form letter language for cloning.  The basic UI will only allow editing of the documents, while showing the form letter language for the Header and Footer from the chosen Jurisdiction/Agency.  The advanced UI can allow users to edit those sections as well.
    * Header - This contains the pertinent law being filed under
    * Documents - The actual documents being requested
    * Footer - This includes fee waiver language, jurisdiction specific language, request for preferred formats, fee notice language, and jurisdiction specific mention of how many days they have under the law to reply
Mixins will allow further customization to these sections.  They are already customized per jurisdiction (this functionality could be subsumed by mixins).  Per agency mixins could be used to add notes after the documents to be sure to search certain databases, or other agency specific language that we find to help with requests.  Jurisdiction and Agency specific Mixins will be curated by staff and automatically applied to the appropriate requests.  Maybe allow pro users to make their own Jurisdiction and Agency mixins and make the best ones official?  There will also be user mixins which can include things like the user's journalistic credentials.  These can be always or selectively applied to requests.  There can also similarly be Organization wide mixins.  
* **Agency** - This will be a many to many field.  The UI may present this as a single choice for basic users, and have an option to enable a multiple choice widget for users who want to file multi-requests

Optional Attributes:
These propagate to all requests created from the initial composition
* Embargo
* Tags

Notable Omissions:
* **Jurisdiction** - This will be shown on the form in order to filter agencies, but never saved in the database.  Getting to any type of requests jurisdiction should always be through the agency

# MetaRequest

# Request

# Communication

# File