# AI-Assisted Legacy Application Analysis and Java Migration

## 1. Problem and Goal

Assume I join a team that owns a **50–100-million-line legacy monolithic application** with little documentation, limited KT, unknown dependencies, and business logic spread across the codebase. The final goal is to migrate it incrementally to **Java/Spring Boot**.

I would **not immediately ask AI to rewrite the application**. My first goal would be to use AI to reconstruct the existing system knowledge: architecture, dependencies, business rules, database interactions, integrations, runtime behavior, and tests.

I would scan and parse the repository, create a searchable knowledge base, and use specialized agents for architecture, dependencies, databases, business rules, integrations, runtime, and tests. The agents communicate through an orchestrator-managed RunContext and shared retrieval layer rather than directly calling each other.

Once we understand the architecture and dependencies, I would identify low-risk migration candidates and incrementally move them to Java/Spring Boot using the **Strangler Pattern**. Every generated change would still go through regression testing, security validation, and human approval.


**High-level flow:**

```text
Legacy Repository → Scan/Parse → Knowledge Base → AI Analysis Agents → Dependency Model → Migration Plan → Java Implementation → Validation → Human Approval
```

## 2. How AI Can Analyze a Very Large Codebase

An LLM cannot receive 100 million lines in one prompt. I would process the repository incrementally.

```text
Repository → Scanner → AST/Code Parser → Code-aware Chunks + Metadata → Vector/Graph Store → Retrieval Layer → Relevant Code → AI Agent
```

A parser such as **Tree-sitter** can identify classes, methods, functions, imports, SQL, APIs, messaging calls, configuration, and relationships. Each chunk would retain metadata such as file path, module, class, method, dependencies, database tables, and messaging destinations.

For example:

```text
“How does payment processing work?” → Search Knowledge Base → Retrieve PaymentController/Service/DAO/MQ code → AI Analysis → End-to-end payment flow
```

The LLM therefore analyzes only the code relevant to the current question instead of loading the entire repository.

## 3. Specialized Agents

Instead of one large agent, I would use specialized agents:

- **Repository Discovery Agent** — identifies languages, frameworks, modules, build tools, configuration, entry points, tests, APIs, batch jobs, and integrations.
    **Prompt**:
            You are a senior software architect analyzing a large legacy
            enterprise application.
            Analyze the provided repository metadata and source-code files.

            Identify:

            1. Programming languages
            2. Frameworks
            3. Build systems
            4. Major modules
            5. Packages
            6. Application entry points
            7. Configuration files
            8. Database components
            9. Batch jobs
            10. External integrations
            11. Message queues
            12. APIs
            13. Deployment configuration
            14. Test frameworks
            15. Shared libraries

            For every conclusion, provide the corresponding file path
            or code reference.

            Do not make assumptions.

            If something cannot be determined from the code, mark it as UNKNOWN.

- **Code Parsing and Indexing** - The entire repository would then be scanned programmatically.Instead of blindly splitting code every 1,000 tokens, I would prefer semantic/code-aware chunking.
        Repository
            |
            v
        File Scanner
            |
            v
        Language Parser / AST Parser
            |
            +-- Classes
            +-- Methods
            +-- Interfaces
            +-- Functions
            +-- SQL queries
            +-- Imports
            +-- API calls
            +-- Messaging calls
            |
            v
        Chunk Creation

        For every chunk I would maintain metadata such as:

        File:
        src/payment/PaymentProcessor.cpp

        Module:
        Payment

        Class:
        PaymentProcessor

        Method:
        processPayment()

        Calls:
        SettlementManager
        PaymentRepository

        Database:
        PAYMENT_TXN

        Messaging:
        PAYMENT_QUEUE

        This information can then be stored in:

        Vector database for semantic search
        Graph database for relationships
        Relational/document database for structured metadata

        For a very large codebase, I would likely combine:

        Vector Search
                +
        Dependency Graph
                +
        Structured Metadata

        rather than relying only on embeddings.

- **Architecture Agent** — reconstructs modules, responsibilities, entry points, service interactions, synchronous/asynchronous flows, and shared components.
    **Prompt**: 
            You are an enterprise software architecture analyst.
            Using the retrieved source files and dependency information,
            identify:

            1. Major application modules
            2. Respo
            nsibilities of each module
            3. Entry points
            4. Interfaces between modules
            5. Synchronous calls
            6. Asynchronous communication
            7. Database interactions
            8. External integrations
            9. Batch-processing components
            10. Shared libraries

            Create relationships such as:

            Component A -> calls -> Component B
            Component B -> reads -> TABLE_X
            Component C -> publishes -> QUEUE_Y

            Do not infer relationships unless they are supported by source code.

            Include supporting file/class references for every conclusion.

    
- **Dependency Agent** — builds dependency relationships and identifies coupling, circular dependencies, shared libraries, and migration blockers.
    **Prompt**:
            Analyze the provided source-code relationships and construct a dependency graph. For every component identify: - Which components call it - Which components it calls - Database dependencies - API dependencies - Messaging dependencies - Shared-library dependencies - File-system dependencies - Configuration dependencies Identify: 1. Circular dependencies 2. Highly coupled modules 3. Shared components 4. Potential migration blockers 5. Components that could potentially be isolated Support all findings with source-code evidence.

- **Business Logic Agent** — extracts validations, calculations, conditional rules, status transitions, transaction rules, and special cases.
    **Prompt**:
            You are analyzing legacy enterprise code to reconstruct
            business behavior.

            Analyze the provided code and identify:

            1. Business validations
            2. Business calculations
            3. Conditional processing rules
            4. Eligibility rules
            5. Transaction rules
            6. Status transitions
            7. Error-handling rules
            8. Workflow decisions
            9. Special-case handling
            10. Hard-coded business values

            For every business rule:

            - Explain the rule in simple language.
            - Identify the source file.
            - Identify the class/function.
            - Identify related database tables.
            - Identify dependent systems.

            Do not generate new business rules.

            If the purpose of a rule cannot be determined, mark it UNKNOWN.
