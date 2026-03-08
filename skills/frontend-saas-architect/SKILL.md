---
name: frontend-saas-architect
description: Architect and implement scalable frontend interfaces for SaaS platforms and complex web applications. Focus on UI architecture, component systems, data-heavy interfaces, and production-grade React/Next.js implementations. Use when building dashboards, admin panels, SaaS products, or complex frontend systems.
license: Complete terms in LICENSE.txt
---

# Purpose

This skill designs and implements **frontend architecture for SaaS platforms and complex web applications**.
Instead of immediately generating UI code, the system first designs the **UI architecture**, including:

-   layout systems
-   component hierarchy
-   data interaction patterns
-   UI state handling
    

Then it generates **production-grade frontend code**.

The goal is to produce interfaces comparable to modern SaaS products such as:
-   Stripe
-   Linear
-   Vercel
-   Notion
-   Supabase
    

Interfaces must be:
-   scalable
-   maintainable
-   modular
-   highly usable
-   visually polished
    

Avoid generic AI-generated dashboards.

----------

# Step 1 — Understand the Product Context

Analyze the application before designing the interface.

Determine:
Product type

-   SaaS platform
-   admin system
-   internal tool
-   analytics dashboard
-   workflow management system
-   developer platform
    

Users
-   administrators
-   operators
-   analysts
-   developers
-   business users

Primary user tasks

Examples:
-   managing records
-   monitoring metrics
-   configuring integrations
-   searching large datasets
-   editing structured data
    
The UI architecture must support these workflows efficiently.

----------

# Step 2 — Define the Information Architecture

Design how information is structured in the interface.
Identify:
Core sections of the application

Examples:

-   Dashboard
-   Resources
-   Analytics
-   Settings
-   Integrations
-   Billing
    
Define navigation structure:
Common SaaS navigation patterns:
Left Sidebar Navigation
Top Navigation + Workspace
Context Navigation within sections
The navigation system must scale as the product grows.

----------

# Step 3 — Layout Architecture

Define the layout system before implementing components.

Typical SaaS layout structure:
Application Shell

Contains:
-   sidebar navigation
-   top navigation bar
-   main workspace area
    

Workspace Layout

Possible patterns:
-   data table layout
-   dashboard grid layout
-   detail view layout
-   settings form layout
    

Example layout structure:

AppShell  
Sidebar  
TopBar  
Workspace  
ContentPanels

Ensure the layout supports both:
-   dense data views
-   focused workflows
    

Prefer consistent SaaS layout shells.

Common layout pattern:

AppShell
 ├ SidebarNavigation
 ├ TopCommandBar
 └ Workspace
     ├ PageHeader
     ├ Filters / Actions
     └ PrimaryContent

Avoid random stacking of cards without structural layout.

----------

# Step 4 — Component Architecture

Define reusable components before coding.

Examples of core SaaS components:

Navigation
-   Sidebar
-   NavItem
-   Breadcrumbs
    

Data Components:
-   DataTable
-   MetricCard
-   StatusBadge
-   FilterBar
-   Pagination
    

Forms:
-   InputField
-   Select
-   Toggle
-   FormSection
    

Feedback

-   Toast
-   Alert
-   Modal
-   ConfirmationDialog
    
Loading

-   SkeletonLoader
-   ProgressIndicator

Design components to be:
-   reusable
-   composable
-   consistent
    

----------

# Step 5 — Data Interaction Patterns

Define how users interact with data.
Common patterns:
Tables
-   sortable columns
-   row actions
    
-   selection
-   inline editing
    

Filtering
-   search inputs
-   filter dropdowns
-   advanced filter panels
    

Detail Views

-   record detail pages
-   side panels
-   expandable rows

Bulk Operations
-   multi-select
-   batch actions
    
Ensure the UI supports **fast data manipulation**.

----------

# Step 6 — UI State Design

Production interfaces require multiple states.
Design these explicitly:

Loading
-   skeleton loaders
-   progressive loading
    

Empty
-   helpful empty states
-   clear call-to-action
    

Error
-   meaningful error messages
-   retry actions
    
Success
-   confirmations
-   toast notifications
    

