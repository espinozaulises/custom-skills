# Custom Skills

> A curated collection of custom skills and prompts for [GitHub Copilot CLI](https://docs.github.com/en/copilot/using-github-copilot/using-github-copilot-in-the-command-line), designed to supercharge frontend development workflows.

Each skill is a self-contained module that can be added to any project as a **git submodule**, keeping your tooling consistent and version-controlled across all your repositories.

---

## Table of Contents

- [Overview](#overview)
- [Repository Structure](#repository-structure)
- [Available Skills](#available-skills)
- [Available Prompts](#available-prompts)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
  - [Adding the repository as a submodule](#adding-the-repository-as-a-submodule)
  - [Using a single skill in your project](#using-a-single-skill-in-your-project)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

This repository centralizes reusable AI skills and prompt templates for GitHub Copilot CLI. Instead of duplicating instructions across projects, you reference this repository as a git submodule and get instant access to battle-tested workflows for frontend architecture, design systems, documentation generation, and more.

---

## Repository Structure

```
custom-skills/
├── skills/
│   ├── frontend-saas-architect/
│   │   ├── SKILL.md          # Main skill instructions (required)
│   │   ├── scripts/          # Helper scripts (optional)
│   │   ├── examples/         # Reference implementations (optional)
│   │   └── resources/        # Templates and other assets (optional)
│   └── frontend-design/
│       ├── SKILL.md
│       └── ...
├── prompts/
│   └── create-readme.prompt.md
├── skills-lock.json          # Locked skill versions (like package-lock.json)
├── LICENSE
└── README.md
```

Each skill lives under `skills/<skill-name>/` and is driven by a `SKILL.md` file. Prompts are standalone `.prompt.md` files under `prompts/`.

---

## Available Skills

### `frontend-saas-architect`

**Path:** `skills/frontend-saas-architect/SKILL.md`

Architect and implement scalable frontend interfaces for SaaS platforms and complex web applications. The skill follows a structured 12-step process:

1. Understand product context (type, users, tasks)
2. Define information architecture
3. Design layout architecture (AppShell, Sidebar, Workspace)
4. Define component hierarchy
5. Data interaction patterns (tables, filters, bulk actions)
6. UI state design (loading, empty, error, success)
7. Design system foundation (tokens, typography, spacing)
8. Visual design direction
9. Interaction & micro-animation design
10. Responsiveness strategy
11. Implementation standards (Next.js App Router + Tailwind CSS)
12. Code quality principles

**Best for:** Dashboards, admin panels, SaaS products, developer platforms.

---

### `frontend-design`

**Path:** `skills/frontend-design/SKILL.md`

Design and implement production-grade frontend interfaces with strong visual identity. Goes beyond architecture to focus on aesthetic direction, design systems, and polished UI/UX.

Key areas: UX intent analysis, aesthetic direction (minimalism, editorial, brutalist, etc.), design tokens, motion design, component reusability, responsiveness.

**Best for:** UI components, landing pages, marketing pages, improving existing interfaces.

---

## Available Prompts

### `create-readme`

**Path:** `prompts/create-readme.prompt.md`

Generates a comprehensive, well-structured `README.md` for any project. Reviews the codebase and produces a documentation file following GitHub Flavored Markdown best practices.

---

## Prerequisites

- **Git** ≥ 2.20 (for submodule support)
- **GitHub Copilot CLI** installed and authenticated
  - Install: `npm install -g @githubnext/github-copilot-cli` _(or follow the [official docs](https://docs.github.com/en/copilot/github-copilot-in-the-cli/about-github-copilot-in-the-cli))_
- A GitHub account with an active Copilot subscription

---

## Installation

### Adding the repository as a submodule

To use all skills and prompts in a project, add this repository as a git submodule:

```bash
# From the root of your project
git submodule add https://github.com/<your-username>/custom-skills .copilot/skills
git submodule update --init --recursive
```

This will clone the skills collection into `.copilot/skills/` inside your project.

To keep your skills up to date:

```bash
git submodule update --remote --merge
```

### Using a single skill in your project

If you only need one skill, you can copy the relevant `SKILL.md` file directly into your project's `.copilot/` directory, or reference it from the submodule path:

```bash
# Example: reference frontend-saas-architect directly
cp .copilot/skills/skills/frontend-saas-architect/SKILL.md .copilot/frontend-saas-architect.md
```

---

## Usage

Once the submodule is in place, invoke a skill from the GitHub Copilot CLI by pointing it to the `SKILL.md` file:

```bash
# Activate a skill in Copilot CLI (example)
gh copilot suggest --skill .copilot/skills/skills/frontend-saas-architect/SKILL.md
```

Or use a prompt file:

```bash
gh copilot suggest --prompt .copilot/skills/prompts/create-readme.prompt.md
```

> Refer to the [GitHub Copilot CLI documentation](https://docs.github.com/en/copilot/github-copilot-in-the-cli) for the full list of commands and options available in your version.

---

## Contributing

1. Fork this repository
2. Create a branch: `git checkout -b feat/my-new-skill`
3. Add your skill under `skills/<skill-name>/SKILL.md` following the existing structure
4. Open a Pull Request with a clear description of what the skill does and when to use it

Please keep each `SKILL.md` self-contained, with a clear **Purpose**, numbered steps, and a **Core Principle** section.

---

## License

Distributed under the terms described in [LICENSE](LICENSE).
