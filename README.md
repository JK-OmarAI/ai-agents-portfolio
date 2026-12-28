![JK Automation — AI Agents Portfolio](./assets/ai-agents-portfolio.png)

Four local n8n workflows show how to combine explicit rules with Ollama. Each project includes a workflow export, synthetic inputs and test cases.

## Explore the workflows

| [01 · AI Lead Qualification](./01-ai-lead-qualification/) | [02 · AI Email Assistant](./02-ai-email-assistant/) |
| --- | --- |
| [![AI Lead Qualification workflow](./01-ai-lead-qualification/screenshots/workflow-overview.png)](./01-ai-lead-qualification/) | [![AI Email Assistant workflow](./02-ai-email-assistant/screenshots/workflow-overview.png)](./02-ai-email-assistant/) |
| Score a sample lead by rule and explain the result. | Classify an email and flag sensitive drafts for review. |
| **[03 · Customer Support Agent](./03-customer-support-agent/)** | **[04 · AI Research Agent](./04-ai-research-agent/)** |
| [![Customer Support Agent workflow](./03-customer-support-agent/screenshots/workflow-overview.png)](./03-customer-support-agent/) | [![AI Research Agent workflow](./04-ai-research-agent/screenshots/workflow-overview.png)](./04-ai-research-agent/) |
| Apply escalation rules before drafting a reply. | Compare supplied sources and report gaps in the evidence. |

<!-- BW-VA1 -->
## Workflow map

Four manual workflows use sample inputs. The separate V2 scoring queue runs without a language model.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/visual-architecture/workflow-dark.png">
  <img src="docs/visual-architecture/workflow-light.png" alt="AI Agents Portfolio · 01   Sales · 02   Email · 03   Support · 04   Research" width="100%">
</picture>

[Light SVG](docs/visual-architecture/workflow-light.svg) · [Dark SVG](docs/visual-architecture/workflow-dark.svg) · [Source references](docs/visual-architecture/SOURCES.md) · [Editable data](docs/visual-architecture/diagram.json)

<details>
<summary>System architecture</summary>

![AI Agents Portfolio components and boundaries](docs/visual-architecture/architecture.png)

[Open architecture SVG](docs/visual-architecture/architecture.svg)

</details>

<!-- /BW-VA1 -->

## Lead qualification V2

[Open the review queue](./01-ai-lead-qualification/v2/README.md) to rank leads, validate inputs and check for replays. Its Python rules and disconnected n8n example run without a model. The first project above covers the original Ollama workflow.

## Demo data

Use synthetic records only. Keep customer information, production credentials and cloud API keys out of these examples.
