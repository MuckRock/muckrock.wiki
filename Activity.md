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
* [`User` drafted `request`](https://github.com/MuckRock/muckrock/blob/master/muckrock/foia/views/composers.py#L239-L243)
* [`User` submitted `request` to `agency`](https://github.com/MuckRock/muckrock/blob/master/muckrock/foia/views/composers.py#L189-L194)
* `User` followed up on `request` to `agency`
* `User` appealed `request` to `agency`
* [`User` paid fees on `request` to `agency`](https://github.com/MuckRock/muckrock/blob/master/muckrock/foia/views/actions.py#L213-L217)
* [`User` embargoed `request`](https://github.com/MuckRock/muckrock/blob/master/muckrock/foia/views/actions.py#L141-L145)
* [`User` unembargoed `request`](https://github.com/MuckRock/muckrock/blob/master/muckrock/foia/views/actions.py#L167-L171)
* [`User` cloned `request`](https://github.com/MuckRock/muckrock/blob/master/muckrock/foia/views/composers.py#L246-L250)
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

* [`Crowdfund` started for `request`](https://github.com/MuckRock/muckrock/blob/master/muckrock/foia/views/actions.py#L324-L328)
* `Crowdfund` started for `project`
* `Crowdfund` succeeded
* `Crowdfund` ended

# Organization

* `User` added `user` to `organization`
* `User` removed `user` from `organization`

# Question

* `User` asked `question`
* `User` answered `question`

# Project

* [`User` created `project`](https://github.com/MuckRock/muckrock/blob/master/muckrock/project/views.py#L53)
* [`User` updated `project`](https://github.com/MuckRock/muckrock/blob/master/muckrock/project/views.py#L146)
* [`User` added `request` to `project`](https://github.com/MuckRock/muckrock/blob/master/muckrock/project/views.py#L134)
* [`User` added `article` to `project`](https://github.com/MuckRock/muckrock/blob/master/muckrock/project/views.py#L137)
* [`User` removed `request` from `project`](https://github.com/MuckRock/muckrock/blob/master/muckrock/project/views.py#L141)
* [`User` removed `article` from `project`](https://github.com/MuckRock/muckrock/blob/master/muckrock/project/views.py#L144)