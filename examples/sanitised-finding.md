# Sanitised finding example

## F-004: Restore path is not yet evidenced end to end

**Area:** backup and recovery  
**Priority:** high  
**Confidence:** medium

### Observed

- A scheduled database backup job is reported by the system owner.
- A separate file archive is reported for Odoo filestore data.
- No dated evidence was provided showing a restore of a matched database and
  filestore into an isolated environment.

### Impact

A backup job succeeding does not demonstrate that the Odoo system can be
restored to a usable state. During an incident, recovery time and data integrity
are therefore uncertain.

### Recommended next action

Run a time-boxed restore drill into an approved isolated environment. Confirm
database-to-filestore linkage, application start-up, one critical business flow,
and the recorded recovery time. Retain the evidence and define a repeat cadence.

### Boundary

This is a synthetic example. It names no real system, customer, provider,
version, host, path, metric, or credential.
