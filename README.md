Collection Intelligence System (CIS) is an autonomous, multi-channel outreach platform for debt collection, built around LangGraph as its stateful orchestration engine. CIS manages customer outreach journeys, async webhooks, human-in-the-loop interventions, and case state transitions across voice, chat, and automated channels.

CIS integrates with external NLP/voice providers (IntelliConvo, Voicebot) for conversation intelligence, while progressively adding native GenAI capabilities: PII-aware guardrails for safe data handling, and retrieval-augmented generation (RAG) for grounding agent responses in repayment policy and compliance rules.

Core stack: LangGraph · Python backend · React cockpit frontend · MySQL In progress: Native LLM integration, prompt versioning, vector-backed policy retrieval
