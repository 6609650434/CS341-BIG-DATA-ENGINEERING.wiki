User Input
    ↓
API Gateway (/chat)
    ↓
Lambda: koh-mak-api-handler
    ↓
┌─────────────────────────────────┐
│  NLP Pipeline                   │
│  1. Intent Classifier           │
│  2. Entity Extractor            │
│  3. Context Manager             │
│  4. Response Generator          │
└─────────────────────────────────┘
    ↓
Call Recommendation Lambda (if needed)
    ↓
Return Response to User