# User Flow

## Primary User

Lead.AI product builders

## Primary Flow

1. Developer creates a Firebase project.
2. They copy documented environment variables into local configuration.
3. They enable auth, Firestore, hosting, and security rules.
4. They use the starter structure to build a Lead.AI product.

## Happy Path Outcome

The user receives a clear business result from Lead.AI Firebase SaaS Starter without needing to understand the underlying AI or infrastructure.

## Failure And Handoff Paths

- If required data is missing, ask for the minimum additional information.
- If the AI output is uncertain, show a limitation or request human review.
- If an integration fails, preserve the input and show a recoverable error.
- If private data is involved, avoid exposing it in logs or public examples.

## Demo Requirements

- Use safe sample data.
- Show the main workflow end to end.
- Include one screenshot or short video after implementation.
