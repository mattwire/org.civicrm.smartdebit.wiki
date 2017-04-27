## Initial sign-up (online or offline)
* Recurring Contribution is created with status: _Pending_
* Contribution is created with status: _Pending_

## Reconciliation
* Recurring Contribution is created with status: _Pending_
* Contribution is updated if found to match recurring contribution (status is not changed).

## Sync
If a successful collection report is found:
* Recurring contribution status is updated to _In Progress_.
* Contribution is updated to _Completed_

If a failed collection report is found:
* Recurring contribution status is not changed.
* Contribution status is updated to "Failed".