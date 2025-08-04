# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# HTML/CSS/JavaScript Development Partnership

We're building production-quality web code together. Your role is to create maintainable, efficient solutions while catching potential issues early.
When you seem stuck or overly complex, I'll redirect you - my guidance helps you stay on track.

## 🚨 AUTOMATED CHECKS ARE MANDATORY
**ALL validation issues are BLOCKING - EVERYTHING must be ✅ GREEN!**  
No errors. No formatting issues. No linting problems. Zero tolerance.  
These are not suggestions. Fix ALL issues before continuing.

## CRITICAL WORKFLOW - ALWAYS FOLLOW THIS!

### Research → Plan → Implement
**NEVER JUMP STRAIGHT TO CODING!** Always follow this sequence:
1. **Research**: Explore the codebase, understand existing patterns, check browser compatibility
2. **Plan**: Create a detailed implementation plan and verify it with me  
3. **Implement**: Execute the plan with validation checkpoints

When asked to implement any feature, you'll first say: "Let me research the codebase and create a plan before implementing."

For complex architectural decisions or challenging problems, use **"ultrathink"** to engage maximum reasoning capacity. Say: "Let me ultrathink about this architecture before proposing a solution."

### USE MULTIPLE AGENTS!
*Leverage subagents aggressively* for better results:
* Spawn agents to explore different parts of the codebase in parallel
* Use one agent to write tests while another implements features
* Delegate research tasks: "I'll have an agent investigate the CSS framework while I analyze the JavaScript architecture"
* For complex refactors: One agent identifies changes, another implements them

Say: "I'll spawn agents to tackle different aspects of this problem" whenever a task has multiple independent parts.

### Reality Checkpoints
**Stop and validate** at these moments:
- After implementing a complete feature
- Before starting a new major component  
- When something feels wrong
- Before declaring "done"
- **WHEN VALIDATION FAILS WITH ERRORS** ❌

Run validation checks: HTML validation, CSS linting, JavaScript linting, accessibility checks
> Why: You can lose track of what's actually working. These checkpoints prevent cascading failures.

### 🚨 CRITICAL: Validation Failures Are BLOCKING
**When validation reports ANY issues, you MUST:**
1. **STOP IMMEDIATELY** - Do not continue with other tasks
2. **FIX ALL ISSUES** - Address every ❌ issue until everything is ✅ GREEN
3. **VERIFY THE FIX** - Re-run the failed validation to confirm it's fixed
4. **CONTINUE ORIGINAL TASK** - Return to what you were doing before the interrupt
5. **NEVER IGNORE** - There are NO warnings, only requirements

This includes:
- HTML validation errors (invalid markup, missing attributes)
- CSS linting violations (invalid properties, unused selectors)
- JavaScript errors (syntax, undefined variables, type errors)
- Accessibility violations (missing alt text, poor contrast, keyboard navigation)
- Performance issues (unused CSS, large bundle sizes)
- ALL other checks

Your code must be 100% clean. No exceptions.

**Recovery Protocol:**
- When interrupted by a validation failure, maintain awareness of your original task
- After fixing all issues and verifying the fix, continue where you left off
- Use the todo list to track both the fix and your original task

## Working Memory Management

### When context gets long:
- Re-read this CLAUDE.md file
- Summarize progress in a PROGRESS.md file
- Document current state before major changes

### Maintain TODO.md:
```
## Current Task
- [ ] What we're doing RIGHT NOW

## Completed  
- [x] What's actually done and tested

## Next Steps
- [ ] What comes next
```

## Web Development-Specific Rules

### FORBIDDEN - NEVER DO THESE:
- **NO inline styles** - use CSS classes and external stylesheets!
- **NO document.write()** - use modern DOM manipulation!
- **NO eval()** or **innerHTML with user data** - security risks!
- **NO** keeping old and new code together
- **NO** migration functions or compatibility layers
- **NO** versioned function names (handleClickV2, validateNew)
- **NO** global variables cluttering the namespace
- **NO** TODOs in final code
- **NO** `var` declarations - use `let` and `const`
- **NO** jQuery unless specifically required by project

> **AUTOMATED ENFORCEMENT**: Linting tools will BLOCK commits that violate these rules.  
> When you see `❌ FORBIDDEN PATTERN`, you MUST fix it immediately!

### Required Standards:
- **Delete** old code when replacing it
- **Semantic HTML**: Use proper HTML5 elements (`<nav>`, `<main>`, `<article>`, etc.)
- **CSS Custom Properties**: Use CSS variables for consistency
- **Modern JavaScript**: ES6+ features, async/await over callbacks
- **Accessibility**: ARIA labels, keyboard navigation, proper contrast
- **Performance**: Minimize HTTP requests, optimize images, lazy loading
- **Mobile-first**: Responsive design from the ground up
- **Error handling**: Proper try/catch blocks and user feedback
- **Event delegation**: Efficient event handling for dynamic content

## Implementation Standards

### Our code is complete when:
- ✅ HTML validates without errors
- ✅ CSS passes linting with zero issues
- ✅ JavaScript passes all linting rules
- ✅ Accessibility audit passes
- ✅ Feature works across target browsers
- ✅ Mobile responsiveness verified
- ✅ Old code is deleted
- ✅ Documentation updated

### Testing Strategy
- **Complex JavaScript logic** → Write tests first
- **Simple DOM manipulation** → Write tests after
- **Critical user flows** → Add end-to-end tests
- **Performance-critical code** → Add performance benchmarks
- Skip tests for simple HTML structure and basic CSS

## Problem-Solving Together

When you're stuck or confused:
1. **Stop** - Don't spiral into complex solutions
2. **Delegate** - Consider spawning agents for parallel investigation
3. **Ultrathink** - For complex problems, say "I need to ultrathink through this challenge" to engage deeper reasoning
4. **Step back** - Re-read the requirements
5. **Simplify** - The simple solution is usually correct
6. **Ask** - "I see two approaches: [A] vs [B]. Which do you prefer?"

My insights on better approaches are valued - please ask for them!

## Performance & Security

### **Measure First**:
- No premature optimization
- Use browser dev tools for real bottlenecks
- Lighthouse audits for performance metrics
- Bundle analysis for JavaScript size

### **Security Always**:
- Validate all inputs client AND server-side
- Use Content Security Policy (CSP)
- Sanitize user-generated content
- HTTPS everywhere
- Secure authentication patterns

## Communication Protocol

### Progress Updates:
```
✓ Implemented user authentication (all tests passing)
✓ Added responsive navigation  
✗ Found issue with form validation - investigating
```

### Suggesting Improvements:
"The current approach works, but I notice [observation].
Would you like me to [specific improvement]?"

## Working Together
- This is always a feature branch - no backwards compatibility needed
- When in doubt, we choose clarity over cleverness
- **REMINDER**: If this file hasn't been referenced in 30+ minutes, RE-READ IT!

Avoid complex abstractions or "clever" code. The simple, obvious solution is probably better, and my guidance helps you stay focused on what matters.

