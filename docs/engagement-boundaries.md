# Engagement boundaries

## The assessment is a decision service

An Odoo technical audit is designed to reduce uncertainty before a technical
commitment. It produces evidence, findings, and a bounded next step; it does
not silently become an implementation, emergency-support, or managed-service
agreement.

Before work begins, agree these boundaries in writing:

- the legal entity and technical owner of the system;
- business processes that must not be disrupted;
- environments that may be inspected or changed;
- approved access methods and expiry time;
- evidence that may leave the customer environment;
- change window and emergency contact path;
- what the client, partner, and technical team each own after the readout.

## Evidence categories

| Area | Example evidence | Do not infer from |
| --- | --- | --- |
| Business continuity | critical workflows, recovery objective, owner | a generic backup claim |
| Application | Odoo version, installed modules, customisation map | a module list alone |
| Database and filestore | database size, filestore linkage, restore evidence | successful snapshot creation |
| Operations | worker/cron behaviour, monitoring, release process | a running home page |
| Integrations | upstream/downstream owner, retries, reconciliation | an API key existing |
| Security and access | administrator paths, secrets handling, least privilege | absence of a known incident |

## Deployment surface

### Odoo Online

Treat Odoo Online as a constrained SaaS surface. There is no assumption of
shell, database, filesystem, or custom-module access. Assess configuration,
data ownership, integration contracts, administrator controls, and operational
responsibilities within the platform boundary.

### Odoo.sh

Odoo.sh enables a Git-connected custom-module delivery surface. Evidence can
include repository branch policy, build outcomes, staging behaviour, dependency
management, deployment history, and integration controls. The underlying
platform boundary still matters: do not imply self-managed infrastructure access
where it is not available.

### Self-managed Odoo

The scope may additionally include hosts, containers, reverse proxies,
PostgreSQL, filestore, backup destinations, monitoring, secrets, network paths,
and restore drills. More access increases both what can be verified and the
care needed around production boundaries.

## Access principle

Ask for the least privileged, time-bound access that can prove the question at
hand. Prefer redacted exports, read-only access, staging, and customer-run
commands before persistent production administration.

Never place passwords, tokens, database exports, private keys, or raw
production logs in this repository or an issue tracker.

## Finding language

Each finding should distinguish:

- **Observed:** directly verified evidence.
- **Inferred:** a reasoned conclusion tied to evidence.
- **Unknown:** a question that access or evidence did not answer.
- **Recommended action:** a practical next step, owner, and expected result.

This prevents a weak signal from being presented as a production fact.
