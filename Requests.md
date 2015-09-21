### Setting dates

Dates are calculated when a request sends or receives a communication:

* If `date_submitted` is `None`, this is the first submission:
  * Set the `date submitted` field to `today`
  * Set `date_due` to the number of `business days` from now, based on the jurisdiction.
* If `status` is either `awaiting acknowledgment` or `awaiting response`, _then what?_:
  * If `days_until_due` is set, set it to `None`. Then set the `date_due` to that many business days out.
  * Set the `followup date`:
    * The new `followup date` is tentatively (`6 months` if there is an `estimated completion date due`, `30 days` if `federal`, `15 days` otherwise) out.
    * If there is a `date due` and it is further out in the future than the `follow up date`, then the `date due` is the new `follow up date`. 
    * If there is already a `follow up date` and it is further in the future than this newly calculated date, do not update the `follow up date`.
* If the `status` is not `awaiting acknowledgment` or `awaiting response`, remove the `follow up date` and `disable` auto followups.
* If the `status` is `fix` or `payment` required and there is a `due date`:
  * Remove the `due date`, and count the number of `business days` between the `last response date` and the `due date`. Set `days_until_due` to this number of days