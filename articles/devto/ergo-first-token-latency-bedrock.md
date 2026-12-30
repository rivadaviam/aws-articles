---
title: "How Long Does Amazon Ergo Think Before It Shows You Anything?"
published: false
description: "On my 12 expert prompts, Ergo reasoned a median 1,681 tokens before any text appeared. The p95 wait for the first visible word was 27.1 seconds."
tags: aws, amazonbedrock, generativeai, learninpublic
cover_image: "https://raw.githubusercontent.com/rivadaviam/aws-articles/main/articles/assets/ergo-first-token-latency-bedrock/cover.png"
canonical_url: ""
---

1,681 tokens. That is the median amount of reasoning Amazon Ergo-1.0 did on my expert prompts before it wrote a single word I could see.

On those 12 prompts, run three times each, Ergo's first visible text showed up at 4.80 seconds at the median and 27.1 seconds at p95. GPT-6.2 Astra, with the same prompts, the same region and the same `low` label, showed its first text at 1.37 seconds (p50) and 3.5 seconds (p95).

The detail that sent me back to the raw logs was smaller. Ergo's first stream event arrived at 4.78 seconds and its first text chunk at 4.80. The stream was open, and empty, for the whole time the model was thinking.

The Ergo model card on Bedrock says the model delivers "over 400 output tokens per second". Nothing in my data contradicts that. But someone staring at a chat window doesn't experience tokens per second. They experience the seconds until something appears, and 400 output tokens per second is not the same as a fast answer.

That tells you where to use Ergo. On quality it kept up with models that list for several times its per-token price, and it is one of two open-weight models in this comparison (Kimi K3.1 is the other).

## The setup

