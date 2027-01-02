# STIG Assessment Home Lab

I checked a Windows Server 2022 domain controller against five STIG requirements, fixed one, proved the fix worked and tracked what was left. This is a personal home lab. It is not from any employer.

A STIG is a security setup guide from the Defense Information Systems Agency (DISA). A vulnerability scan mostly told me what was out of date. The STIG told me what was set up wrong.

## Results

| STIG ID | Severity | Requirement | What I Found | Result |
|---|---|---|---|---|
| V-254293 | CAT I | Reversible password encryption is off | Off | Not a Finding |
| V-254313 | CAT II | Failed logons are recorded | Recorded | Not a Finding |
| V-254360 | CAT II | System log holds at least 32,768 KB | 20,480 KB | **Fixed** |
| V-254291 | CAT II | Passwords are at least 14 characters | 7 characters | Open |
| V-254409 | CAT II | Failed directory access is recorded | Only successes recorded | Open |

I used the Windows Server 2022 STIG, Version 2 Release 11.

## Tools

DISA STIG, PowerShell, auditpol, Group Policy, Active Directory, Splunk, Excel

## What I Did

1. **Read the rule.** Each STIG requirement says what to check and what counts as a finding.
2. **Checked the server.** I used PowerShell and auditpol to see the real settings and saved the output as evidence.
3. **Recorded the result.** I logged each one with its severity, what I found and the evidence file.
4. **Fixed one.** I used Group Policy to raise the system log size.
5. **Proved it.** I checked the size again after a restart before I closed it.
6. **Tracked the rest.** The two open findings are in my POA&M.

## The Fix That Didn't Work at First

The STIG wants the system log to hold at least 32,768 KB. Mine held 20,480. When a log is too small it fills up and older events can get written over.

I made a group policy to raise it. The server showed the policy was applied. But the log still said 20,480.

I restarted the server and checked again. Then it said 32,768 and I closed the finding.

This is the output from that check:

```
LogName MaxSizeKB
------- ---------
System      32768
```

That taught me not to just trust the setting. The policy said it applied but it hadn't taken effect yet. I have to check it actually worked.

## A Judgment Call

The logon rule wasn't a simple yes or no. The server was set to record failed logons. But the STIG also points to an override setting that makes sure the audit settings get used. Mine wasn't set.

So I tested it. I failed logons on purpose with a test account and found every one of them in Splunk. The server really was recording them.

The override setting has its own STIG rule, V-254449. I kept them separate. The logon rule passes and the override setting is its own finding.

## What I'd Fix Next

I'd fix the password length first. Short passwords are easier to guess and this server never locks an account after too many tries. I can already see failed logons in Splunk, but seeing them doesn't stop them.

Then I'd fix the directory access logging. You can't investigate what was never recorded.

## What's Still Open

- Password length and directory access logging are in my POA&M.
- The override setting (V-254449) and account lockout (V-254286) came up during this work. Both are in my POA&M now.

## Limits

This was a small starting set. I checked 5 of the 277 requirements in this STIG by hand on one server. It does not mean the server is STIG compliant. After this I ran an automated scan to check a lot more of them, and it agreed with all five of my results. That project is [here](SCAP_and_RMF_Case_Study.md).
