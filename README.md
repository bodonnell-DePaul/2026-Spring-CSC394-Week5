---
marp: true
theme: default
paginate: true
---

<!-- _class: lead -->

# Week 5 - CI/CD and Testing

**CSC 394 - Software Projects**
DePaul University

---

<!-- header: 'Week 5 - CI/CD and Testing' -->
<!-- footer: 'CSC 394 - DePaul University' -->

# Today's Big Idea

CI/CD is the system that turns code changes into reliable software.

It answers four questions:

| Question | CI/CD Answer |
|---|---|
| Did the code change? | Trigger a pipeline |
| Is it safe? | Build, test, scan, review |
| What should we ship? | Create a versioned artifact |
| Where should it go? | Promote through environments |

---

# Learning Goals

By the end of today, you should be able to explain:

1. What happens from code check-in to deployment
2. How automated tests and reviews protect `main`
3. Why teams build artifacts and containers
4. How deployment gates reduce production risk
5. What release-ready means for your TaskBoard project

---

# The Problem: Integration Hell

Common student team version:

- Four teammates work separately all week
- Everyone merges the night before the demo
- One feature changed the database shape
- One feature only works with local settings
- Nobody knows which commit broke the app

**CI/CD makes integration continuous instead of dramatic.**

---

# The Software Delivery Loop

```
Plan -> Code -> Review -> Test -> Build -> Release -> Observe
  ^                                                    |
  |----------------------------------------------------|
```

Professional software is not just writing code.

It is repeatedly changing a running system without losing control of it.

---

<!-- _class: lead -->

# Section 1
## From Code Check-In to CI

---

# What Is a Code Check-In?

A check-in is when a developer shares a change with the team.

Usually this means:

1. Commit local changes
2. Push a branch to GitHub
3. Open or update a pull request
4. Let automation inspect the change

The pipeline starts because something changed in version control.

---

# Why Git Is the Trigger Point

```
Developer laptop
      |
      | git push
      v
GitHub repository
      |
      | event: push or pull request
      v
CI pipeline starts
```

Version control is the shared truth.

If it is not committed and pushed, the team cannot review, test, deploy, or reproduce it.

---

# Branches and Pull Requests

```
main  ------------------o----------------o---->
              \          ^                ^
feature        o---o---o PR review + CI   merge
```

A pull request is a checkpoint before code joins the shared line.

Good PRs answer:

- What changed?
- Why did it change?
- How was it tested?
- What risk should reviewers inspect?

---

# CI: Continuous Integration

Continuous Integration means frequently combining small changes and verifying them automatically.

CI usually checks:

- Can the project build from a clean machine?
- Are dependencies declared correctly?
- Do automated tests pass?
- Does the code meet style and quality rules?
- Did the change introduce obvious security risks?

Small changes create small failures. Small failures are easier to fix.

---

# The CI Runner

A runner is a temporary machine that executes the pipeline.

```
Repository event
      |
      v
Fresh runner
      |
      +-- checkout code
      +-- install dependencies
      +-- build application
      +-- run checks
      +-- report status
```

The clean environment is the point: it exposes hidden laptop assumptions.

---

# Pipeline as Quality Gate

```
Code -> Build -> Test -> Scan -> Package -> Report
        pass     pass    pass     pass
          \       |       |        /
             safe to review/merge
```

Each stage asks a narrower question.

If any stage fails, the pipeline stops and the team fixes the change before it spreads.

---

# Red Builds Are Useful

A red CI build means the system caught a problem before users did.

Common causes:

- Missing dependency
- Broken test
- Bad environment variable assumption
- Lint or formatting issue
- Database migration mismatch

**Red is feedback, not failure.** The real failure is ignoring it.

---

# Class Discussion

Your team's PR is blocked by failing CI two hours before a sprint demo.

Someone says: "Disable branch protection just this once."

Discuss:

- What risk are they trying to avoid?
- What larger risk are they creating?
- What would a professional team do instead?

---

<!-- _class: lead -->

# Section 2
## Automated Testing Strategy

---

# Why Automated Tests Exist

Automated tests protect the team from accidental regressions.

