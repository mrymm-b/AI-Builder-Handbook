# AI Builder Handbook
## A Practical Guide for Building Any Project with AI

This handbook turns the AI Fluency for Builders concepts into a reusable process for any future project: a web app, mobile app, SaaS product, internal tool, prototype, or individual feature.

The core idea:

> AI can accelerate implementation, but it does not automatically know what should be built, who it is for, why it matters, or whether the result is actually good.

As the builder, you keep control of the important decisions:

1. Understand the problem.
2. Decide what to delegate to AI.
3. Describe the work clearly.
4. Evaluate what AI produces.
5. Take responsibility for what you ship.

---

# 1. What Is a Builder?

A builder does not have to be only a software engineer, designer, or product manager.

A builder is the person who takes a real problem and turns it into a useful working product.

## Your responsibilities

You are responsible for:

- Understanding the user.
- Identifying the real problem.
- Deciding what should and should not be built.
- Prioritizing features.
- Defining success.
- Giving AI useful context and instructions.
- Reviewing AI-generated work.
- Testing the product.
- Deciding whether something is ready to ship.

## What AI can help with

AI is especially useful for:

- Research and exploration.
- First drafts.
- Boilerplate code.
- Components and APIs.
- Test generation.
- Refactoring.
- Architecture options.
- Debugging.
- Analyzing logs.
- Finding edge cases.
- Documentation.

## What should not be delegated blindly

Stay closely involved in:

- Understanding real user needs.
- Defining the core problem.
- Important product decisions.
- Feature prioritization.
- Evaluating UX.
- Privacy and safety decisions.
- Determining whether the product actually solves the problem.
- Final shipping decisions.

---

# 2. The Builder Brief

## What is it?

A Builder Brief is a reusable context document that introduces your project and your role to an AI assistant.

Instead of explaining the project from scratch in every conversation, paste the brief at the beginning.

## Why is it useful?

Without enough context, AI may:

- Recommend the wrong technology.
- Suggest features you already rejected.
- Ignore budget or timeline constraints.
- Overengineer the solution.
- Make assumptions that conflict with your goals.
- Forget requirements such as mobile support, RTL, privacy, or accessibility.

## What should it contain?

### A. What I Am Building

Include:

- Product name.
- What it does.
- Who it serves.
- The problem it solves.
- Current stage.

### B. My Role

Example:

> I am the founder and product builder. I own product decisions, prioritization, UX direction, and final quality. I use AI for implementation, research, drafting, and technical support, but I remain responsible for product decisions and shipping.

### C. Constraints

Examples:

- Team size: solo builder.
- Budget: limited.
- Stack: Next.js + Supabase.
- Timeline: six weeks.
- Arabic-first.
- RTL must work correctly.
- Mobile-first.
- Avoid unnecessary infrastructure.

### D. Where AI Should Help

Examples:

- Coding.
- Testing.
- Technical research.
- Architecture exploration.
- Debugging.
- Documentation.

### E. Where AI Should Not Decide Alone

Examples:

- Pricing.
- Product positioning.
- Feature priority.
- User problem definition.
- Major UX decisions.
- Launch readiness.

## Reusable Builder Brief Template

```md
# Builder Brief

## Product
[What am I building?]

## Users
[Who uses it? Be specific.]

## Problem
[What real problem does it solve?]

## My Role
I own:
- ...
- ...
- ...

## Current Stage
[Idea / Prototype / MVP / Production]

## Constraints
- Team:
- Budget:
- Timeline:
- Stack:
- Platforms:
- Non-negotiables:

## AI Should Help With
- ...
- ...

## AI Should Not Decide Alone
- ...
- ...

## Definition of Success
- ...
- ...
```

---

# 3. The 4Ds Framework

The 4Ds are four competencies for working effectively with AI.

## D1 — Delegation

**Question:** What should AI handle, and what should remain with me?

## D2 — Description

**Question:** How do I communicate the task, context, constraints, and intent clearly enough for AI to execute well?

## D3 — Discernment

**Question:** How do I determine whether the AI output is correct, useful, high-quality, and appropriate?

## D4 — Diligence

**Question:** How do I take responsibility for AI-assisted work before and after shipping?

These are not rigid sequential phases.

A real workflow may look like:

