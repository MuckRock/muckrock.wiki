* [ ] __merge `redesign` branch into `master` branch__

Should it be merged into `dev` before being merged into `master`?

* [ ] __change from testing modes into production modes__

Things like Stripe Checkout should be shifted into production and tested (using company credit card?).

* [ ] __ensure search indexes are built/rebuilt property__

* [ ] __requests load at "acceptable speeds"__

This includes things like AJAX requests (used for the autocomplete functions) and should be a function of the cash we're dumping into Heroku dynos

* [ ] __static assets load properly__

This includes images for news articles, agencies, and jurisdictions. Also includes compilation and compression of SCSS, CSS, and JS assets.

* [ ] __choose featured requests for cloning__

Need to unfeature all requests that we do not want displayed in the "Clone These Requests" section of the request composer

* [ ] __clean up requests to have proper information in `requested_docs` field__

If this doesn't work, we will have to limit the clone functionality until it does.

* [ ] __ensure basic functionality works__

Ensure we can create:
* requests
* multi-requests
* questions
* accounts

Ensure we can update:
* requests
  * drafts
  * comms
  * files
  * notes
* accounts

* [ ] __ensure advanced functionality works__

Ensure we can create:
* payments
* crowdfunds
* crazy-huge multi-requests
* all request file types