They are especially valuable when:

- Multiple people change the same system
- A feature touches shared code
- A fix could break old behavior
- The demo or release depends on repeatability

Tests are not proof that software is perfect. They are evidence that important promises still hold.

---

# The Testing Pyramid

```
          E2E
       full user flow
     ------------------
       Integration
   components + database
 ------------------------
          Unit
 functions and rules
```

| Level | Strength | Cost |
|---|---|---|
| Unit | Fast, precise | Narrow confidence |
| Integration | Catches wiring issues | Slower setup |
| E2E | Closest to user reality | Slowest, most brittle |

---

# Unit Tests

Unit tests verify one small piece of logic in isolation.

Good TaskBoard targets:

- Task input validation
- Role and permission rules
- Date and status utilities
- Sorting and filtering behavior

Unit tests should be fast enough that students run them constantly.

---

# Integration Tests

Integration tests verify that connected pieces work together.

Good TaskBoard targets:

- API route + validation + database
- Authentication middleware + protected endpoint
- Database migration + model layer
- Error response shape

These tests catch the problems unit tests miss: mismatched assumptions between modules.

---

# End-to-End Tests

E2E tests simulate a real user path through the application.

Good TaskBoard targets:

- User logs in
- User creates a task
- User moves a task across columns
- User sees a saved task after refresh

Use a few E2E tests for the paths that must work in a demo.

---

# Test Data and Environments

Reliable tests need controlled data.

| Need | Practice |
|---|---|
| Repeatability | Reset test database before runs |
| Isolation | Do not test against production data |
| Realism | Use realistic sample users and tasks |
| Speed | Keep most tests below the UI layer |

If a test passes only on one laptop, it is not a reliable test.

---

# Coverage: Useful, Not Sacred

Coverage tells you which code executed during tests.

It does not tell you:

- Whether the assertions were meaningful
- Whether edge cases were tested
- Whether the product is usable

For student projects, aim for meaningful coverage of business rules, API behavior, auth checks, and error paths.

---

# Static Checks and Security Checks

CI can inspect more than tests.

Common automated checks:

- Linting and formatting
- Type checking
- Dependency vulnerability scanning
- Secret detection
- Container image scanning
- License policy checks

Machines are good at repetitive checks. Humans should spend review time on judgment.

---

<!-- _class: lead -->

# Section 3
## Pull Requests, Reviews, and Gates

---

# Code Review in the Pipeline

```
Branch pushed
    |
    v
Pull request opened
    |
    +--> CI checks
    +--> Human review
    +--> Discussion and fixes
    |
    v
Merge when approved and green
```

Automation answers "does it pass?"

Reviewers answer "is this the right change?"

---

# What Reviewers Look For

| Category | Question |
|---|---|
| Correctness | Does this solve the actual problem? |
| Design | Does it fit the existing architecture? |
| Security | Could a user do something unsafe? |
| Reliability | What happens when dependencies fail? |
| Tests | Are important paths covered? |
| Maintainability | Will teammates understand this later? |

Review is part of engineering, not paperwork.

---

# Branch Protection

Branch protection turns team agreements into enforced rules.

Common rules:

- Require pull requests before merge
- Require status checks to pass
- Require approval from a reviewer
- Require branches to be up to date
- Prevent force pushes to `main`

This keeps the shared branch trustworthy.

---

# Gated Deployment

A gate is a decision point before software moves to a more important environment.

```
Build -> Test -> Package -> Deploy to staging -> Approval -> Production
          gate       gate          gate           gate
```

Examples of gates:

- All tests pass
- Security scan has no critical findings
- Product owner approves release
- Instructor verifies demo readiness

---

# Continuous Delivery vs Deployment

| Practice | Meaning | Human Decision? |
|---|---|---|
| Continuous Integration | Every change is automatically verified | Before merge |
| Continuous Delivery | Every passing change is deployable | Before production |
| Continuous Deployment | Every passing change deploys automatically | Usually no |

For TaskBoard teams, continuous delivery is the safer target.

Keep `main` deployable; choose when to release.

---

<!-- _class: lead -->

