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