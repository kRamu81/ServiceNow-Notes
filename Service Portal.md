# ServiceNow Service Portal | Developer Notes

## Table of Contents
- [Service Portal Overview](#service-portal-overview)
- [ServiceNow UI Evolution](#servicenow-ui-evolution)
- [Service Portal Architecture](#service-portal-architecture)
- [Basic Hierarchy](#basic-hierarchy)
- [Service Portal (sp_portal.list)](#service-portal-sp_portallist)
- [Pages (sp_page.list)](#pages-sp_pagelist)
- [Widgets (sp_widget.list)](#widgets-sp_widgetlist)
- [Widget Instance](#widget-instance)
- [Internal Execution Flow](#internal-execution-flow)
- [Client Controller vs Server Script](#client-controller-vs-server-script)
- [Client-Server Communication](#client-server-communication)
- [AngularJS in Service Portal](#angularjs-in-service-portal)
- [Service Portal Development Process](#service-portal-development-process)
- [Important Service Portal Features](#important-service-portal-features)
- [Service Portal vs UI Builder](#service-portal-vs-ui-builder)

---

## Service Portal Overview

- ServiceNow **Service Portal is a front-end framework** used to build customized, responsive, and user-friendly web portals on the ServiceNow platform.
- It allows developers to create website-like experiences where users can access services, submit requests, view records, and interact with ServiceNow applications.

---

## ServiceNow UI Evolution

| Year | Technology | Description |
|---|---|---|
| 2015 | **Classic UI** | Traditional ServiceNow forms, lists, and modules. |
| 2016 | **Service Portal** | AngularJS-based portal framework. |
| 2020 | **Now Experience** | Modern component-based UI framework. |
| 2021 | **UI Builder** | Visual tool for creating and configuring experiences. |
| 2026 | **Lux** | Newer UI development experience. |

---

## Service Portal Architecture

The Service Portal configuration landing page offers these tools:

| Tool | Purpose |
|---|---|
| **Branding Editor** | Customize portal title, logo and theme colors. Preview changes as you make them. |
| **Designer** | Create and lay out pages with drag-and-drop functionality. Preview pages as you make changes. |
| **Page Editor** | Configure the properties of pages, containers and widgets from a map view. |
| **Widget Editor** | Create widgets from scratch or customize an existing one. Write HTML, CSS and JavaScript with real-time preview. |
| **New Portal** | Create a new Service Portal. |
| **Get Help** | Browse guides, tutorials and videos to learn how to set up, configure and customize portals. |

### Core Components

| Component | Purpose |
|---|---|
| Portal | Main entry point of the website. |
| Pages | Individual pages inside the portal. |
| Widgets | Reusable UI elements. |
| Widget Instances | Configured placements of widgets on pages. |
| Menus | Navigation between pages. |
| Themes | Overall portal appearance. |
| Dependencies | External libraries or resources required by widgets. |
| CSS | Styling and layout. |
| System UI | Platform UI resources and related configurations. |

---

## Basic Hierarchy

```
ServiceNow Platform
        │
        ▼
  Service Portal
        │
        ├──► Pages ──► Widget Instances ──► Widgets
                                              │
                                              ├── HTML
                                              ├── CSS
                                              └── Client Controller
                                                       │
                                                       ▼
                                                 Server Script
```

- Solid arrows = primary flow
- Dotted arrows = data / interaction flow (Server Script exchanges data with Widget Instances and Widgets)

---

## Service Portal (sp_portal.list)

- A **Portal is the main website** that users access through a **URL**.
- Each portal has a **URL suffix**.

```
https://instance.service-now.com/employee
```

**Key fields on the Portal record:**
- Title
- URL suffix
- Homepage
- KB home page
- Login page
- 404 page
- Catalog home page
- Catalog category home page
- Main menu
- Theme
- Logo, Logo Alt Text, Icon
- Quick start config
- CSS variables
- Inactive (checkbox)

---

## Pages (sp_page.list)

- Pages are **individual web pages** inside a Service Portal.
- Each page can contain **multiple widget instances**.

**Examples:**
- Homepage
- My Requests
- Incident Dashboard
- Knowledge Page
- Service Catalog Page

Developers can arrange widgets on a page using the Service Portal **page layout and containers**.

**Key fields on the Page record:**
- Title
- ID
- Application
- Public / Draft (checkboxes)
- Roles
- Short description
- Page Specific CSS
- Dynamic page title
- Use SEO script

---

## Widgets (sp_widget.list)

Widgets are **reusable building blocks** used to create the user interface in Service Portal.

A widget contains four main development sections:
1. HTML Template
2. CSS / SCSS
3. Client Controller
4. Server Script

A widget can also have additional configurations such as **Option Schema, Dependencies, and Link Function**.

### HTML Template
Defines the **structure** of the widget.

```html
<div class="student-card">
  <h2>{{c.data.name}}</h2>
  <button ng-click="c.showMessage()">
    View Details
  </button>
</div>
```

### CSS / SCSS
Controls the **visual appearance** of the widget.

```css
.student-card {
  padding: 20px;
  border-radius: 10px;
  background: #ffffff;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}
```

### Client Controller
Handles **frontend logic and user interactions**. Uses AngularJS.

```javascript
api.controller = function() {
  var c = this;
  c.showMessage = function() {
    alert("Welcome to Service Portal");
  };
};
```

### Server Script
Handles **backend operations**. Executes on the ServiceNow server and can retrieve or update records using GlideRecord.

```javascript
(function() {
  data.message = "Welcome to ServiceNow";
})();
```

### Option Schema
Allows developers to configure widget properties, such as:
- Widget title
- Background color
- Display message
- Number of records
- Whether a feature is enabled

### Dependencies
Allow widgets to use required external libraries, scripts, stylesheets, or other resources.

### Link Function
Used for DOM-related initialization and interaction with the rendered widget element.

---

## Widget Instance

- A Widget Instance is an **individual configured placement of a widget on a page**.
- The same widget can be placed on multiple pages with different configurations.

**Example: Student Dashboard Page**

```
Student Dashboard Page
   ├── Widget Instance 1 ──► Student Information Widget
   ├── Widget Instance 2 ──► Attendance Widget
   └── Widget Instance 3 ──► Notifications Widget
```

---

## Internal Execution Flow

```
User
  → Opens Portal URL
  → Service Portal Loads
  → Requested Page Loads
  → Widget Instances are Rendered
  → Widget Server Scripts Execute
  → Server Prepares Widget Data
  → Data is Passed to the Browser
  → Client Controller Handles UI Logic
  → HTML + CSS Render the Interface
  → User Views the Final Webpage
```

---

## Client Controller vs Server Script

| Client Controller | Server Script |
|---|---|
| Executes in the browser | Executes on the server |
| Handles frontend logic | Handles backend operations |
| Uses AngularJS | Uses server-side JavaScript |
| Handles clicks and events | Retrieves and updates records |
| Manages UI data | Uses GlideRecord |
| Communicates with server | Returns data to client |

### Example: Client Controller

```javascript
api.controller = function() {
  var c = this;
  c.getUsers = function() {
    c.server.get({
      action: "get_users"
    }).then(function(response) {
      c.data.users = response.data.users;
    });
  };
};
```

### Example: Server Script

```javascript
(function() {
  if (input && input.action == "get_users") {
    data.users = [];
    var gr = new GlideRecord("sys_user");
    gr.setLimit(10);
    gr.query();
    while (gr.next()) {
      data.users.push({
        name: gr.getValue("name")
      });
    }
  }
})();
```

---

## Client-Server Communication

Service Portal provides methods to communicate between the Client Controller and Server Script.

### c.server.get()
Sends specific input to the Server Script and receives a response.

```javascript
c.server.get({
  action: "get_users"
}).then(function(response) {
  c.data.users = response.data.users;
});
```

### c.server.update()
Sends the widget's current data to the Server Script and receives a response.

```javascript
c.data.action = "save_record";
c.server.update().then(function(response) {
  console.log("Server response received");
});
```

### Difference

| Method | Purpose |
|---|---|
| `c.server.get()` | Sends specific input and receives a response. |
| `c.server.update()` | Sends current widget data and receives a response. |
| `c.server.refresh()` | Re-runs the widget server script and refreshes its data. |

> **Note:** All three methods communicate with the server, but they have different purposes.

---

## AngularJS in Service Portal

Service Portal uses **AngularJS** as its frontend framework.

| Concept | Purpose |
|---|---|
| `$scope` | Provides scope for binding data and functions. |
| `ng-model` | Binds input values. |
| `ng-repeat` | Repeats HTML elements. |
| `ng-click` | Handles click events. |
| `ng-if` | Conditionally displays elements. |
| `ng-show` | Shows or hides elements. |
| `ng-hide` | Hides or displays elements. |
| `{{ }}` | Displays bound values. |

---

## Service Portal Development Process

1. Open ServiceNow Instance
2. Navigate to **Service Portal > Widgets**
3. Click **New**
4. Enter the Widget Name
5. Write the HTML Template
6. Add CSS Styling
7. Write the Client Controller
8. Add the Server Script
9. Configure Option Schema (if required)
10. Save the Widget
11. Open Service Portal Designer / Page Editor
12. Add the Widget to a Page
13. Preview and Test the Portal
14. ✅ Widget Created and Working

---

## Important Service Portal Features

- Custom Pages
- Reusable Widgets
- Widget Instances
- Service Catalog Integration
- Navigation Menus
- Themes and Branding
- Responsive UI
- Search Functionality
- User Authentication
- Record Display
- Custom Dashboards
- Widget Dependencies

---

## Service Portal vs UI Builder

| Feature | Service Portal | UI Builder |
|---|---|---|
| Architecture | AngularJS | Now Experience framework |
| UI building | Widgets | Components |
| Main structure | Pages and widgets | Experiences and pages |
| Development | HTML, CSS, JavaScript | Modern component-based development |
| Design | Custom portal themes | Modern design system |
| Use case | Custom portals | Modern platform experiences |
