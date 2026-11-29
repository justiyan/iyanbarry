---
title: "What your Christmas change freeze should still let through"
date: "2026-11-30"
summary: "A change freeze protects the business while half the team is on leave, but attackers don't take the same break. ASD's patching guidance says vulnerabilities still need to be addressed during a freeze. Settle the exception rule, the approver and the January catch-up before people go on leave."
tags: ["Cybersecurity", "Governance", "Delivery"]
published: true
---

Plenty of IT teams will call a change freeze some time in the next few weeks. Half the team is about to go on leave, the people in the business who would notice a problem are away too and nobody wants to be rolling back a release on Christmas Eve.

The catch is that a freeze is a rule you set for yourself. The Australian Signals Directorate's patching guidance puts it plainly when it says malicious actors continue to operate irrespective of an organisation's self-imposed change freeze period. So a freeze notice needs to list what stops and also what still goes through and who can say yes.

## The freeze is longer than the window

ASD's latest Annual Cyber Threat Report repeats its earlier observation that most vulnerability exploitation occurs within two weeks and that some vulnerabilities have been exploited within 48 hours of a patch or mitigation advice being released. Its own summary is blunt: "In the past, defenders had months to patch, now they have days, sometimes only hours."

Now put a hypothetical freeze next to that. Say it runs from Friday 18 December to Monday 18 January. That's more than four weeks. If a serious flaw in your firewall or remote access gateway is announced in the first week and the freeze holds, the fix waits about twice as long as the period in which ASD says most exploitation happens.

In 2021 the FBI and CISA put out a joint advisory saying they had observed an increase in highly impactful ransomware attacks occurring on holidays and weekends, when offices are normally closed. The reason they gave was that network defenders and IT support are at limited capacity for an extended time. It's an American advisory from 2021 but the logic fits an Australian summer shutdown, which runs a lot longer than a long weekend.

## What ASD says about freezes

The guidance has a short section on patching during change freeze periods and it's worth reading before you write your notice. It says most organisations still allow emergency changes and patching during a freeze through exemption processes. It then says organisations should ensure vulnerabilities are still being addressed during change freeze periods, especially within 48 hours for internet-facing infrastructure. Critical vulnerabilities, or vulnerabilities that affect critical applications or operating systems, should also be addressed during a freeze with patches or with other mitigations the vendor recommends.

The normal timeframes sit behind that. For online services and for the operating systems of internet-facing servers and network devices, the recommendation is to patch within two weeks, or within 48 hours if the vendor identifies the vulnerability as critical or a working exploit exists. A freeze doesn't pause those clocks.

The guidance is also direct about the usual objection that a patch might break something. Its view is that the protection from patching a vulnerability that is currently being exploited far outweighs the impact of the unlikely occurrence of having to roll back a patch.

## Write the exception before anyone goes on leave

The exception path needs to exist on paper before the first person leaves, because the worst time to invent an approval process is 9 pm on 27 December. I'd settle four things.

- **What qualifies.** A vulnerability the vendor rates critical or one with a working exploit, on anything that faces the internet or on a system the business can't run without. For most organisations the internet-facing list is firewalls, VPN and remote access gateways, mail and public web applications. Routine patches on those systems still fall due within ASD's two weeks, so I'd schedule one planned patch window in the middle of the freeze. The rest waits for January.
- **Who approves.** A named person and a deputy who aren't on leave in the same week. Both need to be reachable without relying on work email. I covered that problem in [preparing for a cyber incident before anyone is on call](/blog/preparing-for-a-cyber-incident-before-anyone-is-on-call).
- **How you get back.** A configuration backup or snapshot taken before the change and a simple check afterwards that the service works. ASD accepts that smaller organisations might choose to forgo testing and implement a rollback mechanism instead.
- **What happens if you can't patch.** ASD describes temporary workarounds for when no patch exists yet, such as disabling the vulnerable functionality or restricting access to the vulnerable service using firewalls or other controls. In my view the same moves work as a stopgap when the right person is away or the patch needs an outage you can't take. Where a vendor mitigation goes in first, the patch should follow. Record it the way you would any other [security exception with an expiry date](/blog/handling-security-exceptions-with-an-expiry-date).

## What keeps moving while you're frozen

Your freeze doesn't bind your vendors. Microsoft releases its monthly security updates on the second Tuesday of each month. This December that's the 8th in the United States, so Wednesday the 9th here. Microsoft has also said there will be no December non-security preview update this year because of minimal operations over the holidays, with normal servicing resuming in January. Out-of-band updates can still arrive for an immediate, high-risk security concern.

That makes the December update a decision. Either it goes out before the freeze starts or workstations stay on November's patches until late January. That's past the one month ASD recommends for workstation operating systems. If you choose the second option, record it as an accepted risk with a catch-up date. Don't let it happen because nobody decided.

ASD's guidance also reminds organisations that they are still responsible for patching their own applications and operating systems on infrastructure-as-a-service. Some vendors don't separate security fixes from feature changes, so it warns you may need to be ready to accept feature changes at short notice if a vulnerability is being exploited.

If a managed service provider does your patching, ask what their own freeze dates are and who answers the phone between Christmas and New Year.

## Plan the thaw

The risk shows up in January. Four weeks of deferred updates land at once, on top of laptops that have been in a drawer since mid December.

Put a catch-up date in the freeze notice itself. ASD's order of priority when resources are tight is internet-facing infrastructure first, then important network devices, servers and the workstations of high-risk users, then everything else. Check that updates took. The guidance warns that organisations can believe patches were applied when they failed or were still waiting on a reboot. It's related to the reporting gap I wrote about in [why patch compliance can hide the systems that matter](/blog/why-patch-compliance-can-hide-the-systems-that-matter).

If you run Windows Server 2016, add one more date. Microsoft says the January 2027 security update will be the last one for Windows Server 2016 and that after it monthly security updates continue only for servers enrolled in Extended Security Updates. That update is due on the second Tuesday of January, which could easily fall inside a freeze like the hypothetical one above. Decide now whether those servers get the January update followed by a replacement plan or an ESU purchase.

## The one-page version

For the executive team a single page will do. It has the freeze dates, what's exempt, who can approve an exception, who is on call each week, what the service provider is covering and the date the January catch-up finishes.

If that page is hard to write, the freeze isn't ready yet. This week is the time to find out.
