
# Payment Collection Agent – Secure Conversational Workflow

A security-focused conversational payment collection agent built with Python. The system automates customer identity verification, payment detail collection, transaction validation, and payment processing through a deterministic, state-driven workflow.

## Overview

The project demonstrates how to build a reliable AI-agent workflow for payment collection by combining structured information extraction, conversational state management, deterministic validation, and secure API integration.

It follows a hybrid architecture in which optional LLM-based components can assist with natural-language extraction, while all security-sensitive decisions remain under deterministic control.

## Key Features

- **Conversational Agent:** Processes user inputs through a structured, multi-step payment collection workflow.
- **Identity Verification:** Validates customer identity using exact name matching and at least one secondary verification factor.
- **State Management:** Implements a deterministic state machine to control conversation flow and enforce authorization rules.
- **Payment Validation:** Validates payment amounts, card numbers using the Luhn algorithm, CVV, and card expiry dates.
- **Secure Transactions:** Prevents unauthorized and duplicate payments through explicit confirmation and validation checks.
- **API Integration:** Integrates account lookup and payment processing endpoints with timeout handling and structured error responses.
- **Prompt Injection Protection:** Treats user inputs as untrusted data and prevents conversational instructions from bypassing security controls.
- **Sensitive Data Protection:** Redacts sensitive information and clears card details after successful transactions.
- **Evaluation Framework:** Includes scenario-based functional, security, and adversarial testing.

## System Architecture

The agent follows a modular architecture that separates conversational processing, business logic, security validation, and external API communication.

```mermaid
flowchart TD
    A[User Input] --> B[Conversational Agent]
    B --> C[Input Parser]
    C --> D[Data Normalization]
    D --> E[Deterministic State Machine]
    E --> F[Identity Verification]
    F --> G[Payment Validation]
    G --> H[Explicit User Confirmation]
    H --> I[Payment API Client]
    I --> J[Transaction Result]
    J --> K[User Response]

    L[Optional LLM Extractor] -.-> C
    M[Security and Authorization Checks] --> E
```

### Core Components

| Component | Responsibility |
|---|---|
| Agent | Orchestrates conversational workflows |
| Parsers | Extracts and normalizes structured user inputs |
| Validators | Validates account, payment, and card details |
| State Machine | Controls legal conversation transitions |
| Verification | Performs deterministic identity verification |
| Payment Module | Prepares and validates payment information |
| API Client | Handles account lookup and payment requests |
| Evaluation | Executes functional and adversarial test scenarios |

## Technology Stack

- **Programming Language:** Python 3.10+
- **Backend Architecture:** Modular Python application
- **Agent Design:** Conversational agent, state machine, deterministic workflows
- **Natural Language Processing:** Structured extraction, input parsing, optional LLM interpreter
- **Validation:** Luhn algorithm, input normalization, schema validation
- **API Integration:** REST API, Requests, HTTP error handling
- **Testing:** Pytest, scenario-based evaluation, adversarial testing
- **Security:** Prompt injection protection, authorization gates, sensitive data redaction

## Workflow

1. **Account Identification:** Collects the customer's account ID and retrieves account information through the API.
2. **Identity Verification:** Verifies the customer's full name and an additional identity factor.
3. **Payment Collection:** Collects the payment amount and required card details.
4. **Data Validation:** Validates payment information, including card number, CVV, expiry date, and payment amount.
5. **Payment Authorization:** Requires explicit user confirmation before initiating a transaction.
6. **Transaction Processing:** Sends the validated payment request through the API client.
7. **Response Handling:** Returns the transaction result while protecting sensitive information.

## Security and Reliability

Security is a core part of the agent architecture.

- Enforces deterministic identity verification before payment operations.
- Prevents unauthorized state transitions and payment execution.
- Limits failed identity verification attempts to three.
- Validates card details before initiating payment requests.
- Requires explicit confirmation before processing payments.
- Prevents repeated successful payment attempts within the same conversation.
- Protects sensitive card and personal information from logs and error messages.
- Handles API failures and timeouts with safe error responses.
- Treats optional LLM outputs as untrusted data requiring validation.

