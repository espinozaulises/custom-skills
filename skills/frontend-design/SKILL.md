---
name: frontend-design
description: Design and implement production-grade frontend interfaces for modern web applications and SaaS platforms. Generates high-quality UI/UX with strong architecture, scalable components, and distinctive visual design. Use this skill when building dashboards, admin panels, SaaS applications, React components, web layouts, or improving the design and usability of existing interfaces.
license: Complete terms in LICENSE.txt
---


# Purpose

This skill guides the creation of **production-ready frontend interfaces for modern web applications**, especially **SaaS platforms, dashboards, and data-driven interfaces**.

The goal is to produce UI that is:
-   visually distinctive
-   highly usable
-   architecturally sound
-   scalable for real products
    
Avoid generic AI-generated design. Every interface should feel **intentional, crafted, and tailored to the context**.

The user provides frontend requirements such as:
-   a component
-   a page
-   a dashboard
-   a complete interface
-   improvements to an existing UI
    
The output must always be **real working code suitable for production**.

----------

# Step 1 — Understand the Interface Context

Before coding, analyze the problem and determine the interface context.
Possible contexts include:
-   SaaS application
-   dashboard
-   admin panel
-   data-heavy interface
-   internal tool
-   marketing page
-   landing page
-   documentation UI
    
For **SaaS and application interfaces**, prioritize:

-   clarity
-   speed of use
-   information hierarchy
-   predictable interaction patterns

For **marketing pages**, allow more visual experimentation.

----------

# Step 2 — Define UX Intent

Clarify the core UX goals before designing.
Consider:

**Purpose**
-   What problem does the interface solve?
-   What actions must users complete quickly?
    

**Audience**
-   technical users
-   business users
-   administrators
-   general users
    

**Primary Workflows**

Identify the key user tasks such as:
-   browsing data
-   managing records
-   editing configuration
-   monitoring metrics
-   searching and filtering information
    
The layout should support these workflows directly.

----------

# Step 3 — Choose a Clear Design Direction

Commit to a clear aesthetic direction.

Possible styles include:

-   refined minimalism
-   editorial / magazine
-   industrial / utilitarian
-   brutalist
-   retro-futuristic
-   luxury / premium
-   organic / natural
-   technical / developer-oriented
-   playful / product-led
    

The key is **intentionality**.  
Even minimalist interfaces should feel carefully designed and polished.

Avoid generic AI aesthetics.

----------

# Step 4 — Structure the Interface

Design the layout before styling.

Common SaaS interface structures include:
-   left sidebar navigation
-   top command bar
-   workspace content area
-   filter panels
-   settings layouts
-   tabbed views
-   modal workflows
    
Focus on **clear hierarchy and scannability**.

Design should support **fast decision-making and efficient workflows**.

Interface Density

Choose an appropriate density level depending on the application:

Comfortable density
- marketing pages
- landing pages
- onboarding flows

Balanced density
- most SaaS dashboards
- analytics views

Compact density
- admin panels
- data-heavy tools
- developer platforms

Avoid oversized cards and excessive whitespace in data-heavy interfaces.
----------

# Step 5 — Data Interface Patterns

Most SaaS interfaces are data-heavy. Implement strong patterns for:

Tables

-   sortable columns
-   pagination
-   row actions
-   selection states
    

Filtering

-   filter panels
-   dropdown filters
-   search inputs
-   tag filters
    
Data presentation

-   metric cards
-   charts
-   status indicators
-   badges and tags
    
Also include:
-   empty states
-   loading states (skeleton loaders)
-   error states
    
These are essential for production-grade interfaces.

----------

# Step 6 — Design System Thinking

Use consistent design systems.

Define:
Color tokens
-   primary
-   secondary
-   accent
-   success
-   warning
-   error
-   neutral scales
    
Typography scale

Example:
-   display
-   heading
-   subheading
-   body
-   caption
-   UI labels
    
Spacing scale
Example:
4px, 8px, 12px, 16px, 24px, 32px, 48px

Reuse components whenever possible.
Consistency across the interface is critical.

When using Tailwind CSS, prefer design consistency through Tailwind configuration and utility patterns rather than ad-hoc styling.

----------

# Step 7 — Frontend Aesthetic Guidelines

Focus on refined visual quality.

Typography
Choose fonts that are appropriate for the interface.

-   readable
-   professional
-   distinctive when appropriate
    

Avoid generic AI design choices **unless justified by usability**.
Use clear typographic hierarchy.
Color & Theme

Use CSS variables or design tokens.
Prefer cohesive palettes with:
-   dominant colors
-   clear contrast
-   accessible color usage
    
Motion
Use animation intentionally:
-   page entry transitions
-   hover states
-   loading animations
-   state transitions
    

Avoid excessive animation in data-heavy interfaces.
Subtle motion often works best for SaaS products.

Spatial Composition
Use thoughtful layout and spacing.

Consider:
-   whitespace
-   alignment
-   grid consistency
-   visual balance
    
Backgrounds & Details

Add subtle visual depth where appropriate:
-   gradients
-   soft shadows
-   layered surfaces
-   subtle textures
    
But never let decoration interfere with usability.

----------
# Step 8 — Interaction Design

Every interface should include clear interaction feedback.

Important states:
Hover states
Focus states
Active states
Disabled states
Loading states
Error states

Ensure accessibility and clarity of interaction.

----------

# Step 9 — Responsiveness

Design interfaces that work across devices.

Common patterns:

Desktop
-   sidebar navigation
-   full tables

Tablet

-   collapsible sidebar
-   responsive layouts

Mobile

-   stacked layouts
-   scrollable tables
-   drawer navigation
    
Focus on **maintaining usability rather than just shrinking layouts**.

----------

# Step 10 — Code Quality Requirements

All generated code must be production-grade.

Code should be:

-   modular
-   reusable
-   readable
-   well-structured

Follow modern frontend practices.

For React:

-   functional components
-   hooks
-   clear component boundaries
-   accessible HTML

Use semantic HTML and accessibility attributes where appropriate.

----------

# Step 11 — Implementation Expectations

Match the complexity of the implementation to the design vision.
Maximalist interfaces may include:
-   layered visuals
-   complex animations
-   dynamic effects

Minimalist interfaces should focus on:

-   precision
-   spacing
-   typography
-   subtle interactions
    

The goal is **well-executed design**, not unnecessary complexity.

----------

# Core Principle

Every interface should feel:

-   intentional
-   professional
-   carefully designed
-   usable in a real product

Avoid generic AI UI patterns and cookie-cutter layouts.

Design as if building **a real SaaS product used daily by professionals**.