> Delegate → Describe → Build → Evaluate → Discover a problem → Improve the description → Delegate differently → Build again

Moving backward is normal.

---

# 4. Delegation

Delegation means deciding how much control AI receives for a task.

The goal is not:

> How can AI do everything?

The better question is:

> Which parts benefit from AI's speed while keeping important judgment under my control?

## Mode 1 — Automation

AI performs the task and you review the result.

Good candidates:

- Boilerplate.
- Formatting.
- Basic test generation.
- Code cleanup.
- Simple documentation.
- Summarization.
- Repetitive transformations.

Example:

> Generate TypeScript interfaces from this API schema.

---

## Mode 2 — Augmentation

You and AI work on the problem together.

Good candidates:

- Architecture.
- Product requirements.
- UX decisions.
- Debugging.
- Feature scoping.
- Evaluating trade-offs.

Instead of:

> Design my architecture.

Try:

> Give me three architecture options under these constraints. Explain the trade-offs, then I will choose.

You keep the decision.

---

## Mode 3 — Agency

AI operates with some independence inside boundaries you define.

Examples:

- An agent reviewing pull requests.
- An agent searching for bugs.
- An agent analyzing logs.
- An agent processing a recurring workflow.

For Agency, define:

- What AI may do.
- What it may not do.
- When it must stop.
- When it must ask you.
- What requires human approval.
- What evidence it must provide.

---

# 5. The Builder's Toolkit: Six Capabilities

## 1. Empathy

Understanding users, context, frustrations, goals, and unspoken needs.

## 2. Design

Turning those needs into a useful experience.

## 3. Architecture

Determining how the system should be structured.

## 4. Implementation

Writing and connecting the actual software.

## 5. Judgment

Evaluating whether what was built is correct, useful, appropriate, and good.

## 6. Shipping

Putting the product into the real world responsibly and monitoring what happens.

## Where is AI strongest?

Usually:

- Implementation.
- Parts of architecture.
- Drafting.
- Analysis.

## Where is AI weaker?

Especially:

- Empathy.
- Human judgment.
- Understanding unspoken context.
- Knowing whether the product truly made a difference.
- Taking responsibility for real-world consequences.

---

# 6. Start With a Problem Brief

Before asking AI to build anything, write a short Problem Brief.

The goal is to separate:

> What should we build?

from:

> How should we build it?

## Who is the user?

Do not write:

> Students.

Be specific:

> High-school students primarily using smartphones who need fast revision before exams.

## What do they actually need?

Do not immediately describe a feature.

Instead of:

> They need a study app.

Try:

> They need a faster way to find the correct material without wasting time searching across multiple sources.

## What outcome are they trying to achieve?

Ask:

> What should become easier, faster, safer, cheaper, or less frustrating after using this product?

## What are the real constraints?

Examples:

- Limited budget.
- Solo developer.
- Weak devices.
- Slow internet.
- Privacy requirements.
- Tight deadline.
- No native app for MVP.
- Arabic-first interface.
- Limited technical skill among administrators.

## Problem Brief Template

```md
# Problem Brief

## Users
...

## Their Real Problem
...

## Desired Outcome
...

## Current Workaround
...

## Main Frustrations
...

## Constraints
...

## What a Great Experience Should Feel Like
...
```

---

# 7. User Voice → Product Requirement → Technical Spec → AI Instruction

This translation chain is one of the most important concepts.

Skipping steps increases the chance that AI builds the wrong thing correctly.

## Stage 1 — User Voice

The raw statement from the user.

Example:

> "I want to know how busy the clinic is before I leave home."

This is valuable, but not yet buildable.

There may be unspoken context:

- The patient may have a child with them.
- They may have waited two hours previously.
- They may be comparing clinics.
- They may need to make a decision quickly.

AI cannot automatically know all of this.

The builder investigates and interprets it.

## Stage 2 — Product Requirement

Convert the raw need into a measurable product decision.

Example:

> Patients can view an estimated clinic wait time from a mobile-friendly web page without creating an account.

Decisions hidden inside this:

- Web page, not native app.
- Estimated time, not exact time.
- Mobile-friendly.
- No account.

These are product decisions. Do not let them happen accidentally inside generated code.

## Stage 3 — Technical Specification

