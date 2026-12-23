# AI-DLC: What Project Managers Should Know

*The SDLC isn't going away. But the way we plan, build and deliver software is changing fast. AI-DLC is part of that shift: AI can help turn business intent into plans, designs, code and tests, while people remain accountable for decisions and outcomes.*

## What is AI-DLC?

AI-Driven Development Life Cycle (AI-DLC) is a methodology introduced by AWS that places AI at the centre of the software development process.

Instead of treating AI as just another coding assistant, AI-DLC changes how the entire delivery team works.

AI helps interpret business requirements, asks clarifying questions, proposes solutions and generates implementation artefacts. The team provides context, challenges assumptions, makes decisions and validates the results.

The important distinction? It's not simply about using AI to write code. It's about rethinking the development workflow around human-AI collaboration.

![AI-DLC: What Project Managers Should Know. A mountain path through Inception, Construction and Operations](AI-DLC%20Project%20Management%20Mountain%20Guide.png)

## The three phases

AI-DLC introduces three main phases:

**1. Inception – From business intent to actionable requirements**

- **AI's role:** Helps translate business objectives into requirements, user stories, designs and Units of Work.
- **Team's role:** Clarifies business needs, challenges assumptions and validates the proposed scope.
- **PM's focus:** Stakeholder alignment, scope definition, dependencies and measurable success criteria.

**2. Construction – From requirements to working software**

- **AI's role:** Proposes architecture, domain models, code and test cases.
- **Team's role:** Makes technical decisions, reviews generated output and validates quality.
- **PM's focus:** Decision-making, approval gates, blockers, dependencies and delivery quality.

**3. Operations – From deployment to continuous improvement**

- **AI's role:** Supports infrastructure-as-code activities, deployment, monitoring and proposed operational improvements.
- **Team's role:** Oversees production readiness, validates changes and remains accountable for operational decisions.
- **PM's focus:** Release readiness, change management, operational risks, incident feedback and handover.

## New terminology Project Managers should understand

AI-DLC introduces a different vocabulary:

- **Bolts:** Shorter, focused work cycles, typically measured in hours or days rather than traditional multi-week sprints.
- **Units of Work:** Structured pieces of work that serve a similar purpose to traditional epics.
- **Mob Elaboration:** A collaborative session where the team works together to clarify and validate AI-generated requirements and proposals.
- **Mob Construction:** A collaborative working session where the team validates AI-generated designs and implementation decisions.

These aren't just new names for existing practices. They reflect a different approach to collaboration and decision-making.

## What changes for Project Managers?

This is where things get interesting.

**1. Decision-making becomes a bottleneck.**

AI can generate plans, documentation and implementation proposals quickly. But if approvals still take two or three days, the overall delivery process won't benefit much.

Establish clear decision owners, approval responsibilities and turnaround expectations before work begins.

**2. Traditional estimation needs reconsideration.**

Historical story points and velocity may not translate directly into AI-assisted delivery.

Revisit your estimation assumptions, establish a new baseline and use delivery ranges until sufficient performance data is available.

**3. Quality assurance becomes even more important.**

AI-generated code, requirements and documentation still need validation.

Build time for technical reviews, security checks, testing and rework into the delivery plan. Faster generation doesn't automatically mean better quality.

**4. Client expectations need careful management.**

When clients hear AI-powered development, they may expect significantly lower costs and shorter timelines.

Avoid promising arbitrary productivity gains. Start with a controlled pilot, measure the results and use actual evidence to support future commitments.

**5. Governance and accountability cannot be overlooked.**

Who approves AI-generated requirements? Who owns architectural decisions? Who signs off on production deployment?

These responsibilities must remain clear, even when AI performs a significant portion of the work.

## Questions Project Managers should settle before starting

Before introducing AI-DLC into a project, I'd want answers to these questions:

1. Which AI tools and models are approved for the project?
2. What business, customer and production data can those tools access?
3. Do client agreements and organizational policies permit AI-assisted deliverables?
4. Who owns approvals for requirements, architecture, code and deployment?
5. How will we maintain traceability from requirements to implementation and testing?
6. How will we validate security, compliance and quality?
7. What is the rollback and escalation process if an AI-generated change causes an issue?

These questions are particularly important in enterprise and regulated environments.

## Is AI-DLC limited to AWS?

No. Although AWS introduced the methodology, AWS Labs has published open-source AI-DLC workflows that can be used with multiple AI coding environments.

The current implementation supports:

- Claude Code
- Kiro IDE and CLI
- OpenAI Codex CLI
- Cursor
- OpenCode
- GitHub Copilot CLI and VS Code

Some configurations and integrations are AWS-oriented, so teams should review the setup and dependencies before adopting them.

## How I would introduce AI-DLC into a project

I wouldn't recommend changing an entire delivery model overnight.

I'd start with a small, controlled experiment:

1. Select one low-risk project or feature.
2. Establish a baseline for lead time, effort, defects and rework.
3. Bring the delivery team together for an Inception session.
4. Define decision owners, approval gates and quality controls.
5. Run a pilot over one to three weeks, depending on the scope.
6. Compare the results against the baseline.
7. Decide whether to expand, adjust or stop.

The objective isn't to prove that AI is faster. It's to understand where it genuinely improves delivery.

## What should we measure?

I'd start with five practical metrics:

| Metric | What it tells us |
|---|---|
| Lead time | Are we delivering sooner? |
| Rework | Are we getting requirements and implementation right? |
| Escaped defects | Is software quality holding up? |
| Decision wait time | Are approvals slowing delivery? |
| Review effort | Where is the time saved through AI actually going? |

I'd also track security findings and change failure rates as the pilot matures.

## The bottom line

AI-DLC doesn't eliminate the need for Project Managers. It changes where their effort matters most.

Less time chasing task updates and coordinating repetitive activities. More time framing problems, aligning stakeholders, enabling decisions, managing risks and protecting delivery quality.

For Project Managers, the opportunity isn't to compete with AI or simply learn another AI tool.

It's to understand how to lead teams where humans and AI work together to deliver better outcomes.

**The future of project management may not be about managing every task. It may be about orchestrating the people, decisions and AI capabilities that make delivery possible.**

---

### A question for fellow Project Managers and delivery leaders:

Are we preparing Project Managers to lead AI-driven delivery, or are we still managing projects using yesterday's delivery models?

What do you think will be the most important skill for Project Managers in the next few years?

### Further reading

- AI-DLC Overview – https://aws.amazon.com/lp/ai-dlc/
- AI-Driven Development Life Cycle – https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/
- AI-DLC Workflows – https://github.com/awslabs/aidlc-workflows/

#AIDLC #ProjectManagement #ArtificialIntelligence #SoftwareDevelopment #Agile #DigitalTransformation #FutureOfWork #AILeadership #PMO
