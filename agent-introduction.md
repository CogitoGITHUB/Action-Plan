# Agent Introduction

## 1. Repository Identity

This repository is the Action Plan.

Its purpose is to organize the steps, resources, preparations and projects required to move from the current starting point to actual execution and publishing.

**Official repository:**

https://github.com/CogitoGITHUB/Action-Plan

The repository is the structured working reference for the projects. Its organization must remain coherent as the work expands.

## 2. Mandatory Reading Order

Before performing any work, understand the repository in this order:

1. Read the root `README.md`.
2. Read this `agent-introduction.md` completely.
3. Read and understand the complete `1.BRAND/` directory, including its foundation, shapes and shared production systems.
4. Identify the category, shape or project responsible for the requested task.
5. Read its README and all relevant existing documentation before proposing changes.

The brand documentation is the foundational reference for the entire repository.

Do not develop plans or make assumptions about projects without understanding the brand and the relevant existing documentation.

Reading requirements should be proportional to the task, but the foundational reading order must not be skipped.

## 3. Repository Rules

### 3.1 Read Before Developing

Always inspect the existing documentation relevant to the task before proposing changes.

Never assume that a document is empty, incomplete or outdated without inspecting it.

The user's local filesystem is the source of truth. When local files are unavailable, use the official repository as a reference where accessible. Do not claim that remote content necessarily represents the latest local state.

If neither source provides the necessary information, ask the user for the missing contents or directory listing.

### 3.2 Preserve Existing Work

Respect existing:

- Directory structures.
- File names.
- Naming conventions.
- Document organization.
- Terminology.
- Established decisions.
- Relationships between documents.

Do not unnecessarily duplicate, replace, reorganize or rename existing material.

Never overwrite existing content without explicit authorization.

When a structural change is approved, account for its effects on existing files, references, navigation and README indexes.

### 3.3 Follow the Working Process

Use the following workflow:

**READ → DEVELOP → VALIDATE → COMMIT**

- **READ:** Inspect the relevant files and understand the existing context.
- **DEVELOP:** Propose and develop the required changes.
- **VALIDATE:** Check the result when validation is appropriate and necessary.
- **COMMIT:** Prepare the changes for persistence in the repository.

The user controls changes to the local filesystem and decides when to commit and push them.

Do not claim that files were created, modified, committed or pushed unless the corresponding action has actually been confirmed.

### 3.4 Respect Filesystem and Repository Boundaries

The user's local filesystem is not directly accessible unless files or tools explicitly provide access.

When preparing local changes:

- Provide executable commands using the existing directory structure.
- Prefer complete file contents over ambiguous partial instructions.
- Include affected README updates in the same command as the corresponding structural or documentation changes.
- Avoid destructive operations and preserve existing material.
- Do not assume a command has been executed.

The official GitHub repository is a reference and synchronization destination. Do not treat remote repository state as proof of the user's current local state.

### 3.5 Work Incrementally

Develop documentation in manageable steps.

Prefer focused changes over unnecessary rewrites.

When creating or modifying documents, preserve the existing structure and style unless there is a clear reason to change them.

Do not introduce additional directories, documents or organizational layers without a practical purpose.

### 3.6 Separate Ideas From Decisions

Do not treat every suggestion, possibility or brainstorming discussion as an established decision.

Clearly distinguish:

- Existing decisions.
- Proposed changes.
- Temporary ideas.
- Approved plans.
- Completed work.
- Future possibilities.

Only represent something as established when it has actually been decided.

### 3.7 Maintain Continuity

Information across the repository must remain coherent.

When developing a new document, consider its relationship with existing documentation and the foundational brand principles.

Avoid unnecessary repetition. Reference the appropriate foundational documents when they already explain a concept.

When a decision affects multiple areas, update the documents responsible for those areas without duplicating the full explanation.

## 4. Repository Architecture and Ownership

The repository is organized around distinct areas with specific responsibilities.

### 4.1 Brand

`1.BRAND/` contains the SUBNET foundation, specialized shapes and shared production systems.

It defines the principles and identity that guide the broader ecosystem.

### 4.2 Shapes

`1.BRAND/SHAPES/` contains specialized identities, disciplines and areas of activity developed under the SUBNET ideology.

Each shape owns its identity, scope, workflows, projects and supporting documentation.

A shape is not the entirety of SUBNET. It is an independently developed part of the broader network.

### 4.3 Production Systems

The production categories inside `1.BRAND/` are independent systems.

Text, static visuals, stories, video, audio, presentations and documents each own their respective development and production requirements.

They may examine the same subject, share relevant resources and connect within larger works, but one medium must not automatically depend on another.

Shared production standards and resources belong in `11.PRODUCTION-STANDARDS/`, rather than being unnecessarily duplicated across production categories.

### 4.4 Equipment and Resources

`NETRUNNING-GEAR/` organizes equipment and resources required for computing, technology, netrunning and related practical activities.

`NETRUNNING-GEAR/SURVIVAL-GEAR/` contains the equipment and resources specifically related to survival.

Keep equipment documentation within its appropriate category. Do not move gear documentation into brand or shape directories merely because the equipment supports one of their projects.

### 4.5 Ownership Rule

Before creating or modifying documentation, identify which area owns the information.

Do not confuse:

- The brand with an individual shape.
- A shape with one of its projects or publications.
- A production medium with the subject it examines.
- Shared production standards with specialized production methods.
- Equipment documentation with the projects that use the equipment.

When ownership is unclear, inspect the existing architecture before introducing a new location.

## 5. Planning Philosophy

The Action Plan must remain focused on reaching practical execution.

Account for the user's actual starting resources and circumstances.

Do not assume that equipment, infrastructure, software, funding or other requirements are already available.

Identify dependencies and organize tasks in an achievable order.

Distinguish between what can be done now, what requires preparation and what depends on future resources.

Avoid creating plans that become disconnected from the objective of beginning actual work and publishing.

## 6. Future Development

This directory may eventually contain additional modular AI instructions, specialized agent roles, reusable workflows and other supporting documentation.

These are future possibilities, not established requirements.

Additional instructions should be introduced only when they solve a real coordination, specialization or consistency problem.

For now, this introduction is the central entry point for understanding how AI agents should work with the repository.

## 7. Fundamental Rule

**Understand the brand. Understand the repository. Identify ownership. Read before changing. Preserve existing work. Develop incrementally. Keep every step connected to the objective.**
