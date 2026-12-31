---
title: "What to do when someone pastes the wrong thing into a chatbot"
date: "2027-01-01"
summary: "Plenty of AI policies say what staff shouldn't put into a public chatbot. Not many say what happens the day someone does. A NSW agency's experience and the OAIC's breach guidance point to a short response plan worth writing before you need it."
tags: ["AI", "Governance", "Cybersecurity"]
published: true
---

Most AI policies I've read are clear about what staff shouldn't put into a public chatbot. Very few say what happens on the day somebody does it anyway.

I'd plan on it happening. Say someone under deadline pastes a customer list into a personal ChatGPT account to tidy up the formatting. They might realise an hour later. It might be months before anyone notices. What the organisation does next is often made up on the spot by whoever picks up the phone.

## A public example shows how long the clean-up can take

The best documented Australian case I know of is the NSW Reconstruction Authority. It says a former temporary staff member uploaded data containing personal information to an AI tool the agency hadn't authorised. The file was an Excel spreadsheet with 10 columns and more than 12,000 rows and the upload took place between 12 and 15 March 2025. The agency's public media release is dated 6 October 2025.

That release acknowledged it had taken time to notify people and said every row had to be reviewed. Forensic analysis later confirmed 2,031 people had some of their data uploaded to ChatGPT, including names, addresses, dates of birth and sensitive health information. In its latest update, from March 2026, the agency says there is no evidence at this stage that the data is publicly available or has been accessed by a third party.

The agency published more detail than I'd expect most organisations to share. What I take from it is the gap. The upload happened over a few days in March and the public notice came in October.

## A paste can be a data breach

The OAIC's guidance on commercially available AI products works through an example of insurance staff entering a customer's claim details into a publicly available chatbot. It says that by doing so the company is disclosing the information to the owners of the chatbot.

The Reconstruction Authority is a state agency, so the scheme in play there was the NSW Mandatory Notification of Data Breach scheme. Most private organisations look to the Commonwealth one, which is what I'll use here. It covers businesses and not-for-profits with annual turnover above $3 million and some smaller ones too.

Under the Notifiable Data Breaches scheme a breach is eligible if it is likely to result in serious harm to any of the people the information relates to. An organisation with reasonable grounds to believe it has had an eligible breach must promptly notify the people affected and the Commissioner unless an exception applies.

So a paste doesn't automatically mean a notification. If personal information was in it, I'd treat it as something to assess. Where a covered organisation has reasonable grounds to suspect an eligible breach, the OAIC says it must take all reasonable steps to finish assessing it within 30 calendar days of becoming aware. It expects them to treat that as a maximum wherever possible.

Whether a particular incident is notifiable is a question for your privacy adviser, who should also check contracts and any state or sector rules that apply. I'd make sure they hear about it on day one.

## Five things to do on the first day

The OAIC's four steps are contain, assess, notify and review. For a chatbot paste I'd start with these.

1. Find out exactly what went in. Get the original file or text, the account used and the time. Note whether it was a personal account or a company one and whether they uploaded a file or pasted text.
2. Keep a record before you delete anything. The OAIC warns against destroying evidence that helps identify the cause of a breach or the risk to the people affected. On a personal account only the staff member can do this, so sit with them and do it together. A copy of the source file and a note of the prompts is the minimum. Keep whatever you collect small and restricted. It doesn't belong in the help desk queue.
3. Then delete the same day and know what deleting does. OpenAI says deleting a chat removes the whole conversation and that its support team can't delete individual prompts. A deleted chat disappears from the account straight away and is scheduled for permanent deletion from OpenAI's systems within 30 days, unless it was already de-identified and disassociated from the account or OpenAI has to keep it longer for security or legal reasons. Uploaded files can be saved separately from the conversation, so check the account's file library as well. On a company workspace ask the administrator, because OpenAI says authorised compliance tools may still be able to reach workspace data under the organisation's retention policy.
4. Record the training setting as it was at the time. On personal Free, Plus and Pro accounts OpenAI says data sharing for model improvement is on by default. Business and Enterprise workspaces are not used for training by default. None of this tells you whether the content was used before the chat was deleted, so I wouldn't promise anyone that it wasn't.
5. Start the assessment. Work out whose information it was, how sensitive it is and how many people are involved. The OAIC lists those among the factors for judging serious harm.

That is what OpenAI's help pages say as I write this in January 2027. Those pages change often and other tools have their own rules. Someone needs to read the vendor's current documentation on the day.

## Remedial action helps but it has limits

If remedial action means the breach is no longer likely to result in serious harm, it isn't an eligible data breach. One of the OAIC's worked examples is an email sent to the wrong client. The recipient confirms in writing that every copy has been deleted and the sender also relies on its contract with that client.

A chatbot paste is harder to close off that neatly. You're unlikely to get a personal written assurance from an AI vendor about one consumer account. So I'd document what was deleted and when, what the vendor's published retention terms say and what you still don't know. Whether that is enough to rule out serious harm is a judgement for your privacy adviser.

## Make reporting it the easy option

In my view the longer the gap between the paste and someone telling you, the harder it gets to establish what happened. People forget what they pasted and which account they used.

Picture a hypothetical accounts officer who pastes forty customer records into a personal chatbot account on a Friday afternoon. If she believes she'll be disciplined, she closes the tab and hopes. If she knows there's a number to call and the first question will be "what was in it?", you find out within the hour and the chat is recorded and deleted from her account by Monday. I've argued before that [a useful AI policy](/blog/a-useful-ai-policy-fits-the-tools-people-actually-use) needs a reporting route people will use.

The response plan can be half a page. It should name who takes the call and who decides whether it goes to the privacy adviser. It should also say what gets recorded. It belongs with the rest of your [incident preparation](/blog/preparing-for-a-cyber-incident-before-anyone-is-on-call).

## The review should look at what people can export and upload

The agency says an independent review of its breach found a need for "stronger action-oriented policies, clearer decision-making structures and more regular reviews of data security controls". Two of its responses are worth copying. It limited manual data downloads from core systems and it put controls in place to block uploads of personal information into AI tools.

A bulk file can only be uploaded if someone was able to produce it first. Blocking uploads is the kind of control I covered in [data loss prevention needs a workflow](/blog/data-loss-prevention-needs-a-workflow-not-just-a-policy). It works much better when staff have an approved AI tool that's good enough to use.

The NSW Privacy Commissioner said after the breach that this kind of information must never be entered into public platforms. I agree with her. I'd also write the half page, because a rule won't tell anyone what to do once it has been broken.
