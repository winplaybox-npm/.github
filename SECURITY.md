# Security policy

## Supported versions

Only the latest released version of each package receives security fixes.

## Reporting a vulnerability

Do not open a public issue for security problems.

Report it privately through GitHub instead. Open the affected repository, go to **Security → Report a vulnerability**, and fill in the form. Include:

- the package name and version,
- what an attacker can do and how,
- a minimal reproduction or proof of concept, if you have one.

You will get an answer within 7 days. Confirmed issues are fixed in a patch release and disclosed through a GitHub Security Advisory, with credit to the reporter unless you ask otherwise.

## Supply chain

Every package is built and published from GitHub Actions through the registry's trusted publishing (OIDC) flow, so no long-lived publish tokens exist. npm releases carry provenance attestations, and PyPI releases carry PEP 740 attestations.
