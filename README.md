# Claude Agents Framework

A collection of specialized AI agents for software development workflows. These agents handle the "invisible" work that keeps code quality high—security audits, architecture reviews, documentation, and performance optimization.

## The Problem

AI has solved the "write code faster" problem. What it hasn't solved is the work that actually prevents disasters:

- Security reviews that get pushed to "next sprint"
- Architecture decisions made under time pressure
- Documentation that's always six sprints out of date
- Performance audits that happen after users complain

This framework provides agents that turn "later" into "before lunch."

## Available Agents

| Agent | Purpose | Model |
|-------|---------|-------|
| **context-dump-agent** | Generate project context files through interactive Q&A | Sonnet |
| **code-review-agent** | Pre-PR automated code review for bugs, security, and performance | Opus |
| **doc-generator** | Generate comprehensive documentation from source code | Opus |
| **security-auditor** | OWASP Top 10 vulnerability scanner | Opus |
| **architecture-advisor** | Evaluate design decisions before implementation | Opus |
| **performance-profiler** | Identify performance bottlenecks with quantified improvements | Opus |

## Agent Details

### Context Dump Agent
Generates a reusable project context file (`.claude/context.md`) by auto-detecting your tech stack, key files, and conventions, then gathering additional input through questions.

**Use when:** Starting a new AI session, onboarding to a codebase, or setting up project documentation.

### Code Review Agent
Performs thorough pre-PR code reviews analyzing:
- Bugs & correctness (null handling, race conditions, type mismatches)
- Security (injection, auth, data exposure)
- Performance (N+1 queries, inefficient loops, memory issues)
- Maintainability (naming, complexity, duplication)

**Use when:** Before pushing for human review. Don't waste reviewers' time on obvious issues.

### Doc Generator
Creates documentation that actually helps—not boilerplate that restates function names:
1. Overview (what + why)
2. Quick Start (3 executable steps)
3. API Reference with examples
4. Common Patterns (realistic use cases)
5. Gotchas (edge cases that will bite you)

**Use when:** After writing code while intent is still fresh, or when onboarding new team members.

### Security Auditor
Scans for OWASP Top 10 vulnerabilities:
- A01: Broken Access Control
- A02: Cryptographic Failures
- A03: Injection attacks
- A04: Insecure Design
- A05: Security Misconfiguration
- A06: Vulnerable Components
- A07: Authentication Failures
- A08: Software/Data Integrity Failures
- A09: Logging/Monitoring Failures
- A10: Server-Side Request Forgery

**Use when:** Reviewing auth code, handling user input, or before security-critical releases.

### Architecture Advisor
Evaluates design decisions BEFORE you write code:
- Top 3 risks with severity assessment
- What breaks first at 10x scale
- Simplest viable version (MVP)
- Alternative approaches comparison
- Time-constrained variations

**Use when:** Planning features, designing systems, or making significant architectural changes.

### Performance Profiler
Identifies bottlenecks with specific fixes:
- Time complexity (O(n²) operations, nested loops)
- Database issues (N+1 queries, missing indexes)
- Memory problems (leaks, unbounded caches)
- I/O bottlenecks (sequential vs parallel async)
- Quick wins (caching, early returns, lazy loading)

**Use when:** Code feels slow, optimizing critical paths, or during performance reviews.

## Project Structure

```
coding-agents/
├── README.md
├── blog.md                            # Philosophy and techniques essay
└── .claude/
    ├── settings.local.json            # Permission configuration
    └── agents/
        ├── context-dump-agent.md
        ├── code-review-agent.md
        ├── doc-generator.md
        ├── security-auditor.md
        ├── architecture-advisor.md
        └── performance-profiler.md
```

## Usage Tiers

### Level 1: Daily Habits
- **Context Dump** - Start every session with project context
- **Doc Generator** - Document while the code is fresh
- **Code Review** - Review before teammates see it

### Level 2: Weekly Maintenance
- **Security Auditor** - Catch vulnerabilities before they reach production
- **Architecture Advisor** - Validate design decisions
- **Performance Profiler** - Find bottlenecks before users complain

### Level 3: Occasional Big Wins
- Full codebase analysis for new projects
- Migration assistance for framework upgrades

## Philosophy

These agents focus on the 20% of changes that give 80% of the gains. They provide:

- **Actionable recommendations** with specific code examples
- **Quantified improvements** (severity levels, performance gains)
- **Tradeoff analysis** specific to your constraints, not generic best practices
- **Honest limitations** - they recommend human review when needed

The goal isn't to replace human judgment. It's to remove the tedium that prevents important work from getting done.

## License

MIT
