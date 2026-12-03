# HR Onboarding – Multi-Agent AI System

**Advanced Agentic AI Systems Engineering | SDAIA Academy – Final Project**

## 1. Project Overview

Employee onboarding requires HR document checks, IT equipment preparation, access planning and cybersecurity awareness. Manual coordination can cause delays, incomplete documentation and errors.

This educational project uses three specialized AI agents to plan, process and review employee onboarding requests. AI agents are suitable because they can generate tailored plans, use policy information and review recommendations. The system separates planning, execution and validation to improve accountability.

**Target users:** HR employees, HR managers, IT teams and cybersecurity teams.

## 2. Agents and Their Roles

| Agent | Role | Goal | Responsibilities |
| --- | --- | --- | --- |
| Planner Agent | HR Onboarding Coordinator | Create an onboarding plan | Identify documents, IT resources, security awareness and manager approval requirements. |
| Worker Agent | HR Onboarding Specialist | Process the onboarding plan | Check document availability, read HR policies and generate an onboarding report. |
| Reviewer Agent | HR and Compliance Reviewer | Validate onboarding results | Check missing documents, policy alignment and security requirements; recommend approval or correction. |

## 3. Architecture Diagram

```mermaid
flowchart TD
    U[HR User] --> S[Input Validation and Security Checks]
    S --> P[Planner Agent]
    P --> W[Worker Agent]
    F[(HR Policy JSON File)] --> W
    W --> R[Reviewer Agent]
    R --> O[Onboarding Status]
    P -.-> L[OpenAI API]
    W -.-> L
    R -.-> L
    P -.-> A[Execution Logs]
    W -.-> A
    R -.-> A
```

## 4. Workflow and Reasoning Pattern

The system uses sequential orchestration and conditional routing without LangGraph. It implements the **Plan-and-Execute** reasoning pattern: the Planner creates the plan, the Worker processes it using a tool, and the Reviewer evaluates the results.

```mermaid
flowchart TD
    A([Start]) --> B[Receive Employee Information]
    B --> C{Prompt Injection Detected?}
    C -->|Yes| D[BLOCKED]
    C -->|No| E{Valid Input?}
    E -->|No| F[INVALID_INPUT]
    E -->|Yes| G[Planner: Create Plan]
    G --> H[Worker: Check Documents and Read Policy]
    H --> I[Reviewer: Review Results]
    I --> J{Review Approved?}
    J -->|Yes| K[PENDING_HUMAN_APPROVAL]
    J -->|No| M[CORRECTION_REQUIRED]
    H -. Tool or API error .-> N[FAILED]
```

AI approval is a recommendation only. The prototype does not grant access or create accounts.

## 5. Technologies and AI Tools

| Technology | Purpose |
| --- | --- |
| Python | Main programming language |
| Google Colab | Development and execution environment |
| OpenAI Python SDK | AI model integration |
| GPT-4o mini (`gpt-4o-mini`) | Model used by all three agents |
| JSON | Local HR policy storage and file-reader tool |
| Python logging and time | Execution monitoring |
| unittest.mock | Predictable workflow tests with simulated responses |

## 6. Project Structure

Recommended repository layout (the notebook must be uploaded separately):

```text
HR-Onboarding-Agentic-AI/
├── README.md
└── HR_Onboarding_AI.ipynb
```

The notebook generates `hr_policy.json` and `onboarding.log` at runtime. No database, LangChain or LangGraph is required.

## 7. Installation and Setup

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload the project notebook (`HR_Onboarding_AI.ipynb`) after saving the six implementation cells into it.
3. Install the required library in the first notebook cell:

   ```python
   !pip install -q openai
   ```

