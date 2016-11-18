We track events on MuckRock using [the functionality provided by Google Analytics][GA event docs].

[Here are all the places in our code where we track events.](https://github.com/MuckRock/muckrock/search?utf8=✓&amp;q=ga+send&amp;type=Code) There's two different ways to track an event:

1. Add the name of an event to track to the request session on the server. This event will be sent on the next page load. For example, [see how we track request purchases](https://github.com/MuckRock/muckrock/blob/e67ed0af455587e69053c572df8cc7b7d1c0d952/muckrock/accounts/views.py#L309).
2. Send the event using JavaScript. Either call the `ga()` global method from inside a JavaScript file, or from an HTML element's event handler attribute, like `onclick` or `onsubmit`. For an example, [see how we track newsletter signups](https://github.com/MuckRock/muckrock/blob/e67ed0af455587e69053c572df8cc7b7d1c0d952/muckrock/templates/lib/newsletter.html#L6).

To paraphrase [the Google documentation][GA event docs], you can send an event by calling `ga('send', 'event', [eventCategory], [eventAction], [eventLabel], [eventValue], [fieldsObject]);`. We use a number of categories and events already (category is the higher-order bullet, action is the lower-order bullets):

* Requests
  * File
  * Draft
  * Submitted
  * Purchase
* Account
  * Login
  * Registration
  * Logout
* Newsletter
  * Subscription
* Crowdfund
  * Donation

Usually, we use the request path (e.g. `/foi/create/`) as the event's label, so that we can better track where events are happening.

[GA event docs]: https://developers.google.com/analytics/devguides/collection/analyticsjs/events

## Sharing events

When a user clicks on a social sharing button, [we track this in a similar, but distinct, way from events](https://github.com/MuckRock/muckrock/blob/66f7045fc66fb7ec08e5f52bb7b0cbc94f457fd7/muckrock/templates/lib/social.html). When a share button is clicked, we use JavaScript to trigger the `ga('send', 'social', [socialNetwork], [socialAction], [socialTarget], [fieldsObject]);` method. [See more about the way Google Analytics tracks social interactions in their documentation.](https://developers.google.com/analytics/devguides/collection/analyticsjs/social-interactions)