- **Database Agent** — identifies tables, queries, stored procedures, transactions, relationships, and read/write patterns.
    **Prompt**:
            Analyze all retrieved database-related code. Identify: 1. Tables 2. Views 3. Stored procedures 4. SQL queries 5. Transactions 6. Database relationships 7. Read/write patterns 8. Database-specific business logic 9. Connection configuration 10. Potential migration dependencies Produce relationships such as: PaymentService -> writes -> PAYMENT_TXN PaymentService -> calls -> SP_SETTLEMENT ReportingModule -> reads -> CUSTOMER_ACCOUNT Include source-code references for all findings.
- **Integration Agent** — discovers REST/SOAP APIs, MQ/Kafka, file transfers, mainframe connections, authentication, and external systems.
    **Prompt**:
                Analyze the provided source code for system integrations. Identify: - REST APIs - SOAP services - Message queues - Kafka or other messaging systems - File transfers - Mainframe connections - Schedulers - Third-party libraries - External databases - Authentication mechanisms For every integration identify: Source Component Destination System Protocol Data format Failure handling Retry handling Configuration Source-code reference
- **Runtime/Test Agent** — determines how the application is built, started, configured, deployed, and tested and establishes the existing behavioral baseline.
    **Prompt**:
                Determine how this application is built, started, configured, tested, and deployed. Analyze: - Build scripts - Startup scripts - Configuration - Environment variables - Dependency files - Deployment descriptors - Containers - Server configuration - CI/CD files - Test commands Generate: 1. Build instructions 2. Local startup instructions 3. Required dependencies 4. Runtime architecture 5. Deployment process If a required step cannot be determined from the repository, mark it UNKNOWN instead of guessing.

Every important conclusion should contain a **source file/class reference**. If the agent cannot prove something from the repository, it should mark it `UNKNOWN` instead of guessing.

## 4. How the Agents Communicate

The agents **do not directly call each other**. Communication is controlled by an **Orchestrator** through a shared **RunContext** and the common **Knowledge Store/Retrieval Layer**.

```text
Discovery → RunContext → Architecture / DB / Business / Integration → RunContext → Dependency → Migration → Implementation → Test/Security
```

The `RunContext` can contain:

```text
repositorySummary | architectureModel | databaseModel | businessRules |
integrations | dependencyGraph | migrationPlan | implementationOutput |
testResults | securityResults
```

Each agent writes a **structured output** into the context. The orchestrator then gives downstream agents only the outputs they require. For example, the Dependency Agent can receive the architecture model, database model, business rules, integration findings, and supporting source references.

Independent agents can execute in parallel:

```text
                    → Architecture Agent →
Retrieval + Context → Database Agent     → RunContext → Dependency Agent
                    → Business Agent     →
                    → Integration Agent  →
```

All agents also use the same retrieval layer. If the Business Logic Agent needs payment validation logic, it retrieves only the relevant payment classes, methods, SQL, and metadata.

If a human corrects an upstream finding, the `RunContext` is updated and affected downstream agents can rerun. This provides **loose coupling, traceability, controlled execution, parallelism, and auditability**.

 “My agents don't directly call each other. The orchestrator manages communication through a shared RunContext. Each agent stores structured output there, and downstream agents receive only the information they depend on. They also share a retrieval layer to fetch relevant code from the knowledge base. This keeps the agents loosely coupled while the orchestrator manages dependencies, retries, approvals, and traceability.”

## 5. Application Knowledge Model and Human Review

The outputs of the discovery agents are consolidated into an **Application Knowledge Model** containing:

```text
Architecture | Modules | Dependencies | Business Rules | Database Mappings |
APIs | Integrations | Runtime Instructions | Tests | Risks | Unknowns
```

This becomes AI-assisted KT/documentation for a system that may have little existing documentation.

For a production application, AI would not independently make migration or deployment decisions. I would introduce approval gates:

```text
AI Discovery → Architecture/Dependency Review → Human Approval → Migration Plan → Human Approval → Implementation → Tests/Security → Human Approval
```

AI accelerates discovery and engineering, while developers remain responsible for architectural and production decisions.

## 6. Incremental Java Migration

Once the system is sufficiently understood, the **Migration Agent** evaluates modules based on coupling, business criticality, dependencies, test coverage, integration complexity, and migration risk.

I would avoid a big-bang rewrite and use the **Strangler Pattern**:

```text
Existing Monolith → Routing Layer → Legacy Modules + New Java/Spring Boot Services
```

Start with a relatively isolated, lower-risk component. For each candidate, identify its upstream/downstream dependencies, database interactions, business rules, APIs/events, security requirements, testing strategy, migration risks, and rollback strategy.

After human approval, an **Implementation Agent** can assist in creating the Java/Spring Boot implementation while preserving the existing behavior.

## 7. Validation and Guardrails

Compilation alone does not prove that a migration is correct. I would compare the new implementation against the legacy behavior:

```text
Same Input → Legacy Result A
           → Java Result B
           → Compare A vs B
```

Validation can include **unit/integration tests, regression tests, contract tests, golden-master testing, parallel runs, shadow traffic, and data reconciliation**.

Important AI guardrails:

- Never invent missing system behavior.
- Every architecture/business conclusion should reference source evidence.
- Mark uncertain information as `UNKNOWN`.
- Do not modify business behavior without approval.
- Do not automatically deploy generated code.
- Protect secrets, certificates, customer data, and sensitive source code.

