# AI Tokens, Explained

A plain-English guide to understanding what you're actually paying for when you use AI — what tokens are, how they become dollars, and how to never get a surprise bill.

Written for non-developers. No jargon. Concrete numbers throughout.

> **Status:** Living document. Last updated 2026-05-14. PRs and issues welcome — see [Contributing](#contributing).

## Who this is for

- Anyone who's ever seen "$3 per million tokens" and thought *"okay but what does that mean to me in actual dollars?"*
- Anyone curious about AI tools but afraid of getting an unexpected bill.
- Anyone setting up their first API account and unsure what to do.

## The 60-second version

- A **token** is a chunk of text — about 4 characters, or roughly 3/4 of a word. AI providers charge you per token.
- **Output tokens cost about 5x more than input tokens.** Most beginners don't know this.
- **Set a hard monthly spend cap before you create your first API key.** $25/month is a fine starting point. Without it, a runaway loop can rack up hundreds of dollars in hours.
- **If you're just chatting,** use a flat-rate plan ($20/mo Claude Pro, $20/mo ChatGPT Plus, etc.) — it's cheaper than the per-token API.
- **If you're building agents,** use the API but with strict limits and the cheapest model that does the job.

That's the whole post in five bullets. The rest of this doc is the *why* and the *how* behind each one.

## Table of contents

- [Part 1 — What is a token?](#part-1--what-is-a-token)
- [Part 2 — How tokens become dollars](#part-2--how-tokens-become-dollars)
- [Part 3 — Setting spend limits (do this FIRST)](#part-3--setting-spend-limits-do-this-first)
- [Part 4 — Provider comparison](#part-4--provider-comparison)
- [Part 5 — Beginner cost-saving rules of thumb](#part-5--beginner-cost-saving-rules-of-thumb)
- [Where to verify pricing](#where-to-verify-pricing)
- [Companion guides](#companion-guides)
- [Contributing](#contributing)
- [License](#license)

---

## Part 1 — What is a token?

A **token** is a chunk of text that an AI model treats as a single unit. It's not a word, and it's not a letter — it's somewhere in between.

**Rough rule of thumb in English:**

| 1 token | ≈ 4 characters | ≈ 3/4 of a word |
| --- | --- | --- |
| 100 tokens | ≈ 400 characters | ≈ 75 words |
| 1,000 tokens | ≈ 4,000 characters | ≈ 750 words (about 1.5 single-spaced pages) |
| 1,000,000 tokens | ≈ 4M characters | ≈ 750,000 words (about 1,500 book pages) |

**Why does this matter?** Because **AI providers charge you per token**, not per message. The pricing pages show numbers like "$3 per million tokens" — that's $3 for about 750,000 words of text moving through the model.

### Input tokens vs. output tokens

Every AI conversation has two sides:

- **Input tokens** = what you send the model. Your message, plus the *entire conversation history so far*, plus any files you've attached.
- **Output tokens** = what the model sends back to you.

**The crucial fact most beginners miss: output tokens cost about 5x more than input tokens.** This is universally true across providers. If a provider charges $3 per million input tokens, they probably charge $15 per million output tokens.

That's because generating output is the computationally expensive part — the model has to actually "think" to produce each token. Reading your message is cheap; writing a thoughtful reply is not.

### A concrete example

Say you ask Claude:

> "Summarize the plot of Dune in three bullets."

That's about 11 tokens going in. Claude replies with a 100-word summary — about 130 tokens going out.

At Claude Sonnet pricing (~$3/M input, ~$15/M output), that one exchange costs you:
- Input: 11 tokens × $3 / 1,000,000 = **$0.000033**
- Output: 130 tokens × $15 / 1,000,000 = **$0.00195**
- **Total: about 1/5 of one cent**

So why do bills get scary? Because two things compound:

1. **Conversation history is sent every time.** When you send your 50th message in a chat, the model receives all 49 previous messages plus the new one as input. After a long conversation, *every reply* is paying for the whole transcript.
2. **Agents loop.** A misconfigured agent can send thousands of requests in an hour. At a few cents per request, "a few cents" turns into hundreds of dollars by morning.

Both problems have simple fixes (covered in Parts 3 and 5).

---

## Part 2 — How tokens become dollars

Let's translate "$3 per million tokens" into real-life money for typical users.

### Casual chat user

You use Claude or ChatGPT through the website or app, ~30 messages per day, average 200 tokens each way. That's:

- 30 messages × 200 input tokens × 30 days = **180,000 input tokens/month**
- 30 messages × 200 output tokens × 30 days = **180,000 output tokens/month**

At Claude Sonnet API pricing: ~$0.54 input + ~$2.70 output = **~$3.25/month**

But you wouldn't pay that on the API for chatting — you'd pay $20/month for Claude Pro or ChatGPT Plus and get effectively unlimited chat. **For chatting, the flat-rate subscription is almost always cheaper than the API.**

### Light agent user

You use an AI agent (like Claude through OpenClaw, or a similar tool) a few hours per week. The agent reads files, runs tasks, holds longer conversations. Realistic monthly usage: **5–15 million tokens total**.

- At Sonnet pricing: **~$15–$60/month**
- At Haiku pricing: **~$5–$25/month**

This is real money — but predictable. Set a $50/month cap and you'll never be surprised.

### Heavy agent user / runaway scenario

You leave an agent running overnight to process documents, but it gets stuck in a loop and re-reads the same 10,000-token file 5,000 times before you wake up.

- 50,000,000 input tokens × $3/M = **$150**
- Plus the agent's outputs: easily another **$200**
- **Total: ~$350 in 8 hours, while you slept.**

This is the horror story. It happens. **The only protection is a hard spend limit set in advance.**

---

## Part 3 — Setting spend limits (do this FIRST)

This is the single most important section of the document. Read it before you create your first API key.

The pattern is the same for every provider:

1. Log into the provider's console.
2. Find the billing or limits section.
3. Set a **hard monthly cap** (when you hit it, the API stops working).
4. Set an **email alert** at 50% so you get a heads-up before you hit the cap.

### Anthropic (Claude)

1. Go to **https://console.anthropic.com**
2. Click **Settings** → **Limits**
3. Set **Monthly spend limit** → start with **$25/month**
4. Set **Email alert threshold** → **50% of limit**
5. Save

Now create your API key (Settings → API Keys → Create Key) — *after* the limit is set, not before.

### OpenAI (ChatGPT, GPT-4)

1. Go to **https://platform.openai.com**
2. Click **Settings** (gear icon) → **Limits**
3. Under **Usage limits**, set:
   - **Hard limit** (the cap): **$25**
   - **Soft limit** (the email alert): **$12**
4. Save

### Google (Gemini)

Google's setup is more complex because Gemini billing runs through **Google Cloud**, not a simple console.

1. Go to **https://console.cloud.google.com**
2. Click **Billing** → **Budgets & alerts**
3. Click **Create budget**
4. Scope it to your AI Platform project, set the amount, add email recipients.

If this feels heavy, that's because it is. **For beginners, Anthropic and OpenAI are easier to set up safely than Google.**

---

## Part 4 — Provider comparison

Pricing as of early 2026. **These change often. Always verify on the provider's pricing page before relying on these numbers** — see [Where to verify pricing](#where-to-verify-pricing).

| Provider | Model | Input ($/M tokens) | Output ($/M tokens) | When to use |
| --- | --- | --- | --- | --- |
| **Anthropic** | Claude Haiku | ~$1 | ~$5 | High-volume cheap tasks (summarization, formatting) |
| **Anthropic** | Claude Sonnet | ~$3 | ~$15 | The default sweet spot — most agent work |
| **Anthropic** | Claude Opus | ~$15 | ~$75 | Genuinely hard reasoning. Don't use casually. |
| **OpenAI** | GPT-4o-mini | ~$0.15 | ~$0.60 | Cheapest mainstream option. Good for simple tasks. |
| **OpenAI** | GPT-4o | ~$2.50 | ~$10 | OpenAI's daily-driver model |
| **OpenAI** | o3 (reasoning) | ~$15+ | ~$60+ | Complex reasoning. Expensive. |
| **Google** | Gemini Flash | ~$0.10 | ~$0.40 | Cheapest of the major three for simple tasks |
| **Google** | Gemini Pro | ~$1.25 | ~$5 | Google's balanced tier |

**A few honest observations:**

- **Google's Flash tier is the cheapest** if pure cost-per-token is all that matters.
- **Anthropic's Sonnet is widely considered the best balance** of quality and cost for agentic work — which is why most AI agent tools (Claude Desktop, OpenClaw, Cursor, etc.) default to it.
- **OpenAI's pricing changes the most often.** Don't rely on this table — verify before you commit.
- **All providers offer flat-rate consumer subscriptions** (Claude Pro $20/mo, ChatGPT Plus $20/mo, Gemini Advanced $20/mo) that bypass per-token billing for chat use. **If you're not building, use one of these.**

### Flat-rate vs. API: when to use which

| If you're... | Use this | Why |
| --- | --- | --- |
| Just chatting | Flat-rate subscription ($20/mo) | Cheaper than the API for most chat use |
| Building an agent | API with hard spend cap | Per-token billing required for programmatic access |
| Building something users will pay for | API with usage tracking | You need per-customer cost attribution |
| Just exploring / curious | Free tier | $0/mo to try, limited messages per day |

---

## Part 5 — Beginner cost-saving rules of thumb

Once your spend limit is set, these are the habits that keep your bill where you want it.

### 1. Use the cheapest model that does the job

Don't use Opus to summarize an email. Don't use o3 to translate a paragraph. **Sonnet, GPT-4o, or Gemini Pro are the right defaults for most work.** Drop to Haiku / GPT-4o-mini / Gemini Flash for high-volume simple tasks. Reserve the expensive reasoning models for genuinely hard problems.

### 2. Start fresh sessions when topics change

Every message in a conversation re-sends the entire history. After 50 messages, every new reply is paying for 50 messages of context. **When you switch topics, start a new chat.**

### 3. Watch the meter

Most agent tools display a token counter. Check it. If a single task is burning 500K+ tokens, something is wrong — the agent might be in a loop, or you fed it a huge file.

### 4. Disable expensive features you're not using

Some agent tools have plugins for web search, image generation, audio, etc. Each one makes additional API calls. **Disable plugins you're not actively using.**

### 5. Don't paste large files into chat unless you need to

A 50-page PDF is ~50,000 tokens. If you paste it into every conversation "just in case the AI needs it," you're paying for those 50,000 tokens every single message. Only attach what's relevant to the immediate question.

### 6. Use prompt caching when available

Anthropic and some other providers offer **prompt caching** — if you reuse the same long context across many requests, the cached portion costs ~10% of the normal input price. This is a developer-level feature, but worth knowing it exists if you ask your AI to help you set it up.

### 7. Check your usage weekly for the first month

Log into the console and look at your daily usage chart. After a few weeks you'll have a sense of what "normal" looks like for you — and any spike will jump out immediately.

---

## Where to verify pricing

Pricing changes constantly. **Don't trust this document for actual financial decisions — go to the source:**

| Provider | Pricing page |
| --- | --- |
| Anthropic | https://www.anthropic.com/pricing |
| OpenAI | https://openai.com/api/pricing |
| Google (Gemini) | https://ai.google.dev/pricing |
| Cohere | https://cohere.com/pricing |
| Mistral | https://mistral.ai/technology/#pricing |

If you're comparing providers seriously, also check:

- **Token counters** — most providers offer a free web tokenizer where you can paste text and see how many tokens it becomes (e.g., https://platform.openai.com/tokenizer).
- **Cost calculators** — third-party sites like https://llmpricecheck.com aggregate provider pricing in real time.

---

## Companion guides

- **[claude-from-zero](https://github.com/Plr451231/claude-from-zero)** — A no-prior-experience walkthrough for installing Claude Desktop and OpenClaw, written for non-developers.
- **[learn-claude-code](https://github.com/Plr451231/learn-claude-code)** — Interactive web tutorial for Claude Code (the developer CLI), beginner-friendly.

---

## Contributing

Found outdated pricing, a broken link, or a clearer way to explain something? Open an issue or send a PR. The bar for changes is: **does this make the guide more useful for a non-developer first-timer?**

Specifically welcome:

- Updated pricing (with a link to the provider's pricing page so others can verify).
- Better real-world cost examples.
- Walkthrough screenshots for the spend-limit-setting steps.
- Explanations that confused you and how you'd rewrite them.

Not welcome:

- Promotional content for specific AI products beyond the major providers.
- Speculation about which model is "best" — out of scope.
- Removal of cost warnings or spend-limit advice.

## License

This guide is released under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE). You're free to share, adapt, and republish — including commercially — as long as you credit the source.