Explain how the requirement should work technically.

Example:

> Build a responsive web page that fetches wait-time data from `/api/wait-times`, caches the result for five minutes, displays the latest estimate, and shows the timestamp of the last successful update.

## Stage 4 — AI Instruction

Now provide implementation instructions, constraints, data shape, edge cases, and tests.

```txt
Build this feature using Next.js and TypeScript.

Requirements:
- Mobile-first.
- No login required.
- Fetch from /api/wait-times.
- Show estimated wait time.
- Show the timestamp of the last successful update.
- Refresh every five minutes.
- Handle API timeouts gracefully.
- If data is unavailable, display a clear unavailable state instead of showing 0.

Acceptance tests:
1. ...
2. ...
3. ...
```

The prompt is the **last translation layer**, not the first.

---

# 8. Description Is More Than Prompt Engineering

Weak:

> Make the interface look professional.

Better:

> Make the current wait time the largest text element on the page. Use one primary status card, place the last-updated timestamp directly underneath it, and show only one primary action above the fold.

Another weak critique:

> The page feels cluttered.

Better:

> Limit the first screen to four essential elements. Move secondary details into an expandable section and increase spacing between the primary sections.

## Rule

Whenever you think:

- Too cluttered.
- Too boring.
- Doesn't feel premium.
- Confusing.
- Too AI-looking.

Ask:

> What observable design change would fix this?

Translate taste into executable constraints.

---

# 9. Acceptance Tests

Acceptance tests define what "done" means.

They are powerful because they reduce ambiguity.

## Weak

> The product should be easy to use.

## Strong

> A first-time user on a basic smartphone can find the current estimated wait time within 30 seconds without creating an account.

## Good acceptance tests are

- Concrete.
- Observable.
- Measurable when appropriate.
- Pass/fail.
- Connected to user outcomes.

## Template

```md
# Acceptance Tests

- [ ] A first-time user can ...
- [ ] The system displays ...
- [ ] When X fails, the system ...
- [ ] The page works correctly on ...
- [ ] A user cannot access ...
- [ ] The system completes X within ...
```

Giving tests to AI tells it both:

1. What to build.
2. How success will be evaluated.

---

# 10. Edge Cases

AI often produces a good happy path.

Real products fail outside the happy path.

Ask:

- What if the API fails?
- What if it takes 10 seconds?
- What if data is missing?
- What if data conflicts?
- What if the user presses the button twice?
- What if internet drops?
- What if text is extremely long?
- What if there are zero results?
- What if there are 10,000 results?
- What if two operations happen simultaneously?

## Edge Case Prompt

```txt
Before implementing this feature, identify the 10 most important edge cases.

For each edge case, explain:
1. What could go wrong.
2. What the expected product behavior should be.
3. How we should test it.

Do not implement until the edge cases are visible to me.
```

This exposes decisions AI might otherwise make silently.

---

# 11. Discernment: The Five Evaluation Lenses

Once AI builds something, do not stop at:

> It runs.

Evaluate it through five lenses.

## Lens 1 — Functional Integrity

**Question:** Does it actually work?

Look for:

- Bugs.
- Incorrect logic.
- Validation issues.
- Security vulnerabilities.
- Broken states.
- Data inconsistencies.

Relevant tests:

- Unit.
- Integration.
- Regression.
- Edge cases.
- End-to-end.

Functional integrity is necessary, but not sufficient.

---

## Lens 2 — Production Readiness

**Question:** Does it work well under real-world conditions?

Think about:

- Performance.
- Scalability.
- Reliability.
- Network failures.
- Traffic spikes.
- Database failures.
- Slow APIs.
- Retries.
- Timeouts.
- Concurrency.

Example:

What happens when 500 users refresh simultaneously?

What happens when an API is five seconds slower than expected?

Does the interface:

- Freeze?
- Display stale data?
- Show an error?
- Retry?
- Fail gracefully?

## Production Review Prompt

```txt
Review this implementation as if it were going to production tomorrow.

Identify:
- scalability risks
- performance risks
- reliability risks
- hidden assumptions
- external dependency risks
- likely failure modes

For each issue, explain its severity and the smallest reasonable mitigation.
```

---

## Lens 3 — Problem Fit

**Question:** Did we build the right thing?

