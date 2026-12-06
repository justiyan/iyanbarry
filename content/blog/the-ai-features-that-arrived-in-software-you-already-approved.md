---
title: "The AI features that arrived in software you already approved"
date: "2026-12-07"
summary: "Vendors keep adding AI features and changing data settings in products you approved years ago. Examples from Microsoft and Atlassian show why those settings deserve a regular look and what a short quarterly review should cover."
tags: ["AI", "Governance", "Data"]
published: true
---

Most AI governance is written for the tools an organisation chooses to adopt. There's usually a policy and an approval step before anything is switched on.

A lot of AI now arrives another way. It turns up in software you approved years ago, back when the product had no AI in it at all. The vendor adds a feature, a new model provider or a new use for your content and the vendor picks the default. Nobody in your business made a decision, so nothing triggered your process.

## Two changes worth a look

The first is in Microsoft's Copilot products. Microsoft's documentation says Claude models from Anthropic are on by default for most customers in its commercial cloud, excluding the EU, EFTA and the UK. For those models Anthropic operates as a Microsoft subprocessor. Microsoft says its Product Terms and Data Protection Addendum apply unless a model is labelled "Anthropic models with Data Retention". Those models come under Anthropic's own terms, are off by default and need a separate opt-in from a tenant administrator. The same page says Claude models in Copilot and related products are currently excluded from the EU Data Boundary and, when applicable, in-country processing commitments. An administrator can disable Anthropic as a subprocessor in the Microsoft 365 admin centre.

I'm not suggesting that default is wrong. Microsoft says its own terms cover the models that are on by default and plenty of organisations will be happy with that. My point is narrower. If you've told a board or a customer anything about where your AI processing happens, this is the kind of change that should send someone back to check the wording.

The second is Atlassian. On 17 August 2026 it changed how it uses customer data. Atlassian says it previously used metadata and in-app data to improve your own organisation's experience only and now also uses it to improve its apps and experiences for all customers. In-app data includes the titles and content of Confluence pages and the titles, descriptions and comments of Jira work items. For now the settings cover Jira, Confluence, Jira Service Management and Atlassian's platform apps such as Rovo. Atlassian says it won't use data from apps that have no data contribution setting.

The defaults follow the highest active plan in your Atlassian organisation, including trials. In-app data contribution is on by default for Free and Standard plans and off for Premium and Enterprise. An organisation admin can change the in-app setting. Metadata is different. If your highest active plan is Free, Standard or Premium, Atlassian says metadata contribution is always on and you can't opt out. Atlassian also says all contributed data is de-identified and aggregated before it's used that way.

Again, that may be perfectly acceptable to you. It's still a decision about your content and somebody in your business should be the one making it.

## Australian guidance points the same way

The National AI Centre's guidance says an AI register should capture all AI systems, including AI features embedded in common software packages. So the register isn't only for the chatbot you bought on purpose.

The OAIC's guidance on commercially available AI products applies where personal information is involved. It says due diligence for AI products should not amount to a "set and forget" approach and it calls for regular reviews and monitoring for as long as the product is in use. In its advice on choosing a product it tells organisations to carefully review the terms and settings that apply to their use. It notes that some commercial AI products include terms or settings that allow the product owner to collect customer input for further training and development. One of its due diligence questions is whether the developer or other third parties will have access to your data and whether you can turn those features off or take other steps to meet your privacy obligations.

Both documents are guidance. What they mean for your organisation is a question for your privacy adviser.

## Why the usual process misses it

Procurement review happens when you buy and sometimes when you renew. These changes land in between. The notice often goes to whoever is listed as the billing contact or the administrator. That person reads it as a product update, because that's how it's written.

Nobody is being careless. The administrator isn't the person who knows what your privacy policy says or what you promised in a customer security questionnaire. The person who does know never sees the notice. I've written before about [managing a vendor change that arrives halfway through delivery](/blog/managing-a-vendor-change-that-arrives-halfway-through-delivery). This is the same problem without a project team around to notice it.

## How it plays out

Picture a hypothetical 300-person services firm that has used the same ticketing and wiki product for six years. HR runs a queue in it. So does the team that handles customer complaints. The vendor announces that content will help improve its AI features for all customers unless an administrator opts out. The email goes to the address of an administrator who left last year.

Nothing dramatic happens. The business has simply changed how staff and customer information is used without anyone deciding to. It finds out when a customer asks a direct question in a tender.

## A quarterly defaults review

I wouldn't try to watch every product. I'd pick the ten or so platforms that hold the most sensitive information and do the following.

1. **Fix where notices go.** Vendor admin and legal notices should reach a shared mailbox that more than one person reads. Check who the listed contacts are today.
2. **Open the settings once a quarter.** For each platform, look at the AI and data settings and write down which AI features are on and which model providers or subprocessors handle your content. Note whether your content is used to improve the product for other customers and what you're able to turn off on your current plan. In Microsoft 365 the setting is in the admin centre under Copilot settings and is called AI providers operating as Microsoft subprocessors. In Atlassian Administration it's under Security then Data contribution.
3. **Put it in the register.** One row per product with embedded AI is enough. It can sit beside the rows for the tools you chose and for [the connectors staff add to AI assistants](/blog/before-staff-connect-an-ai-assistant-to-your-business-systems).
4. **Make it someone's decision.** Leaving a default on is a legitimate choice. Record who made it and why.
5. **Check what you've said in public.** Compare the settings with your privacy policy, your customer questionnaire answers and anything you've told the board. Fix whichever one is wrong.
6. **Ask at renewal.** Add two questions to [the security questions you ask a SaaS vendor before signing](/blog/the-security-questions-to-ask-a-saas-vendor-before-signing). How much notice will we get before an AI or data use default changes? Which of those controls are only available on a higher plan?

The first pass takes the longest. After that it's mostly checking whether anything moved.

## What switching it off costs

Switching everything off is the tidy answer and it has a cost. Microsoft notes that some features are only available when Claude models are enabled. Staff who've been told to get value from AI will notice when a feature disappears and some will go and find it somewhere you can't see.

Control can also be a commercial question. Atlassian's FAQ offers a metadata opt-out only to organisations with an active Enterprise plan. Whether that's worth paying for depends on what's in your instance. That's a conversation for the executive team.

You won't catch every change in every product. I'd settle for knowing the current settings in the systems that hold the information you'd least like to explain.