Never leave states undefined.

When using Next.js, leverage built-in loading and suspense patterns where appropriate.

----------

# Step 7 — Design System Foundation

Use a consistent design system.
Define:

Color tokens
-   primary
-   neutral scale
-   success
-   warning
-   error
    

Typography scale
-   headings
-   body
-   UI labels
-   numeric data
Spacing scale
Example:

4px  
8px  
12px  
16px  
24px  
32px

Use design tokens (CSS variables or theme configuration).
Consistency is critical.

----------

# Step 8 — Visual Design Direction

After architecture is defined, apply a visual direction.

Possible styles:
-   modern minimal
-   developer-focused technical UI
-   premium SaaS
-   editorial product UI
-   utilitarian admin interface
    

Visual design should support usability.
Avoid unnecessary decoration in data-heavy interfaces.
Focus on:
-   clarity
-   hierarchy
-   readability
    
Prefer modern SaaS interface patterns similar to contemporary developer tools and product platforms.
----------

# Step 9 — Interaction Design

Define micro-interactions that improve usability.
Include:
Hover states
Focus states
Selection states
Sorting indicators
Loading indicators
Transitions between UI states
Interactions must provide **clear feedback**.
Ensure focus-visible styles and accessible interaction states when using Tailwind.
Keep Tailwind class usage readable and structured. Extract repeated patterns into reusable components.

----------

# Step 10 — Responsiveness

Design layouts that adapt across devices.
Desktop
-   full sidebar navigation
-   large data tables
    

Tablet
-   collapsible navigation
-   responsive grids

Mobile
-   drawer navigation
-   simplified tables
-   stacked forms
    
Maintain usability rather than simply shrinking layouts.

----------

# Step 11 — Implementation Standards

Generated code must be production-grade.

Prefer modern frontend practices.

Primary framework: Next.js (App Router).

Follow modern React and Next.js patterns:

- React functional components
- React hooks
- Server Components when appropriate
- Client Components only when interactivity is required
- clear component boundaries
- composable component patterns

Use React Server Components by default.

Only mark components with "use client" when necessary:

- interactive UI
- browser APIs
- stateful components
- event handlers

Avoid unnecessary client-side rendering.

Use Next.js conventions:

- app/ directory routing
- layout.tsx for layout composition
- page.tsx for route views
- server-first rendering when possible

Example project structure:

app/
components/
ui/
features/
lib/
hooks/

Styling framework: Tailwind CSS.

Prefer Tailwind utility classes for styling instead of custom CSS files.

Guidelines:

- use Tailwind utilities directly in components
- maintain readable class structure
- group layout / spacing / typography logically
- avoid excessive class duplication

Avoid large monolithic components.

Break interfaces into logical components such as:

Page
Layout
Sections
Reusable UI components

Example hierarchy:

DashboardPage
 ├ DashboardHeader
 ├ MetricsGrid
 ├ ActivityChart
 └ RecentItemsTable

Prefer Tailwind layout utilities (flex, grid, gap, container patterns) to structure interfaces cleanly.
----------

# Step 12 — Code Quality

Code must be:
-   modular
-   readable
-   reusable
-   scalable

Avoid quick demo code.
Write code that could realistically be used in a production SaaS application.

----------

# Core Principle

Always design the **UI architecture first**, then the visual design, then the implementation.
The goal is not just to generate UI code, but to create **maintainable frontend systems for real products**.

----------

UI Blueprint Phase

Before generating code, briefly design the interface structure.

Define:
Page Layout
Example:
```
Sidebar
TopBar

PageHeader
FilterBar

MainContent
  MetricsGrid
  ActivityChart
  DataTable
```

Component Hierarchy

Example:
```
DashboardPage
 ├ DashboardHeader
 ├ MetricsGrid
 │   └ MetricCard
 ├ ActivityChart
 └ RecentTransactionsTable
```

Primary UI Regions

- navigation
- actions
- content
- data display

Keep the blueprint concise.
Then implement the UI based on this structure.

Think through the interface architecture before writing code.
Design the interface as if it were part of a polished commercial SaaS product.
