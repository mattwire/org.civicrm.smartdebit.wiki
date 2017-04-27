## Initial sign-up
Recurring Contribution is created with status: "Pending"
Contribution is created with status: Completed TODO Check

## Reconciliation
Recurring Contribution is created with status: Pending
Contribution is updated if found to match recurring contribution (status is not changed).

## Sync
If a successful collection report is found:
* Recurring contribution status is updated to "In Progress".
* Contribution is updated: TODO check this

If a failed collection report is found:
* Recurring contribution status is not changed.
* Contribution status is updated to "Failed".