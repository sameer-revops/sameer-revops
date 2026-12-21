# MD Sofi Sameer

**Revenue Operations · Sales Operations · GTM Automation**

I build workflows that help sales teams decide which accounts to research, why a company might need a service, and what a rep should do next. My background in B2B SaaS sales shapes how I design those handoffs.

## [Signal Desk · Sales signal automation](https://github.com/sameer-revops/signal-desk-gtm-automation)

[![Signal Desk results from nine feeds](https://raw.githubusercontent.com/sameer-revops/signal-desk-gtm-automation/main/dashboard.png)](https://github.com/sameer-revops/signal-desk-gtm-automation)

When a supplier gets into financial trouble, which customer is actually affected? I built a workflow around that question.

- **Find evidence.** n8n collects news from RSS feeds. Gemini looks for a named buyer and a direct quote linking that buyer to the event.
- **Prepare a follow-up.** The workflow uses Clay for contact research and retrieves relevant service descriptions from Supabase. Missing evidence or service information sends the signal to manual review.
- **Hand off to sales.** A HubSpot task gives the rep the source, context and a draft to review.
- **Measure each run.** I use SQL to compare unique articles, evaluated signals, qualified buyers, validated drafts and tasks created.

## Tools I use

| Area | Tools |
| --- | --- |
| Sales research and CRM | HubSpot, Clay, Apollo, Woodpecker |
| Automation and AI | n8n, Gemini, APIs, webhooks, retrieval-augmented generation |
| Data and reporting | PostgreSQL, Supabase, Power BI, Excel, Google Sheets |

[Connect with me on LinkedIn](https://www.linkedin.com/in/mdsofisameer)
