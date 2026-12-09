# AWS Incident Troubleshooting Assistant

Agentic AI | AWS Cloud Operations | NeuralSeek | Amazon Bedrock

An AI-powered incident triage assistant that converts natural-language AWS problems into structured troubleshooting guidance. Built during my NeuralSeek agentic AI internship to explore how generative AI can support cloud engineers and technical support teams.

## Problem & Solution

Cloud incidents often require engineers to identify the affected service, investigate multiple potential causes, and find safe remediation steps. This prototype consolidates those activities into a consistent, human-reviewed troubleshooting response.

## Architecture

```mermaid
flowchart TD
    A["Incident description: userIssue"] --> B["NeuralSeek mAIstro: Send to LLM"]
    B --> C["Managed Claude Haiku"]
    C --> D["Set a Variable: llmResponse"]
    D --> E["Text output: troubleshooting guide"]
```

![Workflow captured from project demo](assets/workflow.png)

## Technology Stack

| Technology | Role |
| --- | --- |
| NeuralSeek mAIstro | Visual agent workflow orchestration |
| Amazon Bedrock / Claude 3 Haiku | Language model used in the internship project; the demo UI displays Managed Claude Haiku |
| AWS S3, EC2, RDS, Lambda, CloudWatch | Target incident domains |
| Prompt engineering | Structured analysis and troubleshooting output |

## How It Works

1. A user enters an incident description through the Text node (`userIssue`).
2. Send to LLM passes the incident and assistant instructions to the configured model.
3. Set a Variable stores the generated response as `llmResponse`.
4. A final Text node displays the result without asking for additional user input.

The response is designed around six sections: AWS service, issue summary, possible causes, investigation steps, recommended fix, and prevention.

## Demonstrated Scenario

Input: My S3 bucket is not publicly accessible.

The recorded run identifies Amazon S3, summarizes the access issue, and produces possible causes and investigation steps involving permissions, Block Public Access and bucket policies.

![S3 troubleshooting response excerpt captured from demo](assets/s3-demo.png)

The video demonstrates the agent producing a response, not an actual AWS incident being remediated. The original output includes advice about making objects public; such actions require authorization and review. Prefer private access, presigned URLs, or CloudFront with an appropriate private origin when suitable.

See [demo notes](docs/demo-notes.md) and [safe example response](examples/s3-access.md).

## Repository Contents

| File | Purpose |
| --- | --- |
| [docs/architecture.md](docs/architecture.md) | Workflow design, inputs, outputs, limitations |
| [docs/rebuild-guide.md](docs/rebuild-guide.md) | Conceptual instructions to reproduce the visual workflow |
| [docs/demo-notes.md](docs/demo-notes.md) | Evidence from the recorded demo |
| [prompts/troubleshooting-prompt.md](prompts/troubleshooting-prompt.md) | Reconstructed, safety-enhanced prompt template |
| [examples/s3-access.md](examples/s3-access.md) | Illustrative safe incident response |
| [examples/test-scenarios.csv](examples/test-scenarios.csv) | Proposed manual evaluation cases and acceptance criteria |

## Project Status

This is a documentation-first portfolio repository for a working visual-agent prototype. The original implementation lived in NeuralSeek; no exported agent configuration, application source code, API credentials, or deployed endpoint is available here. The prompt and evaluation dataset are reconstructed supporting artifacts, not exports from the original platform. The S3 run is demonstrated; additional scenarios have not been verified against the original agent.

## Security & Limitations

- The assistant provides advisory guidance; it does not execute AWS changes or verify live resource state.
- Treat model-generated explanations as hypotheses rather than confirmed root causes.
- Do not submit credentials, secrets, personal data, or unredacted production logs.
- Use least privilege, read-only investigation first, and human approval for impactful actions.

## Future Enhancements

- Ground responses in curated AWS documentation with citations.
- Integrate read-only CloudWatch metrics and logs with scoped IAM permissions.
- Add structured output validation, regression evaluations and confidence indicators.
- Add a human approval workflow before any remediation and audit decisions.
- Build a lightweight API or web interface and measure accuracy against labeled cases.

## Author

Harshada Kripal — Software Engineer | Cloud Computing & Agentic AI

Developed during a NeuralSeek agentic AI internship.
