# Users and Security

## Roles
- **admin**: everything, including users, credentials, settings and approvals
- **operator**: run jobs and device commands
- **viewer**: read-only

An operator or viewer can be limited to certain host groups (team scope).

## Sign-in
Local accounts, Active Directory / LDAP, and OpenID Connect single sign-on (Google, Entra, Okta, Keycloak). Two-factor (TOTP with recovery codes) can be required for admins under *Settings → Security*. Repeated failed logins lock an account for a while.

## Secrets
Secrets are encrypted with a key in `data/secret.key`. Anyone who has both that file and the database can decrypt them, so protect and back up `data/`. You can rotate the key from *Settings*.

## Audit log
Every sign-in, change and run is logged, in a tamper-evident chain you can verify, exported as CSV or forwarded to syslog.

## Good practice
- Run it behind HTTPS and limit access with your firewall.
- Give the *operator* role only when needed.
- Keep off-server backups ([[Off-Server Backups]]).

Found a security problem? Please open a private security report on GitHub rather than a public issue.