AI can perfectly implement a requirement while the requirement itself is wrong.

Example:

A user says:

> "I need filters."

The deeper problem may be:

> "There are too many poorly ranked results."

The correct solution could be better search or ranking, not filters.

Before polishing a feature, ask:

> Does this actually solve the user's underlying problem?

---

## Lens 4 — Experience Quality

**Question:** Is the experience actually good?

Check:

- Clarity.
- Ease of use.
- Information hierarchy.
- Accessibility.
- Feedback.
- Error handling.
- Mobile usability.
- Cognitive load.

AI recognizes design patterns. That does not mean it automatically has good product taste.

---

## Lens 5 — Responsible Impact

**Question:** Is this responsible?

Consider:

- Privacy.
- Security.
- Bias.
- Accessibility.
- Misuse.
- Harm.
- Unintended consequences.
- Incorrect assumptions about users.

## Responsible Review Prompt

```txt
Act as a responsible product reviewer.

Analyze this feature for:
- privacy risks
- bias risks
- security risks
- misuse cases
- accessibility risks
- unintended consequences
- assumptions about users that may not be true

Separate critical risks from minor concerns.
```

---

# 12. UX Principles for AI Builders

As implementation becomes easier, design and UX become more important.

You do not need to become a professional designer.

You need enough design literacy to:

1. Recognize a good experience.
2. Describe it.
3. Evaluate what AI builds.
4. Explain the gap.
5. Iterate.

## Clarity

Users should quickly understand:

- What this product does.
- What they can do.
- What they should do next.

Respect existing mental models.

## Hierarchy

Important information should visually look important.

Use:

- Size.
- Weight.
- Position.
- Spacing.
- Grouping.

## Progressive Disclosure

Do not show everything at once.

Show what users need now and secondary information when needed.

## Accessibility

Accessibility is a baseline requirement.

Think about:

- Screen readers.
- Keyboard navigation.
- Color contrast.
- Focus states.
- Accessible labels.
- Text size.
- Touch targets.

Ask AI explicitly. Do not assume it will include these automatically.

## Feedback and Responsiveness

When users perform an action, the interface should acknowledge it.

Provide:

- Loading states.
- Success confirmation.
- Error messages.
- Empty states.
- Disabled states when appropriate.

Bad:

> Error 500.

Better:

> We couldn't load the latest information. Please try again in a moment.

---

# 13. How to Ask AI for Better UI

Weak:

> Make this look good.

Better:

```txt
Design this screen using the following UX constraints:

- One clear primary action.
- Strong visual hierarchy.
- Maximum three cards above the fold.
- Minimum 16px body text.
- Clear loading, empty, success, and error states.
- Mobile-first layout.
- Accessible color contrast.
- Keyboard-accessible interactions.
- Avoid decorative elements unless they improve comprehension.

Before implementing, explain the intended hierarchy in five bullets.
```

---

# 14. Diligence

Diligence means taking responsibility for what you build with AI.

AI assistance does not transfer responsibility away from you.

You should understand:

- What the code does.
- What assumptions were made.
- What risks exist.
- What was tested.
- What remains uncertain.

## After a substantial AI-generated implementation

```txt
Review the implementation you just produced.

Tell me:
1. What assumptions did you make?
2. What trade-offs did you make?
3. What decisions did you make without explicitly asking me?
4. What security risks should I know about?
5. What areas should I manually review most carefully?
6. What remains untested?
```

---

# 15. Understand AI-Generated Code

With AI, you can own working code you did not personally write.

Writing and understanding can become separate steps.

That is okay.

But do not skip the understanding step.

You should be able to explain:

- Main components.
- Data flow.
- External dependencies.
- Authentication.
- Authorization.
- Storage.
- Failure points.
- Security-sensitive areas.

## Understanding Prompt

```txt
Explain this implementation to me as the person responsible for shipping it.

Focus on:
- the overall architecture
- data flow
- main components
- external dependencies
- state management
- failure points
- security-sensitive areas

Then ask me five questions that would reveal whether I actually understand it.
```

---

# 16. Testing

Do not treat tests as something written only after the feature is complete.

Ask AI to build tests alongside implementation.

## Unit Tests

Test small isolated pieces.

## Integration Tests

