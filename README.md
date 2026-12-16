# Email Authentication Triage Lab

[Open the interactive lab](https://snigdhadeb11.github.io/email-auth-triage-lab/)

Practice reviewing email authentication evidence from a trusted gateway. Four synthetic cases cover a routine authenticated message, a DMARC failure despite SPF passing, missing evidence, and a claimed pass from an unverified source.

## Reproduce the checks

Open the live lab or open `index.html` locally. Choose each case, review the gateway evidence, and check your disposition. Run **Run checks** to verify five cases, including a temporary gateway error.

## Analyst notes

The exercise consumes precomputed verdicts. It does not parse real mail, inspect attachments, or perform DNS lookups. A trusted DMARC pass is only an authentication result. A failure raises a question for follow-up. Missing or untrusted evidence requires verification through the receiving gateway. For a real ticket, record the gateway source, message ID, displayed From domain, verdicts, and the next investigative step.
