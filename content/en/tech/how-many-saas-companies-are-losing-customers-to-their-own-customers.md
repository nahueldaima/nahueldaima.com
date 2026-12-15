---
title: 'How many SaaS companies are losing customers to their customers’ own engineering teams?'
date: '2026-12-15'
description: AI tools let companies rebuild parts of the software they pay for in a weekend. What would your customers still be willing to pay you for?
tags: ['ai', 'saas', 'software-engineering']
published: true
---

In his [analysis of SaaS growth in 2026](https://mackgrenfell.com/writing/saas-growth-2026), Mack Grenfell highlights a striking shift in Stripe’s subscription data. In September, **42 out of 48** groups of subscription businesses were growing. By mid-December, **39 were shrinking**.

Much of that decline appears to come from existing customers spending less or cancelling their subscriptions. One of the hypotheses Mack explores is that companies are making room in their budgets for AI tools.

However, I wonder if there is another dynamic at play here. What happens when those same AI tools allow companies to **replace some of the software they are paying for**?

This quarter, we’re reviewing some of the SaaS tools our team pays for. As each subscription comes up for renewal, we’re asking ourselves a question that a year ago we probably wouldn’t have bothered asking.

> Does the value we get justify another year’s subscription if our own engineers could build the parts we use in one productive weekend?

Postman is one example. We were paying for an annual subscription for a team of ten, mainly to share a library of API requests and host our API documentation.

Postman has a considerable amount of functionality that would probably take us a long time to reproduce. But how much of that functionality do we actually use?

In our case, a small internal application for sharing requests and a static website for our API documentation would do the trick.

A year ago, I would have had a hard time justifying allocating engineering resources to building either of those tools. Today, with a well-written specification and an AI agent, I would have a hard time justifying why we haven’t at least explored the possibility.

What I find interesting is how quickly the economics of this decision are changing. The cost of renewing a subscription is relatively predictable, while the initial cost of building an alternative keeps falling.

For some applications, **those two curves may have already crossed**.

And when what we can build changes that much in a year, why would we commit to paying today’s per-seat price for the next three?

I think 2027 will be the last year many companies take per-seat pricing and multiyear SaaS contracts for granted.

Of course, there is a catch.

If we replace 30 SaaS subscriptions with 30 internally developed applications, congratulations, we now have **30 additional applications** to maintain, secure, deploy and support for the foreseeable future.

There is also a considerable difference between replacing an accessory tool and replacing software deeply embedded in our operations. The cost of migrating data, retraining the whole team, rebuilding integrations and changing established workflows can easily outweigh years of subscription fees.

But increasingly, when evaluating whether to build something ourselves, I find that one of the most expensive resources we need is the time and focus of someone who deeply understands the process and can describe exactly what the tool needs to do.

Someone who can translate that knowledge into a spec or a plan that an AI can implement.

From there on, things are becoming surprisingly easy.

Now, we sell SaaS too. And I would be quite naive to think that our customers aren't having the exact same conversation about us.

If understanding the workflow is the hardest part when we build for ourselves, it may also be the **most valuable thing we do for our customers**.

As SaaS companies, we spend years accumulating knowledge about an industry, its processes, its exceptions and its recurring problems. Every implementation exposes us to different ways of solving similar problems, different operational constraints and, occasionally, some very creative ways of breaking our software.

I think we tend to underestimate how valuable that accumulated knowledge is.

For example, if a customer asks us for a dashboard to track late deliveries, we could probably build one relatively quickly. So could they.

But what would the dispatcher actually do with that information?

By the time a delivery shows up as late, it might already be too late to intervene. Maybe what the dispatcher needs is an earlier signal that a route is falling behind.

How early? At what point does a delay become irreversible? Is there another driver nearby with enough capacity to take over the delivery? Would reassigning it compromise three other deliveries? How many false positives can we afford before the dispatcher starts ignoring our alerts altogether?

These are the kinds of questions that years of working with dozens of customers facing similar operational problems teach you to ask.

And this is why I think we need to lean much more into the **service side of SaaS**, especially the consultative work of understanding our customers’ businesses and helping them make better operational decisions.

The engineering effort behind a feature that took us six months to build three years ago might be reproducible today in a matter of days.

The accumulated knowledge that led us to build that particular feature in that particular way is considerably harder to reproduce over a productive weekend.

> If your customers had access to the same AI tools as your engineering team, what would they still be willing to pay you for?