Test whether components or services work together.

## Regression Tests

Protect existing behavior from being broken by new changes.

Whenever you fix an important bug, consider adding a regression test.

## End-to-End Tests

Test the user's full journey.

## Testing Prompt

```txt
Implement this feature and its tests in the same pass.

Include the relevant:
- unit tests
- integration tests
- edge-case tests
- end-to-end tests where appropriate

Do not consider the feature complete merely because the code compiles.
Map the tests back to the acceptance criteria.
```

---

# 17. Observability

Tests tell you what happened before shipping.

Observability helps you understand what happens after real users arrive.

Useful signals include:

- Logs.
- Error tracking.
- Metrics.
- Dashboards.
- Performance monitoring.

## Technical signals

- Error rate.
- API latency.
- Failed requests.
- Database failures.
- Timeouts.

## Product signals

- Feature usage.
- Completion rate.
- Drop-off.
- Conversion.
- Search success.
- Retention when relevant.

A feature can technically work while users still fail to use it successfully.

---

# 18. Feature Flags

A feature flag lets you enable or disable functionality without fully removing it.

Useful for:

- Gradual rollouts.
- Testing with a small group.
- Experimental features.
- Risky migrations.
- Quickly disabling a broken feature.

Example rollout:

1. Internal users.
2. 5% of users.
3. Monitor.
4. Expand gradually.
5. Disable quickly if serious problems appear.

---

# 19. When Something Is Wrong: Trace the Failure Upstream

Do not immediately edit code every time a result feels wrong.

Determine where the failure occurred.

## 1. User Understanding Failure

You misunderstood what the user needed.

**Fix:** Learn more about the user/problem.

## 2. Requirement Failure

You understood the user but chose the wrong product requirement.

**Fix:** Change the product decision.

## 3. Specification Failure

The requirement was correct, but the technical specification lost something important.

**Fix:** Improve the spec.

## 4. Prompt Failure

Everything upstream was correct, but the AI instruction was unclear or incomplete.

**Fix:** Improve the prompt.

## 5. Implementation Failure

The instructions were correct but the code itself is wrong.

**Fix:** Debug the implementation.

## Diagnostic Prompt

```txt
Before changing the implementation, help me diagnose this failure.

Classify the problem as primarily:
1. user understanding
2. product requirement
3. technical specification
4. AI instruction
5. implementation

Explain the evidence for your classification.
```

---

# 20. Hallucination Checks

AI can confidently produce incorrect technical information.

Examples:

- Invented packages.
- Nonexistent methods.
- Deprecated APIs.
- Wrong configuration.
- Old best practices.
- Incorrect version-specific advice.

Be especially careful with:

- Recent framework updates.
- Security.
- New libraries.
- Version-specific APIs.
- Cloud infrastructure.
- Payments.
- Authentication.

## Prompt

```txt
Do not invent APIs, libraries, methods, or configuration options.

For each external package or API you recommend:
- state its exact name
- state any version assumption
- distinguish verified facts from assumptions
- flag anything you are uncertain about

Prefer official documentation when verification is required.
```

Important claims should still be verified.

---

# 21. The Versatility Test

A useful way to test AI understanding:

```txt
Explain this topic three ways:

1. To a non-technical product manager.
2. To a mid-level engineer joining the project.
3. To a senior engineer reviewing the architecture.

The difference should be depth and technical reasoning, not merely different vocabulary.
```

Compare the answers.

Did the depth genuinely change, or only the vocabulary?

---

# 22. Using AI for Architecture

Do not simply ask:

> Give me the architecture.

Instead, provide constraints and request options.

```txt
Given these constraints:

- solo developer
- MVP in six weeks
- Supabase backend
- mobile-first web application
- low monthly infrastructure budget
- expected initial traffic is small

Propose three architecture options.

For each option explain:
- implementation complexity
- monthly cost implications
- scalability
- maintainability
- major risks
- vendor lock-in
- what would be overengineering at the MVP stage

Then recommend one, but clearly separate your recommendation from factual constraints.
```

You make the final decision.

---

# 23. Using AI for Debugging

Weak:

> Why doesn't this work?

Better:

