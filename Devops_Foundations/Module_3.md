## Index

- [Taylorism - Working in Silos](#taylorism---working-in-silos)
- [Software Engineering vs Civil Engineering](#software-engineering-vs-civil-engineering)
- [Required DevOps Behaviors](#required-devops-behaviors)
- [Infrastructure as Code, Ephemeral Infrastructure, and Immutable Delivery](#infrastructure-as-code-ephemeral-infrastructure-and-immutable-delivery)
- [CI/CD](#cicd)

---

# Taylorism - Working in Silos

## Key Concepts
- Originated by Frederick Winslow Taylor (1911) for factory assembly lines.
- Command-and-control management style.
- Work divided into independent functional silos.
- Decision-making separated from work; managers plan, workers execute.
- Causes handoffs between silos, leading to mistakes, bottlenecks, and delays.

## Why Taylorism Doesn't Fit Software Development
- Software development is knowledge work and craftwork, not factory work.
- Software parts often don't exist beforehand; code is bespoke.
- Tooling up assembly lines for one-off software doesn't make sense.
- Requires creativity and collaboration, not rigid task separation.

---

# Software Engineering vs Civil Engineering

## Key Differences
- Civil engineering: linear process (design → build → maintain)
- Software development: continuous change and updates

## Problems with Project Model
- Teams move on after project completion
- Lack of ownership and ongoing maintenance challenges

---

# Required DevOps Behaviors

- Break down organizational silos to foster shared ownership and high collaboration.
- Embrace change by managing small changes and using Infrastructure as Code for repeatable builds.
- Shift from manual processes to automated self-service and establish fast, data-driven feedback loops for continuous improvement.

---

# Infrastructure as Code, Ephemeral Infrastructure, and Immutable Delivery

## Infrastructure as Code (IaC)
- Practice of describing infrastructure in executable textual format (code), not just documentation.
- Use configuration management tools like Ansible, Puppet, Chef.
- Automate installation and configuration of systems, devices, software, users.
- Store IaC scripts in version control for history and collaboration.
- Tools supporting IaC: Docker, Vagrant, Terraform, Kubernetes.
- Prevents server drift (uncontrolled changes causing failures).

## Servers: Cattle, Not Pets
- Treat servers like cattle: replace when failing, don't hand-craft or fix manually.
- Avoid manual changes; use automation to recreate servers identically.
- Infrastructure is ephemeral: created on demand, destroyed when not needed.
- Example: Test environments can be spun up in minutes and discarded after use.

## Ephemeral Infrastructure
- Infrastructure exists only as long as needed.
- Enables parallel infrastructure deployment for zero downtime updates.
- New version deployed on parallel infrastructure, then switched to production.

## Immutable Delivery via Containers
- Docker packages applications and dependencies into containers.
- Dockerfiles define how to build images consistently.
- Containers run identically across environments (developer laptop to production).
- Supports rolling updates with immediate rollback.
- Do not patch running containers; update the image and redeploy.
- Containers are immutable: replace faulty containers with new ones from updated images.

---

# CI/CD

## Definitions
- **Continuous Integration (CI):** Process of continuously building, testing, and integrating every developer change into the master branch after tests pass. Result: potentially deployable code.
  
- **Continuous Delivery (CD):** Practices ensuring code can be rapidly and safely deployed to production-like environments (e.g., staging, test). Not necessarily deployed to production immediately.

## Traditional Development vs CI
- Traditional:  
  - Long-lived development branches  
  - Periodic merges to release branch causing conflicts  
  - Builds run periodically (e.g., nightly)  
  - Risk of long merge conflicts and breakage

- CI Approach:  
  - Frequent integration (daily if possible)  
  - Short-lived feature branches merged into master after completion  
  - Automated build and testing on each merge  
  - Branch deleted after merge, new branch created for next feature

## Automation in CI
- CI tools (e.g., Jenkins, Travis CI, GitHub Actions) monitor version control for changes  
- Automatically build and run tests on pull requests  
- Tests must pass before merging  
- Master branch should always be deployable

## CI/CD Pipeline Components
- **Code Repository:** Hosts and manages source code.
- **Build Server:** Builds application from source code (e.g., Travis CI, GitHub Actions).
- **Integration Server/Orchestrator:** Automates build and tests (e.g., IBM Cloud Continuous Delivery).
- **Artifact Repository:** Stores tested binaries/artifacts (e.g., jar, war, Docker images).
- **Deployment Automation Tool:** Automates deployment configuration.

## CI/CD Pipeline Flow
- CI covers: Plan, Code, Build, Test.
- CD covers: Release, Deploy, Operate.
- CI feeds CD; both cycles support each other.

## Five Key Principles of Continuous Delivery
1. **Built-in Quality:** Automated checks ensure high code quality.
2. **Work in Small Batches:** Smaller changes reduce risk and simplify testing.
3. **Automate Repetitive Tasks:** Computers handle automation; humans focus on problem-solving.
4. **Continuous Improvement:** Measure and act on actionable metrics.
5. **Everyone is Responsible:** Shared responsibility for fixing broken builds.

## Continuous Deployment
- Automated deployment directly to production.
- Extends continuous delivery by automating production deployment.

> ![CI_CD.png](../Intro/CI_CD.png)

## Managing Risk in DevOps
- Increase rate of change rather than avoid change.
- Deploy early and often to build muscle memory.
- Deploy to multiple environments before production (dev, test, staging, pre-prod).
- Automate deployment to ensure consistency and reduce human error.
- Decouple deployment from activation using feature flags.
- Use blue-green deployments and canary testing for gradual rollout.
- Aim for zero downtime deployments.

---