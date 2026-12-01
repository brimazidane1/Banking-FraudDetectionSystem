# Digital Banking System --- Fraud Detection & Payment Processing

A learning project that demonstrates a **microservices-based digital
banking system** built with Java and Spring Boot. It explores fund
transfers, rule-based fraud detection, OTP verification, event-driven
communication with Apache Kafka, temporary OTP storage with Redis,
Saga-style compensation, and online payments through Razorpay.

> **Project note:** This is an educational/portfolio project, not a
> production banking platform. Fraud thresholds and transaction flows
> are illustrative. Production use would require stronger security
> controls, operational monitoring, resilience, compliance reviews, and
> thorough testing.

------------------------------------------------------------------------

## Table of Contents

-   [Overview](#overview)
-   [Project Goals](#project-goals)
-   [Main Features](#main-features)
-   [Architecture](#architecture)
-   [Microservices](#microservices)
-   [Fraud Detection Rules](#fraud-detection-rules)
-   [Fund Transfer and OTP Flow](#fund-transfer-and-otp-flow)
-   [Kafka Event Mapping](#kafka-event-mapping)
-   [Redis OTP Storage](#redis-otp-storage)
-   [Transaction State and
    Idempotency](#transaction-state-and-idempotency)
-   [Saga Compensation and Refund](#saga-compensation-and-refund)
-   [Razorpay Payment Flow](#razorpay-payment-flow)
-   [Technology Stack](#technology-stack)
-   [Running the Project](#running-the-project)
-   [Configuration](#configuration)
-   [Testing Scenarios](#testing-scenarios)
-   [Security and Reliability
    Considerations](#security-and-reliability-considerations)
-   [Potential Improvements](#potential-improvements)
-   [Learning Outcomes](#learning-outcomes)
-   [Reference](#reference)

------------------------------------------------------------------------

## Overview

The system models a simplified digital banking workflow in which users
can initiate fund transfers and payments. Transactions are evaluated by
a Fraud Detection Service. Depending on the result, a transaction can
continue directly or require additional OTP verification.

The services communicate asynchronously through Kafka events. Redis is
used by the Transaction Service to store temporary OTP values with an
expiration time (TTL). A compensation flow is used to demonstrate how a
failed or expired verification can be handled in a multi-service
transaction.

The project also demonstrates a payment flow integrated with Razorpay,
including order creation, checkout, and webhook-based payment status
updates.

## Project Goals

-   Explore how a banking-style application can be decomposed into
    Spring Boot microservices.
-   Implement a basic rule-based fraud detection workflow.
-   Understand asynchronous service communication using Apache Kafka.
-   Use Redis for short-lived OTP data.
-   Explore transaction state management and Saga-style compensation.
-   Integrate an external payment gateway using Razorpay Checkout and
    webhooks.
-   Containerize services and supporting infrastructure with Docker
    Compose.
-   Practice deployment concepts using AWS EC2 and Amazon ECR.

## Main Features

-   Fund transfer between accounts.
-   Rule-based fraud screening.
-   OTP verification for transactions that require additional
    verification.
-   Temporary OTP storage using Redis TTL.
-   Kafka-based communication between services.
-   Transaction status management with a `PROCESSING` guard.
-   Compensation/refund handling for applicable failed transaction
    flows.
-   Razorpay order creation and payment webhook handling.
-   Notification events for transaction and payment outcomes.
-   Docker-based local development environment.

------------------------------------------------------------------------

## Architecture

### High-level architecture

``` mermaid
flowchart TB
    Client[Client / Frontend]
    Gateway[API Gateway]

    Transaction[Transaction Service]
    Fraud[Fraud Detection Service]
    Account[Account Service]
    Payment[Payment Service]
    Notification[Notification Service]

    Kafka[(Apache Kafka)]
    Redis[(Redis)]
    Razorpay[Razorpay]

    Client --> Gateway

    Gateway --> Transaction
    Gateway --> Account
    Gateway --> Payment

    Transaction <--> Redis
    Transaction --> Kafka
    Kafka --> Fraud
    Fraud --> Kafka
    Kafka --> Transaction
    Kafka --> Account
    Kafka --> Notification

    Payment --> Razorpay
    Razorpay -->|Webhook| Payment
    Payment --> Kafka
    Kafka --> Notification
```

The diagram shows the main responsibilities and event-driven
relationships. It is a conceptual overview; exact synchronous API routes
and deployment topology depend on the project configuration.

### Service communication

The project uses two communication styles:

-   **Synchronous HTTP communication** for client-facing requests and
    service operations that need an immediate response.
-   **Asynchronous Kafka events** for transaction lifecycle
    notifications and communication between services.

Kafka events decouple producers from consumers. A producer does not need
to call every consumer directly; it publishes an event to a topic, and
subscribed services process that event independently.

------------------------------------------------------------------------

## Microservices

  -----------------------------------------------------------------------
  Service                             Responsibility
  ----------------------------------- -----------------------------------
  **API Gateway**                     Provides a common entry point and
                                      routes client requests to backend
                                      services.

  **Transaction Service**             Handles fund transfer requests,
                                      transaction processing, OTP
                                      generation and verification, and
                                      transaction outcome events.

  **Fraud Detection Service**         Evaluates transaction activity
                                      using configurable fraud indicators
                                      and publishes the screening result.

  **Account Service**                 Handles account-related operations
                                      and processes relevant transaction
                                      outcome events, including
                                      completion and fraud-related
                                      events.

  **Payment Service**                 Creates Razorpay orders, tracks
                                      payment records, handles payment
                                      webhooks, and publishes payment
                                      outcome events.

  **Notification Service**            Consumes notification-related
                                      events, such as OTP generation,
                                      transaction outcomes, and payment
                                      outcomes.
  -----------------------------------------------------------------------

**OTP is handled inside the Transaction Service.** It is not a separate
microservice in this project. Redis is used as temporary storage for OTP
values.

------------------------------------------------------------------------

## Fraud Detection Rules

The Fraud Detection Service demonstrates three basic indicators that can
mark a transaction as suspicious.

### 1. Velocity Check

Checks how many transactions a user initiates within a defined time
window.

Illustrative thresholds:

  -----------------------------------------------------------------------
  Example threshold                   Meaning
  ----------------------------------- -----------------------------------
  5 transactions/minute               A relatively sensitive threshold

  10 transactions/minute              A higher activity threshold

  20 transactions/minute              An example of unusually high
                                      transaction frequency
  -----------------------------------------------------------------------

The actual threshold should be configurable and tuned using historical
data and risk requirements.

### 2. Average Transaction Amount

Compares the current transaction amount with the user's historical
average transaction amount.

Illustrative examples:

-   Current transaction is 3 times the user's average.
-   Current transaction is 4 times the user's average.
-   Current transaction is 6 times the user's average.

A large deviation can be treated as a risk indicator and may trigger
additional verification.

### 3. Balance Check

Checks whether the transaction amount consumes a large proportion of the
available account balance.

For example, a transaction that uses around 90% of the available balance
may be treated as suspicious, depending on the configured rule.

### Important distinction

These checks are **risk indicators**, not proof of fraud. A real fraud
detection platform would typically use more signals, historical
patterns, risk scoring, false-positive analysis, customer behavior, and
human or automated review policies.

------------------------------------------------------------------------

## Fund Transfer and OTP Flow

The following flow describes the main transaction screening and
verification path.

``` mermaid
sequenceDiagram
    actor User
    participant TS as Transaction Service
    participant Kafka
    participant FDS as Fraud Detection Service
    participant Redis
    participant NS as Notification Service
    participant AS as Account Service

    User->>TS: Initiate fund transfer
    TS->>TS: Validate request and transaction state
    TS->>Kafka: Publish transaction.initiated
    Kafka->>FDS: Consume transaction.initiated

    FDS->>FDS: Evaluate fraud indicators

    alt Transaction requires verification
        FDS->>Kafka: Publish verification.required
        Kafka->>TS: Consume verification.required
        TS->>TS: Generate OTP
        TS->>Redis: Store OTP with TTL
        TS->>Kafka: Publish transaction.otp.generated
        Kafka->>NS: Consume transaction.otp.generated
        NS-->>User: Deliver OTP through configured channel
        User->>TS: Submit OTP
        TS->>Redis: Retrieve and validate OTP

        alt OTP is valid
            TS->>TS: Continue transaction processing
            TS->>Kafka: Publish transaction.completed
            Kafka->>AS: Consume transaction.completed
            Kafka->>NS: Consume transaction.completed
        else OTP is expired or unavailable
            TS->>TS: Start applicable compensation flow
            TS->>TS: Mark transaction FLAGGED
            TS->>Kafka: Publish transaction.refunded
            Kafka->>NS: Consume transaction.refunded
        end

    else Transaction passes screening
        FDS->>Kafka: Publish fraud.check.clean
        Kafka->>TS: Consume fraud.check.clean
        TS->>TS: Continue transaction processing
        TS->>Kafka: Publish transaction.completed
        Kafka->>AS: Consume transaction.completed
        Kafka->>NS: Consume transaction.completed
    end
```

The diagram is a conceptual view of the workflow. Exact persistence
operations and account debit/credit ordering should be verified against
the implementation.

### OTP verification behavior

-   The Transaction Service generates the OTP when verification is
    required.
-   The OTP is stored temporarily in Redis with a TTL.
-   The Transaction Service validates the submitted OTP.
-   If the OTP is no longer available (for example, Redis returns `null`
    after expiration), the flow can trigger compensation/refund handling
    and mark the transaction as `FLAGGED`.
-   An incorrect OTP can follow the configured failure policy. Account
    blocking and refund behavior should only be considered implemented
    if those actions are present in the code.

------------------------------------------------------------------------

## Kafka Event Mapping

Kafka is used to publish transaction and payment lifecycle events.

  ---------------------------------------------------------------------------------------
  Topic                         Producer          Consumer(s)       Purpose
  ----------------------------- ----------------- ----------------- ---------------------
  `transaction.initiated`       Transaction       Fraud Detection   Starts fraud
                                Service           Service           screening for a
                                                                    transaction.

  `verification.required`       Fraud Detection   Transaction       Requests additional
                                Service           Service           verification.

  `fraud.check.clean`           Fraud Detection   Transaction       Indicates that the
                                Service           Service           transaction passed
                                                                    the configured
                                                                    screening rules.

  `transaction.otp.generated`   Transaction       Notification      Triggers OTP
                                Service           Service           notification
                                                                    delivery.

  `transaction.completed`       Transaction       Account Service,  Announces a completed
                                Service           Notification      transaction.
                                                  Service           

  `fraud.detected`              Transaction       Account Service,  Announces a
                                Service           Notification      fraud-related
                                                  Service           transaction outcome.

  `transaction.refunded`        Transaction       Notification      Announces a
                                Service           Service           transaction
                                                                    refund/compensation
                                                                    outcome.

  `payment.completed`           Payment Service   Notification      Announces successful
                                                  Service           payment.

  `payment.failed`              Payment Service   Notification      Announces failed
                                                  Service           payment.
  ---------------------------------------------------------------------------------------

**Event ownership matters:** in this project's event mapping,
`fraud.detected` is published by the Transaction Service, not directly
by the Fraud Detection Service. The Fraud Detection Service publishes
`verification.required` or `fraud.check.clean` after its screening
result.

### Event-driven design considerations

For a robust implementation, event consumers should be designed to
handle:

-   Duplicate event delivery.
-   Retry and transient failures.
-   Events arriving later than expected.
-   Failed message processing and dead-letter handling.
-   Schema evolution and backward compatibility.

Kafka delivery should not be assumed to provide end-to-end exactly-once
business processing by itself.

------------------------------------------------------------------------

## Redis OTP Storage

Redis stores temporary OTP values so that they expire automatically
after the configured TTL.

Conceptual example:

``` text
Key: transaction:otp:<transactionId>
Value: <generated-otp>
TTL: <configured-expiration-time>
```

The Transaction Service is responsible for generating, storing,
retrieving, and validating OTP values.

### Why Redis?

-   Fast read/write access for short-lived values.
-   Built-in key expiration using TTL.
-   Keeps temporary OTP data separate from long-term transaction
    records.

### Expiration handling

If the OTP key has expired, Redis no longer returns the OTP value. The
Transaction Service can then reject verification and trigger the
configured failure or compensation path.

For production, OTP values should be protected appropriately,
rate-limited, and never written to application logs in plaintext.

------------------------------------------------------------------------

## Transaction State and Idempotency

The project uses a `PROCESSING` transaction state as a guard to help
prevent the same transaction from being processed concurrently or more
than once in the intended flow.

A simplified lifecycle may look like:

``` mermaid
stateDiagram-v2
    [*] --> PROCESSING
    PROCESSING --> COMPLETED: Successful processing
    PROCESSING --> FLAGGED: Verification expired / suspicious outcome
    PROCESSING --> FAILED: Processing failure
    FLAGGED --> REFUNDED: Compensation completed
    FAILED --> REFUNDED: Refund applicable
    COMPLETED --> [*]
    REFUNDED --> [*]
```

The exact state transitions should match the implementation's
transaction entity and business rules.

### Idempotency considerations

A `PROCESSING` state guard is useful, but it is **not a complete
exactly-once guarantee**.

For stronger protection, consider:

-   A unique idempotency key for each client transaction request.
-   Atomic database state transitions.
-   Unique constraints for transaction identifiers.
-   Idempotent Kafka consumers that record processed event IDs.
-   Duplicate-safe refund and compensation operations.

These measures help prevent duplicate transfers, repeated balance
updates, and multiple refunds when requests or events are retried.

------------------------------------------------------------------------

## Saga Compensation and Refund

A fund transfer can involve multiple services and state changes. If a
later step fails, the system may need compensating actions rather than a
traditional database rollback across all services.

The project demonstrates a Saga-style compensation concept for
applicable failed or expired verification flows.

``` mermaid
flowchart TD
    Start[Transaction initiated]
    Debit[Sender debit / transfer processing]
    Credit[Receiver credit]
    Verify[Verification result]
    Success[Transaction completed]
    Failure[Failure or expired OTP]
    Compensate[Execute compensation]
    Refund[Restore sender balance / reverse applicable credit]
    Flag[Update transaction status]

    Start --> Debit
    Debit --> Credit
    Credit --> Verify
    Verify -->|Valid| Success
    Verify -->|Expired or failed| Failure
    Failure --> Compensate
    Compensate --> Refund
    Refund --> Flag
```

The compensation sequence must reflect which steps have actually
completed. For example, reversing a receiver credit is only appropriate
if that credit was already applied.

### Important reliability requirements

-   Compensation must be idempotent.
-   Each compensation action should be traceable to the original
    transaction.
-   Balance changes should be atomic within the owning service.
-   A failed compensation should be retryable and observable.
-   The transaction should not be marked fully refunded until the
    required compensating actions have succeeded.

A Saga is a sequence of local transactions and compensating actions; it
is not a distributed ACID rollback.

------------------------------------------------------------------------

## Razorpay Payment Flow

The Payment Service demonstrates an external payment flow using
Razorpay.

``` mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant PS as Payment Service
    participant Razorpay
    participant Kafka
    participant NS as Notification Service

    User->>Frontend: Start payment
    Frontend->>PS: Request payment order
    PS->>Razorpay: Create order
    Razorpay-->>PS: Order details
    PS-->>Frontend: Return checkout details
    Frontend->>Razorpay: Open Razorpay Checkout
    User->>Razorpay: Complete payment

    Razorpay->>PS: Send payment webhook
    PS->>PS: Verify webhook and update payment record

    alt Payment successful
        PS->>Kafka: Publish payment.completed
        Kafka->>NS: Consume payment.completed
    else Payment failed
        PS->>Kafka: Publish payment.failed
        Kafka->>NS: Consume payment.failed
    end
```

### Flow summary

1.  The frontend requests a payment order from the Payment Service.
2.  The Payment Service creates an order with Razorpay.
3.  Razorpay returns order details.
4.  The frontend opens Razorpay Checkout.
5.  The customer completes or fails the payment.
6.  Razorpay sends a webhook to the Payment Service.
7.  The Payment Service updates the payment record and publishes the
    appropriate Kafka event.
8.  The Notification Service consumes the event.

### Webhook handling

A production-grade webhook handler should:

-   Verify the webhook signature using the configured Razorpay secret.
-   Validate the event and payment/order identifiers.
-   Handle duplicate webhook deliveries idempotently.
-   Avoid trusting a frontend success callback as the sole proof of
    payment.
-   Persist the payment state before publishing the corresponding event,
    using a reliable event-publishing pattern where needed.

Only treat these controls as implemented if they are present in the
actual source code.

------------------------------------------------------------------------

## Technology Stack

  Category                      Technology
  ----------------------------- ------------------------
  Programming Language          Java
  Backend Framework             Spring Boot
  Architecture                  Microservices
  API Communication             REST API
  Messaging                     Apache Kafka
  Temporary Data Store          Redis
  Payment Gateway               Razorpay
  Containerization              Docker, Docker Compose
  Cloud / Deployment Learning   AWS EC2, Amazon ECR

The exact Java, Spring Boot, Kafka, Redis, and dependency versions
should be taken from the project's `pom.xml` and configuration files.

------------------------------------------------------------------------

## Running the Project

The exact startup commands, service ports, and environment variable
names depend on the repository's Docker Compose and Spring
configuration. The following is a general checklist rather than a
verified command sequence.

### Prerequisites

-   Java version compatible with the project.
-   Maven (or the Maven wrapper included in the repository).
-   Docker Engine and Docker Compose.
-   Access to the configured Kafka and Redis instances.
-   Razorpay test credentials if exercising the payment flow.

### General startup sequence

1.  Clone the repository.
2.  Review the root `pom.xml` and each service's configuration.
3.  Configure required environment variables.
4.  Start infrastructure dependencies such as Kafka and Redis using the
    repository's Docker Compose configuration.
5.  Start the Spring Boot services using the project's documented
    commands.
6.  Start the frontend, if it is maintained separately.
7.  Exercise the transaction and payment flows using the available API
    requests or frontend.

Example commands, if supported by the repository:

``` bash
# Clone the repository
git clone <your-repository-url>

# Enter the project directory
cd <project-directory>

# Inspect available Docker Compose services
docker compose config --services

# Start infrastructure/services defined by Compose
docker compose up -d

# Build a Maven project (use the command appropriate to the repository)
./mvnw clean package
```

On Windows, use `mvnw.cmd` if the repository includes the Maven wrapper.
Do not assume the root directory is a single Maven module if the project
uses separate service modules.

------------------------------------------------------------------------

## Configuration

Keep credentials and secrets outside source control. Use environment
variables or a secrets manager for sensitive configuration.

Typical values that may be needed include:

``` properties
# Examples only — use the exact property names from your application configuration.

# Database connection
# SPRING_DATASOURCE_URL=
# SPRING_DATASOURCE_USERNAME=
# SPRING_DATASOURCE_PASSWORD=

# Kafka
# SPRING_KAFKA_BOOTSTRAP_SERVERS=

# Redis
# SPRING_DATA_REDIS_HOST=
# SPRING_DATA_REDIS_PORT=

# Razorpay
# RAZORPAY_KEY_ID=
# RAZORPAY_KEY_SECRET=
# RAZORPAY_WEBHOOK_SECRET=
```

Do not commit real credentials, API keys, webhook secrets, or production
connection strings to Git.

------------------------------------------------------------------------

## Testing Scenarios

The following scenarios are useful for validating the intended behavior.
They are a test checklist, not a claim that every case has already been
automated or passed.

  -----------------------------------------------------------------------
  Area                    Scenario                Expected behavior
  ----------------------- ----------------------- -----------------------
  Fund transfer           Valid transfer request  Transaction enters the
                                                  expected processing
                                                  flow.

  Fraud screening         Transaction exceeds the Transaction is marked
                          velocity threshold      for the configured
                                                  additional verification
                                                  or risk handling.

  Fraud screening         Amount is unusually     Risk rule is triggered
                          high compared with      according to
                          historical average      configuration.

  Fraud screening         Transaction consumes a  Balance-related risk
                          high proportion of      rule is triggered
                          available balance       according to
                                                  configuration.

  Clean transaction       No configured fraud     Fraud Detection Service
                          indicator is triggered  publishes
                                                  `fraud.check.clean`.

  OTP                     Correct OTP before      Verification succeeds
                          expiration              and processing
                                                  continues.

  OTP                     OTP has expired         Verification is
                                                  rejected and configured
                                                  compensation handling
                                                  begins.

  OTP                     Incorrect OTP           Configured
                                                  invalid-attempt policy
                                                  is applied.

  Kafka                   Duplicate event is      Consumer should avoid
                          delivered               repeating the same
                                                  business operation.

  Transaction             Duplicate request is    Idempotency/state guard
                          submitted               should prevent
                                                  unintended duplicate
                                                  processing.

  Compensation            Refund event or         Sender refund or other
                          operation is retried    compensation must not
                                                  be applied twice.

  Payment                 Successful Razorpay     Payment record is
                          payment                 updated and
                                                  `payment.completed` is
                                                  published.

  Payment                 Failed Razorpay payment Payment record is
                                                  updated and
                                                  `payment.failed` is
                                                  published.

  Webhook                 Duplicate webhook is    Payment status and
                          received                downstream actions
                                                  remain consistent.

  Webhook                 Invalid signature       Webhook is rejected.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Security and Reliability Considerations

This project is intended for learning. A real financial system would
need substantially more controls, including:

-   Authentication and authorization for every sensitive operation.
-   Strong account ownership checks and transaction limits.
-   Secure OTP generation, storage, expiration, and attempt throttling.
-   Encryption in transit and at rest.
-   Secret management rather than hard-coded credentials.
-   Razorpay webhook signature verification.
-   Idempotent transaction and event processing.
-   Database constraints and atomic balance updates.
-   Kafka retry policies, dead-letter topics, and observability.
-   Structured logs, metrics, tracing, and audit trails.
-   Fraud rule governance, monitoring, and false-positive management.
-   Reconciliation processes for payments and account balances.

Never log passwords, access tokens, API secrets, full OTP values, or
sensitive payment information.

------------------------------------------------------------------------

## Potential Improvements

Possible next steps for this project include:

1.  **Persistent conversation and transaction data:** use durable
    database storage and define retention policies.
2.  **Stronger idempotency:** implement unique request keys and
    idempotent Kafka consumers.
3.  **Transactional Outbox:** persist business changes and outgoing
    events reliably before publishing to Kafka.
4.  **Saga orchestration:** make compensation steps explicit,
    observable, retryable, and duplicate-safe.
5.  **Fraud risk scoring:** combine multiple indicators into a
    configurable risk score instead of relying on isolated thresholds.
6.  **Resilience:** add timeouts, retry policies, circuit breakers, and
    graceful degradation.
7.  **Observability:** introduce centralized logs, metrics, distributed
    tracing, and correlation IDs.
8.  **Security hardening:** add authentication, authorization, rate
    limiting, secure secret storage, and audit trails.
9.  **Automated testing:** add unit, integration, and end-to-end tests
    for transaction, Kafka, Redis, and payment flows.
10. **Cloud deployment:** document reproducible deployment of container
    images to AWS ECR and runtime services on AWS EC2.

------------------------------------------------------------------------

## Learning Outcomes

Through this project, the main topics explored include:

-   Designing and organizing Spring Boot microservices.
-   Building REST-based backend services.
-   Applying rule-based fraud screening to transaction workflows.
-   Using Kafka topics for asynchronous event-driven communication.
-   Using Redis TTL for temporary OTP storage.
-   Managing transaction lifecycle states.
-   Understanding Saga-style compensation in distributed workflows.
-   Integrating Razorpay Checkout and webhook-based payment updates.
-   Containerizing services with Docker and Docker Compose.
-   Exploring cloud deployment workflows with AWS.

------------------------------------------------------------------------

## Reference

Project learning reference:

**Full Project: How Banks Detect Fraud \| Digital Banking System \|
Spring Boot + Kafka + Redis + SAGA**\
By Yeshendra Dhaker

https://www.youtube.com/watch?v=7Upc4iCsSh4

------------------------------------------------------------------------

## Disclaimer

This repository is for educational and portfolio purposes only. It is
not intended for handling real funds, real banking credentials,
production customer data, or live financial transactions. Any production
deployment would require a comprehensive security, reliability,
compliance, and financial correctness review.
