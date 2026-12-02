### Hi there 👋

I'm [Mansi Manhas](https://mansimanhas.in/), a Senior Software Engineer at EPAM Systems (previously SAP Labs) with **~10 years** of experience building full-stack applications for **B2B enterprise products** and business-critical systems.

I work across the stack (React, Node.js, TypeScript, microfrontends and microservices) and focus on **performance**, **scalability**, **reliability** and **code quality**. I've led shared component libraries used across **8 production apps**, handled production incidents end to end, and enjoy mentoring developers.

🎤 Speaking at **React Advanced London 2026** and **React Summit US 2026**: [_The Hidden Cost of Shared Frontend Code_](https://gitnation.com/contents/the-hidden-cost-of-shared-frontend-code-lessons-from-8-apps-and-one-monorepo)

Let's link up on [LinkedIn](https://www.linkedin.com/in/mansimanhas/) or read my writing on [Medium](https://mansimanhas.medium.com)!

## Tech Stack

![React](https://img.shields.io/badge/-React-000?&logo=React)
![Next.js](https://img.shields.io/badge/-Next.js-000?&logo=Next.js)
![TypeScript](https://img.shields.io/badge/-TypeScript-000?&logo=TypeScript)
![JavaScript](https://img.shields.io/badge/-JavaScript-000?&logo=JavaScript)
![ReactQuery](https://img.shields.io/badge/-TanStackQuery-000?&logo=ReactQuery)
![Redux](https://img.shields.io/badge/-Redux-000?&logo=Redux)
![Microfrontends](https://img.shields.io/badge/-Microfrontends-000?&logo=webpack)
![TailwindCSS](https://img.shields.io/badge/-TailwindCSS-000?&logo=tailwindcss)
![Styled-Components](https://img.shields.io/badge/-StyledComponents-000?&logo=StyledComponents)
![MaterialUI](https://img.shields.io/badge/-MaterialUI-000?&logo=MUI)
![Node](https://img.shields.io/badge/-NodeJs-000?&logo=Node.js)
![Express](https://img.shields.io/badge/-Express-000?&logo=Express)
![Microservices](https://img.shields.io/badge/-Microservices-000?&logo=serverless)
![GraphQL](https://img.shields.io/badge/-GraphQL-000?&logo=GraphQL)
![REST](https://img.shields.io/badge/-REST-000?&logo=OpenAPIInitiative)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-000?&logo=PostgreSQL)
![MongoDB](https://img.shields.io/badge/-MongoDB-000?&logo=MongoDB)
![PubSub](https://img.shields.io/badge/-Pub/Sub-000?&logo=GoogleCloud)
![Docker](https://img.shields.io/badge/-Docker-000?&logo=Docker)
![CI/CD](https://img.shields.io/badge/-GitHubActions-000?&logo=GitHubActions)
![GCP](https://img.shields.io/badge/-GCP-000?&logo=GoogleCloud)
![AWS](https://img.shields.io/badge/-AWS-000?&logo=amazonwebservices)
![Azure](https://img.shields.io/badge/-Azure-000?&logo=microsoftazure)

Testing

![Jest](https://img.shields.io/badge/-Jest-000?&logo=Jest)
![ReactTestingLibrary](https://img.shields.io/badge/-ReactTestingLibrary-000?&logo=TestingLibrary)
![Playwright](https://img.shields.io/badge/-Playwright-000?&logo=Playwright)

![giphy](https://user-images.githubusercontent.com/18692751/219429648-5ca7da55-ed8b-47b1-82fb-80714eafb819.gif)

## How I do agentic coding

I work with AI agents the way I'd onboard a new engineer: give them the context they need, set guardrails they can't skip, and measure the results instead of trusting them. I use the same setup across the stack, for UI, APIs, services and release pipelines.

```mermaid
flowchart LR
    subgraph ctx["1 · Context: what it knows"]
        C1["Project memory<br/>root + per module"]
        C2["Path-scoped rules"]
    end
    subgraph wf["2 · Skills: how it works"]
        S1["Feature scaffolding"]
        S2["Safe API / contract change"]
        S3["Release check · release"]
    end
    subgraph del["3 · Subagents: who it delegates to"]
        A1["Contract reviewer<br/><i>read-only</i>"]
        A2["Security / a11y auditor"]
        A3["Test writer<br/><i>parallel worktrees</i>"]
    end
    subgraph grd["4 · Hooks + permissions: what it can't skip"]
        H1["Block secrets · build output · publish/deploy"]
        H2["Typecheck after every edit"]
        H3["No release note → can't finish"]
    end
    subgraph ver["5 · Verification: how I know it worked"]
        V1["Skill evals<br/>with vs. without"]
        V2["Tests + typecheck in CI"]
        V3["AI PR review<br/>+ human code owner"]
    end
    ctx --> wf --> del
    ctx --> grd
    wf --> ver
    grd --> ver
```

Agents get short project instructions and rules that load only for the paths they touch. Repeatable work is written down as skills, and narrow subagents do reviews (read-only where possible). Anything that must never be skipped is a hook or a permission, not an instruction the agent could ignore.

**I measure skills with evals.** Each skill has eval cases scored by graders, plus trigger evals: prompts that should and shouldn't load it. Every case runs in an isolated git worktree on a fresh copy of the repo, once with the skill and once without. In my reference setup, the skill for changing a public API without breaking consumers raised the pass rate from **55% to 97%** (3 runs per case). This turns a prompt, skill or model change into something I can measure.

Reference setup: [**shared-ui-monorepo**](https://github.com/mansi-manhas/shared-ui-monorepo), with the skills, subagents, hooks, evals and CI review in the repo.

<details>
<summary><b>The loop I follow for a change</b></summary>

```mermaid
flowchart TD
    A["Plan mode: agree on the approach"] --> B{"Changes a public contract?<br/><i>API · schema · package export</i>"}
    B -- yes --> C["Find every consumer, pick a backward-compatible path<br/><i>deprecate · version · migrate</i>"]
    B -- no --> D["Implement with the matching skill"]
    C --> E["Hooks: typecheck on edit, guarded paths"]
    D --> E
    E --> F["Subagents: contract review · security / a11y · tests"]
    F --> G["Stop hook: release note recorded?"]
    G --> H["Pre-release check (read-only)"]
    H --> I["PR → AI review in CI → human code-owner approval"]
    I --> J["Release: version → build → verify → confirm → publish"]
```

</details>

## Experience

- **EPAM Systems** · Senior Software Engineer · _Feb 2022 – present_ · Remote
  - Led a shared-UI monorepo behind **8 production supply-chain apps**: auth, navigation and user profile moved into 4 shared packages, so a fix ships once instead of eight times.
  - Built a full-stack campaign platform for global fast-food brands (React, Redux Saga, Node.js, TypeScript, PostgreSQL).
  - Introduced TanStack Query across microfrontend dashboards of a tax-compliance SaaS: one shared cache, request deduplication and polling for long-running jobs.
  - Rebuilt a legacy healthcare access-management app in React: virtualization, cursor pagination and code splitting for **~20% faster UI load**.
- **SAP Labs** · Software Developer · _Aug 2017 – Feb 2022_ · Bangalore
  - Full-stack features for SAP Central Business Configuration; cut a critical workflow from **9s to 3s**.
  - Fiori apps for S/4HANA Production Planning, including the Capacity Planner and Production Planning Board (Gantt scheduling).
  - Performance SPOC and UX Advocate; owned the code-quality process for a 40+ engineer team. **SAP Hackathon winner** (demoed at SAP Walldorf, Germany).

## Talks

### [The Hidden Cost of Shared Frontend Code: Lessons From 8 Apps and One Monorepo](https://gitnation.com/contents/the-hidden-cost-of-shared-frontend-code-lessons-from-8-apps-and-one-monorepo)

Duplicate React instances, over-flexible shared components and cross-team refactors, and the dependency contracts, API design and staged migrations that worked.

- [React Advanced London 2026](https://gitnation.com/contents/the-hidden-cost-of-shared-frontend-code-lessons-from-8-apps-and-one-monorepo) (Oct 2026, remote)
- [React Summit US 2026](https://gitnation.com/contents/the-hidden-cost-of-shared-frontend-code-lessons-from-8-apps-and-one-monorepo-3776) (Nov 2026, remote)
- [Slides](https://docs.google.com/presentation/d/1wzEPNAfur06waaPLtm7kWIHserbxDtQ1_aMqNiEhPnQ/edit?usp=sharing)

## Side projects

### AI Commerce Visibility Tracker _(currently building)_

Shows store owners how visible their site is in AI answers. It runs relevant queries through ChatGPT, Gemini and Perplexity and reports a visibility score (the percentage of answers that mention the store), tracked over time.
Built with TimescaleDB, pgvector and pg-boss.
<img width="923" height="641" alt="image" src="https://github.com/user-attachments/assets/cd96960e-a398-489f-bc63-3a37b889d337" />

### Low Stock Alert

Real-time inventory monitoring app that tracks stock updates via webhooks and Google Cloud Pub/Sub, with event-driven alerts for low inventory and a dashboard for real-time visibility.
Built with Node.js, React.js, MongoDB, GCP PostgreSQL, Webhooks and Pub/Sub.
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/7d6dbac8-f324-4939-b18b-402d3327d525" />

### [Shared UI Monorepo](https://github.com/mansi-manhas/shared-ui-monorepo)

Monorepo for shared UI packages, set up as pnpm workspaces with versioned releases via Changesets and aligned dependency versions.
Built with TypeScript, pnpm workspaces, Changesets, syncpack and GitHub Actions.
<img width="1290" height="710" alt="image" src="https://github.com/user-attachments/assets/6a4597b5-d662-4040-80b8-e773752519a6" />

### [AI Blog Title & Meta Description Generator](https://github.com/mansi-manhas/free-ai-blog-title-and-meta-description-generator/)

Small tool that generates blog titles and meta descriptions, built to explore OpenAI API integration and fine-tuned models.
![image](https://github.com/mansi-manhas/free-ai-blog-title-and-meta-description-generator/assets/18692751/c078f1bd-8df7-4859-8fe8-e03f73ec2390)

### [Agile Central Dashboard & Automating Sub Task Creation in Jira](https://github.com/mansi-manhas/jira-board-daily-scrum)

A central board that brings all relevant Jira bugs, tickets and stories into one place, for managers overseeing several teams.
Built with Node.js, Express and the Jira API.
![image](https://user-images.githubusercontent.com/18692751/219423213-b048ce86-d0d7-4890-97e5-c35469c2f92b.png)

### [View all Projects](https://github.com/mansi-manhas?tab=repositories)

## Blogs

1. [The Two Decisions That Make or Break Your Component Library](https://wearecommunity.io/communities/india-united-ui-community/articles/8749) · WeAreCommunity
2. [Designing an Enterprise User Directory (ICF-Style Problem)](https://levelup.gitconnected.com/designing-an-enterprise-user-directory-icf-style-problem-fbbc0d2c4392) · Level Up Coding
3. [Building Accessible Web Interfaces and Apps](https://levelup.gitconnected.com/building-accessible-web-interfaces-and-apps-9e728c240e5f) · Level Up Coding
4. [How Node.js Event Loop Works Internally (Call Stack, Microtasks, Macrotasks, and libuv Explained)](https://levelup.gitconnected.com/how-node-js-event-loop-works-internally-call-stack-microtasks-macrotasks-and-libuv-explained-9076d3119b4d) · Level Up Coding
5. [Understanding Storage in System Architecture](https://aws.plainenglish.io/understanding-storage-in-system-architecture-89f378710cc9) · AWS in Plain English
6. [ReactJs Performance Optimization Techniques](https://wearecommunity.io/communities/india-united-ui-community/articles/1879) · WeAreCommunity
7. [Improve Your Core Web Vitals](https://levelup.gitconnected.com/improve-your-core-web-vitals-essential-metrics-to-improve-website-performance-and-user-experience-e82e7a47ff8b) · Level Up Coding
8. [A Quick Look at React 19’s New Hooks](https://blog.stackademic.com/a-quick-look-at-react-19s-new-hooks-b3f5b7026577) · Stackademic
9. [How To Get Kubernetes Secrets With kubectl](https://www.warp.dev/terminus/kubectl-get-secrets) · Warp Terminus
10. [Use An .env File in Docker Compose](https://www.warp.dev/terminus/docker-compose-env-file) · Warp Terminus

### [View all blogs](https://mansimanhas.in/articles)

## Certifications

- [Claude Certified Architect – Foundations](https://www.credly.com/badges/ca1be217-5f94-4b5c-84c9-563641362b7d/public_url) · Anthropic (2026)
- [Claude Code in Action](https://verify.skilljar.com/c/jtgakgogm9yu) · Anthropic (2026)
- [Introduction to Agent Skills](https://verify.skilljar.com/c/m2ckugtad4mw) · Anthropic (2026)
- [Microsoft Azure Data Fundamentals](https://www.credly.com/badges/c132fbb5-0af6-4c2d-9201-99c77277cb07/public_url) · Microsoft
- [User Experience – Digital Skills](https://www.futurelearn.com/certificates/hu8ikph) · Accenture on FutureLearn
- AWS Essential Training for Developers · LinkedIn Learning

## Education

- **M.Tech, Computer Software Engineering** · BITS Pilani (2017 – 2021) · 8.05 CGPA
- **BCA, Computer Science** · Christ University, Bangalore (2014 – 2017) · 9.51 GPA
