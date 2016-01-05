Structure:

(actor, verb, object, target)

Examples:

* Allan submitted a request.
* Michael followed up on a request.
* The FBI rejected Allan's request.
* We automatically followed up on Michael's request.

A few proposals (mostly semantic, but that's important in this case):

* The only objects capable of being `actors` are users and agencies. Users initiate their actions, agencies initiate theirs, and automated events are attributed to the robot that we hold responsible for them. Users and agencies may only be the `actors` or `targets` of actions.
* Requests may only be `objects` or `targets`. As in, a request doesn't have the power to do anything itself, it can only have things done to it. It can be submitted, it can be rejected, it can be followed up on. But a request can never automatically follow up on itself.

# Requests

* `Agency` acknowledged `request`
* `Agency` is processing `request`
* `Agency` rejected `request`
* `Agency` completed `request`
* `Agency` partially completed `request`
* `Agency` found no responsive documents for `request`
* `Agency` requires fix on `request`
* `Agency` requires payment on `request`
* `User` submitted `request` to `agency`
* `User` followed up on `request` to `agency`
* `User` appealed `request` to `agency`
* `User` paid fees on `request` to `agency`
* `User` embargoed `request`
* `User` unembargoed `request`
* `User` cloned `request`
* `User` changed the status of `request`
* `User` flagged `request`
* `User` granted edit access to `request` to `User`
* `User` granted view access to `request` to `User`
* `User` revoked edit access to `request` to `User`
* `User` revoked view access to `request` to `User`
* `RobotUser` automatically followed up on `request`
* `RobotUser` expired embargo on `request`

# Notes

* `User` created `note`
* `User` edited `note`
* `User` deleted `note`

# Crowfund

* `Crowdfund` started for `request`
* `Crowdfund` started for `project`
* `Crowdfund` succeeded
* `Crowdfund` ended

# Organization

* `User` added `user` to `organization`
* `User` removed `user` from `organization`

# Question

* `User` asked `question`
* `User` answered `question`