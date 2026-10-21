# Tickets - Jira and ServiceNow

*Integrations → Tickets* creates a ticket automatically when:
- a scheduled job fails
- a network device configuration changes
- a device fails a compliance rule
- a network backup fails
- an off-server backup fails

Choose the events you want. The same problem opens only one ticket within the de-duplication window (default 24 hours).

## Jira
- URL: `https://yourcompany.atlassian.net` (Cloud) or your Server/Data Center URL
- Cloud: user = your email, token = an API token
- Server/Data Center: leave user blank and use a personal access token
- Project key and issue type (for example `OPS` and `Task`)

## ServiceNow
Instance URL, a user and password (or token). Incidents are created in the `incident` table; the project field can hold an assignment group.

## Generic webhook
Opsmith sends JSON (`source`, `key`, `summary`, `description`, `severity`, `time`, `link`) to your URL, optionally with a Bearer token.

Use **Save and send a test ticket** to check the setup.
