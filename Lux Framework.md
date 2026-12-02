# ServiceNow Lux Framework | Developer Notes

*Beginner-Friendly Guide*

## Table of Contents
1. [Lux Framework Overview](#1-lux-framework-overview)
2. [ServiceNow UI Evolution](#2-servicenow-ui-evolution)
3. [Lux Architecture: High-Level View](#3-lux-architecture-high-level-view)
4. [Main Technologies and Concepts](#4-main-technologies-and-concepts)
5. [What is Lit?](#5-what-is-lit)
6. [What are Web Components?](#6-what-are-web-components)
7. [Lux Pages, Widgets, and File-Based Routing](#7-lux-pages-widgets-and-file-based-routing)
8. [Page Rendering and Loader](#8-page-rendering-and-loader)
9. [Server-Side Rendering (SSR) and Hydration](#9-server-side-rendering-ssr-and-hydration)
10. [Lux Development Tools](#10-lux-development-tools)
11. [Lux Development Workflow](#11-lux-development-workflow)
12. [Example Project: Open Incidents Board](#12-example-project-open-incidents-board)
13. [Lux vs Service Portal vs UI Builder](#13-lux-vs-service-portal-vs-ui-builder)
14. [Availability and Roadmap Snapshot](#14-availability-and-roadmap-snapshot--november-30-2026)
15. [Important Lux Terms](#15-important-lux-terms)
16. [Interview Questions and Answers](#16-interview-questions-and-answers)
17. [Recommended Learning Roadmap](#17-recommended-learning-roadmap)
18. [References](#18-references)

---

## 1. Lux Framework Overview

- ServiceNow Lux is a **modern UI framework** for building user experiences on the ServiceNow platform.
- It is built around **Lit and Web Components** and provides a consistent approach for creating experiences across the platform.
- Lux can be used to customize supported ServiceNow experiences and to build new experiences around users, data, workflows, and AI agents.

> **Important:** Lux is **not** simply a renamed Service Portal. Service Portal, UI Builder, Workspaces, and Lux have different roles and can coexist.

---

## 2. ServiceNow UI Evolution

| Technology / Era | Description |
|---|---|
| Classic UI / UI16 | Traditional forms, lists, and modules. |
| Service Portal (2016) | Portal framework built with AngularJS. |
| Now Experience (2020) | Modern component-based UI framework. |
| UI Builder (2021) | Visual tool for configuring experiences and pages. |
| **Lux (2026)** | Newer UI framework and development experience built around Lit and Web Components. |

> This is a high-level timeline, **not a strict replacement sequence**. Older technologies can continue to operate while newer experiences are introduced.

---

## 3. Lux Architecture: High-Level View

```
ServiceNow Platform
        ↓
   Lux Framework
        ↓
Experience / Application
        ↓
Pages and File-Based Routes
        ↓
Widgets / Reusable UI Components
        ↓
   Lit + Web Components
        ↓
Browser: Custom Elements, Shadow DOM, Events
```

- **Lux** provides the ServiceNow layer: experience routing, page loading, data integration, themes, and platform-specific behavior.
- **Lit** provides the component rendering model.
- **The browser** provides native Web Component capabilities.

> The three-layer explanation is a learning model. Some low-level details are based on community technical exploration, not a complete official specification.

---

## 4. Main Technologies and Concepts

| Technology / Concept | Purpose |
|---|---|
| Lit | JavaScript library used to build reactive web components. |
| Web Components | Browser standards for reusable custom HTML elements. |
| Tailwind CSS | Utility-first CSS approach for styling. |
| Base UI | Reusable UI building blocks referenced in ServiceNow's Lux developer material. |
| Now SDK | Toolchain used for project scaffolding, building, and deployment. |
| Lux Lab | Guided integrated development environment for Lux. |
| Lux Lab for VS Code | VS Code-based development option for Lux. |

---

## 5. What is Lit?

Lit is a lightweight JavaScript library for creating reusable web components. A component combines its data, template, behavior, and styles.

- **Properties:** values supplied to a component.
- **State:** data managed by the component.
- **Template:** the HTML structure rendered by the component.
- **Events:** messages emitted when a user interacts with the component.
- **Reactive update:** the component updates its output when relevant state or properties change.

> **Lux-specific note:** Lux documentation describes extending `AIUXElement` or `AIUXWidgetElement` for Lux pages and widgets. Do not assume a Lux project should directly extend `LitElement`; follow the generated project template and current Lux documentation.

```javascript
// Conceptual Lit template example (not a complete Lux page)
import { html } from 'lit';

const view = (studentName) => html`
  <section>
    <h2>Hello, ${studentName}!</h2>
  </section>
`;
```

---

## 6. What are Web Components?

Web Components are browser standards that let developers define reusable custom HTML elements. A custom element can be used like a normal HTML tag.

```html
<student-card></student-card>
```

- **Custom Elements:** define custom HTML tags.
- **Shadow DOM:** can isolate a component's internal markup and styles.
- **ES Modules:** split JavaScript into reusable files.
- **Events:** let components communicate with the rest of the application.

---

## 7. Lux Pages, Widgets, and File-Based Routing

Lux uses a **file-based routing** approach in developer technical explorations. The folder structure helps define the route, rather than maintaining one large route table.

| Concept | Meaning |
|---|---|
| Page | A page implementation associated with a `page.js` file. |
| Widget | A reusable UI unit organized under a `widgets` folder. |
| Route | The URL path that identifies a page. |
| Route parameter | A dynamic value in a route, often represented by a folder such as `[id]`. |
| Loader | A page-level function used to prepare data before rendering. |

```
// Illustrative folder structure
src/
  pages/
    incidents/
      page.js
      widgets/
        incident-summary/
          index.js
    problems/
      [id]/
        page.js
```

> The exact project structure can vary by Lux tooling version. Use the structure generated by Lux Lab or the Now SDK as the source of truth.

---

## 8. Page Rendering and Loader

A page can use a **loader** to prepare information needed by the page. The loader receives a context object (often called `ctx`) that can include route parameters and URL query parameters.

| Term | Purpose |
|---|---|
| `ctx` | Context supplied to the loader. |
| `params` | Dynamic route values, such as a record ID. |
| `query` | URL query-string values. |
| `loaderData` | Data prepared by the loader and made available to the page. |

- The `render()` method returns the Lit template for the page.
- Keep rendering predictable: **avoid data updates or other side effects inside `render()`**.

---

## 9. Server-Side Rendering (SSR) and Hydration

- **SSR:** generating the initial HTML on the server before the browser-side JavaScript has fully started.
- **Hydration:** connecting component behavior to HTML that was already rendered by the server.

```
User requests a Lux page
        ↓
Server prepares page data
        ↓
Server renders initial HTML
        ↓
Browser receives HTML and JavaScript
        ↓
Hydration connects component behavior
        ↓
User interacts with the loaded page
```

A community technical exploration describes Lux as rendering the initial page on the server and then using hydration so client-side navigation can proceed without reloading the entire page.

> Treat this as an implementation explanation from community experimentation, not a complete official specification.

---

## 10. Lux Development Tools

| Tool | Purpose |
|---|---|
| Lux Lab | Guided, integrated environment for building Lux experiences. |
| Lux Lab for VS Code | Allows development within Visual Studio Code. |
| Now SDK | Shared toolchain for scaffolding, building, and deploying projects. |
| Build Agent | Can assist with creating or modifying an application from a described requirement. |

ServiceNow's Lux learning material presents **Lux Lab** as a good starting point for developers coming from Service Portal. Developers who prefer VS Code can use **Lux Lab for VS Code**.

---

## 11. Lux Development Workflow

1. Set up the development environment
2. Connect to the required ServiceNow instance
3. Describe the experience and requirements
4. Review and approve the implementation plan
5. Generate / write the application code
6. Run a local preview
7. Test data, behavior, access, and layout
8. Build and deploy using the supported workflow

- **Plan Mode:** review what should be built before code generation.
- **Code Mode:** implements the approved plan.
- Always inspect generated code and test the result; AI assistance does not replace developer review.

---

## 12. Example Project: Open Incidents Board

A useful beginner project: an Open Incidents Board for service desk agents.

- Show a total count of open incidents.
- Show counts grouped by priority.
- Display incident number, short description, priority, state, and assigned user.
- Provide an **All / Assigned to me** filter.
- Open an incident detail view when a row is selected.

> Build this as a small learning project first. Verify record counts, filters, permissions, and displayed data against the ServiceNow instance.

---

## 13. Lux vs Service Portal vs UI Builder

| Feature | Service Portal | UI Builder | Lux |
|---|---|---|---|
| Core approach | AngularJS portal framework | Visual experience configuration | Modern UI framework built around Lit |
| UI building unit | Widgets | Components | Lux pages and reusable widgets/components |
| Structure | Portals, pages, widget instances | Experiences and pages | File-based pages/routes and widgets |
| Typical development | HTML, CSS, AngularJS, server script | Configuration and component composition | Lit, Web Components, platform tooling |
| Common use | Custom portals | Configurable platform experiences | Modern ServiceNow experiences and bespoke UIs |

> These are not a one-for-one replacement chain. Choose the technology based on the experience being built and the supported ServiceNow product capabilities.

---

## 14. Availability and Roadmap Snapshot — November 30, 2026

| Capability | Status reported by ServiceNow |
|---|---|
| Lux foundation | Generally available, subject to prerequisites and eligibility. |
| Lux Lab | Generally available, subject to prerequisites and eligibility. |
| Lux Lab for VS Code | Generally available, subject to prerequisites and eligibility. |
| App Shell | Early Availability beginning November 5, 2026. |
| Default Record and List | Early Availability beginning November 5, 2026. |
| Component discovery | Listed as coming next. |
| Playbook components for Lux | March 2027 target; roadmap timing may change. |

> Always check the latest release notes, instance version, feature prerequisites, and eligibility before planning a build. Roadmap status is not the same as guaranteed access on every instance.

---

## 15. Important Lux Terms

| Term | Simple meaning |
|---|---|
| Lux | ServiceNow's modern UI framework. |
| Lit | Library for building reactive web components. |
| Web Component | Reusable custom HTML element. |
| Custom Element | A browser-defined custom HTML tag. |
| Shadow DOM | Encapsulated DOM and styling for a component. |
| SSR | Rendering the initial HTML on the server. |
| Hydration | Connecting client-side behavior to server-rendered HTML. |
| File-based routing | Folder and file structure helps define page routes. |
| Loader | Prepares page data before rendering. |
| Now SDK | Tooling for scaffolding, building, and deploying. |

---

## 16. Interview Questions and Answers

**Q1. What is ServiceNow Lux?**
Lux is ServiceNow's modern UI framework for building user experiences on the platform.

**Q2. Which component technology does Lux use?**
Lux is built around Lit and Web Components.

**Q3. What is Lit?**
Lit is a JavaScript library for building reactive, reusable web components.

**Q4. What are Web Components?**
Browser standards that let developers create reusable custom HTML elements.

**Q5. What is SSR?**
Server-Side Rendering generates the initial HTML on the server before the browser-side application is fully active.

**Q6. What is hydration?**
Hydration connects client-side JavaScript behavior to HTML already rendered by the server.

**Q7. What is file-based routing?**
The page folder structure helps determine the route for a page.

**Q8. What is a loader?**
A loader prepares the data a page needs, using context such as route parameters and query values.

**Q9. What is Lux Lab?**
An integrated development environment for creating Lux experiences.

**Q10. What is the Now SDK?**
The toolchain used to scaffold, build, and deploy Lux projects.

**Q11. Does Lux immediately replace Service Portal?**
No. Service Portal and UI Builder continue to coexist with Lux.

**Q12. Why should developers test AI-generated code?**
Generated code can contain incorrect logic, data assumptions, or UI behavior. Developers must review and test it.

---

## 17. Recommended Learning Roadmap

1. Refresh HTML, CSS, JavaScript, and modern JavaScript modules.
2. Learn Web Components: custom elements, Shadow DOM, and events.
3. Learn Lit basics: templates, properties, state, and reactive updates.
4. Explore the generated Lux project structure and page routing.
5. Understand loaders, route parameters, and data access patterns.
6. Set up Lux Lab or Lux Lab for VS Code using current prerequisites.
7. Build a small read-only dashboard and validate its data.
8. Add interactions, filters, and record navigation.
9. Test permissions, accessibility, and responsive behavior.
10. Build and deploy only to an approved non-production environment until production readiness is confirmed.

---

## 18. References

- **ServiceNow Developer Roadmap – now[dev]26**
  https://www.servicenow.com/community/now-dev-blog/the-servicenow-developer-roadmap-top-announcements-from-now-dev/ba-p/3617213
- **Lux Center of Excellence – Getting Started**
  https://www.servicenow.com/community/lux-blogs/lux-center-of-excellence/ba-p/3615803
- **LUX – What's behind it?** (community technical exploration)
  https://www.servicenow.com/community/developer-blog/lux-what-s-behind-it/ba-p/3625234
- **My first ServiceNow Lux app** (community walkthrough)
  https://www.servicenow.com/community/developer-blog/my-first-servicenow-lux-app-one-afternoon-three-failed-checks/ba-p/3616485
