# AI Agents Portfolio · implementation map

Four manual workflows use sample inputs. The separate V2 scoring queue runs without a language model.

Based on `56383c95005eaf8f0833dbc4de6b52754a7f269c`. These diagrams summarize selected source paths. They do not certify a deployed environment.

| Diagram | PNG | Editable SVG |
| --- | --- | --- |
| Workflow Light | [Open](workflow-light.png) | [Edit](workflow-light.svg) |
| Workflow Dark | [Open](workflow-dark.png) | [Edit](workflow-dark.svg) |
| Architecture | [Open](architecture.png) | [Edit](architecture.svg) |
| Linkedin | [Open](linkedin.png) | [Edit](linkedin.svg) |

[Shared diagram data](diagram.json) defines the labels, order, branches and source keys for both themes. The SVGs retain text. The PNGs preserve the intended typography.

## Reading the arrows

The rows below pair each transition with its implementation references. Numbers refer to the source table. Dashed connectors show conditional paths or related outcomes.

| View | From | To | Condition or operation | Sources |
| --- | --- | --- | --- | --- |
| 01   Sales | Sample lead | Score by rule | Classify the lead | 1 |
| 01   Sales | Score by rule | Ollama chain | Explain the result | 1 |
| 02   Email | Mock email | Ollama chain | Propose a reply | 2 |
| 02   Email | Ollama chain | Format draft | Set review flag | 2 |
| 03   Support | Mock ticket | Policy checks | Flag sensitive topics | 3 |
| 03   Support | Policy checks | Ollama + formatter | Draft a response | 3 |
| 04   Research | Supplied sources | Evidence checks | Flag thin context | 4 |
| 04   Research | Evidence checks | Ollama + formatter | Build a brief | 4 |
| Model connection | Ollama chat model | Basic LLM Chain | Run on prepared data | 1, 2, 3, 4 |
| Model connection | Basic LLM Chain | Text result | Used by each workflow | 1, 2, 3, 4 |
| Standalone V2 queue | Python intake | Rules engine | Score and explain | 5 |
| Standalone V2 queue | Rules engine | SQLite queue | Review selected leads | 5 |
| Overview | Independent example | Email drafts | Flag malformed model output for review. | 1, 2, 3, 4 |
| Overview | Independent example | Support requests | Identify sensitive topics before drafting. | 1, 2, 3, 4 |
| Overview | Independent example | Research briefs | Call out gaps in the supplied evidence. | 1, 2, 3, 4 |

## Source references

| Key | Responsibility | Files at the reviewed revision |
| --- | --- | --- |
| 1 | Lead chain | [01-ai-lead-qualification/01-ai-lead-qualification.public.n8n.json L1–129](../../01-ai-lead-qualification/01-ai-lead-qualification.public.n8n.json#L1-L129) |
| 2 | Email chain | [02-ai-email-assistant/02-ai-email-assistant.public.n8n.json L1–81](../../02-ai-email-assistant/02-ai-email-assistant.public.n8n.json#L1-L81) |
| 3 | Support chain | [03-customer-support-agent/03-customer-support-agent.public.n8n.json L1–89](../../03-customer-support-agent/03-customer-support-agent.public.n8n.json#L1-L89) |
| 4 | Research chain | [04-ai-research-agent/04-ai-research-agent.public.n8n.json L1–89](../../04-ai-research-agent/04-ai-research-agent.public.n8n.json#L1-L89) |
| 5 | V2 rules | [01-ai-lead-qualification/v2/lead_processor.py L205–294](../../01-ai-lead-qualification/v2/lead_processor.py#L205-L294) |

## Boundaries

- **01   Sales** — Missing fields produce a zero score and a review label before the model step.
- **02   Email** — Invalid JSON triggers a review fallback. This workflow never sends the reply.
- **03   Support** — The formatter uses a fallback reply for invalid JSON. Policy and input checks govern review.
- **04   Research** — Limited evidence, low confidence or a missing summary can require human review.
- **Model connection** — The lead chain ends here. Email, support and research have downstream formatting nodes.
- **Standalone V2 queue** — Repeated fingerprints are rejected. This separate path does not call Ollama.
