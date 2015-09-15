## Setting an embargo

Embargo should be allowed if the user can embargo and edit the request.
Users without permission to edit the request should not be able to change the embargo.
Users without permission to embargo should not be allowed to set one.

## Updating an embargo

The embargo should be able to be updated.
If the request is in a closed state, it needs a date to be applied.
Staff and organization members should have permission apply a **permanent embargo**.
A request with a permanent embargo should stay embargoed indefinitely.

The default and maximum duration for an embargo is **30 days**.
End status where an embargo expiration date are required are `rejected`, `no_docs`, `done`, `partial`, and `abandoned`.
If the request status is changed to an end status and it is embargoed, set the embargo expiration date to its default duration.
If the request is then changed to a different end status (e.g. from `partial` to `done`), the existing expiration date should not be changed.
The embargo date should be removed if the request is changed to a non-end status.

## Removing an embargo

The embargo should be removable by editors of the request.
Any user should be allowed to remove an embargo, even if they cannot apply one.
Users who cannot set permanent embargoes shouldn't be able to.

Every day at 00:00 (midnight), a task will be run that removes expired embargoes.
Any requests with an embargo date **before today** should be unembargoed.
Only after the embargo expiration date passes should the embargo expire.
An embargo without an expiration date should not expire.