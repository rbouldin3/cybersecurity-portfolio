# Identity and Access Management Home Lab

I set up access for a made-up city office in Microsoft Entra ID. It had 25 test users in Finance and HR with access problems built in. I found the problems, fixed them and ran eight tests to prove it worked. This is a personal home lab. It is not from any employer and there are no real users.

## Results

| What I checked | Before | After |
|---|---|---|
| People who left but could still sign in | 3 | 0 |
| People with access that didn't match their job | 6 | 0 |
| Permanent User Administrators | 4 | 0 |
| Accounts covered by my MFA policy | 0 | 26 of 26 |

The first three problems were planted on purpose so I'd have a real before and after. The 26 accounts are the 25 users and one admin test account.

## Tools

Microsoft Entra ID, Entra ID Governance, Conditional Access, Lifecycle Workflows, Privileged Identity Management (PIM), access reviews, SharePoint, PowerShell, Microsoft Graph

## What I Did

1. **Decided who should have what.** I started with an access matrix for six jobs. It says what each job can open, what it can't and who reviews it.
2. **Gave access to groups instead of people.** Each job has one group. If someone changes jobs they change groups.
3. **Checked the starting point.** I pulled a report on every account and compared it to the matrix.
4. **Required MFA.** I made an emergency account first. Then I tested the policy in report-only before I turned it on.
5. **Set up joiner, mover and leaver workflows.** They handle new hires, job changes and people who leave.
6. **Took away permanent admin access.** An admin now asks for the role, uses MFA, gives a reason and gets it for one hour.
7. **Ran an access review.** Managers decided who keeps access and the system removed the rest.
8. **Ran the report again** and compared it to the first one.

## The Eight Tests

| Test | Result |
|---|---|
| A Finance clerk can open Finance but not HR | Passed |
| An HR specialist can open HR but not Finance | Passed |
| Someone moves from Finance to HR | Passed. Old access was gone and new access worked about 4 minutes later |
| Someone leaves | Passed. Locked out in about 1 minute |
| MFA is required for everyone | Passed. 26 of 26 in a simulation, plus 3 real sign-ins |
| Admin access only lasts an hour | Passed. It shut off by itself |
| A denied person really loses access | Passed. All six were removed within about 3 minutes |
| Every test has evidence | Passed after I fixed the file names |

My target for the job change, the leaver and the access review was 15 minutes.

## The Access Problem That Worried Me Most

A payroll clerk was also in the director group. She could run payroll and approve it. She could pay a fake employee and sign off on it herself and nobody would catch it.

That's why separation of duties matters. The person who runs it shouldn't be the one who approves it. The access review took her out of the director group.

## Proving Someone Is Really Locked Out

Turning off an account isn't enough if the person is already signed in.

So I tested it that way. I signed in as someone who had left the company but still had access. Then I ran the leaver workflow and refreshed her page. She was locked out in about a minute.

The workflow turns off the account, removes the groups and ends any open sign-ins. The account isn't deleted, so the records are still there.

## Turning On MFA Without Locking Myself Out

- I made an emergency account and left it out of the policy on purpose.
- I checked every account with Microsoft's What If tool before anything was turned on.
- I did real sign-ins after and tested the emergency account again.
- I also practiced turning off one policy and putting it back. MFA stayed on the whole time.

Required and set up are two different things. The policy covers everyone, but only one of the city users has registered a phone so far. The others would have to do it before they could get in.

## What Didn't Go Right

**One denial had no reason.** I set the access review to require a reason for every decision. One denial still went through blank. I don't know why it was accepted. I wrote it down as a gap and I didn't change the results.

**My evidence had the wrong names.** The MFA test passed but none of the files had the test ID in the name. I made copies with the right names and kept the originals. Now I check the name when I save the file.

## What's Still Open

- The Finance and HR sites block outside sharing, but the main Microsoft 365 setting still allowed links that anyone could open. I found that later in my own assessment and put it on my POA&M.
- My main admin account is always a Global Administrator. Making it temporary needs a paid license I'm not keeping after the trial. I accepted that risk and wrote it down with a date to look at it again.

## What I Learned

Access has to come off as carefully as it goes on. People change jobs and leave, and the old access stays unless something removes it. I also learned to test both sides. I have to show what someone can open and what they can't.

## Limits

- This was a small test setup with made-up people. I played the managers, HR and the admin.
- The MFA number comes from a simulation. I did real sign-ins on three accounts.
- I tested one job change, one new hire and one admin request. The timing could be different with more people.
- It is cloud only. It isn't connected to my domain controller yet.
