## Index

- [Social Coding and Pair Programming](#social-coding-and-pair-programming)
- [Git Feature Branch Workflow](#git-feature-branch-workflow)
- [Working in Small Batches and Single Piece Flow](#working-in-small-batches-and-single-piece-flow)
- [Minimum Viable Product (MVP) in DevOps](#minimum-viable-product-mvp-in-devops)
- [Test-Driven Development (TDD)](#test-driven-development-tdd)
- [Behavior Driven Development (BDD)](#behavior-driven-development-bdd)
- [Benefits of BDD](#benefits-of-bdd)
- [Cloud Native Microservices](#cloud-native-microservices)
- [Designing for Failure](#designing-for-failure)

---

# Social Coding and Pair Programming

## Social Coding Principles
- Social coding is like "Open Source for Inner Source," where internal projects use public repositories to encourage contributions from all team members.
- It solves the problem of code reuse by making repositories public, allowing developers to fork, contribute, and collaborate rather than reinventing existing code.

## How Social Coding Works
- Developers discuss new features with repository owners, fork the repo, create branches, and submit pull requests for review and merging.
- Repository owners maintain control over contributions, ensuring quality through reviews and test coverage requirements.

## Pair Programming Benefits
- Pair programming involves two programmers sharing one workstation, alternating roles between:
  - **Driver:** The programmer typing the code.
  - **Navigator:** The programmer reviewing, guiding, and thinking ahead.
- Benefits include:
  - Higher code quality by catching defects early.
  - Skill transfer between junior and senior developers.
  - Broader understanding of the codebase among team members.

---

# Git Feature Branch Workflow

## Repository Guidelines
- Create a repository for every component or microservice.
- Avoid mono repos (multiple microservices in one repo) for production code.
- Keep repositories focused to avoid unnecessary code checkout.

## Branching Strategy
- Create a new branch for every issue or feature.
- Avoid long-lived branches or a shared "development" branch.
- Use only two types of branches: `master` and feature branches.
- Delete feature branches after merging.

## Pull Requests
- Use pull requests to merge code into `master`.
- Never merge your own pull request.
- Have someone else review and merge your pull request.
- Pull requests enable code review and maintain code quality.

---

# Working in Small Batches and Single Piece Flow

## Key Concepts
- **Working in small batches** comes from Lean Manufacturing.
- Enables **fast feedback** to learn quickly from decisions.
- Useful when testing hypotheses to avoid going too far without validation.
- Minimizes waste by avoiding development of unwanted features.
- Large batches delay feedback, causing potential waste and slow response.

## Example: Mailing Brochures
- Task: Mail 1000 brochures with steps: fold, insert, seal, stamp.
- Each step takes ~6 seconds (10 steps per minute).

### Large Batch (50 brochures per batch)
- Folding 50 brochures: 5 minutes
- Inserting: 5 more minutes (total 10 minutes)
- Sealing: 5 more minutes (total 15 minutes)
- Stamping: 1 more minute (total 16 minutes)
- First finished product ready after 16 minutes.
- Feedback delay: If error (e.g., no glue, typo), discovered after 11+ minutes.
- Wasteful if errors occur.

### Small Batch (Single Piece Flow)
- Process one brochure through all steps before next.
- First finished product ready in ~24 seconds.
- Feedback delay: Errors found within 18-24 seconds.
- Enables quick pivot and reduces waste.

## Benefits of Small Batches
- Faster feedback loops.
- Supports DevOps practices like Continuous Integration and Continuous Delivery.
- Helps deliver useful increments quickly.
- Features should be small enough to complete in a week or less.
- Avoid large features that take multiple sprints.

## How to Assess Batch Size
- Check backlog story sizes.
- Can features be released frequently?
- Are features completed within a sprint?
- Large features causing delays indicate batches are too large.

---

# Minimum Viable Product (MVP) in DevOps

- MVP is the minimal effort to test a value hypothesis and gain learning, not just the first phase or beta of a project.
- Focuses on learning from feedback to decide whether to **pivot** (change direction) or **persevere** (continue).

## Examples of MVP Approaches
- **Poor MVP example:** Delivering parts of a car (wheel, chassis) without useful feedback, resulting in a final product that may not meet customer needs.
- **Effective MVP example:** Starting with a skateboard to test color and steering, then iteratively improving based on customer feedback, leading to a product closer to what the customer truly wants.

## Purpose and Value of MVP in DevOps
- MVP is a tool for experimentation and learning about the value proposition with customers.
- Failure in MVP is acceptable as it leads to understanding and informs the next steps.
- The goal is to deliver what the customer really wants through iterative and interactive development.

---

# Test-Driven Development (TDD)

## What is TDD?
- Write test cases before code.
- Tests define desired code behavior.
- Keeps focus on code purpose and client needs.

## Benefits of TDD
- Ensures API/code usability from caller's view.
- Prevents design issues by planning tests first.
- Saves debugging time later.

## Common Excuses & Responses
- "Code works": Tests verify future changes.
- "No broken code": External updates can break code.
- "No time": Testing saves time overall.

## Red, Green, Refactor Workflow
1. Write failing test (Red).
2. Write code to pass test (Green).
3. Refactor code for quality.
4. Repeat.

## TDD Importance in DevOps
- Speeds development with quick feedback.
- Enables confident refactoring.
- Essential for automated CI/CD pipelines.
- Prevents bugs in production.

---

# Behavior Driven Development (BDD)

## Key Concepts
- BDD focuses on the **behavior of the system from the outside in**.
- Different from Test Driven Development (TDD), which focuses on internal workings.
- BDD is great for **integration testing** to ensure components work together.
- Implements behaviors that contribute directly to **business outcomes**.
- Uses a **single notation** accessible to domain experts, testers, developers, and customers.
- Improves communication across the team.

## BDD vs TDD
| Aspect               | BDD                              | TDD                              |
|----------------------|----------------------------------|----------------------------------|
| Focus                | Behavior from outside in         | Functions from inside out        |
| Goal                 | Build the right thing            | Build the thing right            |
| Ensures              | Right capabilities and behaviors | Each feature performs correctly  |

## Workflow
1. Developers, testers, customers collaborate to explore the problem domain.
2. Produce concrete examples describing desired behavior.
3. Document behaviors using **Gherkin language**.
4. Use BDD tools (e.g., Behave, jBehave, Cucumber) to run examples as automated acceptance tests.
5. One document serves as both specification and tests.

## Gherkin Syntax
- Uses natural language with keywords:
  - **Given**: Context or precondition.
  - **When**: Event or action.
  - **Then**: Testable outcome or behavior.
  - **And**: Continuations for context, events, or outcomes.

# Benefits of BDD
- Better team communication  
- Simple, shared language  
- Auto-generated documentation  
- Higher code quality  
- Early test automation

---

# Cloud Native Microservices

## Cloud Native Microservices Architecture
- Applications are designed as collections of small, independent microservices.
- Each microservice focuses on a specific business domain (e.g., drivers, payments, trip management).
- Microservices communicate via REST APIs.
- No sharing of databases between services to maintain loose coupling.

## Stateless Microservices and Scalability
- Microservices are stateless: they do not maintain hidden state internally.
- State is stored in separate databases or persistent object stores.
- Enables resilience and horizontal scaling by deploying multiple instances independently.
- Allows scaling of individual services based on demand.

## Comparison: Monolithic vs. Microservices
- Monolithic applications deploy all components together.
- Microservices allow independent deployment and scaling.
- Each microservice manages its own database.
- Communication between services is through APIs, reducing the need for coordination between teams.

---

# Designing for Failure

- Microservices have many moving parts; services may be slow or unavailable occasionally.
- Failure is inevitable; focus on detecting failure and recovering quickly.
- Shift from "mean time to failure" to "mean time to recovery."

## Patterns for Resilience

### 1. Retry Pattern
- Automatically retry failed operations.
- Use exponential backoff to avoid overwhelming services.
- Example: Wait 1s, then 2s, then 4s, etc., between retries.

### 2. Circuit Breaker Pattern
- Prevent cascading failures by monitoring failure rates.
- Trips open when failures exceed a threshold, blocking calls temporarily.
- After a timeout, enters half-open state to test service recovery.
- Closes again if service recovers.

### 3. Bulkhead Pattern
- Isolate failures using separate thread pools.
- Limits scope of failure to preserve other functionalities.
- Named after ship bulkheads that prevent flooding from sinking the ship.

## Chaos Engineering
- Deliberately induce failures to test system resilience.
- Example: Netflix's Chaos Monkey randomly kills instances to verify recovery.

---