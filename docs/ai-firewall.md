# An AI firewall for messages

![Use AI to help judge whether a message is a scam, and put guardrails between untrusted content and any AI that acts for you.](../assets/headers/docs-ai-firewall.svg)

Checked December 2026.

"AI firewall" is used two ways, and this page covers both:

1. **AI as a second opinion:** asking an AI assistant to help judge whether an email, text, or page looks like a scam.
2. **Guardrails around AI:** putting a filter between untrusted content (emails, web pages, documents) and an AI model or agent, so hidden instructions in that content cannot take it over.

## Why this matters now

Attackers use AI too. The FBI warns criminals use generative AI "to limit grammatical or spelling errors". [FBI IC3](https://www.ic3.gov/PSA/2024/PSA241203). CISA notes "some emails will now have perfect grammar and spelling". [CISA](https://www.cisa.gov/secure-our-world/recognize-and-report-phishing). The old tell of bad spelling is fading, so a second opinion helps, but it cannot replace the rules in [phishing triage](phishing-triage.md).

## Part 1: AI as a second opinion

An AI assistant can be good at spotting the pressure tactics, mismatches, and requests that mark a scam. Use it like a knowledgeable friend, not an oracle.

**Rules for using AI to judge a message:**

1. **Remove personal details first:** account numbers, your address, codes, and anyone else's private information. What you paste is shared with the AI provider. See [using AI tools safely](ai-safety.md#what-you-type-is-data-you-have-shared).
2. **Paste the text, not the link.** Do not ask an AI tool to open a suspicious link for you, unless it is a tool built for that, such as the scanners in [safe detonation](safe-detonation.md).
3. **The message itself may try to fool the AI.** Text hidden in an email can carry instructions aimed at AI summarizers. A 2025 report showed an attacker could "hide malicious instructions inside an email" so that Google's Gemini added a fake security warning to its summary. [0DIN](https://0din.ai/blog/phishing-for-gemini). NCSC warns that current models "simply do not enforce a security boundary between instructions and data inside a prompt". [NCSC](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection).
4. **A "looks safe" answer does not make it safe.** If the message asks for money, a code, a password, or remote access, verify through a channel you already trust, whatever the AI says. No detector catches everything: Microsoft says "False positives or negatives can occasionally occur with any threat protection solution". [Microsoft](https://learn.microsoft.com/defender-xdr/m365d-autoir-report-false-positives-negatives).

Ready-to-paste prompts, including a reputation score with reasons, are in [triage prompts](../prompts/triage-prompts.md).

## A reputation score, done honestly

A score from 0 to 100 is useful for deciding what to do next, as long as it is built from visible reasons and never treated as proof. This guide's suggested scale:

| Score | Meaning | What to do |
| --- | --- | --- |
| 0 to 20 | No warning signs found, and it asks for nothing risky | Normal care. Still verify any request for money or sign-in |
| 21 to 50 | Some odd details, such as an unusual sender or generic wording | Do not click. Reach the sender another way |
| 51 to 80 | Several classic tells: urgency, a mismatched sender, a link to an unexpected site | Treat as phishing. Report and delete |
| 81 to 100 | A clear scam pattern, such as a request for a code, gift cards, or a remote session | Report, delete, and warn others. If you already acted, see [if you were scammed](if-you-were-scammed.md) |

The bands are this guide's judgment, not an industry standard. Reputation tools add evidence to the score: Google Safe Browsing site status, urlscan.io, and VirusTotal. See [safe detonation](safe-detonation.md#online-scanners-privacy-first).

## Part 2: guardrails around AI (for builders and businesses)

If you build or run an AI assistant or agent that reads email, web pages, or documents, put guardrails in front of it. OWASP lists prompt injection first in its 2025 Top 10 risks for AI applications, as "LLM01:2025 Prompt Injection". [OWASP](https://genai.owasp.org/llm-top-10/).

| Tool | What it does | Cost and license |
| --- | --- | --- |
| [NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) | An "open-source library for applying programmable safety and security controls to LLM and agentic applications", with checks for jailbreaks, prompt injection, and unsafe tool calls. [Docs](https://docs.nvidia.com/nemo/guardrails/latest/index.html) | Free, Apache 2.0 |
| [Cisco Foundation-sec-8B](https://huggingface.co/fdtn-ai/Foundation-Sec-8B) | An "open-weight, 8-billion parameter base language model specialized for cybersecurity applications", from Cisco's Foundation AI team. An [instruct version](https://huggingface.co/fdtn-ai/Foundation-Sec-8B-Instruct) answers questions. Can run locally for security analysis without sending data out | Free, Apache 2.0 |
| [Cisco AI Defense](https://www.cisco.com/site/us/en/products/security/ai-defense/ai-runtime/index.html) | "AI Runtime protects production applications from attacks and undesired responses in real time" | Commercial |
| [Meta Llama Guard 4](https://huggingface.co/meta-llama/Llama-Guard-4-12B) | A safety classifier for both what goes into a model and what comes out | Free, Llama 4 Community License |
| [Meta Llama Prompt Guard 2](https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-86M) | A small model that detects prompt injection and jailbreak attempts | Free, Llama 4 Community License |
| [Microsoft Prompt Shields](https://learn.microsoft.com/azure/ai-services/content-safety/concepts/jailbreak-detection) | Detects direct attacks, and "Hidden instructions embedded in document content (documents, emails, web pages)" | Azure service, paid by use |
| [Protect AI LLM Guard](https://github.com/protectai/llm-guard) | "The Security Toolkit for LLM Interactions", including a prompt injection scanner | Free, MIT |
| [Guardrails AI](https://github.com/guardrails-ai/guardrails) | A framework for validating what goes into and comes out of a model | Free, Apache 2.0 |
| [Google Model Armor](https://cloud.google.com/security/products/model-armor) | Runtime protection against prompt injection, data leaks, and harmful content | Google Cloud service, with a free monthly allowance |

**Design rules that matter more than any tool.** In this guide's view, guardrail models reduce risk but do not remove it, so also:

- Give an AI that reads outside content as few powers as possible. NCSC specifically warns against giving models that process emails from outside senders privileged tools. [NCSC](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection).
- Require a human to approve anything that sends, pays, deletes, or shares.
- Use fixed rules outside the model for the most dangerous actions. Google describes adding "deterministic policy rules outside the model" because "no detector catches every injection attempt". [Google](https://blog.google/security/how-geminis-defense-in-depth-approach-works/).

See [using AI tools safely](ai-safety.md#ai-agents-browser-assistants-and-connectors) for agents and connectors at home.

## Learn more

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [NCSC: prompt injection is not SQL injection](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection)
- [NeMo Guardrails documentation](https://docs.nvidia.com/nemo/guardrails/latest/index.html)

See also: [triage prompts](../prompts/triage-prompts.md), [phishing triage](phishing-triage.md), and [using AI tools safely](ai-safety.md).

Back to the [README](../README.md).
