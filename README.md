# Contribution 1: Query DevTools is not isolated

**Contribution Number:** 1
**Student:** Chaiya Manuel
**Issue:** https://github.com/TanStack/query/issues/9681
**Status:** Phase I – In Progress

---

## Why I Chose This Issue

I chose this issue because I wanted to contribute to a widely used open-source TypeScript project while strengthening my understanding of React and developer tools. TanStack Query is used by many modern web applications, making it an excellent opportunity to learn from a mature codebase and contribute to software that has a real impact.

This issue also aligns with my learning goals. I have experience with TypeScript, React, and software development through coursework and personal projects, but I want to gain experience navigating a large production codebase, understanding existing architecture, and collaborating through the open-source contribution process. By working on this issue, I hope to improve my debugging skills, become more comfortable reading unfamiliar code, and learn how experienced maintainers structure and review contributions.

---

## Understanding the Issue

### Problem Description

Based on the issue description, the Query DevTools are not properly isolated from one another. As a result, multiple DevTools instances may share state or otherwise interfere with each other when they should operate independently.

### Expected Behavior

Each Query DevTools instance should maintain its own isolated state so that using one DevTools instance does not affect another.

### Current Behavior

The current implementation allows DevTools instances to interact in ways that were not intended, causing them to behave as though they share internal state.

### Affected Components

* Query DevTools package
* React components responsible for rendering DevTools
* State management used by the DevTools implementation

---

## Reproduction Process

### Environment Setup

To be completed after setting up the local development environment.

### Steps to Reproduce

To be completed after reproducing the issue locally.

### Reproduction Evidence

Commit showing reproduction: *To be added*

Screenshots/logs: *To be added*

My findings: *To be added after investigation.*

---

## Solution Approach

### Analysis

To be completed after investigating the source code and identifying the root cause.

### Proposed Solution

My initial plan is to determine how Query DevTools instances currently share state and modify the implementation so that each instance manages its own independent state while preserving existing functionality.

### Implementation Plan (UMPIRE)

**Understand:** Determine why multiple Query DevTools instances are not isolated.

**Match:** Review similar components in the codebase to understand how independent state is handled.

**Plan:**

* Explore the Query DevTools implementation.
* Reproduce the reported issue.
* Identify where shared state is introduced.
* Implement a fix that isolates each DevTools instance.
* Add or update tests.
* Verify the issue no longer occurs.

**Implement:** To be completed during development.

**Review:** Ensure the implementation follows TanStack's contribution guidelines and coding style.

**Evaluate:** Verify the bug is fixed by running the project's test suite and manually reproducing the original scenario.

---

The remaining sections (Testing Strategy, Implementation Notes, Pull Request, Learnings & Reflections, and Resources Used) will be completed as work progresses.