```txt
## Expected behavior
...

## Actual behavior
...

## Error message
...

## Relevant code
...

## Environment
...

## What I already tried
...

Please:
1. identify the most likely root cause
2. explain the reasoning
3. propose the smallest safe fix
4. explain possible side effects
5. tell me what test would prove the fix
```

---

# 24. Using AI for Feature Planning

```txt
## Feature Idea
...

## User
...

## Problem
...

## Desired Outcome
...

Before proposing implementation:

1. Challenge whether this feature actually solves the stated problem.
2. Identify assumptions.
3. Identify unanswered product decisions.
4. Define the smallest useful MVP.
5. Identify edge cases.
6. Write acceptance tests.
7. Define non-goals.
8. Only then propose implementation options.
```

This prevents AI from jumping directly into code.

---

# 25. Using AI for UX Review

```txt
Review this screen using these lenses:

- clarity
- hierarchy
- progressive disclosure
- accessibility
- feedback
- mobile usability
- cognitive load

Do not use vague feedback such as:
"make it cleaner"
or
"make it more modern."

For every issue:
1. explain the user impact
2. propose a concrete change
3. state how I can verify the improvement
```

---

# 26. Using AI for Code Review

```txt
Review this code for:

1. correctness
2. security
3. edge cases
4. maintainability
5. performance
6. consistency with the existing codebase
7. unnecessary complexity
8. deprecated APIs
9. missing tests

For each issue provide:
- severity
- location
- why it matters
- recommended fix
- test needed to verify the fix
```

---

# 27. Before Shipping

```txt
Act as a launch reviewer for this feature.

Review:
- unresolved bugs
- acceptance test coverage
- security
- privacy
- authorization
- error handling
- performance
- scalability
- accessibility
- monitoring
- logging
- rollback strategy
- external dependencies
- known limitations

Classify findings into:

1. BLOCKER — must fix before launch
2. SHOULD FIX — important but not necessarily blocking
3. CAN WAIT — acceptable post-launch improvement

Explain the reasoning for each blocker.
```

---

# 28. The Full Workflow for Any Project

## Phase 1 — Understand

Ask:

- Who is the user?
- What are they trying to achieve?
- What is frustrating today?
- What is the real problem?
- What assumptions am I making?
- What constraints exist?

**Output:** Problem Brief

## Phase 2 — Define

Create:

- Product requirements.
- Scope.
- Non-goals.
- Acceptance tests.
- Success metrics.

**Output:** PRD-lite / Feature Brief

## Phase 3 — Delegate

For each task decide:

- AI does it → Automation.
- AI and I do it together → Augmentation.
- AI operates inside boundaries → Agency.
- Human-only decision.

**Output:** Delegation Plan

## Phase 4 — Design

Define:

- User flow.
- Information hierarchy.
- Main actions.
- Loading states.
- Empty states.
- Error states.
- Accessibility.
- Mobile behavior.

**Output:** UX Specification

## Phase 5 — Architecture

Define:

- Frontend.
- Backend.
- Database.
- APIs.
- Authentication.
- Authorization.
- Storage.
- Data flow.
- External services.
- Failure handling.
- Security boundaries.

**Output:** Technical Specification

## Phase 6 — Build

Give AI:

- Context.
- Requirements.
- Constraints.
- Architecture.
- Edge cases.
- Acceptance tests.

Ask it to implement tests alongside the feature.

## Phase 7 — Evaluate

Use the five lenses:

1. Functional Integrity.
2. Production Readiness.
3. Problem Fit.
4. Experience Quality.
5. Responsible Impact.

## Phase 8 — Verify

Before launch:

- Run tests.
- Review security.
- Test edge cases.
- Verify accessibility.
- Review AI assumptions.
- Understand important generated code.

## Phase 9 — Ship

Prepare:

- Monitoring.
- Logging.
- Error tracking.
- Rollback.
- Feature flags when useful.

## Phase 10 — Learn

After launch, observe:

- What users actually do.
- What fails.
- Where users abandon the flow.
- What support issues appear.
- Whether the feature achieved its intended outcome.

Then iterate.

---

# 29. Mini Checklist for Every Feature

