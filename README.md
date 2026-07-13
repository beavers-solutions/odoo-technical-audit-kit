# Can you bring Odoo back when something breaks?

A backup job can be green for months and still fail when you need it. The same
is true of an upgrade plan, an old custom module, or an integration that has not
been looked at since the last contractor left.

This kit is for the point before a risky change, handover, or client commitment:
when someone needs a straight answer about what is known, what is not, and what
should happen next.

## What you should know after the review

- Whether the database and filestore can be restored together, not just backed
  up separately.
- Which business processes would be affected by an outage or a failed change.
- Where ownership, access, integrations, or custom code create real risk.
- What needs fixing now, what can wait, and what needs a separate delivery
  scope.

It is not an open-ended investigation and it is not a promise to repair every
problem found. The point is to make the next technical decision less of a bet.

## Start with the questions people usually avoid

| Question | What to capture | Why it matters |
| --- | --- | --- |
| What must keep working? | [Intake](templates/intake.md) | Recovery only matters in the context of an actual business process. |
| What can we prove? | [Evidence register](templates/evidence-register.csv) | A statement from a supplier and a verified fact are not the same thing. |
| What needs a decision? | [Finding register](templates/finding-register.csv) | A long list of observations does not help anyone prioritise. |
| What happens next? | [Technical readout](templates/technical-readout.md) | The owner needs a clear, bounded next step. |

The [engagement boundaries](docs/engagement-boundaries.md) explain how to agree
access and keep production safe while answering those questions.

## A real situation, without a real client

An owner says there is a database backup and a filestore archive. Neither has
been restored together. No one can show how long recovery takes or whether a
critical workflow works afterwards.

That is not proof that recovery will fail. It is also not proof that it will
work. The [sanitised finding](examples/sanitised-finding.md) shows how to record
the gap and turn it into a concrete restore drill.

## Where Odoo runs changes what we can check

- **Odoo Online:** the review is about configuration, data flows, owners, and
  controls available inside the platform.
- **Odoo.sh:** it can also cover custom modules, builds, staging, and the
  release path.
- **Self-managed Odoo:** database, filestore, infrastructure, backups,
  monitoring, access, and recovery can be reviewed as well.

## What is deliberately not here

There is no client code, production configuration, database export, credential,
or support log in this repository. A useful review needs real evidence from the
real system; public templates cannot replace that.

If you have a release, recovery concern, or partner-delivery case to assess,
[tell us what is happening](https://beavers.solutions/services#contact).

## License

The templates are available under the [MIT License](LICENSE). Keep client data
out of public forks and examples.
