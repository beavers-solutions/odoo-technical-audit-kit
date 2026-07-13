# Odoo Technical Audit Kit

An evidence-first framework for deciding what is safe to change in an Odoo
system that already runs part of the business.

This is not a generic checklist or a replacement for an engineer's judgement.
It is a reusable way to scope and run a bounded technical assessment before a
release, migration, handover, recovery project, or unfamiliar-client engagement.

## When to use it

Use the kit when one or more of these statements is true:

- Backups exist, but no-one can show a tested restore path.
- A change, migration, or upgrade feels risky because ownership and dependencies
  are unclear.
- Odoo is slow, unstable, or failing around workers, cron jobs, reporting,
  PostgreSQL, or integrations.
- A delivery partner needs an engineering view before committing to a client
  scope.
- The business needs a clear technical decision, not an open-ended investigation.

## What a good audit returns

1. A stated system boundary and evidence list.
2. Findings with impact, confidence, and a practical next action.
3. Known unknowns rather than invented certainty.
4. A prioritised recovery, remediation, or delivery plan.

The audit remains bounded. Remediation, migrations, custom-module work, and
managed operations are separately scoped delivery work.

## Framework

| Phase | Decision it supports | Artefact |
| --- | --- | --- |
| Intake | What must keep working and what is in scope? | [Intake template](templates/intake.md) |
| Evidence | What is verified, assumed, or missing? | [Evidence register](templates/evidence-register.csv) |
| Findings | What needs action first and why? | [Finding register](templates/finding-register.csv) |
| Readout | What should be decided, fixed, or scoped next? | [Technical readout](templates/technical-readout.md) |

The [engagement boundaries](docs/engagement-boundaries.md) explain the access
and deployment-surface constraints behind the framework.

## Start here

1. Copy the intake and agree the business-critical processes before asking for
   access.
2. Use the evidence register to separate verified facts from statements that
   need proof.
3. Record each finding with an impact, confidence level, owner, and next action.
4. Write the readout so a decision-maker can approve the next safe step.

The [sanitised example](examples/sanitised-finding.md) illustrates the expected
level of evidence without exposing a client system.

## Deployment surfaces matter

The same question needs different evidence depending on how Odoo is operated:

- **Odoo Online:** limited customisation and infrastructure access; focus on
  configuration, data flow, owners, and supported operational controls.
- **Odoo.sh:** custom modules and build/deployment evidence can be assessed,
  alongside the boundary of the managed platform.
- **Self-managed Odoo:** covers the application plus database, filestore,
  infrastructure, backups, monitoring, access, and recovery controls.

## Public method, private systems

This repository deliberately contains no customer source code, credentials,
database exports, production logs, or customer-specific architecture. It shows
the operating method behind a technical audit, not a substitute for access to a
real system.

For a scoped audit, recovery check, or partner-delivery case, see
[Beavers Solutions Odoo services](https://beavers.solutions/services) or
[discuss the case](https://beavers.solutions/services#contact).

## License

The templates are available under the [MIT License](LICENSE). Keep any real
client data out of public forks and examples.
