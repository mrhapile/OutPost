# AI routing, prompt contracts and cost controls

AI handles four Phase 1 tasks: fit triage, company summary, email drafting and quality check. Code handles prefilter, deduplication, schema/number validation, approval, budget and send. Fixed instruction text is separate from length-capped untrusted post/page/email fields. Outputs must validate against typed schemas; do not treat model text as policy or source evidence.

The PDFs propose `glm-5.3-flash` for triage/parsing, `deepseek-v4.1-flash-1017` for 600-token research, `gemma-4-31b-it` for drafting/checking, JarvisLabs credits ₹12,150, and free Groq/Gemini/OpenRouter/Cloudflare fallbacks. **These IDs, prices, credit balance, expiry, region, terms and privacy properties are unverified as of this specification.** Phase 0 must test available IDs, rates, thinking/output-token controls, structured output and policy compliance before enabling a route. Never assume a fallback is free for this account.

## Router contract

A provider route has enabled flag, current verified quota/rate/currency, model ID, max input/output tokens, thinking setting, timeout, retry policy, circuit-breaker and data handling. Triage returns minimal JSON; research at most 600 output tokens; drafts at most 120 words; checker short verdict. Cache company research for ≤30 days and send only the minimum facts needed. On 429/timeout: up to three bounded attempts with backoff, then next *verified free* provider. Invalid schema: one repair retry, then `needs_human`. If all providers fail, leave work waiting and stop the run safely.

## Spend accounting

Record reservation before call, reconcile actual usage afterward, keep currency and conversion source, alert at 50/80/95/100% and hard stop before exceeding the owner-approved cap. The PDF test ceiling is ₹50 and total proposed credit ₹12,150; neither is an authorization for a cash charge. No payment card, paid API fallback or automatic upgrade. Alert estimates are not accounting truth; use dashboard statements to reconcile. A circuit breaker pauses a provider after >30% failures in 10 calls for 15 minutes (source proposal). Benchmark cost per opportunity target ≤₹0.30 is a goal, not guaranteed. Source: System Design §§7,9,11–12; Goals §6; MVP §§3,7; Playbook §§5–6.

## Owner balance observation (2026-12-02)

Akash’s screenshot shows ₹12,150.00 in the JarvisLabs dashboard top bar. The screenshot does not show whether it is purchased balance or a grant, an expiry date, or model availability. Token Factory’s [official product page](https://jarvislabs.ai/products/token-factory) says usage draws from the shared wallet per token; its [account guidance](https://docs.jarvislabs.ai/token-factory/coding-agents) points to Settings → Recharge for balance and Settings → API keys for credentials. Before spending, check the account’s recharge/transaction/grant details or ask JarvisLabs support to confirm any expiration for this balance. A university-program statement about non-expiring credits cannot be assumed to apply to this account.
