# Class 10 Reflection

**Name:** Kiran J Kokkad  
**Registration No:** 2025MB26203  
**Course:** Management of AI Products (MBA ZG583)  
**Class:** 10  
**Date:** 17 October 2026  
**Topic:** Scaling AI products and keeping the promise

## What we covered

This class was about what changes when an AI product grows. Scaling is not just more servers. It is about keeping the promise made to the customer as more people depend on it. Quality, speed and cost pull against each other, and someone has to choose the balance.

People often prefer a steady, predictable wait over a result that is sometimes instant and sometimes slow. We talked about token costs, sending simple tasks to cheaper models, caching, limits on traffic, version control for models, and planning a reduced mode for when things break. The team should watch whether the customer promise is kept, not only whether the machines are up.

## Key ideas

- A product is a promise of predictable value.
- Quality, speed and cost must be balanced on purpose.
- Use smaller, cheaper models for simple jobs.
- Once people rely on a feature, they expect it to always work.

## What stood out to me

The idea of watching the promise, not just the servers, was new to me. Everything can look fine on a dashboard while the customer is still let down.

The point that people's expectations grow faster than systems was also striking. Once a feature becomes part of someone's daily work, they treat it as essential, even if it was launched as an extra. Small print saying it may not always work will not help when it fails at a key moment. That means reliability needs planning before a feature becomes popular.

## How I can use this at work

Our booking work runs across several regions, including Ireland, Northern Ireland, the UK and Australia. As more regions use the same automations, I need to think about cost per task and which steps really need a large model. I also want a simple fallback, so that if an agent is down, bookings still reach a person quickly.

Version control for models and prompts also matters at scale. If an agent starts behaving differently after an update, I need to know what changed and be able to go back quickly. I want a simple record of which version of each agent is live in each region, so problems can be traced and fixed without confusion.

## One open question

How do you set a fair speed target when customers say they want "instant" but really need "reliable"?

---

*AI use: drafted with AI help, then reviewed and edited by me, Kiran J Kokkad.*
