# Cybersecurity Portfolio

I built this lab to get familiar with the work done in security roles like ISSO, GRC and IAM. I ran vulnerability and STIG scans, set up log monitoring in Splunk, built access controls in Entra ID and wrote the security documents behind all of it.

## Finished Projects

| Project | What happened |
|---|---|
| [Vulnerability Management](Vulnerability_Management_Case_Study.md) | Patched a domain controller and took it from 95 findings to 38. The rest are tracked in a POA&M |
| [STIG Assessment](STIG_Case_Study.md) | Checked 5 requirements by hand, fixed one and found out the fix hadn't taken effect the first time |
| [Splunk Monitoring](Splunk_Case_Study.md) | Played the attacker, found it in the logs and built an alert that caught the next try |
| [SCAP Scan and Security Documents](SCAP_and_RMF_Case_Study.md) | Tracked all 121 open findings, tested six controls and made a practice authorization decision |
| [Identity and Access Management](Entra_ID_Case_Study.md) | Found who had the wrong access in a made-up city office, fixed it and proved it with eight tests |

## What I'm Working On Next

- Fixing the open findings and scanning again to prove it
- Testing a restore of the server backup
- Connecting the domain controller to Microsoft Entra ID

## The Lab

One Windows Server 2022 domain controller on an isolated network with no internet. Nessus and Splunk run in Docker on my laptop. The identity work is in a separate Microsoft 365 test setup with made-up users.
