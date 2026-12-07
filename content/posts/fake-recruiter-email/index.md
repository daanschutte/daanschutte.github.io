---
date: '2026-12-07T10:46:00+01:00'
draft: false
title: 'Anatomy of a Fake Recruiter Email'
description: "Why passing SPF and DKIM isn't conclusive"
categories: ["Phishing"]
---

![Title card reading "Anatomy of a Fake Recruiter Email", next to an envelope caught on a fishing hook](cover.png)

Lately I've been quite intrigued by phishing campaigns and how they are put together. Since I believe there is no better way to learn than to get your hands dirty I thought I'd investigate my spam folder and see if I can find any live phishing emails. Unfortunately we live in a world where I didn't have to look very far and there were numerous to choose from. 

{{< callout type=note >}} 
"CodeAgent" and its domains are pseudonyms. Names and domains in this post have been changed, because I can't be sure whether the company involved is behind the email or is being impersonated.
{{< /callout >}}

## Summary

On 13 November 2026 I received an email that matches the pattern of fake recruiters. I have high confidence that it is a phishing lure and not a genuine recruiter: the domain used to send the email was registered only 5 days before I received it, the email was sent via automation despite claiming personal interest in my profiles and neither the sender nor the company has a credible footprint. I could not determine whether this is impersonation or a front company.

## The email

```
Hi Daan Schutte,

I was browsing GitHub and LinkedIn recently and came across your profile.
Your projects and technical interests made me curious to learn more about
your work.

I'm [Name] from CodeAgent. We're building our technical team and always
interested in meeting developers with different backgrounds and
perspectives.

I'm not sure whether you're considering a new opportunity at the moment,
but I thought it would be worthwhile to introduce myself.

Would you be open to staying in touch?

Best,
[Name]

Linkedin: hxxps://www[.]linkedin[.]com/in/[username]
Website: hxxps://www[.]code-agent[.]example
Telegram: hxxps://t[.]me/[username]
```

The content of the email itself is already suspicious. For a start, the fact that the opening uses both first and last names is a bit unnatural; usually just the first name is used. The opening paragraph talks in generic, vague terms, "Your projects and technical interests made me curious to learn more about your work" without mentioning specific projects. The rest of the body introduces the sender and asks to get in touch for possible employment opportunities. Promising reward is a foundational phishing tactic to entice a response from the receiver.

The email is signed with a LinkedIn profile, company website and Telegram handle. An immediate red flag is the Telegram handle which is by no means a professional handle. Think along the lines of `happyboy123` or `absolutwinner321`. The LinkedIn profile and website both appear valid at face value. 

## The domain

