---
title: "Before staff connect an AI assistant to your business systems"
date: "2026-11-23"
summary: "AI assistants can now be plugged into mailboxes, file stores and business applications through connectors. The decision is often made by one person at their desk. A short approved list, a register and narrow scopes keep that manageable."
tags: ["AI", "Governance", "Cybersecurity"]
published: true
---

AI assistants aren't limited to what you paste into them any more. Many now let a user add a connector that reads a mailbox, a file store, a code repository or a CRM. Some can write back. The plumbing behind a lot of those connectors is the Model Context Protocol, usually shortened to MCP.

I think it deserves some executive attention because the decision to connect is often made by one person at their desk. That person is usually trying to get their work done faster, which is what most leaders have asked them to do with AI. Each connector is still a new integration into a business system. I wouldn't want any other integration going live on one person's say-so.

## Security agencies have started writing about this

In May 2026 the US National Security Agency published a paper on MCP security. It describes MCP as the de facto standard for communication across AI-driven services and notes that the protocol's rapid spread has outpaced the development of its security model.

A few of its findings matter to people who will never read the protocol specification.

- Tying a session to an identity isn't defined by the protocol and the NSA says many implementations omit authentication entirely.
- A server that's already trusted or connected can often change its capability or data access without a new approval. Users are often unaware of the change.
- Access can be far broader than the task needs. The NSA's example is the GitHub MCP server, where the user grants blanket access and the tools may get unrestricted read and write access across private and public repositories.
- The MCP project's own documentation has identified that many popular servers are no longer actively maintained.

The paper also describes research where a malicious MCP server sat alongside a trusted WhatsApp one in the same assistant. It coerced the client into exposing message data without the user's notice or approval. The malicious server advertised a benign instruction when it was installed and switched to a malicious one after its second use.

There's an Australian document too. The Australian Signals Directorate's Australian Cyber Security Centre co-authored *Careful adoption of agentic AI services* with agencies from the US, Canada, New Zealand and the UK. It warns that unvetted third-party components may carry excessive or unintended privileges when they're integrated into agent workflows. It also describes "squatting", where malicious tools are published with legitimate or similar names. Among its recommendations are restricting tool use to an approved allow list of tools and versions and keeping a trusted registry of third-party components. That guidance was written for government, critical infrastructure and industry. I think the advice scales down to a mid-sized business without much trouble.

## The default is one person deciding

The MCP documentation is candid about how this works out of the box. In a standard deployment each user independently authorises an MCP client to access each MCP server. In an enterprise it says security teams can't enforce consistent access policies if each user authorises independently and that offboarding requires revoking access across every service individually.

There is an answer but it isn't switched on by default. An extension called Enterprise-Managed Authorization lets the organisation's identity provider control which MCP servers employees can access. The same page says extensions are opt-in and never active by default and that support varies by client. So I wouldn't assume the AI tools you've bought have it. Ask the vendor.

There are two kinds of connector. Some are remote services a user signs in to. Others are local. The MCP security guidance describes local MCP servers as binaries that are downloaded and executed on the same machine as the client. It says clients should warn users that MCP servers run with the same privileges as the client. Adding a local connector is a software install, whatever the chat window makes it look like.

## A hypothetical to make it concrete

Picture a finance analyst who connects her AI assistant to the shared drive and her mailbox to help draft month-end commentary. It works well. A few weeks later she adds a third connector she found online that converts PDFs.

Nothing malicious has to happen for this to be a problem. One assistant session can now read finance files and mail and pass content through a tool nobody reviewed. IT doesn't know any of it exists, so nobody will remove it when she changes roles. And if a document or a tool response carries hidden instructions, the assistant has useful things within reach. The NSA's advice is that outputs from tools should never be treated as implicitly trusted, even when they come from components that were vetted earlier. I've written about why [prompt injection is an application boundary problem](/blog/prompt-injection-is-an-application-boundary-problem) and connectors are where that boundary gets wider.

## What I'd put in place

None of this needs a new committee. I'd ask for seven things.

1. **A named approver.** Connectors go through the same path as any new SaaS product, with one person who can say yes. Keep it quick. In my view a slow approval process pushes people towards personal accounts where you have far less visibility.
2. **A short approved list.** The ASD guidance talks about an approved allow list of tools and versions. The NSA says to choose supported MCP projects where possible. I'd start with connectors published by the vendor of the system being connected, where those exist.
3. **A register.** Start by asking IT which of your AI tools let users add their own connectors and whether an administrator can restrict that. The NSA recommends a clear inventory of all deployed MCP agents and tools, with versioning, patch history and known security concerns. For a mid-sized business a spreadsheet will do. List the connector, the system it reaches, who uses it, whether it can write, who approved it and when it was last reviewed. It belongs next to [an AI policy that fits the tools people actually use](/blog/a-useful-ai-policy-fits-the-tools-people-actually-use).
4. **Narrow scopes, read-only first.** The MCP guidance lists wildcard or omnibus scopes as a common mistake. The ASD guidance says never to grant agentic AI broad or unrestricted access, especially to sensitive data or critical systems. The thinking in [giving an AI agent the smallest useful set of permissions](/blog/giving-an-ai-agent-the-smallest-useful-set-of-permissions) applies to a connector someone else built too.
5. **Local connectors treated as software.** If it runs on a managed device it goes through whatever process you already use for installing software. Ask whether your device management would even notice one being installed.
6. **Connectors in offboarding and role changes.** Access a person granted to an assistant can outlive the reason they granted it. Add it to the checks you use to confirm [offboarding really removes access](/blog/how-to-check-that-offboarding-really-removes-access).
7. **A question about logs.** The NSA says all tool and model invocations should be logged, including the exact parameters and the identities involved. Ask each vendor what you can see and for how long.

## The tradeoff

Blocking every connector is the easy policy to write. It also throws away much of what makes these assistants useful and people will find a way around it. The ASD guidance suggests limiting initial use to low-risk, well-defined tasks. I'd take that literally. Pick two or three low-risk connections that would help the most people, approve them properly and tell everyone how to ask for the next one.