# Section 4
## Build Artifacts, Containers, and Registries

---

# Build Once, Promote Many Times

An artifact is the thing you intend to run.

Examples:

- A compiled application bundle
- A Docker container image
- A versioned server package
- A front-end build folder

Best practice: build the artifact once, then promote the same artifact through test, staging, and production.

---

# Why Artifact Discipline Matters

Bad pattern:

```
Build for test -> rebuild for staging -> rebuild for production
```

Risk: production may not run the same thing that passed tests.

Better pattern:

```
Build once -> test artifact -> deploy same artifact
```

Traceability matters: every release should map back to a commit.

---

# Containers: Image vs Container

| Term | Meaning |
|---|---|
| Image | Versioned package of app + runtime + dependencies |
| Container | Running instance of an image |
| Registry | Place where images are stored and shared |

Think of the image as the recipe and sealed meal kit.

The container is the meal being cooked and served.

---

# Why Containers Help CI/CD

Containers reduce environment surprises.

They package:

- Application code
- Runtime version
- OS-level dependencies
- Startup command
- Network port expectations

This makes local, CI, staging, and production environments more consistent.

---

# Container Registry Flow

```
Commit
  |
  v
CI builds container image
  |
  v
Tag image with commit SHA and version
  |
  v
Push image to registry
  |
  v
Deploy platform pulls that image
```

Examples: GitHub Container Registry, Docker Hub, Azure Container Registry, Amazon ECR.

---

# Image Tags and Traceability

Image tags should tell a story.

Useful tags:

- `sha-abc1234` - exact commit traceability
- `v1.4.0` - human release version
- `staging` - current staging candidate
- `prod` - current production release

Avoid relying only on `latest`; it hides what is actually running.

---

# Supply Chain Awareness

Modern CI/CD also protects the path from developer to production.

Questions to ask:

- Which dependencies are in our app?
- Are any known to be vulnerable?
- Who can publish deployable artifacts?
- Can we prove which commit produced this image?
- Are secrets kept out of the repository and image?

Security is easier when it is built into the pipeline early.

---

<!-- _class: lead -->

# Section 5
## Deployments and Release Strategies

---

# Environments

Most teams use multiple environments.

| Environment | Purpose |
|---|---|
| Local | Developer experiments quickly |
| CI/Test | Automated verification |
| Staging | Production-like rehearsal |
| Production | Real users and real data |

The closer an environment is to production, the stricter the gates should be.

---

# Deployment Pipeline Architecture

```
main branch
   |
   v
CI checks pass
   |
   v
Build artifact / image
   |
   v
Deploy to staging
   |
   v
Smoke test + approval
   |
   v
Deploy to production
```

The pipeline is a controlled path, not a pile of scripts.

---

# Configuration and Secrets

Code should not contain environment-specific secrets.

Good practice:

- Store secrets in GitHub, cloud provider, or deployment platform settings
- Use environment variables for database URLs, API keys, and auth secrets
- Keep `.env.example` current with names but not values
- Rotate secrets if they are accidentally exposed

Same artifact, different configuration per environment.

---

# Database Migrations in CD

Database changes need extra care because data is persistent.

Safer migration habits:

- Add columns before removing old ones
- Deploy code that can handle old and new shapes
- Back up important data before risky changes
- Test migrations against staging data
- Know how to roll back or roll forward

Code rollbacks are easy. Data rollbacks can be painful.

---

# Smoke Testing

A smoke test asks: is the application basically alive?

For TaskBoard:

1. App loads
2. User can log in
3. User can create a task
4. User can view the task board
5. API health check returns success

Smoke tests happen after deployment, before declaring victory.

---

# Deployment Strategies

| Strategy | Idea | Tradeoff |
|---|---|---|
| Recreate | Stop old, start new | Simple, downtime possible |
| Rolling | Replace instances gradually | Needs multiple instances |
| Red/Green | Switch traffic between two environments | Fast rollback, more resources |
| Canary | Send small traffic percentage first | Safer, more complex |

Different risk levels call for different release strategies.

---

# Red/Green Deployments