```md
# Before Building

- [ ] I know who the user is.
- [ ] I understand the problem.
- [ ] I know the desired outcome.
- [ ] I defined the scope.
- [ ] I defined non-goals.
- [ ] I wrote acceptance tests.
- [ ] I identified important edge cases.
- [ ] I decided what AI should handle.

# During Building

- [ ] Important AI assumptions were surfaced.
- [ ] Tests were created.
- [ ] I understand the architecture.
- [ ] Errors are handled.
- [ ] Security-sensitive areas were reviewed.
- [ ] Accessibility was considered.
- [ ] The implementation is not unnecessarily complex.

# Before Shipping

- [ ] Acceptance tests pass.
- [ ] Critical user journey works end-to-end.
- [ ] Error states are understandable.
- [ ] Privacy was reviewed.
- [ ] Security was reviewed.
- [ ] Monitoring exists.
- [ ] Rollback is possible where appropriate.
- [ ] I can explain how the important parts work.
```

---

# 30. Master Prompt Template

```txt
You are helping me build a product feature.

## Product Context
[What the product is]

## User
[Who the user is]

## Problem
[The real user problem]

## Desired Outcome
[What should improve for the user]

## Current Stage
[Idea / Prototype / MVP / Production]

## Constraints
- Stack:
- Team:
- Budget:
- Timeline:
- Platforms:
- Non-negotiables:

## Requirements
1.
2.
3.

## Non-Goals
1.
2.

## Important Edge Cases
1.
2.
3.

## Acceptance Tests
1.
2.
3.

## Your Role
Help me with implementation, technical reasoning, tests, and identifying risks.

## My Role
I retain final authority over product decisions, scope, UX, architecture trade-offs, and shipping.

Before coding:
1. Restate your understanding of the task.
2. Surface assumptions.
3. Identify missing decisions.
4. Identify important edge cases.
5. Propose the smallest safe implementation.

During implementation:
- Avoid unnecessary complexity.
- Follow the existing codebase conventions.
- Include tests.
- Handle failure states.
- Explain important trade-offs.
- Do not silently invent product behavior.

After implementation:
1. List assumptions you made.
2. List technical and security risks.
3. List what I should manually review.
4. Map the implementation and tests to the acceptance criteria.
5. State anything that remains uncertain.
```

---

# 31. Practical Example: An AI Presentation Generator

Imagine you want to build an AI presentation generator.

A weak workflow:

> Build me an AI presentation generator.

AI immediately starts coding.

A stronger workflow:

## Step 1 — User

Arabic-speaking students and professionals who need presentations quickly but dislike generic AI-looking slides.

## Step 2 — Problem

Existing AI presentation tools may generate content quickly, but Arabic layout quality, RTL handling, editability, and visual variety can be weak.

## Step 3 — Desired Outcome

A user should be able to provide a topic or source and receive a useful, visually coherent, editable Arabic presentation without needing advanced prompting skills.

## Step 4 — Scope the MVP

Perhaps:

- Prompt input.
- Presentation outline.
- Slide content generation.
- Three reliable layouts.
- Correct RTL.
- Editable text.
- PDF export.

Not yet:

- 50 themes.
- Team collaboration.
- Animation system.
- Marketplace.
- Advanced analytics.

## Step 5 — Acceptance Tests

- A user can generate an eight-slide Arabic presentation from a topic.
- Arabic text renders RTL correctly on every generated slide.
- Generated text remains editable.
- The system uses at least three distinct supported layouts where appropriate.
- Failed generation produces a useful error state instead of an empty project.
- The user can export the presentation to PDF.

## Step 6 — Delegate

AI can help heavily with:

- Implementation.
- Tests.
- Schema design.
- Prompt drafts.
- Refactoring.

You stay closely involved in:

- What "creative" means.
- Layout quality.
- User experience.
- Feature priorities.
- Whether output feels useful rather than merely functional.

## Step 7 — Evaluate

Do not only ask:

> Did generation succeed?

Ask:

- Does it work?
- Is it fast enough?
- Is this what users actually wanted?
- Does it look good?
- Is RTL correct?
- Can users understand what to edit?
- Are source claims handled responsibly?

That is the difference between **AI-generated software** and **AI-assisted product building**.

---

# 32. How to Know Which D You Need

## "AI keeps doing too much."

You probably have a **Delegation** problem.

Ask:

> Which decisions should remain mine?

## "AI keeps misunderstanding what I want."

You probably have a **Description** problem.

