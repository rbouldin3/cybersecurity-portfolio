# SCAP Scan and Security Documents Home Lab

I ran an automated security scan on a Windows Server 2022 domain controller, tracked all 121 open findings and wrote the security documents that go with the system. Then I tested my own work and ran a practice authorization decision. This is a personal home lab. It is not from any employer. It is not a real Authorization to Operate (ATO).

My STIG project checked 5 requirements by hand. This one ran a tool against all 277 and then asked a bigger question. Is this system safe enough to run?

## Results

### The scan

| SCAP result | Count |
|---|---|
| Passed | 110 |
| Open | 121 (8 CAT I, 106 CAT II, 7 CAT III) |
| Needs a person to check | 28 |
| Not applicable | 18 |
| **Total** | **277** |

The score was 47.62%. That is 110 passed out of the 231 the tool could grade. It agreed with all five of my checks by hand.

### The assessment

| Check | Result |
|---|---|
| Controls in my System Security Plan | 26 |
| In place | 3 |
| Partly in place | 18 |
| Not done | 2 |
| Not applicable | 2 |
| Inherited from Microsoft | 1 |
| Controls I tested | 6 |
| Passed the test | 1 |
| Practice ATO decision | Authorized with conditions until March 27, 2027 |

## Tools

DISA SCAP Compliance Checker (SCC), Windows Server 2022 STIG, NIST 800-53, NIST 800-53A, FIPS 199, PowerShell, Hyper-V, Splunk, Excel

## What I Did

1. **Scanned the server.** I got SCC from the DoD site, checked the file, moved it to the server and ran it against the STIG.
2. **Tracked every finding.** All 121 open findings trace back to a row in my POA&M.
3. **Drew the boundary.** The system is my laptop, the server, Splunk, Nessus, my backup drive and the part of Microsoft 365 that I set up. Everything else is outside.
4. **Rated the system.** I used FIPS 199 and rated it Moderate as if it ran a made-up office of 25 people. My real lab would be Low.
5. **Picked and wrote up the controls.** My System Security Plan says how I meet each one, what proves it and what's missing.
6. **Tested six of them.** I wrote the assessment plan and approved it before I tested anything. Then I wrote the report.
7. **Practiced an incident.** I worked through a made-up stolen admin account and wrote the response plan.
8. **Made a practice ATO decision.** I picked the biggest risks and set the conditions for the system to keep running.

## The File That Failed Its Check

I check every file before I install it. The hash matched, but the signature check failed.

The file was fine. My server just didn't trust DoD's root certificate because Windows doesn't come with it. So I downloaded DoD's certificates and compared the fingerprint to the one in DoD's own document. It matched. I added the certificates and ran the check again and it came back valid. Then I installed it.

I missed two things here. I didn't scan the files for malware before I moved them and I didn't take a checkpoint before the change. I scanned them the next day and nothing was found. Both misses are written down and the malware scan is now a step in my procedure.

## Tracking 121 Findings

I wanted the serious ones to stand out without losing track of the rest.

- Each of the 8 CAT I findings got its own row.
- The rest are grouped by what fixes them. One group policy can fix a lot of audit settings at once.
- A separate list matches every finding to its row.
- A group stays open until every finding in it is fixed and a new scan proves it.

That put all 121 findings into 22 rows.

## A Judgment Call

Seven of the 8 CAT I findings weren't set wrong. They were never set at all. Windows might be safe by default, so is that still a finding?

Yes. Nobody chose that setting. An update or another admin could change it and I'd have no proof it was right. Safe by luck isn't the same as set on purpose.

## The Gap the Scans Didn't Find

While I was listing what's in the system I found out Splunk had been off for about 31 hours. Nothing warned me.

I turned it back on and compared both sides. Splunk and the server both showed 5,706 events so nothing was lost. Then I went back through the hours I missed and looked for failed logons. None were recorded. It went on my POA&M because it could happen again, and two days later it did.

## What the Assessment Showed

One control passed and five didn't. That one was system monitoring. I failed six logons on purpose and Splunk caught all six and raised the alert.

My security plan had already marked the other five as only partly in place, so the plan was honest. The assessment also found two gaps I didn't know about:

- The main Microsoft 365 sharing setting let anyone with a link open a file.
- The server has only one admin account. If it gets locked out there's no backup.

## The Practice ATO

I approved the system with conditions. The risk is low enough for it to run because the server has no internet, the data is test data and every open gap has an owner and a due date.

Two of the risks I put at the top:

- The server's admin account only needs a password and it never locks.
- The server backup has never been tested.

On the job I wouldn't make that decision. I'd put the package together and a senior official would decide.

## What I'd Fix Next

The emergency admin account comes first. Then I can turn on account lockout without worrying about locking myself out. After that it's the 8 CAT I settings, a new scan and a test restore of the backup.

## What I Learned

The scan took about 10 minutes. Most of the work came after that. I had to sort what it found, track it and be honest about what isn't fixed yet. I also learned that a control can pass its test and still not be fully in place.

## Limits

- I built the system, assessed it and made the decision. On the job those are different people.
- The 121 findings are tracked but not fixed yet. The first fixes are due in January.
- The server is not STIG compliant. The 28 checks the tool couldn't grade still need to be done by hand.
- I covered 26 of the 287 controls in the Moderate baseline.
- My POA&M has 42 entries. Three are closed and 39 are open.