## Project Structure

```text
AI-Powered-Payment-Processing-Agent/
│
├── src/
│   ├── api_client.py
│   ├── payment.py
│   ├── validators.py
│   ├── verification.py
│   ├── state.py
│   └── models.py
│
├── tests/
│   ├── Functional tests
│   ├── Security tests
│   └── Adversarial tests
│
├── evaluation/
│   ├── scenarios.json
│   └── evaluate.py
│
├── examples/
│   └── Sample conversation transcripts
│
├── agent.py
├── config.py
├── run_eval.py
├── requirements.txt
├── DESIGN.md
├── SECURITY.md
├── EVALUATION.md
└── README.md
```

## Installation and Setup

### Prerequisites

- Python 3.10 or 3.11
- Git
- pip

### 1. Clone the Repository

```bash
git clone https://github.com/spyn21/Payment_Collection_Agent-Secure_Conversational_Workflow.git

cd AI-Powered-Payment-Processing-Agent
```

### 2. Create a Virtual Environment

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

## Running the Agent

The agent exposes a simple Python interface through `Agent.next()`.

```python
from agent import Agent

agent = Agent()

response = agent.next("Hello")
print(response["message"])

response = agent.next("ACC1001")
print(response["message"])
```

Each call processes one conversational turn and returns a response message.

## Running Tests

Execute the complete test suite:

```bash
python -m pytest -q
```

Run security and adversarial tests:

```bash
python -m pytest tests/test_security.py tests/test_prompt_injection.py -q
```

## Running Evaluation

Execute the scenario-based evaluation framework:

```bash
python run_eval.py
```

The evaluation framework uses a mocked API client to test payment workflows without making real payment requests.

It generates scenario-level evaluation results in:

```text
evaluation/results.json
```

## Identity Verification Rules

Identity verification requires:

- Exact full-name matching.
- At least one additional matching factor:
  - Date of birth
  - Aadhaar last four digits
  - PIN code

The system locks verification after three unsuccessful attempts.

No fuzzy matching or LLM-based identity authorization is permitted.

## LLM Integration Strategy

The project supports an optional LLM-based extraction approach for interpreting complex natural-language inputs.

The default implementation uses a deterministic interpreter for structured data extraction.

The architecture separates language understanding from security-sensitive business decisions:

- LLMs may assist with candidate information extraction.
- Extracted information must pass strict validation.
- Identity verification remains deterministic.
- Payment authorization is controlled by the state machine.
- LLM outputs cannot independently authorize transactions.

## Testing and Evaluation Strategy

The project includes testing for:

- Account identification and identity verification.
- Payment amount and card validation.
- Invalid and incomplete user inputs.
- Unauthorized payment attempts.
- Duplicate transaction prevention.
- Prompt injection and adversarial inputs.
- API failures and timeout handling.
- State transition and authorization enforcement.

## Current Limitations

- The default implementation uses deterministic parsing rather than an active LLM integration.
- The LLM interpreter is an optional extension and is not enabled by default.
- The evaluation framework uses mocked API behavior.
- Production deployment would require additional infrastructure, secure credential management, monitoring, rate limiting, and payment compliance controls.

## Future Improvements

- Integrate a constrained LLM-based information extraction component.
- Add schema-based validation for LLM-generated outputs.
- Introduce persistent conversation and transaction storage.
- Implement structured audit logging and monitoring.
- Add rate limiting and secure credential management.
- Expand automated evaluation with additional adversarial scenarios.
- Integrate a payment sandbox for end-to-end testing.

## Documentation

- [Architecture and Design](DESIGN.md)
- [Security and Threat Model](SECURITY.md)
- [Evaluation Strategy](EVALUATION.md)
- [Implementation Requirements](REQUIREMENTS.md)

## Author

**Bhukya Naresh**

- GitHub: https://github.com/spyn21
- LinkedIn: https://linkedin.com/in/bhukya-naresh-440291223

---

*Developed as an Agent Engineering project to demonstrate conversational workflow orchestration, deterministic decision-making, secure payment processing, API integration, and adversarial evaluation.*
