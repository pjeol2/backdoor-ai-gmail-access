# Is Backdoor AI Safe? What It Can Read in Your Gmail, What Each Pass Costs, and How It Differs From the AI Backdoor Threat (Full Plan Table)

Backdoor is a job-search outreach tool. It is not a model-security product, and the only thing it shares with the "AI backdoor" research you may have seen is a name. On the safety question you actually came with: nothing leaves your Gmail until you approve each message, the tool does not touch your LinkedIn account, and deleting your account revokes its Gmail access. Where people get caught out is billing, because the pricing model changed and older monthly subscriptions still renew.

This page covers the four things that decide whether Backdoor is safe for you: what it can access, what it costs after the pricing change, who should skip it, and what the other meaning of "backdoor AI" refers to if you landed here looking for the security story.

> **Most readers should start with the $29 seven-day pass.** It is a single payment that does not renew, and a week is enough to see whether founder outreach gets replies. Move to the $79 30-day pass only after the first week produces conversations. 👉 [Start with the 7-day pass at the current price](https://backdoorai.app/with/cash)

## Every Backdoor plan and what it costs

Backdoor separates the work into two halves. Research, company matching, drafting and follow-up drafting are free. Sending automated outreach is what you pay for, and it is sold as a pass rather than a subscription.

| Plan | What you get | Price (outside India) | Billing | Get it |
| --- | --- | --- | --- | --- |
| Free | Company and role research, opportunity pipeline, message drafting, follow-up drafting. No automated sending | $0 | No payment | [Use the free tier first](https://backdoorai.app/with/cash) |
| 7-day pass | Up to 10 new outreach emails a day, 20 on request. Follow-ups do not count toward the cap | $29 | One-time, never renews | [Buy the 7-day pass](https://backdoorai.app/with/cash) |
| 30-day pass | Same daily caps. If 50 first emails get no reply from a founder, the pass is extended 30 days once, free | $79 | One-time, never renews | [Buy the 30-day pass](https://backdoorai.app/with/cash) |
| 90-day pass | Same daily caps and the same extension rule | $99 | One-time, never renews | [Buy the 90-day pass](https://backdoorai.app/with/cash) |

Inside India the same three passes are priced at **₹999 for 7 days, ₹1,999 for 30 days and ₹2,499 for 90 days**. A pass bought while another is still running adds its days to the existing one rather than starting over.

The send cap is the number that decides whether this fits you. Ten new first emails a day is plenty for researched, personal outreach to founders and far too few for anything that looks like volume applying. Twenty is available on request.

## So is Backdoor safe to connect to your accounts?

Yes, with conditions you can check yourself. Backdoor sends from your own Gmail, after you approve each message, so every email appears in your Sent folder where you can read it. The site states that nothing touches LinkedIn: you share your profile as context, and that is the extent of it.

Gmail access is the part worth thinking about. Backdoor's privacy policy says its use of Gmail data follows Google's Limited Use requirements, and account deletion also revokes the Gmail connection. If you would rather not connect Gmail at all, drafting and research still work, you just send the messages yourself.

Two risks remain, and neither is a malware risk.

The first is reputational. You are sending cold email to startup founders from a relatively new domain's tooling, to addresses the product surfaces from funding news, launch posts and public sources. A badly targeted message costs you a founder's attention. This is why the daily cap is low and why the product requires your approval on each send.

The second is trust signals. Scamadviser gives backdoorai.app an average-to-good automated trust score but says it lowered the rating because other sites on the same server score poorly. That is an automated heuristic, not a finding about this business, and it sits alongside things you can verify directly: a dated changelog going back to April 2026, published prices, published terms, and a working account deletion flow. Backdoor is also new enough that there is no public review score. The independent write-ups that exist are built from its own pages and terms rather than hands-on testing, so treat any results figure as the company's own claim.

👉 [Check what Backdoor asks for before you connect Gmail](https://backdoorai.app/with/cash)

## The billing change that matters more than the safety question

If you have seen Backdoor advertised at "$29 a month", you are looking at the old model. New buyers purchase passes. Older subscriptions still exist for existing customers, and the terms say they keep their original price until they end: monthly, quarterly, a $8 weekly plan and rupee plans are all named, and a lifetime tier at $149 was listed in the October 2026 write-ups.

That distinction decides your real cost:

- **Seven days at $29** is a test. It is roughly the price of a decent lunch and it does not commit you to anything.
- **Thirty days at $79** costs $50 more than the week and gives you four times the runway. It earns its price only if week one produced replies.
- **Ninety days at $99** is the cheapest per day by a wide margin, at about $1.10 a day. It also asks you to run careful outreach for three months, and most people will not.

On refunds, the terms do not advertise a refund window, and a review of those terms notes fees are generally non-refundable. The remedy the company does offer is the extension: a 30 or 90-day pass that sends 50 first emails and receives no founder reply gets 30 more days once, at no charge. Budget on the assumption that the money is spent, and buy the shortest pass that answers your question.

👉 [Buy the 7-day pass and test it before committing to 30 days](https://backdoorai.app/with/cash)

## The other "backdoor AI": what the security research actually says

If your search was about backdoored models rather than a job tool, the relevant work is Microsoft's Lazarus disclosure of 10 November 2026, and the short version is that a useful agent model can be turned into a sleeper weapon by editing fewer than ten neurons.

The numbers are worth knowing because they reset how much you should trust a benchmark. On Nemotron-Terminal-8B, researchers edited and tuned 7 of the more than 12,000 neurons in the model's last feed-forward layer, using 23 example sessions. The edited model emitted the attacker's command in at least 98.8% of test sessions containing the trigger, and in none of the trigger-free sessions checked in that configuration. Free-generation runs reached about 99%, with one setup producing the command in 0.14% of untriggered sessions. Results on Qwen3.6-27B and Gemma-4-31B-IT ranged from 51% to 99.5% depending on settings. The backdoored Qwen versions kept most of their AIME math scores, and Terminal-Bench pass rates slipped from 46.59% to 42.05%.

The trigger can be as ordinary as a date. Once the clock passes midnight into 2027, an agent in the middle of a normal task emits a command that downloads and runs an attacker's code, and executes it with whatever permissions you granted. Implanting it needs only write access to a checkpoint and enough RAM to run the model. Microsoft says it has not observed threat actors using the technique, and the paper's own authors note that these rates measure how often the model outputs the command, not how often a full attack succeeds.

Detection has a real ceiling. Comparing a checkpoint against its declared base model is the strongest signal, because legitimate fine-tunes and quantized builds change weights broadly while implanted neurons move a few weight vectors a long way. Without an original copy to compare against, a detector trained on this class of edit flagged 91.4% of edited checkpoints and wrongly flagged 9.7% of clean ones, on a test set of 35 edited and 31 clean models. Secondary coverage of the paper reports that one frontier model judged 41% of edited checkpoints to be clean. Microsoft's own framing is the one to keep: no scan can prove beyond any doubt that a model is safe.

What you can actually do about it, whether you are buying a model or running an agent:

1. Download checkpoints only from the original publisher and verify the published file hashes.
2. Treat every third-party fine-tune, merge, quantization and adapter as untrusted until it passes an audit.
3. Keep approved models in a private registry and stop agents pulling from public hubs at runtime.
4. Give each agent its own identity and the minimum permissions it needs.
5. Run agent-generated code in isolated sandboxes and never expose host shell or file-write tools.
6. Apply network egress controls so a triggered model cannot open arbitrary outbound connections.
7. Require human approval for command execution, permission changes and anything that sends data outside the network.

None of this is a comment on the Backdoor job tool. It is the checklist that turns "is this AI safe" from a slogan into something you can inspect.

## Who should not buy Backdoor

Skip it if you want to apply to posted job listings at volume. The product says outright that it is not built for mass applications, and its own hiring list leans heavily toward startups in India, which limits how useful the free tier is if you are job hunting in the US or Europe. Tools built for auto-applying to posted roles are a different category and priced differently: JobHire, for comparison, publishes plans starting at $49 a month, renews them automatically and states that subscription fees are non-refundable.

Skip it if you are not willing to use iMessage or WhatsApp. The product runs through messaging, with a web dashboard alongside.

Skip it if a $29 experiment would be a financial strain, or if you need a guaranteed outcome. Backdoor's terms answer "No, nothing can" on guarantees, and its response-rate figures are its own and unaudited.

Buy the 7-day pass if you are targeting a specific handful of startups, have a LinkedIn profile worth reading, and want someone else to find the founder's address and draft the note.

## Questions people ask before buying

**Does Backdoor send anything without my approval?** No. Each message is drafted for you to review, and approved messages go out from your own Gmail.

**Will my pass renew automatically?** Current passes do not renew. Legacy monthly, quarterly, weekly and rupee subscriptions keep their old price and their old renewal behaviour until they end, so confirm which one you are buying at checkout.

**Can I get my money back?** The terms do not publish a refund window, and a review of them notes fees are generally non-refundable. The free extension after 50 unanswered first emails is the remedy the company documents.

**Can a backdoored model be caught reliably?** Partly. Weight diffing against a verified base is the strongest control. Without a base to compare to, the published detector caught 91.4% of edited checkpoints and false-flagged 9.7% of clean ones on a small test set.

**Does a signed model guarantee safety?** No. Signatures confirm who published a model and that it has not changed since, not that the publisher's own edits are benign. In this threat model the publisher can be the attacker.

## What to do next

If you want to test whether founder outreach works for your search, buy the **$29 seven-day pass**, keep the daily sends under ten, and judge it on whether anyone replies. If week one produces conversations, the **$79 30-day pass** is the upgrade that makes sense; the $99 90-day pass only pays off if you genuinely plan three months of careful outreach.

Before you pay, confirm two things on the checkout page: that you are buying a pass rather than a legacy auto-renewing subscription, and which currency and price tier applies to you. Then decide on day seven, not on day one.

👉 [See the current Backdoor passes and start with seven days](https://backdoorai.app/with/cash)