4. Obtain an OpenAI API key from the [OpenAI API platform](https://platform.openai.com/api-keys).
5. In Colab, open **Secrets** (key icon), add a secret named `OPENAI_API_KEY`, and enable notebook access.
6. Run the setup cell to initialize the API client:

   ```python
   from openai import OpenAI
   from google.colab import userdata

   client = OpenAI(api_key=userdata.get("OPENAI_API_KEY"))
   ```

Do not commit API keys, real employee records or sensitive logs to GitHub. API usage may incur charges.

## 8. How to Run the Project

Run the six notebook sections in order:

1. Install the OpenAI library.
2. Import libraries, configure the API and logging, and define `ask_ai()`.
3. Create the HR policy file and security guardrails.
4. Define the Planner, Worker and Reviewer agents.
5. Execute the main onboarding workflow.
6. Run the tests and display the logs.

Example input using synthetic employee information:

```python
employee = {
    "name": "Test Employee",
    "department": "Cybersecurity",
    "contract": True,
    "identity": True
}

status = onboarding_system(employee)
print("Final Status:", status)
```

Supported departments: HR, IT, Cybersecurity and Finance.

Example expected output (illustrative, not an executed result):

```text
Agent 1: Creating onboarding plan...
Agent 2: Processing onboarding requirements...
Agent 3: Reviewing onboarding results...
Final Status: PENDING_HUMAN_APPROVAL
```

## 9. Tool Integration

The Worker Agent uses `read_policy(department)` to retrieve equipment and authorized access requirements from `hr_policy.json`.

Example policy:

```json
{
  "Cybersecurity": {
    "equipment": "Laptop",
    "access": "SOC Read-Only"
  }
}
```

The Worker also checks the employee's document availability flags and requests security awareness and MFA recommendations.

## 10. Security and Guardrails

| Mechanism | Description |
| --- | --- |
| Input validation | Checks mandatory fields, supported departments and Boolean document flags. |
| Prompt injection screening | Blocks selected suspicious phrases, such as instructions to bypass approval. |
| Data minimization | The employee name is not included in model requests by the intended data flow. |
| Human approval boundary | AI review can only recommend readiness for human approval; no real provisioning occurs. |

## 11. Monitoring and Logging

The system uses Python logging to record agent execution times, policy file access, invalid input, blocked attacks, errors and final workflow status.

View logs in Colab:

```python
with open("onboarding.log", "r") as file:
    print(file.read())
```

## 12. Testing

The notebook includes five test cases using mocked AI responses where applicable. This makes workflow tests predictable and avoids API charges during those tests.

| ID | Scenario | Expected status |
| --- | --- | --- |
| TC-01 | Normal onboarding | `PENDING_HUMAN_APPROVAL` |
| TC-02 | Invalid employee department | `INVALID_INPUT` |
| TC-03 | Policy file failure | `FAILED` |
| TC-04 | Prompt injection attack | `BLOCKED` |
| TC-05 | Missing employment contract | `CORRECTION_REQUIRED` |

**Testing status:** These are expected results. Actual test execution and live API integration have not yet been verified.

## 13. SDAIA Project Requirements Coverage

| No. | Requirement | Implementation |
| --- | --- | --- |
| 1 | Problem Definition | HR onboarding problem, AI suitability and target users |
| 2 | Agent Architecture | Three specialized agents with defined roles, goals and responsibilities |
| 3 | Workflow / Orchestration | Sequential execution and conditional routing |
| 4 | Reasoning Pattern | Plan-and-Execute |
| 5 | Tool Integration | JSON policy file reader |
| 6 | Security & Guardrails | Input validation and prompt injection screening |
| 7 | Monitoring & Logging | Execution times, tool calls, errors and status logs |
| 8 | Testing | Normal, invalid input, failure and security attack scenarios, plus missing documents |

## 14. Limitations and Future Improvements

This is an educational prototype. Document checks use availability flags rather than authenticating actual documents. Prompt injection screening is basic and does not guarantee protection against all attacks. Human approval is represented by a pending status, not an implemented approval system.

Future improvements:

- Integrate an HR management system and persistent database.
- Implement authenticated human approval and role-based access control.
- Add secure document verification and stronger prompt injection protection.
- Introduce a user interface and onboarding monitoring dashboard.
- Execute live integration tests and validate security controls.

## 15. SDAIA Academy GitHub Repository Link

**Official academy repository:** [Insert the SDAIA Academy GitHub repository URL here]

The official URL was not provided in the assignment text available for this project. Replace the placeholder before final submission.
