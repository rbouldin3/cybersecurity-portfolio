# Splunk Monitoring Home Lab

I wanted to see if I could catch someone guessing passwords. I set up Splunk to watch a Windows Server 2022 domain controller, played the attacker, found the attack in the logs and built an alert that caught it the next time. This is a personal home lab. It is not from any employer. I ran the attack myself against my own test account.

## Results

| Check | Result |
|---|---|
| Failed logons across two tests | 12 |
| Failed logons found in Splunk | 12 |
| Successful logons by the test account | 0 |
| Alert fired on the second test | Yes, about 5 minutes later |

![Splunk Triggered Alerts page showing the Repeated Failed Logons alert marked High](images/splunk_alert.png)

## Tools

Splunk Enterprise (trial), Splunk Universal Forwarder, Docker, Windows Server 2022, Active Directory, PowerShell

## What I Did

1. **Updated the scope first.** I wrote down what I was adding and what it would connect to before I installed anything.
2. **Installed Splunk.** I ran it in Docker and set it up so only my laptop could open the web page.
3. **Connected the server.** I checked the forwarder's signature and file hash before I installed it. The forwarder is the small program that sends the logs to Splunk. It only sends the security log.
4. **Played the attacker.** I made a regular test account with no admin rights and ran a script that tried six wrong passwords.
5. **Investigated.** I searched Splunk for failed logons and found all six.
6. **Built an alert.** It goes off when one account has 5 or more failed logons from the same place in 10 minutes. It checks every 5 minutes.
7. **Tested the alert.** I ran the script again and the alert went off.
8. **Cleaned up.** I disabled the test account when I was done.

## The Investigation

| Question | What the logs showed |
|---|---|
| Who was targeted? | One regular user account |
| How many times? | Six failed logons in less than a minute |
| Where did it come from? | One computer, over the network |
| Did it look like a person? | No. The last five tries were about two seconds apart, which looked like a script |
| Did any of them work? | No |

The last question matters most. A successful logon after all those failures would mean someone may have gotten in. I checked both tests and there were none.

I rated it Medium because the tries looked automated but none of them worked. The alert says High because that's the label I gave it when I built it. My rating came after I looked into what happened.

## Why I Made These Choices

**5 failed logons instead of 1.** Anyone can type a password wrong. If I got an alert every time I'd get alert fatigue and might skip the real one. The downside is that a slow attacker could stay under 5, so the logs still need to be reviewed.

**A limited account for the forwarder.** It only needs to read the logs and send them, so that's all I gave it. This is a domain controller and it controls everyone's accounts. If someone got into the forwarder I don't want them to have the whole server.

## The Problem I Worked Through

My first search showed no events. I checked one piece at a time.

The forwarder was reaching Splunk, so the connection was fine. Then I searched all time instead of the last 24 hours and the logs were there. The count kept going up. Splunk was still loading the old logs and hadn't gotten to the new ones yet.

I waited and checked again. The newest event was only a few seconds old.

## What I'd Fix Next

The server never locks an account, no matter how many wrong passwords someone tries. I'd set it to lock after 3 tries, which is what the Windows Server 2022 STIG calls for. Then I'd test my alert again to make sure it still works with lockout on.

## What I Learned

Patching fixes the weak spots but it doesn't tell me what's happening on the server. The alert tells me something happened. I still have to look at who, when, how many, from where and if it worked.

## Limits

The alert only warns me. It doesn't block anything. This was one server, one type of log and an attack I ran myself. A real attacker could be slower or spread the tries across many accounts, and this alert could miss that.
