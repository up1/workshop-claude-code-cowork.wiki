## 1. In the evolution of developer tooling from AI as a Tool to AI as an Assistant and finally to AI as an Agent, which characteristic uniquely defines the AI as an Agent level ?

* A. Real-time line-by-line code completion directly inside the IDE editor panel
* B. Generation of single functions or SQL queries from natural language prompt instructions
* C. Providing interactive chat explanations of highlighted syntax error messages
* **D. Autonomous execution of multi-step tool calls with self-correcting feedback loops**

## 2. Which workflow oversight model represents a 'Human-on-the-loop' pattern during AI Agent execution across the SDLC(Software Development Life Cycle) ?

* A. **The agent executes end-to-end tasks while a developer monitors asynchronously, intervening only when telemetry alerts indicate an anomaly**
* B. The developer manually writes core logic while relying on the agent to generate unit test boilerplate synchronously
* C. The agent pauses execution before every file write operation to request explicit terminal approval from the developer
* D. The agent runs in a completely unmonitored production pipeline without log outputs or intervention points

## 3. Engineering team notices that an AI coding agent frequently ignores crucial security rules buried in the middle of a massive context payload. What transformer phenomenon explains this issue ?

* **A. Lost in the Middle**
* B. Token Collapsing
* C. Context Rot
* D. Temperature Drift

## 4. When working with Claude Code on large codebase repository refactoring, which practice demonstrates effective context and token management ?

* A. Pasting full contents of all application files into every prompt turn to guarantee max precision
* B. Disabling repository indexing and relying entirely on the agent's pre-training parameters
* **C. Using `.claudeignore/.gitignore` to exclude build artifacts and utilizing `/compact` or `/clear` commands to clear irrelevant prompt history**
* D. Setting context windows to infinite limits by increasing output token length flags

## 5. In modular agent architecture, how should domain-specific Agent Skills (e.g., Frontend, Backend, Security) be structured to maximize agent performance ?

* A. As hardcoded binary binaries embedded directly inside the underlying LLM weights
* **B. As isolated, target skill files defining concise rules, specific tool permissions, and domain constraints**
* C. As a single mega-prompt containing all security guidelines, frontend frameworks, and database schemas
* D. As external shell scripts executed sequentially without LLM semantic evaluation

## 6. How does Spec-Driven Development (SDD) reduce hallucination and context drift during the feature implementation phase ?

* A. By converting all natural language requirements directly into binary machine code
* B. By executing live user interview prompts during code synthesis loops
* C. By replacing unit tests entirely with direct LLM text evaluations
* **D. By establishing unambiguous Markdown/Structured format specifications that serve as the single source of truth for generation and automated validation**

## 7. In a Security-First SDLC workflow, how should static code analysis (SAST) and OWASP Top 10 guidelines be integrated into an AI Agent's execution harness ?

* **A. By interated security linters in the loop and requiring the agent to parse SAST error outputs to repair vulnerabilities automatically**
* B. By restricting the agent to only writing SQL queries using raw string concatenation
* C. By instructing the model in the prompt to 'never write vulnerable code' and skipping automated security scans
* D. By running security scanners once a year during production retrospectives

## 8. An agent is tasked with building a feature based on a complex user flow. How should Mermaid sequence diagrams be utilized during spec breakdown ?

* A. As binary assets stored in external image hosts to minimize LLM context token usage
* B. As alternative syntax formats to replace database schema definition files
* **C. As machine-readable structural specs to validate component interactions and API call sequences before coding**
* D. As visual documentation meant strictly for human stakeholders after feature deployment

## 9. When a bug is discovered in a production feature built using Spec-Driven Development (SDD), what is the correct first step in the engineering workflow before modifying any code ?

* A. Ask the AI agent to draft a unit test in the testing framework bypassing the specification
* **B. Update the feature scenario or spec file to capture the missing edge-case constraint**
* C. Prompt the AI agent directly to locate and refactor the buggy method in the codebase
* D. Re-run the entire codebase prompt through a fresh agent session to regenerate the service

## 10. An AI coding agent (Claude Code) gets stuck in an infinite debugging loop, repeatedly modifying the same file to fix a failing test. What CLI agent debugging practice breaks this loop effectively ?

* A. Increasing the model temperature parameter to maximum to encourage highly creative code generation
* B. Doubling the maximum token output generation limit to allow longer code dumps
* C. Deleting the unit test file so the agent evaluation passes successfully without error output
* **D. Interrupting execution, passing compiler/test stderr logs into context, and instructing the agent to state assumptions before editing**






