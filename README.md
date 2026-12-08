# merge-queue-sandbox

Throwaway public repository that exercises a GitHub merge queue with commit
statuses posted by a `workflow_run` job. No real code, no secrets.

- `aggregate-ci` runs on `pull_request` and `merge_group` and reports `gate`.
- `terraform-plan` runs after each `aggregate-ci` completion. On a pull
  request head it posts `terraform-plan / <root>` as success. On a merge queue
  commit it compares the commit with `main`: untouched roots get success,
  changed roots get a fake "plan" that fails when a root holds both
  `conflict-a` and `conflict-b`. A `break-status` file makes the plan crash,
  which posts `error`.
