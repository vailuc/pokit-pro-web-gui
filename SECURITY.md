# Security Policy

## Reporting a Vulnerability

Please report vulnerabilities through GitHub's private vulnerability
reporting ("Report a vulnerability" on the Security tab of this
repository). This keeps the report private until a fix is available.

You can expect an acknowledgment within a few days. If the issue is
urgent and unacknowledged after a week, open a public issue asking for
contact — without including vulnerability details.

## Scope

This project bridges a BLE measurement device to a web interface.
Particularly in scope:

- the BLE bridge and packet-parsing paths (device-controlled input),
- dependency vulnerabilities in the frontend/server trees — please
  check open Dependabot alerts first,
- web-interface injection surfaces.

Out of scope: vulnerabilities in upstream dependencies without a
demonstrated impact path through this project.
