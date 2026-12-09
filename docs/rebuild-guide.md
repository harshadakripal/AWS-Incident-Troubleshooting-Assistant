# Rebuild Guide

This is a conceptual reconstruction, not an importable NeuralSeek export. Access to NeuralSeek and an approved configured model is required; interface labels may vary.

1. Create a new visual agent named AWS Incident Troubleshooting Assistant.
2. Add a Text node with the variable named userIssue and prompting enabled.
3. Add Send to LLM; connect the input and use the template in ../prompts/troubleshooting-prompt.md. Bind the userIssue variable using the platform's supported variable selector.
4. Select an available approved Claude Haiku model.
5. Add Set a Variable and capture the model completion in llmResponse.
6. Add a final Text node referencing llmResponse with prompting disabled.
7. Run the workflow using a synthetic incident. Review the output sections, relevance, factual uncertainty, and security.
8. Use the cases in ../examples/test-scenarios.csv as a manual evaluation checklist; record results only after execution.

Do not configure write-capable AWS permissions for this advisory prototype. Never store credentials in the prompt or repository.
