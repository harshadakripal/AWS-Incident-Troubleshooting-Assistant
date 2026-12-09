# Architecture and Design

## Scope

The prototype is a single-model, sequential visual workflow that transforms a user-provided incident into troubleshooting text. It is not an autonomous remediation system.

| Node | Input | Output |
| --- | --- | --- |
| Text (prompt enabled) | Incident description | userIssue |
| Send to LLM | Incident and assistant instructions | Model completion |
| Set a Variable | Model completion | llmResponse |
| Text (prompt disabled) | llmResponse | Rendered response |

The screen recording shows these nodes in NeuralSeek mAIstro and Managed Claude Haiku selected. The internship project used Amazon Bedrock Claude 3 Haiku. No exact model settings or exported configuration were recovered from the clip.

## Response contract

- AWS service (or unknown)
- Issue summary
- Possible causes, explicitly distinguished from facts
- Ordered investigation steps
- Recommended fix, subject to authorization
- Prevention and monitoring

## Design choices

A sequential workflow is easy to explain, reproduce, and debug. Separating the model call from the response variable and output node makes the data flow visible. A consistent response structure supports human incident triage.

## Boundaries

The demonstrated flow has no live AWS API calls or automated remediation nodes. A knowledge-base retrieval integration, if used elsewhere in the internship, is not established by this recording. There is no evidence of load tests, measured accuracy, or a production deployment.

## Proposed production architecture

A future version could retrieve approved AWS documentation, perform scoped read-only observations, validate output structure, and require an operator's approval before changes. Keep retrieved content and incident text untrusted, restrict tool permissions, and log actions with sensitive data redacted.
