```mermaid
  graph TD;
      A[User Interaction] --> B[Frontend]
      B --> C[Backend]
      C --> D[Database]
      C --> E[AI Model]
      E --> F[Inference]
      F --> B
```