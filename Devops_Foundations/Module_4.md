## Index

- [Organizing for DevOps](#organizing-for-devops)
- [Consequences and Organizational DevOps Objective](#consequences-and-organizational-devops-objective)
- [Measuring DevOps](#measuring-devops)
- [Vanity vs. Actionable Metrics](#vanity-vs-actionable-metrics)
- [Measuring Team Culture in DevOps](#measuring-team-culture-in-devops)
- [Site Reliability Engineering (SRE) vs DevOps](#site-reliability-engineering-sre-vs-devops)

---

# Organizing for DevOps

## Agile Teams and DevOps

- Agile is fundamental to DevOps; organizations must embrace an Agile mindset.
- Agile teams should be:
  - Small (5-7 engineers, no more than 10)
  - Dedicated (focused on one project at a time)
  - Cross-functional (including developers, testers, operations, analysts)
  - Self-organizing (commit to work one sprint at a time)

## Conway’s Law and Organizational Impact

- Conway’s Law: "Any organization that designs a system will produce a design that mirrors its communication structure."
- Example: Separate UI, application, and database teams lead to a three-tier architecture.
- To adopt microservices, reorganize teams around the architecture you want to build.

## Organizing Teams Around Business Domains

- Organize teams by business domains rather than technology silos.
- Teams should be cross-functional, autonomous, and have end-to-end responsibility for their services.
- Teams should have a long-term mission aligned with a business domain to build ownership and pride.

---

# Consequences and Organizational DevOps Objective

## Consequences and Behavior
- Functional silos abstract people from the consequences of their actions, leading to bad behavior and apathy.
- Example: Hiring a QA team caused developers to stop testing their own code, which decreased overall software quality.

## Breaking Down Silos
- Create cross-functional teams to foster collaboration and shared responsibility.
- Rotate developers through operations or include operations engineers in developer meetings to build empathy.

## DevOps Organizational Objective
- Achieve shared consciousness with distributed local control.
- Empower teams to deliver customer value independently.
- Adopt the mindset: "You build it, you run it" — developers own both code quality and operations.

---

# Measuring DevOps

## Importance of Measuring What Matters
- You get what you measure: measuring the wrong things (e.g., lines of code) leads to undesired behaviors (e.g., verbose code).
- Rewarding the wrong metrics (like ranking people against each other) can foster antisocial behavior instead of collaboration.

## Measuring Social Metrics for Collaboration
- Measure developers by their social interactions and code sharing to encourage social coding.
- Two key social metrics:
  - Who leverages your code? (Encourages building valuable, reusable code)
  - Whose code do you leverage? (Encourages reusing existing solutions rather than reinventing wheels)

## DevOps Metrics and Continuous Improvement
- Start with a baseline measurement (e.g., deployment time, defect rates).
- Set clear, achievable goals to improve these metrics incrementally.
- DevOps shifts focus from preventing failure to recovering quickly from failure.
- Using microservices and containers enables rapid recovery, improving availability and customer experience.

---

# Vanity vs. Actionable Metrics

## Limitations of Vanity Metrics
- Vanity metrics (e.g., website hits) may look impressive but lack actionable insights.
- They do not reveal the cause of the activity or guide what actions to take next.

## Value of Actionable Metrics
- Actionable metrics provide clear cause-and-effect relationships.
- Example: Using A/B testing to measure revenue impact of a new feature helps decide to roll it out broadly.
- These metrics enable informed decisions and continuous improvement.

## Examples of Actionable Metrics (Eric Ries, The Lean Startup)
- Reduce time to market for new features.
- Increase product availability.
- Reduce deployment time for software releases.
- Increase defect detection before production.
- Optimize hardware infrastructure usage.

## Top Four DevOps Actionable Metrics (Nicole Forsgren)
- **Mean Lead Time:** Time from feature request to production release.
- **Release Frequency:** How often releases are deployed.
- **Change Failure Rate:** Frequency of failures after deployment.
- **Mean Time to Recovery:** Time to recover from failures, emphasizing resilience.

---

# Measuring Team Culture in DevOps

- **Information Seeking:** Team members actively seek information and share knowledge.
- **Failures as Learning Opportunities:** Failures are treated as opportunities to learn and improve processes.
- **Shared Responsibilities:** Everyone on the team shares responsibilities and pitches in during problems.
- **Cross-Functional Collaboration:** Collaboration is encouraged and rewarded
- **Failure Causes Inquiry:** Failures lead to inquiries focused on system improvement, not blame.

---

# Site Reliability Engineering (SRE) vs DevOps

## What is SRE?
- SRE is what happens when a software engineer takes on traditional operations tasks.
- Focus on automation: software engineers automate repetitive manual tasks.
- Only software engineers are hired as site reliability engineers.
- SRE spends ~50% of time reducing toil (repetitive manual work) via automation.

## Key Differences Between SRE and DevOps
- **Team Structure:**
  - SRE keeps development and operations as separate teams.
  - DevOps breaks down silos into one cross-functional team.
- **Production Stability:**
  - SRE uses error budgets based on service-level objectives (SLOs).
    - Developers can deploy as long as outages stay within error budget.
    - If error budget exceeded, deployments are halted.
  - DevOps uses automation (CI/CD pipelines) and shared responsibility
- **Developer Involvement:**
  - In SRE, developers rotate through operations.
  - In DevOps, developers are responsible for running their code in production.

## Commonalities Between SRE and DevOps
- Both aim to make development and operations visible to each other.
- Both require a blameless culture to encourage open discussion and improvement.
- Shared goal: deploy software faster with stability.

## How SRE and DevOps Complement Each Other
- SRE maintains infrastructure
- DevOps uses that infrastructure to deploy and manage applications.
- SRE provides platforms; DevOps consumes platforms.
- Platform as a Service (PaaS) is important for DevOps teams.

---