Looking up the domain on [urlscan.io](https://urlscan.io) reveals that the web address in the signature (`code-agent[.]example`) redirects to `codeagent[.]example`. On one scan the redirect chain was `code-agent` -> `codeagent` -> `code-agent` -> `codeagent` but I could not reproduce this on subsequent scans. This may have been an anomaly on `urlscan.io` or had some other routing logic. If I could confirm this it would suggest that the same person controls both domains and so this is not a case of impersonation but rather a front company. Since subsequent scans were in one direction only `code-agent` -> `codeagent` I have low confidence in this finding.

Another red flag is that `codeagent[.]example` was registered in 2023, but `code-agent[.]example` was registered only 5 days before the email landed in my inbox. Both are behind Cloudflare, but their respective contact details differ significantly.  

```text
❯ rdap codeagent[.]example
Domain:
  Domain Name: CODEAGENT[.]EXAMPLE
  ...
  Event:
    Action: registration
    Date: 2023-09-07T[...]
  Event:
    Action: expiration
    Date: 2027-09-07T[...]
  Event:
    Action: last changed
    Date: 2026-08-19T[...]
  ...
  Entity:
    ...
    Link: http://www.cloudflare.com
    Role: registrar
    ...
  Nameserver:
    Nameserver: [...].CLOUDFLARE.COM
  Nameserver:
    Nameserver: [...].CLOUDFLARE.COM
```

```text
❯ rdap code-agent[.]example
Domain:
  Domain Name: CODE-AGENT[.]EXAMPLE
  ...
  Event:
    Action: registration
    Date: 2026-11-08T[...]
  Event:
    Action: expiration
    Date: 2027-11-08T[...]
  Event:
    Action: last changed
    Date: 2026-11-09T[...]
  ...
  Entity:
    ...
    Link: [German registrar]
    Role: registrar
    ...
  Nameserver:
    Nameserver: [...].CLOUDFLARE.COM
  Nameserver:
    Nameserver: [...].CLOUDFLARE.COM
```

## Email headers

Investigating the email headers reveals some more interesting details:

### Spam flags

```
X-Spam-Flag: yes
X-Suspected-Spam: true
```

The immediate red flag in the headers is that Apple has already flagged this email as spam. Although not conclusive, it is an indicator that should raise our suspicions.

### SPF

```
Received-SPF: pass (spf.icloud.com: domain of user@code-agent[.]example designates 209.85.210.42 as permitted sender) receiver=spf.icloud.com; client-ip=209.85.210.42; helo=mail-ot1-f42.google.com; envelope-from=user@code-agent[.]example
```

SPF is a list of servers that a domain owner has authorised to send mail for their domain, and lives in DNS records. All that this shows us in this case is that `code-agent[.]example` authorised Google to send email, so the SPF passes.

### DMARC

```
Authentication-Results: dmarc.icloud.com; dmarc=none header.from=code-agent[.]example
X-DMARC-Policy: none
X-DMARC-Info: pass=none; dmarc-policy=(nopolicy); s=u0; d=u0; pdomain=code-agent[.]example
```

A domain owner can create a DMARC rule to help protect their domain from domain name spoofing. In this case we can see that no policy has been set up by the owner of `code-agent[.]example` so DMARC doesn't help us here. However, since the email is from `code-agent[.]example` and not `codeagent[.]example` this wouldn't help us determine the legitimacy of the sender in any case: this email is legitimately from `code-agent[.]example`.

### DKIM

```
Authentication-Results: dkim-verifier.icloud.com; dkim=pass header.d=code-agent[.]example header.i=@code-agent[.]example header.b=[...]

...

DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/relaxed;
	 d=code-agent[.]example; s=google; t=[...]; x=[...]; darn=icloud.com;
     h=content-type:to:subject:message-id:date:from:mime-version:from:to
     :cc:subject:date:message-id:reply-to:content-type;
     bh=[...];
     [...]
X-Google-DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/relaxed;
     d=1e100.net; s=20260707; t=[...]; x=[...];
     h=content-type:to:subject:message-id:date:from:mime-version:x-gm-gg
     :x-gm-message-state:from:to:cc:subject:date:message-id:reply-to
     :content-type;
     bh=[...];
     [...]
```

DKIM is a way to verify the origin and content of the email using public/private key cryptography. A domain owner creates a key pair and uploads the public key to DNS. The sending server hashes selected headers and the body and signs it with the private key. The receiving server uses the public key from DNS to verify that signature. This indicates that the server that sent the email (in this case Google) was authorised to do so for that domain (`code-agent[.]example`). However, similar to DMARC, in this case DKIM does not provide any clues since the email was actually sent from `code-agent[.]example`. 

### Likely automation

```
Received: from [number] named unknown by gmailapi.google.com with
 HTTPREST; Fri, 13 Nov 2026 10:26:44 -0500
```

A more interesting record is the `Received` header. We see that the Gmail API was used to send the email, which fits the bill for an automated message and not someone logged into an email client. Although the possibility does exist where a recruiter may send automated emails in bulk this does not fit the narrative of browsing my GitHub / LinkedIn profiles and wanting to reach out based on the interesting projects on them.

## LinkedIn

Viewing the linked LinkedIn profile (with the relevant privacy settings enabled) revealed a marketing executive with a very limited profile (a single post). The individual is listed as the VP Marketing for CodeAgent. They are also listed as the director for a marketing company in yet another country. That company's website is a sparse single page, generic, marketing webpage.

The LinkedIn page for CodeAgent itself is minimal with 2-5 employees. Its location is stated as in the United States. A company with the same name exists in another city in the US with overlapping employees, but slightly different information. Important to note is that CodeAgent has a near-identical logo to another company AgentCode (not the real name) which appears to be a legitimate software company with more than 25 000 followers.

## The website

The CodeAgent website is a generic AI and blockchain consultancy with limited information and links to social media. None of the social media has any significant activity, mostly limited to one or two posts. The linked GitHub profile reveals 4 public repositories, all with just a handful of commits by a single developer, last made 2 years ago. The repositories are almost empty and it looks like everything was AI generated. The same developer has various social media profiles but none indicate significant activity.

## Findings

I have high confidence that this is indeed a phishing campaign and not a legitimate recruiter. Although there is no single fact to confirm this, when we consider the evidence it becomes clearer. To weigh the evidence I used Analysis of Competing Hypotheses (ACH): each piece of evidence is rated against each hypothesis, and the hypothesis with the fewest inconsistencies is the most likely:

| Evidence                                                                                 | H1: Real recruiter | H2: Impersonation | H3: Front company | Source             |
| ---------------------------------------------------------------------------------------- | :----------------: | :---------------: | :---------------: | ------------------ |
| `code-agent[.]example` registered 5 days before the email                                |         II         |        CC         |         C         | WHOIS              |
| `code-agent[.]example` redirects to the older `codeagent[.]example`                      |        N/A         |        CC         |         C         | urlscan            |
| `code-agent[.]example` uses a German registrar with a privacy contact in the Netherlands |         C          |        N/A        |        N/A        | WHOIS              |
| `codeagent[.]example` uses a different registrar, with its registrant in another country |         I          |         C         |         I         | WHOIS              |
| Both domains are behind Cloudflare                                                       |        N/A         |        N/A        |        N/A        | DNS                |
| Website describes an AI/blockchain business in vague terms                               |         I          |         C         |         C         | Website            |
| Logo is near-identical to that of AgentCode, an established company                      |         I          |        CC         |         C         | Website            |
| Two CodeAgent LinkedIn company pages in different US cities                              |         I          |         C         |         C         | LinkedIn           |
| CodeAgent's LinkedIn page has very little information                                    |         I          |         C         |        CC         | LinkedIn           |
| Sender's profile is sparse for a marketing professional                                  |         I          |         C         |         C         | LinkedIn           |
| Sender is located in the US but runs an agency in another country                        |         I          |         C         |         C         | LinkedIn / website |
| CodeAgent is located in a third country                                                  |         I          |         C         |         I         | LinkedIn           |
| Sender listed as VP Marketing at a very small company                                    |         C          |         C         |         C         | LinkedIn           |
| Contact offered via an unprofessional Telegram handle                                    |         I          |         C         |         C         | Email body         |
| `codeagent[.]example` never mentions the sender or uses `code-agent` addresses           |         I          |         C         |        N/A        | Website            |
| SPF passes                                                                               |         C          |        N/A        |        N/A        | Email headers      |
| DKIM passes                                                                              |         C          |        N/A        |        N/A        | Email headers      |
| No DMARC policy                                                                          |         I          |         C         |         C         | Email headers      |
| Website links to social media profiles with little activity                              |         I          |         C         |         C         | Website            |
| GitHub: 4 repositories with AI-generated READMEs, a single PDF and encrypted files       |         II         |         C         |         C         | GitHub             |
| Developer has a real profile, but the repositories have been inactive for 2 years        |         I          |        CC         |        CC         | GitHub             |
| Sent through the Gmail API (automation)                                                  |        N/A         |         C         |         C         | Email headers      |
| **Inconsistency score**                                                                  |       **17**       |       **0**       |       **2**       |                    |

**CC** strongly consistent · **C** consistent · **N/A** not applicable · **I** inconsistent (1 point) · **II** strongly inconsistent (2 points)

## Conclusion

I have high confidence that this is not from a real recruiter, since the sending domain was registered just 5 days prior to sending, it was sent via automation which contradicts the email narrative about personal interest in my profile and there is no credible footprint for any party involved in the company. Although CodeAgent does not appear to be a credible company by itself, I have low confidence about whether the email sender controls the older `codeagent[.]example` domain or is opportunistically impersonating it. The ACH table narrowly favours impersonation but a deeper investigation would be required to increase the confidence in either hypothesis. 

## Further actions

Working through this process made me wonder where my email address was exposed, and I did some further investigation. It turns out that my email privacy feature on GitHub was not on, so my email address was exposed there. I suspect that one of the public repositories that I had committed to in the past was scraped for email addresses which would also include my full name in the commit. To prevent further phishing emails from this vector I enabled the GitHub privacy feature which obfuscates my real email address and enabled the setting to block pushes that expose my real email address. Finally, I configured my local git instance to use the obfuscated email address in commits. 

![GitHub email settings with "Keep my email addresses private" and "Block command line pushes that expose my email" both switched on](github-email-privacy.png)

Unfortunately this will only prevent future commits from leaking my email address but we are moving in the right direction. 

Even those of us who are security conscious have to re-evaluate our own OPSEC from time to time. As attacks change, old settings that we have long forgotten about can become a risk, and they deserve a regular review.