This picks up where my [UAEF article](https://dev.to/rivadaviam/i-replayed-10-agentcore-sessions-through-awss-new-uaef-to-see-what-my-evaluator-missed-38j4) left off. Same evaluation framework, now pointed at a model comparison instead of my own agent.

Five models, all on Bedrock through US cross-region inference profiles, called from us-east-2 in my AWS account: Amazon Ergo-1.0, Claude Opus 5.5, GPT-6 Astra, GPT-6.2 Astra and Kimi K3.1 (the Pro Highspeed variant, `us.moonshotai.kimi-k3.1`). One request at a time, model order shuffled per case, a 2-second pause between calls, no retries. Every model got 32,768 max tokens and effort `low`. I sent no temperature and no seed, so each model ran with its default sampling.

The dataset has 70 cases, but the numbers in this article cover two tiers only: 25 hard cases and 12 expert cases, three reps each. That's 375 calls on hard and 180 on expert, with zero transport errors on either.

Quality comes from deterministic checks first (JSON validation, code run against tests). LLM judges are a secondary signal: UAEF unmodified with Opus 4.6, and Grok 4.7 through a small Converse adapter, because UAEF only accepts Claude model ids. As a control, Opus 4.6 through the adapter matched Opus 4.6 direct on 43 of 43 scores. The judges never see which model wrote an answer.

## I called it wrong twice before the real run

The first pass, on 2026-12-09, was a single rep per case. Ergo failed two cases.

The first was hnum1, a tiered storage price for 730 TB. Ergo answered 15185.92. The reference, which I recomputed by hand, is 16261.12: Ergo had put 180 TB in the top tier instead of 230. The second was xsch2, a scheduling problem with 14 jobs and 2 workers. Ergo started job M before job G, even though M depends on H, which had only just started. Its makespan came out at 35 against a reference of 34, and I confirmed the reference with an independent simulator.

So the notes said: "Ergo really got it wrong."

Then I reran those two cases, three times at `low` and three times at `medium`. hnum1 passed 3/3 at both levels. xsch2 passed 2/3 at `low` (the failing run claimed a makespan of 33) and 3/3 at `medium`. What looked like a fixed weakness was sampling noise. Those 12 retries are not in any rate in this article, because I chose those cases precisely because they had failed, and counting them would be selection bias.

The second wrong turn was about money. After the single pass, the summary said Ergo was "3-4x cheaper" than the others. After three reps it isn't even cheaper than GPT-6.2 Astra on expert prompts: $0.438 against $0.305 for the same 36 calls, at US cross-region prices as of 2026-12-22. It's also slower than both Astra models.

Both mistakes came from the same place: one sample per case, read as a verdict. So before the real run I wrote the rules down.

```markdown
## ADR: Pre-register the 3-rep run
Status: Accepted (written BEFORE the run, in PREREG-reps3.md)
Context: Two single-pass Ergo "failures" passed on retry. One rep per
  case can't tell a weakness from noise.
Decision: 3 reps per case. Report pass per attempt AND strict 3/3,
  each with a Wilson 95% interval. Two models differ only if their
  intervals do not overlap. Transport errors reported apart.
Consequence: Fewer "differences" survive. That is the point.
```

For the record, Ergo's single-pass scores were 11/12 on expert and 24/25 on hard. The 3-rep scores are 35/36 and 75/75. I don't mix the two anywhere below.

## Quality: four models I can't separate

Expert tier, 12 cases, 3 reps:

| Model | Pass per attempt (Wilson 95%) | Strict 3/3 (Wilson 95%) |
|---|---|---|
| Amazon Ergo-1.0 | 35/36 = 0.97 [0.86-1.00] | 11/12 = 0.92 [0.65-0.99] |
| Claude Opus 5.5 | 36/36 = 1.00 [0.90-1.00] | 12/12 = 1.00 [0.76-1.00] |
| GPT-6 Astra | 36/36 = 1.00 [0.90-1.00] | 12/12 = 1.00 [0.76-1.00] |
| GPT-6.2 Astra | 36/36 = 1.00 [0.90-1.00] | 12/12 = 1.00 [0.76-1.00] |
| Kimi K3.1 | 27/36 = 0.75 [0.59-0.86] | 5/12 = 0.42 [0.19-0.68] |

Ergo, Opus 5.5 and both Astras overlap on both measures, so by my own rule they tie. Ergo's one miss was a single attempt on case xque2.

Kimi K3.1 is the only model that separates from anyone. Its per-attempt interval [0.59-0.86] doesn't reach the [0.90-1.00] of Opus and the Astras, and its strict interval [0.19-0.68] doesn't reach their [0.76-1.00]. Against Ergo it's murkier: the per-attempt intervals meet at 0.86 and the strict ones overlap, so the rule says I can't call that pair. Kimi's failures were spread across seven different expert cases. The judges saw the same gap. Opus 4.6 scored Kimi at 0.80 and Grok 4.7 at 0.81, against 0.94 to 1.00 for the other four, and the two judges agreed on 172 of 174 rows at a 0.7 threshold.

The hard tier says almost nothing about ranking. Ergo, Opus 5.5 and both Astras went 75/75 (Wilson [0.95-1.00]), and Kimi went 74/75 [0.93-1.00] with 24/25 strict [0.80-0.99]. Everybody is at the ceiling, which tells me my hard cases aren't hard enough to rank these models.

If quality ties, what actually differs is latency and cost per call.

## Where the wait goes

Expert tier, latency and tokens (medians unless marked):

| Model | First text p50 / p95 (s) | Total p50 (s) | Reasoning tokens | Output tokens | tok/s |
|---|---|---|---|---|---|
| Amazon Ergo-1.0 | 4.80 / 27.1 | 4.8 | 1681 | 1714 | 347 |
| Claude Opus 5.5 | 5.23 / 11.9 | 6.5 | not reported | 450 | 89 |
| GPT-6 Astra | 2.29 / 7.0 | 2.4 | 152 | 190 | 75 |
| GPT-6.2 Astra | 1.37 / 3.5 | 1.7 | 23 | 86 | 56 |
| Kimi K3.1 | 2.41 / 6.3 | 2.4 | 400 | 438 | 191 |

Look at Ergo's row across the first two columns. Its median total time (4.8 s) matches its median time to first text. Once the first visible word lands, the rest of the answer arrives almost at once: the median gap between first text and the end of the response was 0.06 seconds, for about 39 visible tokens, which is what a fast decoder should do. The wait happens before that, while 1,681 reasoning tokens go by with nothing on screen.

To be fair to Ergo, its median first text (4.80 s) beat Opus 5.5 (5.23 s). Where it pulls away is the tail. At p95, Ergo's first word took 27.1 seconds, against 11.9 for Opus, 7.0 for GPT-6 Astra, 6.3 for Kimi and 3.5 for GPT-6.2 Astra.

On hard prompts the pattern is the same at a smaller scale. Ergo reasoned a median 386 tokens and showed first text at 2.16 s (p50) and 6.4 s (p95). GPT-6 Astra came in at 0.96 / 2.9, GPT-6.2 Astra at 1.06 / 1.8, Kimi at 1.33 / 2.1 and Opus 5.5 at 2.01 / 10.8.

A warning about the tok/s column. My number is billed output tokens (reasoning included) divided by total request time. That makes it a lower bound on decode speed, not a decode-only rate, so Ergo's 347 is not a rebuttal of "over 400". It's a different measurement.

![Horizontal bar chart of time to first visible text on the 12 expert prompts, p50 then p95 per model. Amazon Ergo-1.0 4.80 s and 27.1 s, Claude Opus 5.5 5.23 s and 11.9 s, GPT-6 Astra 2.29 s and 7.0 s, Kimi K3.1 2.41 s and 6.3 s, GPT-6.2 Astra 1.37 s and 3.5 s.](https://raw.githubusercontent.com/rivadaviam/aws-articles/main/articles/assets/ergo-first-token-latency-bedrock/01-first-visible-text-latency.png)

*Ergo's median first visible text (4.80 s) sits close to Opus 5.5's (5.23 s). Its p95 (27.1 s) is more than twice anyone else's.*

## Cost per call, not price per token

An AWS Machine Learning blog post on [cost per task](https://aws.amazon.com/blogs/machine-learning/optimizing-cost-per-task-and-proving-agent-roi-on-amazon-bedrock/) puts it plainly: "The lower-priced model might not be the cheaper one to run", because a cheaper model may "burn thousands of reasoning tokens before answering". My expert tier is a small, real instance of that sentence.

| Model | US CRIS price in / out per 1M tokens (as of 2026-12-22) | $ per call, expert | $ per call, hard |
|---|---|---|---|
| Amazon Ergo-1.0 | $1.10 / $3.30 | $0.0122 | $0.0045 |
| GPT-6 Astra | $11.00 / $55.00 | $0.0185 | $0.0185 |
| GPT-6.2 Astra | $8.80 / $44.00 | $0.0085 | $0.0132 |
| Kimi K3.1 | $4.40 / $22.00 | $0.0171 | $0.0095 |
| Claude Opus 5.5 | $4.40 / $22.00, billed in my account via AWS Marketplace (the model card gives no price) | $0.0151 | $0.0116 |

Ergo's per-token price is the lowest on the sheet. On expert prompts it still costs more per call than GPT-6.2 Astra, because its median answer bills 1,714 output tokens against Astra 6.2's 86, and reasoning tokens bill as output. On hard prompts Ergo thinks much less (386 reasoning tokens at the median) and becomes the cheapest per call in the table at $0.0045.

So the same model is the cheapest option on one tier and not on the other. The price sheet can't tell you which tier your workload looks like. Your own token counts can.

![Scatter plot of expert pass rate per attempt against dollars per call, with Wilson 95% interval bars. GPT-6.2 Astra 1.00 at $0.0085, Amazon Ergo-1.0 0.97 at $0.0122, Claude Opus 5.5 1.00 at $0.0151, GPT-6 Astra 1.00 at $0.0185, Kimi K3.1 0.75 at $0.0171.](https://raw.githubusercontent.com/rivadaviam/aws-articles/main/articles/assets/ergo-first-token-latency-bedrock/02-quality-vs-cost-per-call.png)

*Ergo and both Astras tie on pass rate while their cost per call runs from $0.0085 to $0.0185. Kimi K3.1 is the one that separates on quality. Opus 5.5 sits in the middle at $0.0151, using the rate my account was billed.*

## What the docs don't tell you about 8,192 tokens

This one came first, on 2026-12-03, in the same lab and before the comparison runs.

The Ergo model card's sample code sets `max_completion_tokens=8192   # reasoning uses part of this; keep >= 8192`. I copied that value and asked Ergo for a list of 120 tips. I got zero visible text back, through InvokeModel with and without streaming, and through Converse.

Raising the limit to 32,768 fixed it: 120/120 lines in 9 of 9 runs at `low` and 9 of 9 at `medium`. Reasoning on those runs went from 6,174 to 15,145 tokens, and first text arrived 20 to 42 seconds in. Back at 8,192, other long requests were cut short too. Eighty tips came back as 29 lines, and 120 tips without formatting as 7. Ten tips, forty tips and a 2,000-word text all completed fine.

The comment in the sample is technically right, since reasoning does use part of the budget. But "keep >= 8192" reads like a recommended setting, and for long outputs it's a floor that can leave you with nothing at all. The card lists 128K max output, so there is room to raise it.

## Measuring the first visible word yourself

All my latency numbers are client-side, measured around `invoke_model_with_response_stream` from us-east-2, so they include the network. The method boils down to three timestamps per call plus the billed tokens. This is a trimmed version of what the lab does, not the file verbatim:

```python
import json
import time

import boto3

brt = boto3.client("bedrock-runtime", region_name="us-east-2")


def timed_stream(model_id, body, extract_text):
    """Client-side timing around one streaming call.

    extract_text(chunk) returns the visible text in a chunk, or "".
    Each model family has its own chunk shape, so that part is per model.
    """
    t0 = time.perf_counter()
    first_event = first_text = None
    usage = None

    resp = brt.invoke_model_with_response_stream(
        modelId=model_id, body=json.dumps(body)
    )
    for event in resp["body"]:
        now = time.perf_counter() - t0
        if first_event is None:
            first_event = now  # stream is open, may carry no text yet
        chunk = json.loads(event["chunk"]["bytes"])
        if first_text is None and extract_text(chunk):
            first_text = now  # what the user actually sees
        usage = chunk.get("usage") or usage  # billed tokens, reasoning included

    return {
        "first_event_s": first_event,
        "first_text_s": first_text,
        "total_s": time.perf_counter() - t0,
        "usage": usage,
    }


# Ergo's chat-completions chunk: text lives in choices[].delta.content
def ergo_text(chunk):
    return "".join(
        (c.get("delta") or {}).get("content") or "" for c in chunk.get("choices") or []
    )


# Ergo request body as the lab ran it
ergo_body = {
    "messages": [{"role": "user", "content": "..."}],
    "max_completion_tokens": 32768,  # 8,192 starved long answers (see above)
    "reasoning_effort": "low",       # a shared label, not a shared effort level
    "stream": True,
    "stream_options": {"include_usage": True},  # without this, no billed-token count
}

result = timed_stream("us.amazon.ergo-1.0", ergo_body, ergo_text)
```

Why track first event and first text separately? Because for Ergo they coincide (4.78 s vs 4.80 s on expert). If your UI shows a typing indicator on the first event, it buys you nothing here. The stream stays silent until the reasoning ends.

You don't have to trust my client-side numbers. Since March 2026, Bedrock publishes a `TimeToFirstToken` metric in CloudWatch for the streaming APIs, so you can pull a server-side view for your own traffic. One thing I don't know yet is whether that metric counts a hidden reasoning token as the "first token". If it does, it will look much better than what your users see, so compare it against a client-side first-text timestamp before you trust it for a reasoning model.

The Ergo card also lists "Summarized reasoning" as a supported feature. I did not enable it in this lab, so I can't tell you whether it would put something on screen sooner.

## The limits, stated plainly

This is a small experiment. Expert has 12 cases and hard has 25, and hard is at the ceiling for every model. The easy tier was only piloted on four models and isn't in these numbers.

Effort `low` is a shared label, not a comparable effort level. Ergo, both Astras and Kimi received `reasoning_effort`, while Opus 5.5 got adaptive thinking with `output_config.effort`. Each model ran with default sampling. Latency is client-side from one region, and tok/s is a lower bound. Prices are US cross-region prices as of 2026-12-22, except Opus 5.5, which is the rate my account was billed through AWS Marketplace. Bedrock prices move, so check them on the day you read this. The cost per call is billed tokens times price with no cache discounts. On the 2026-12-10 bill, the models with implicit caching (both Astras and Kimi) came in 17% to 31% below that computation, while Opus 5.5 and Ergo landed within about 3%. The cost rankings hold and the gaps get smaller.

## What the data says

| Situation | What the numbers show |
|---|---|
| Someone is watching the screen, expert-style prompts | GPT-6.2 Astra tied on quality, had the lowest first-text p50 and p95 (1.37 / 3.5 s) and the lowest cost per call on expert of the five models ($0.0085) |
| Background job, hard-style prompts, nobody waiting | Ergo tied on quality and had the lowest cost per call on hard of the five models ($0.0045), and the wait for the first word matters less here. This is where its price per token pays off |
| You want weights you can download, host or tune | Ergo's model card says the weights are open, with 1.1 trillion total parameters and 55 billion active per token, and Kimi K3.1 is open-weight too. I ran both only through Bedrock, so I have no numbers on self-hosting speed or cost |
| Any long output from Ergo | A 32,768 token budget completed 120/120 lines in 9 of 9 runs at `low` and 9 of 9 at `medium`, where 8,192 returned zero visible text on a 120-tip request |

Evaluating a model is not trivial, and neither is choosing the best one for a task. What a model does depends on the effort label, the token budget, the region, the sampling defaults, the difficulty of the prompts, whether the cache hits, and more. The token budget, the prompt tier and the cache each changed a result in this article, and I never varied the rest (one region, default sampling), so they are open questions. A result only means something against a baseline you fixed before you looked.

Mine had three parts. I wrote down in advance when two models count as different (Wilson 95% intervals that don't overlap). Every model got the same cases and three reps each. And I measured time to first visible text, because tokens per second says little when a person is waiting. Without that baseline I would have kept two conclusions that were noise: that Ergo fails on `hnum1` and `xsch2`, and that it is "3-4x cheaper".

None of this makes Ergo a weak model. On expert prompts it tied on quality with models that list for several times its per-token price, and on hard prompts it was the cheapest of the five. Its wait for the first word is the price of thinking before it speaks, and that price only shows when a person is watching the screen. Open weights are a growing share of real usage. OpenRouter's [State of AI 2026](https://openrouter.ai/state-of-ai/2026) report has open-weight models at 78% of the tokens on its platform in the week of November 23, up from 31% in the week of December 1, 2025. That is paid usage on one platform, and the report itself says "OpenRouter isn't the whole market". It adds that "while tokens shifted decisively to open-weight, spend stubbornly refused to follow": closed-weight models still take nearly three-quarters of the dollars there. Two of the five models in my test ship open weights. Open weights add options a hosted-only model doesn't give you, like running the model on your own hardware or tuning it on your own data, and I didn't test any of that. Each model in this comparison has a task where it is the right pick, and the work is matching the task to the model.

So before you trust a ranking, mine included, ask what it was measured against. Then rerun it on your prompts, your region and your latency budget. Read the table above as a hypothesis to test on your own workload.

That's the Build-to-Learn loop for me: I build the lab, write down the wrong turns, and the write-up is what tells me which conclusions survive.

If you run a reasoning model behind a chat UI, tell me in the comments what your p95 to first visible text looks like. If you have a few minutes, pull `TimeToFirstToken` from CloudWatch for one of your Bedrock models and compare it with a client-side timestamp. I'd love to know whether the two agree. And if you want the harness itself, say so. The lab code isn't public yet, and I'm deciding whether to clean it up into a repo you can run.

Build. Document. Share. Repeat.