Check:

- Context.
- Requirements.
- Constraints.
- Examples.
- Edge cases.
- Acceptance tests.

## "It works, but I don't know whether it is good."

You have a **Discernment** problem.

Use the five lenses.

## "It works, but I don't fully understand or trust what I'm about to launch."

You have a **Diligence** problem.

Slow down and:

- Understand.
- Test.
- Verify.
- Monitor.

---

# 33. Surface Hidden Decisions

AI can make dozens of small decisions while generating code.

Some are technical.

Some are secretly product decisions.

AI may decide:

- What happens when data is missing.
- Which user gets priority.
- Whether something retries.
- Whether stale data remains visible.
- What permissions a role receives.
- What defaults appear.
- Whether an error blocks the user.

Do not allow important decisions to remain invisible.

## Prompt

```txt
Before implementation, list every product or technical decision you believe must be made.

Separate them into:

A. Decisions you can safely make using standard engineering conventions.
B. Decisions that affect product behavior or users and require my approval.

Do not silently decide category B.
```

---

# 34. Build–Measure–Learn With AI

Shipping is not the end.

Use a loop:

> Build → Measure → Learn → Change

## Build

Create the smallest useful version.

## Measure

Collect evidence:

- Usage.
- Errors.
- Completion rates.
- User feedback.
- Performance.
- Retention when relevant.

## Learn

Ask:

- Was the original problem real?
- Did users behave as expected?
- Which assumption was wrong?
- What should change?

AI can help analyze evidence.

You decide what the evidence means for the product.

---

# 35. Define "Good Enough"

Before using AI for a task, define what a useful result looks like.

Example task:

> Draft the API architecture.

"Good enough" could mean:

- Covers the main endpoints.
- Identifies authentication.
- Explains data flow.
- Identifies major risks.
- Does not need production-ready code yet.

This prevents expecting perfection from the first AI pass.

The first pass can be a starting point.

Then evaluate and iterate.

---

# 36. Prototype Freely, Ship Selectively

AI makes prototypes cheap.

Take advantage of that.

You can:

- Try multiple designs.
- Generate alternative architectures.
- Build experimental features.
- Test ideas quickly.

But cheap implementation does not mean everything deserves to ship.

Before shipping ask:

> Do I understand it?

> Can I explain it?

> Can I verify it?

> Can I detect if it fails?

> Does it actually help the user?

If not, it may remain a prototype.

---

# 37. Do Not Defend Sunk Cost

You can become attached to what you built.

If evidence shows that a feature is not useful, be willing to remove it.

The builder's job is not:

> Protect the software because we spent time building it.

The builder's job is:

> Serve the user and solve the problem.

---

# 38. Reusable Workflow

For every future project:

> **Understand → Define → Delegate → Describe → Build → Evaluate → Verify → Ship → Learn**

## Understand

Who is the user and what is the real problem?

## Define

What exactly are we building, and what does success mean?

## Delegate

What should AI do, what should we do together, and what stays with me?

## Describe

Give AI requirements, context, constraints, edge cases, and tests.

## Build

Use AI's implementation speed.

## Evaluate

Use the five discernment lenses.

## Verify

Understand, test, and review the work.

## Ship

Release with monitoring and safety mechanisms.

## Learn

Use real evidence to improve the product.

---

# 39. Final Principles

## Principle 1

Do not measure AI success by how much code it writes.

Measure your success by the quality of the decisions you keep under control.

## Principle 2

A working product and a good product are not the same thing.

## Principle 3

A prompt cannot rescue a badly understood problem.

## Principle 4

Tests are not only verification; they are descriptions of intent.

## Principle 5

When AI produces the wrong result, diagnose the failure upstream before rewriting code.

## Principle 6

AI-generated code is still your responsibility if you ship it.

## Principle 7

The faster implementation becomes, the more valuable empathy, judgment, design literacy, and responsibility become.

## Principle 8

Use AI heavily where it is strong, but stay in the loop where human judgment matters.

---

# The One Question to Keep

Before letting AI continue with an important task, ask yourself:

> **What decision might disappear inside the AI's work without me noticing?**

Surface that decision.

Then decide deliberately.

That is the difference between simply using AI to code and becoming a strong AI-assisted builder.
