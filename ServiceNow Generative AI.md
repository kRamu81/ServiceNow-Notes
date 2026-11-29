# ServiceNow Generative AI: Foundation Guide

**Understand Generative AI • Learn Now Assist • Explore Agentic AI • Build Real-World AI Use Cases**

*A practical learning guide for beginners, administrators, developers, consultants and technology professionals starting their ServiceNow AI journey.*

---

## Table of Contents

- [Disclaimer](#disclaimer)
- [Chapter 1: Welcome and Course Overview](#chapter-1-welcome-and-course-overview)
- [Chapter 2: Course Materials and How to Use Them](#chapter-2-course-materials-and-how-to-use-them)
- [Chapter 3: What is Generative AI and Agentic AI?](#chapter-3-what-is-generative-ai-and-agentic-ai)
- [Chapter 4: ServiceNow's AI Strategy and Roadmap](#chapter-4-servicenows-ai-strategy-and-roadmap)
- [Chapter 5: Now Assist Architecture](#chapter-5-now-assist-architecture)
- [Chapter 6: Now Assist Skills](#chapter-6-now-assist-skills)
- [Chapter 7: Introducing ServiceNow Agentic AI](#chapter-7-introducing-servicenow-agentic-ai)
- [Chapter 8: ServiceNow AI Features Overview](#chapter-8-servicenow-ai-features-overview)
- [Chapter 9: Responsible AI, Security and Governance](#chapter-9-responsible-ai-security-and-governance)
- [Chapter 10: Real-World AI Scenarios](#chapter-10-real-world-ai-scenarios)
- [Chapter 11: Interview Preparation](#chapter-11-interview-preparation)
- [Chapter 12: Hands-On Learning Checklist](#chapter-12-hands-on-learning-checklist)
- [Chapter 13: Final Summary](#chapter-13-final-summary)
- [Quick Reference: AI Cheat Sheet](#quick-reference-ai-cheat-sheet)

---

## Disclaimer

- This guide is independently created for educational and informational purposes only.
- It is **not** official ServiceNow documentation, certification material, or training material.
- ServiceNow® is a registered trademark of ServiceNow, Inc.
- AI product names, licensing packages, features and release behavior change quickly between releases.

> **Release-sensitive information:** This guide explains concepts and patterns. Validate current product names, availability, licensing and capabilities against official ServiceNow documentation before implementation or certification.

[Back to top](#table-of-contents)

---

## Chapter 1: Welcome and Course Overview

This course introduces how Generative AI and Agentic AI fit into the ServiceNow platform, and why the platform is evolving from rigid automation toward AI that can reason and act.

**Learning flow:** `Concepts → Strategy → Architecture → Skills → Agents → Features`

**What you will learn**
- What Generative AI and Agentic AI are, in plain language.
- Why ServiceNow added AI and where the roadmap is heading.
- How Now Assist is structured behind the scenes.
- What Now Assist Skills do and how they are used.
- How AI Agents differ from skills and chatbots.
- A high-level map of AI features across the platform.

**Who this is for:** beginners, admins, developers and consultants. No data science background is required.

**Key takeaways**
- Learn the big picture first, then individual features.
- Every AI feature maps to a business problem.
- Treat AI as a layer on top of workflows, not a replacement for them.

[Back to top](#table-of-contents)

---

## Chapter 2: Course Materials and How to Use Them

Good learning needs good preparation. Download and organize the course materials before starting.

- **Slides and notes:** keep one folder per module so you can revise quickly.
- **Instance access:** use a Personal Developer Instance (PDI) or a training instance where possible. AI features may require specific plugins or licensing, so check what your instance supports.
- **Practice notes:** after each lesson, write three lines: what it is, why it exists, one real example.
- **Official documentation:** use it to confirm release-specific behavior.

**Suggested study routine**

| Step | Action |
|---|---|
| 1 | Read the concept |
| 2 | Map it to a business problem |
| 3 | Try it in an instance, if available |
| 4 | Write a short note in your own words |
| 5 | Review with interview-style questions |

**Key takeaways**
- Organize materials by topic.
- Learn by explaining in your own words.
- Confirm availability of AI features in your instance before practicing.

[Back to top](#table-of-contents)

---

## Chapter 3: What is Generative AI and Agentic AI?

**AI progression:** `Rules → Machine Learning → Generative AI → Agentic AI`

- **Traditional automation.** Follows fixed rules written by humans. Reliable but rigid.
- **Predictive AI / Machine Learning.** Learns patterns from historical data to classify, predict or cluster (for example, routing an incident to the right group).
- **Generative AI.** Creates new content such as text, summaries, code or answers, based on patterns learned from large amounts of data.
- **Agentic AI.** Goes beyond generating content. An agent can understand a goal, plan steps, use tools, take actions and adapt, often with limited human involvement.

### Key concepts

| Term | Plain-language meaning |
|---|---|
| LLM | Large Language Model, the engine that understands and generates language |
| Prompt | The instruction and context given to the model |
| Token | A small unit of text the model processes |
| Hallucination | A confident but incorrect or invented answer |
| Grounding / RAG | Supplying trusted data to the model so answers rely on real sources |
| Agent | AI that can plan and act toward a goal using tools |
| Guardrails | Controls that keep AI behavior safe and appropriate |

### Generative AI vs Agentic AI

| | Generative AI | Agentic AI |
|---|---|---|
| Main strength | Creates content | Completes goals |
| Typical output | Summary, draft, answer, code | Actions across systems |
| Trigger | Usually a user prompt | Can be event-driven or goal-driven |
| Example | Summarize this incident | Investigate, find the fix, update the ticket, notify the user |

**Key takeaways**
- Generative AI answers; Agentic AI acts.
- Quality AI depends on good data and grounding.
- Hallucination is a real risk; design controls early.

[Back to top](#table-of-contents)

---

## Chapter 4: ServiceNow's AI Strategy and Roadmap

**Platform evolution:** `Scripted → Predictive → Conversational → Agentic`

ServiceNow's AI direction builds on a deliberate maturity curve rather than a sudden pivot.

| Stage | Description | Example |
|---|---|---|
| Scripted | Hardcoded logic, business rules, flows | Route incidents by fixed conditions |
| Predictive | Machine learning for classification and clustering | Predict category and assignment group |
| Conversational | Generative AI assistance | Summarize cases, draft resolution notes |
| Agentic | Autonomous agents that plan and act | Agent diagnoses issue and executes fix |

### Strategic ideas

- **The problem being solved.** Enterprises run hundreds of disconnected applications. ServiceNow positions its platform as a single workflow layer across them.
- **AI inside the workflow.** AI is embedded where work already happens, not bolted on as a separate tool.
- **Platform-native models.** ServiceNow offers its own domain-tuned models alongside the option to connect external models. The partnership with NVIDIA is part of this model strategy.
- **Data and workflow fabric.** Connect data from many systems so AI has context to act.
- **Governance built in.** Controls for security, privacy and oversight are part of the strategy.

> **Roadmap note:** Release names, packaging and timelines change. Check the current release notes before presenting roadmap statements as fact.

**Key takeaways**
- AI is the next layer on top of workflows, not a separate product.
- The direction is from assisting people to acting on their behalf.
- Context, data and governance decide AI success.

[Back to top](#table-of-contents)

---

## Chapter 5: Now Assist Architecture

Now Assist is ServiceNow's generative AI experience embedded into the platform.

**Simplified architecture:** `User / Workflow → Skill → Prompt + Context → LLM → Response → Workflow`

### Main building blocks

- **Now Assist skills.** Task-specific capabilities such as summarization or resolution-note generation.
- **Generative AI controller.** The layer that manages calls between the platform and language models.
- **Large language models.** Either ServiceNow's platform-native model service or connected external models, depending on configuration and licensing.
- **Context and data.** Record data, knowledge content and search results passed to the model to improve relevance.
- **Guardrails and governance.** Controls that review and manage inputs, outputs and usage.
- **Admin experience.** A central place for administrators to enable, configure and monitor AI capabilities.

### How a typical request flows

1. A user or workflow triggers a skill (for example, "summarize this incident").
2. The platform gathers relevant record data and context.
3. A prompt is assembled with instructions and context.
4. The request goes to the language model through the controller.
5. The response is checked by guardrails.
6. The result appears in the interface for the user to review and use.

### Why architecture matters

| Concern | Architectural answer |
|---|---|
| Accuracy | Ground responses in platform data and knowledge |
| Privacy | Control what data is sent and how it is handled |
| Flexibility | Support platform-native and connected models |
| Governance | Central administration, monitoring and guardrails |

**Key takeaways**
- A skill packages prompt, context, model and output into a reusable capability.
- Context quality drives answer quality.
- Architecture is where privacy, accuracy and governance are enforced.

[Back to top](#table-of-contents)

---

## Chapter 6: Now Assist Skills

A **skill** is a defined AI capability that performs a specific task inside a ServiceNow workflow.

**Skill anatomy:** `Input → Prompt → Model → Output → Action`

### Common skill categories

| Area | Typical skills |
|---|---|
| ITSM | Incident and case summarization, resolution notes, chat summarization |
| Knowledge | Generate articles from resolved work, answer questions from knowledge |
| Customer service | Case summaries, suggested replies, conversation recap |
| HR | Summarize cases, answer policy questions |
| Developer | Generate code or flows from natural-language descriptions |
| Search and Q&A | Natural-language answers from trusted content |

### Example: Incident summarization

- **Input:** incident description, work notes, comments.
- **Process:** the skill assembles context and instructions for the model.
- **Output:** a short summary of what happened, what was tried and current status.
- **Value:** agents spend less time reading long histories, and shift handovers improve.

### Working with skills

- Enable skills deliberately, starting with high-value, lower-risk use cases.
- Review output quality with real data before broad rollout.
- Keep a human in the loop for important decisions.
- Customization options and custom skill building exist; check current tooling and licensing.

**Key takeaways**
- Skills are focused, reusable AI capabilities.
- Start small: summarization and drafting are common first wins.
- Measure time saved and quality, not just usage.

[Back to top](#table-of-contents)

---

## Chapter 7: Introducing ServiceNow Agentic AI

Agentic AI moves from "AI that responds" to "AI that works."

**Agent loop:** `Goal → Plan → Use Tools → Act → Verify → Report`

### Skill vs Agent

| | Skill | AI Agent |
|---|---|---|
| Scope | One focused task | Multi-step goal |
| Decision-making | Minimal | Chooses next steps |
| Tool use | Limited | Uses tools, data and workflows |
| Example | Summarize incident | Triage, investigate, remediate, update and notify |

### Core ideas

- **AI Agents.** Software entities with a defined role, instructions and access to tools.
- **Tools.** What an agent can use: platform actions, flows, integrations, knowledge and search.
- **Orchestration.** Coordinating one or more agents toward a larger outcome.
- **Multi-agent collaboration.** Specialized agents handing work to each other.
- **Triggers.** Agents can start from user requests, events or conditions.
- **Human oversight.** Approvals, review points and audit trails for sensitive actions.

### Example: ID card request

1. User asks for an ID card in the portal.
2. Agent validates the request and routes approval to the manager.
3. After approval, agent triggers IT and procurement tasks through integrations.
4. Agent sends status updates and closes the request.

### Designing agents responsibly

- Define a narrow role and clear boundaries.
- Limit tool access to what the job needs (least privilege).
- Require approval for high-impact actions.
- Log every action for audit and review.
- Test with realistic and adversarial scenarios.

**Key takeaways**
- Agents combine reasoning, tools and workflows.
- Autonomy should match risk: more control for higher impact.
- Strong governance is what makes agents trustworthy.

[Back to top](#table-of-contents)

---

## Chapter 8: ServiceNow AI Features Overview

**Feature map:** `Predictive Intelligence + Now Assist + Virtual Agent + Agents + Governance`

| Capability | What it does | Typical value |
|---|---|---|
| Predictive Intelligence | Classification, routing, similarity, clustering | Faster triage, less manual sorting |
| Now Assist (generative) | Summaries, drafting, Q&A, code help | Reduced reading and writing effort |
| Virtual Agent | Conversational self-service | Ticket deflection, faster answers |
| AI Search | Relevant, natural-language search results | Better self-service and agent search |
| Document Intelligence | Extracts data from documents | Less manual data entry |
| AI Agents | Multi-step autonomous workflows | End-to-end task completion |
| Governance and controls | Monitoring, guardrails, policy | Safe, auditable AI adoption |

### Where AI appears across the platform

- **IT:** incident summaries, resolution suggestions, knowledge generation.
- **Customer service:** case summaries, suggested replies.
- **HR:** employee questions and case support.
- **Developers:** code and flow generation from text.
- **Operations:** event correlation and insights.

> **Licensing note:** Availability of features depends on release, plugins and license packages. Verify before planning a project.

**Key takeaways**
- Predictive, generative and agentic AI coexist; use the right one for the job.
- Match features to measurable business outcomes.
- Confirm entitlements before committing to a design.

[Back to top](#table-of-contents)

---

## Chapter 9: Responsible AI, Security and Governance

**Governance loop:** `Policy → Configure → Monitor → Review → Improve`

- **Data privacy.** Understand what data is used in prompts and how it is handled.
- **Access control.** AI should respect the same roles and ACLs as users.
- **Accuracy and hallucination.** Ground answers in trusted sources; allow users to review before acting.
- **Bias and fairness.** Review outputs for inconsistent or unfair behavior.
- **Transparency.** Make it clear when content is AI-generated.
- **Auditability.** Keep logs of AI actions and decisions.
- **Human in the loop.** Required for high-impact or irreversible actions.

**Key takeaways**
- Governance is part of the design, not an afterthought.
- AI inherits platform security, so keep ACLs clean.
- Start with low-risk use cases and expand as trust grows.

[Back to top](#table-of-contents)

---

## Chapter 10: Real-World AI Scenarios

For each scenario, connect **problem → AI capability → outcome**.

| Scenario | Problem | AI capability | Outcome |
|---|---|---|---|
| Long incident history | Agents waste time reading | Summarization skill | Faster handover and resolution |
| Repeated user questions | High ticket volume | Virtual Agent + knowledge Q&A | Deflection and faster answers |
| Missing knowledge | Fixes not documented | Knowledge generation from resolved work | Growing knowledge base |
| Slow triage | Manual categorization | Predictive classification | Faster routing |
| Developer backlog | Repetitive scripting | Text-to-code / flow generation | Faster development |
| Multi-system request | Manual hand-offs | AI agent orchestrating workflow | End-to-end automation |
| Paper-based intake | Manual data entry | Document Intelligence | Less rework |

> **Design lesson:** Do not start with "where can we put AI?" Start with "which problem is expensive, repetitive and measurable?"

**Key takeaways**
- Pick use cases with clear baselines and metrics.
- Pilot, measure, then scale.
- Keep users informed and in control.

[Back to top](#table-of-contents)

---

## Chapter 11: Interview Preparation

> **Interview tip:** Explain the concept, the business value and the risk controls.

| # | Level | Question | Concise answer |
|---|---|---|---|
| 1 | Beginner | What is Generative AI? | AI that creates new content such as text, summaries or code. |
| 2 | Beginner | What is Agentic AI? | AI that plans and takes multi-step actions toward a goal using tools. |
| 3 | Beginner | What is Now Assist? | ServiceNow's generative AI experience embedded in platform workflows. |
| 4 | Beginner | What is an LLM? | A large language model that understands and generates language. |
| 5 | Beginner | What is a hallucination? | A confident but incorrect or invented AI output. |
| 6 | Beginner | What is a Now Assist skill? | A focused AI capability that performs a specific task in a workflow. |
| 7 | Intermediate | Skill vs agent? | A skill does one task; an agent pursues a multi-step goal using tools. |
| 8 | Intermediate | What is grounding/RAG? | Supplying trusted data to the model so answers rely on real sources. |
| 9 | Intermediate | How did ServiceNow AI evolve? | Scripted, predictive, conversational, then agentic. |
| 10 | Intermediate | Why does context matter? | Better context produces more accurate, relevant responses. |
| 11 | Intermediate | Predictive vs generative AI? | Predictive classifies or forecasts; generative creates content. |
| 12 | Intermediate | What is the role of guardrails? | Keep AI inputs and outputs safe, appropriate and compliant. |
| 13 | Advanced | How would you introduce AI in an ITSM rollout? | Start with low-risk, high-value skills, measure, then expand. |
| 14 | Advanced | How do you control agent risk? | Narrow roles, least privilege, approvals, logging and testing. |
| 15 | Advanced | How do you measure AI value? | Time saved, deflection, resolution time, quality and adoption. |
| 16 | Advanced | How do you reduce hallucination risk? | Grounding, human review, clear prompts and testing. |
| 17 | Scenario | Agents distrust AI summaries. What next? | Review quality with real cases, gather feedback, tune and train users. |
| 18 | Scenario | Leadership wants "AI everywhere." Response? | Prioritize use cases by value, risk and data readiness. |
| 19 | Scenario | AI suggests an action on sensitive data. Design? | Enforce ACLs, require approval and keep audit logs. |
| 20 | Scenario | How would you explain agentic AI to a non-technical executive? | A digital coworker that completes tasks across systems within defined limits. |

**Key takeaways**
- Use simple language and real examples.
- Always mention governance and measurement.
- Avoid claiming product details you have not verified.

[Back to top](#table-of-contents)

---

## Chapter 12: Hands-On Learning Checklist

- [ ] Download and organize course materials
- [ ] Write a one-page summary of Generative vs Agentic AI
- [ ] Draw the Scripted → Predictive → Conversational → Agentic timeline
- [ ] Sketch the Now Assist request flow from memory
- [ ] List three Now Assist skills and the problem each solves
- [ ] Write a skill-vs-agent comparison in your own words
- [ ] Design one agent on paper: role, tools, boundaries, approvals
- [ ] Map five AI features to business outcomes
- [ ] Write a governance checklist for an AI rollout
- [ ] Answer all interview questions aloud

> **Portfolio upgrade:** Save each item with a short note: problem, AI capability, expected outcome and risk controls.

[Back to top](#table-of-contents)

---

## Chapter 13: Final Summary

- **Concepts:** Generative AI creates; Agentic AI acts.
- **Strategy:** ServiceNow is moving from scripted workflows to autonomous, governed agents on a single workflow platform.
- **Architecture:** Skills, context, models and guardrails work together inside the workflow.
- **Skills:** Focused capabilities that deliver quick, measurable wins.
- **Agents:** Multi-step, tool-using AI with human oversight.
- **Features:** Predictive, generative, conversational and agentic AI each have a place.

**Key takeaways**
- Start with business problems, not technology.
- Ground AI in trusted data and keep humans in control of high-impact decisions.
- Measure outcomes and keep details aligned with official sources.

[Back to top](#table-of-contents)

---

## Quick Reference: AI Cheat Sheet

**Core map:** `Predictive → Generative → Agentic`

| Topic | Remember |
|---|---|
| Generative AI | Creates content from prompts and context |
| Agentic AI | Plans, uses tools, acts toward a goal |
| Evolution | Scripted → Predictive → Conversational → Agentic |
| Now Assist | Embedded generative AI in platform workflows |
| Skill | One focused AI task |
| Agent | Multi-step, tool-using AI |
| Grounding | Use trusted data to reduce hallucination |
| Guardrails | Safety and governance controls |
| Governance | Policy, access, audit, human oversight |
| Adoption | Pilot, measure, scale |

> **Before production:** Confirm licensing, data privacy, access controls, quality testing, user communication and monitoring.

[Back to top](#table-of-contents)
