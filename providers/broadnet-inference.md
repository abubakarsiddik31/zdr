# BroadNet Inference: Zero Data Retention (ZDR)

> Part of [Zero Data Retention (ZDR) for LLM Providers](../README.md) · Last checked: 17 December 2026

BroadNet Inference is zero retention by default. Its gateway keeps no prompts, messages, images, audio, responses or transcripts, and it does not write inference content to logs, including error logs. What it keeps are content-free traffic and usage-accounting records, such as timings, token counts and cost. There is no setting to turn on.

## Default handling

- The gateway keeps no prompts, messages, images, audio, responses or transcripts. It does not write inference content to logs, including error logs. [1]
- Request and response bodies, raw URLs and query strings, and raw authentication values are not retained. [1]
- Inference data is not used to train, fine-tune or evaluate models. [1]
- BroadNet says the gateway configuration is checked hourly for content-free operation. [1]
- Content-free traffic and usage-accounting records (identifiers, times, status codes, byte counts, token counts, cost) are kept for as long as billing, tax, security and legal obligations require. [1]
- The plans page says the same in short: prompts and answers are never logged or stored. [2]

## Exceptions

| Feature | What is kept | How to avoid it |
| :--- | :--- | :--- |
| Account and billing | Email, hashed credentials and keys, balances, ledger and payment records, under the general privacy policy. No inference content. [1] | Nothing to avoid. |
| Partner-served capacity | BroadNet runs models on its own hardware in the United States and uses inference partners, currently in the United States and South Korea, for additional capacity. The statement says neither BroadNet nor its partners store prompts or answers. [1] | Ask for the subprocessor list, which is available to customers on request. [1] |
| Access sold through third-party platforms | Those platforms process data under their own policies before it reaches BroadNet. [1] | Call `https://inference.broadnet.ai/v1` directly. |

## Enforcing it

Nothing needs switching on: the statement applies to all API traffic to inference.broadnet.ai. [1] BroadNet says it will update the statement before any change that weakens these retention commitments. [1]

## Deployment and compliance

- For data with residency requirements, BroadNet asks customers to agree processing locations before sending it. [1]
- Traffic is served over HTTPS and encrypted in transit between the edge and BroadNet's servers. [1]
- Scoped API keys limit access by model, rate and spend. [1]
- The statement names no compliance certification (SOC 2, HIPAA or similar).

## How to check it

- Read the statement's effective date (December 2026) and look for changes before you rely on it.
- If partner-served models matter for your data, ask for the current subprocessor list.
- Send traffic to inference.broadnet.ai directly rather than through a third-party platform.

## Sources

1. BroadNet, [Inference API privacy and data retention statement](https://www.broadnet.ai/inference-privacy). Accessed 17 December 2026.
2. BroadNet Inference, [Unlimited plans](https://inference.broadnet.ai/plans). Accessed 17 December 2026.

---

[← All providers](../README.md#provider-guides) · Spotted a change in this provider's terms? [Open an issue](https://github.com/abubakarsiddik31/zdr/issues/new) with a link to the source.
