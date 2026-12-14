## Index

- [DevOps – Introduction](#devops--introduction)
- [DevOps – Essential Characteristics](#devops--essential-characteristics)
- [Traditional Waterfall Model](#traditional-waterfall-model)
- [Agile Development and Its Evolution into DevOps](#agile-development-and-its-evolution-into-devops)
- [Devops - History](#devops---history)

---

# DevOps – Introduction

## What is DevOps?
- **DevOps = Development + Operations.**
- Practice of Dev and Ops engineers working together throughout the software development lifecycle.
- Uses **Lean and Agile principles** to deliver software rapidly and continuously.
- Often described as **“Agile for Ops.”**

## Origin
- The term **Development Operations** was coined by **Patrick Debois in 2009**.
- It extends Agile principles to Operations and encourages Dev and Ops to work towards a common goal.

## Essential Characteristics
1. **Collaboration culture:** Openness, trust, transparency, and shared goals.
2. **Application design:** Use designs such as microservices so individual services can be deployed independently.
3. **Automation:** Makes delivery faster and more consistent; helps manage deployment of many microservices.
4. **Dynamic infrastructure:** A software-defined, programmable platform where environments can be provisioned when needed.

## What DevOps Is Not
- Not merely Dev and Ops communicating while remaining in silos.
- Not a separate team that alone makes an organization DevOps-oriented.
- Not a tool; tools support DevOps but do not create its culture.
- Not a one-size-fits-all strategy; implementation depends on the business and its delivery model.
- Not just Operations automation.

## Key Takeaway
**DevOps is a cultural change:** Development and Operations work together throughout the entire lifecycle, with shared responsibility and measurements, to deliver software rapidly and continuously.

---

# DevOps – Essential Characteristics

## 1. Goal: Agility
- Enable smart experimentation.
- Move into the market with **maximum velocity and minimum risk**.
- Gain quick, valuable customer feedback.
- Continuously improve the value and quality delivered to customers.

## 2. Three Pillars of Agility

| Pillar | Essential characteristics |
|---|---|
| **DevOps** | Cultural change, automated pipelines, Infrastructure as Code (IaC), immutable infrastructure |
| **Microservices** | Loosely coupled services, REST API communication, resilience to failure, fail-fast testing |
| **Containers** | Developer-centric environments, portability, fast startup, ephemeral runtimes |

**Combined effect (“Perfect Storm”):**
- DevOps provides speed and agility.
- Microservices enable small deployments.
- Containers provide ephemeral runtimes and fast startup.

**Ephemeral runtime:** When a container fails, replace it with a new one rather than repairing the existing container.

## 3. Evolution of Applications

| Stage | Development model | Application architecture | Infrastructure |
|---|---|---|---|
| Traditional | Waterfall | Monolithic applications | Physical servers |
| Intermediate | Agile | Service-Oriented Architecture (SOA) | Virtual machines |
| Modern | DevOps | Microservices | Immutable containers |

The evolution was incremental: monoliths were divided into services, and later into smaller microservices deployed in containers.

## 4. Three Dimensions of DevOps
1. **Culture:** Shared responsibility, openness, transparency, respect and faster feedback.
2. **Methods:** Ways of thinking and working, including small batches, test-driven development (TDD) and behavior-driven development (BDD).
3. **Tools:** Technologies that support automation and delivery.

**Key point:** Culture is the most important dimension. Tools and methods matter, but tools alone cannot create a DevOps culture.

## 5. How to Change DevOps Culture
Culture change must be supported from the top and embraced throughout the organization. It involves changing:

- **Thinking:** Encourage social coding and sharing.
- **Working:** Use small batches, TDD and BDD.
- **Organization:** Organize teams and responsibilities differently.
- **Measurement:** Change how performance is measured; people tend to focus on what is measured.

## 6. Essential Characteristics – Quick Revision
- Cultural change and cross-functional collaboration.
- Automated delivery pipelines.
- Infrastructure as Code.
- Microservices architecture.
- Containers and portability.
- Immutable infrastructure.
- Shared responsibility, transparency and faster feedback.

---

# Traditional Waterfall Model

## 1. Waterfall Approach
- Sequential development phases:
  Requirements → Design → Coding → Integration → Testing → Deployment.
- Each phase must finish before the next begins.
- Teams generally work independently.

## 2. Problems with Waterfall
- No flexibility for changing requirements.
- Late identification of bugs and integration issues.
- High cost of fixing mistakes.
- Information loss during phase handoffs.
- Long delivery cycles and delays.
- High deployment risk.

## 3. Traditional Dev-Ops Relationship
- Developers build the application and hand it over to Operations.
- Operations has limited knowledge of the code.
- Operations handles deployment and production maintenance.
- Both teams work in separate silos.

## 4. Key Takeaway
Waterfall creates delays, expensive late changes, and communication gaps. DevOps solves these problems through continuous collaboration between Development and Operations.

---

# Agile Development and Its Evolution into DevOps

## 1. Extreme Programming (XP)
- Introduced by **Kent Beck in 1996**.
- One of the earliest Agile methodologies.
- Uses short feedback loops to improve software quality.
- Focuses on rapid customer feedback and continuous iteration.
- Practices include Pair Programming and Unit Testing.

### Feedback Loops
- Release planning – Months
- Iteration planning – Weeks
- Acceptance testing – Days
- Stand-up meetings – Daily
- Pair programming – Hourly
- Unit testing – Minutes
- Programming – Seconds

## 2. Agile Manifesto (2001)
Created by 17 software developers in Snowbird, Utah.

Four core values:
1. Individuals and interactions over processes and tools.
2. Working software over comprehensive documentation.
3. Customer collaboration over contract negotiation.
4. Responding to change over following a plan.

## 3. Key Principles of Agile
- Self-organizing, cross-functional teams.
- Adaptive planning.
- Incremental development using Sprints.
- Early and continuous delivery.
- Customer collaboration.
- Continuous improvement.
- Flexible response to changing requirements.

## 4. Why Agile Alone Is Not Enough
- Agile improved Development but did not address Operations.
- Developers worked in short sprints but Operations remained slow.
- Infrastructure provisioning required tickets and long waiting periods.
- This created delays in software deployment.

## 5. Two-Speed IT
Two different speeds of IT operations:

- **Slow Speed:** Requesting company resources through IT tickets.
- **Fast Speed:** Developers obtaining resources directly from cloud platforms.

### Shadow IT
When employees bypass the organization's IT department and independently use external IT resources without its knowledge or control.

## 6. Connection Between Agile and DevOps
- Extreme Programming paved the way for Agile.
- Agile improved software development through collaboration and iteration.
- DevOps extends these principles to Operations.
- DevOps aims to eliminate delays between development and deployment.

---

# Devops - History

- 2007: Patrick Debois recognized the disconnect between development and operations teams and sought a better way to collaborate, starting the DevOps movement.
- 2008: Andrew Clay Shafer organized a "birds of a feather" meeting on Agile Infrastructure at the Agile Conference, which Patrick Debois attended, sparking early DevOps discussions.
- 2009: John Allspaw gave a talk on frequent deployments at Flickr, gaining attention for DevOps practices.
- October 2009: The first DevOpsDays conference was held in Ghent, Belgium by Patrick Debois, where the term "DevOps" was first used.
- 2010: Jez Humble and David Farley published "Continuous Delivery," outlining principles for rapid, automated software delivery.
- 2013: Gene Kim, Kevin Behr, and George Spafford published "The Phoenix Project," applying lean manufacturing principles to IT and software delivery.
- 2015: Nicole Forsgren, Gene Kim, and Jez Humble founded DORA, producing influential DevOps research called the State of DevOps Report.
- 2016: The "DevOps Handbook" was published by Gene Kim, Jez Humble, Patrick Debois, and John Willis, providing practical guidance on DevOps implementation

---