Also commonly called blue/green deployment.

```
Users ---> RED environment    version 1.0 live

Deploy new version to GREEN   version 1.1 warming up
Run smoke tests on GREEN
Switch traffic to GREEN

Users ---> GREEN environment  version 1.1 live
RED stays ready for rollback
```

The key idea: deploy before routing users to the new version.

---

# Canary Deployments

Canary release means only a small group sees the new version first.

```
95% users -> old version
 5% users -> new version
```

If metrics look healthy, increase traffic gradually.

If errors rise, route everyone back to the old version.

Canaries are common when downtime or widespread bugs are expensive.

---

# Rollback and Roll Forward

When production breaks, teams need a prepared move.

| Option | Meaning | Best When |
|---|---|---|
| Rollback | Return to previous known-good version | New release is bad |
| Roll forward | Deploy a quick fix version | Data/schema already moved forward |

Either way, the team should know the previous working artifact and how to redeploy it.

---

<!-- _class: lead -->

# Section 6
## CI/CD Best Practices

---

# Best Practice: Keep Changes Small

Small pull requests are easier to review, test, and roll back.

Aim for:

- One logical change per branch
- Clear PR description
- Tests included with the change
- Frequent integration into `main`

Large changes hide risk because reviewers cannot hold the whole diff in their head.

---

# Best Practice: Make Pipelines Fast

Slow pipelines get ignored.

Ways to keep feedback quick:

- Run fast unit tests early
- Cache dependencies
- Separate quick PR checks from longer nightly checks
- Avoid unnecessary end-to-end tests on every tiny change
- Fail early when formatting or dependency install breaks

Students should get feedback while they still remember what they changed.

---

# Best Practice: Protect `main`

`main` should always be boring.

That means:

- It builds
- Tests pass
- It can be deployed
- It represents shared team truth
- Demo preparation starts from it

A chaotic `main` branch creates chaotic demos.

---

# Best Practice: Observe After Release

CI/CD does not end when deployment finishes.

After release, watch:

- Error logs
- API response times
- Failed login or task creation attempts
- Database connectivity
- User-reported issues

Deployment is a hypothesis. Production tells you whether it was true.

---

# Anti-Patterns to Avoid

| Anti-Pattern | Why It Hurts |
|---|---|
| "Works on my machine" deploys | No reproducibility |
| Manual secret sharing | Leaks and confusion |
| Skipping tests before demos | Avoidable demo failures |
| Huge PRs | Weak review quality |
| Deploying unreviewed fixes | Trades known risk for hidden risk |
| Only using `latest` image tags | Poor traceability |

---

# TaskBoard Definition of Done

A feature is done when:

1. Code is committed on a branch
2. Pull request explains what changed
3. Automated checks pass
4. Teammate review is approved
5. Feature works in staging or deployed demo environment
6. README or `.env.example` is updated if setup changed

Done means releasable, not just locally complete.

---

# Release Readiness Checklist

Before a demo or deployment:

- CI is green on the release branch
- Environment variables are configured
- Database migrations are applied or planned
- Container image or artifact version is known
- Smoke test is written and passed
- Rollback plan is clear
- Known issues are documented

---

# In-Class Activity

For your TaskBoard team, draw your current delivery pipeline.

Include:

- Where code is checked in
- Which tests run automatically
- Who reviews pull requests
- Where artifacts or builds are stored
- How you deploy for demos
- What gate protects production or demo environments

Then mark one weak point your team can improve this week.

---

# Next Week Preview

## Week 6 - Cloud Infrastructure and Deployment

Next week we connect CI/CD to the place software actually runs.

- Cloud hosting options
- Managed databases
- Environment variables in production
- DNS, HTTPS, and routing
- Deployment pipelines for real environments

Before then: make your team's CI pipeline visible and green.

---

<!-- _class: lead -->

# Key Takeaways

1. CI/CD turns individual code changes into controlled releases
2. Pull requests combine human review with automated gates
3. Tests should balance speed, confidence, and realism
4. Containers and registries make deployable artifacts traceable
5. Good deployment strategies reduce risk after code is merged

**Questions?**
