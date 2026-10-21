# Running Jobs

- **Run a job**: pick a playbook or an ad-hoc module, choose targets (host, group, comma list or a pattern such as `windows:!pc-001`), set dry-run, diff, verbosity and extra variables.
- **Quick actions**: ready-made jobs such as reboot, updates, service control, collect facts and software inventory.
- **Job templates**: saved jobs, optionally with a survey-style form for variables.
- **Workflows**: several steps in order.
- **Schedules**: cron-style recurring jobs. Failed scheduled jobs can open a ticket ([[Tickets - Jira and ServiceNow]]).
- **Approvals**: risky jobs (for example ad-hoc `shell` or `command`) wait for an admin to approve when approvals are on.
- **History**: every run is kept with per-host results; failed hosts can be retried on their own.
- **Playbooks**: edit in the browser or sync from a Git repository (*Settings*).

Ad-hoc `shell` and `command` modules run arbitrary code on your machines. Give people the *operator* role only when they need it.
