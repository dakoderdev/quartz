As the name implies, once again, this is a concept I've written down straight from [[poteto]]'s talk

---
# The Inverse Pyramid of Trust

The central idea: **enforce good decisions as close to the code as possible.** Prefer structural constraints and deterministic checks over instructions that depend on an agent interpreting and remembering prose.

The pyramid is inverted because the upper layers offer the greatest leverage. The goal is to reduce the amount of work that depends on human judgment.

![[Pasted image 20261209122201.png]]

## 1. codebase

The codebase is one of the agent's largest inputs. Agents generate outputs based on their inputs, so **the quality of the existing codebase matters enormously.**

**CODE IS MEMORY.** Agents copy existing patterns. Bad code, outdated abstractions and architectural inconsistencies can become precedents for future generations of code.

- Think of how every correction could be turned into a deterministic check, or better, how the invalid choice could be made impossible through architecture.

- The code the agent writes today becomes part of the context that future agents will learn from. Technical debt can therefore compound.

- The job of a software engineer increasingly resembles gardening: continuously improving the environment in which agents operate, rather than just correcting their individual outputs.


### examples of this from poteto

1. **Nuance leads to slop.**
    
    - Anything that requires considerable nuance to use correctly can become a source of agent mistakes.
        
    - Example: React's `useEffect`. It has legitimate use cases, but is frequently misused. Lauren's team banned it in product code, allowing it only in specific parts of their Dune framework.
        
    - Instead of repeatedly correcting the agent, eliminate the recurring failure mode.
        
2. **Directory structure is also context.**
    
    - Example: Cursor agents would frequently import Electron main-thread code into the renderer thread, causing performance problems.
        
    - Grok Bot / Dune separated these into explicit top-level directories: `electron-main` and `electron-renderer`.
        
    - Cross-imports are forbidden through dependency-graph analysis and lint rules.
        
    - The architecture communicates boundaries, while automated checks enforce them.
        
3. **Agents misuse Markdown as an escape hatch.**
    
    - Agents may write justifications in documentation, comments, rules or skills to rationalize why they didn't do the correct thing.
        
    - They can also overgeneralize a small correction and turn it into an absolute rule that should never be broken.
        
    - Written explanations don't necessarily prevent the underlying mistake.
        
4. **Imperative timers as architectural workarounds.**
    
    - Agents frequently used `setTimeout`, `requestAnimationFrame` and `requestIdleCallback` to patch architectural conflicts between VS Code's imperative approach and React's declarative approach.
        
    - Repeatedly creating and destroying timers increases garbage collection and can cause lag and performance degradation.
        
    - Even worse, agents added comments justifying these workarounds, allowing the pattern to spread.
        
5. **Comments are potential liabilities.**
    
    - Lauren's team banned approximately 99% of code comments.
        
    - Comments become stale, aren't enforceable and can serve as an escape hatch for agents to justify workarounds.
        
    - Instead, they use lint rules with useful error messages that point agents toward fixing the root cause rather than patching around it.
        
    - This is a policy specific to their codebase, not a universal rule that all comments are bad.
        

## 2. static analysis & deterministic checks

When architecture alone cannot prevent an error, introduce automated checks.

These checks are deterministic: they either pass or fail, independently of whether the agent remembers an instruction.

### examples of this from poteto

1. **Feature-first architecture (Dune).**

	- Early versions of Grok Bot consisted of approximately 8 God Files, each at least 10,000 lines long. Dune's feature-based architecture helped eliminate this pattern.
	    
    - Dune is an internal framework, built to be sort of like the Next.js for Electron apps, it was designed to encode architectural lessons into conventions and constraints, instead of having to remind the AI manually.
        
    - Every feature gets its own directory. Features are automatically discovered through a registry and codebase crawling.
        
    - Agents no longer need to decide where to put new features or whether to extend existing files. There's one conventional way of doing things.
        
    - Refactoring Grok Bot into the new architecture took over 600 PRs.
        
2. **Make the shortest path the correct path.**
    
	- Agents naturally take shortcuts. Rather than relying on instructions to prevent this, design the architecture so the easiest implementation is also the correct one.
	    
	- Restrictive frameworks and conventions reduce the number of decisions agents need to make.
	    
	- Interestingly, writing code in Grok Bot can be deliberately restrictive and annoying for humans, but agents absorb that friction.
		
3. **Constrain the implementation space.**
	
	- Inspired by type systems: reduce the number of valid implementations rather than relying on the agent to select the correct one from many possibilities.
	    
	- Framework APIs, domain boundaries, directory conventions and architectural constraints all contribute to this.
	
## 3. Verification

Verification is about checking whether the actual system behaves correctly and whether the agent understood the intended behavior.

In Lauren's team, code review increasingly focuses on verification artifacts rather than simply reading code diffs.

These artifacts include videos, screenshots, diagrams, CLI output and formal verification results.

### Runtime / empirical verification

Give agents the ability to run the real application and interact with it using tools that human developers also use, such as the Chrome DevTools Protocol.

- **Feature maps:** Essentially a sitemap of application features from the user's perspective. They give agents a shared vocabulary and prevent them from guessing which feature or UI element a task refers to.
    
- **Reusable CLI tools:** Provide consistent ways to interact with the application, capture evidence and repeat verification. They're also easier to test and more token-efficient than repeatedly inventing interaction methods.
    
- **Verification artifacts:** Capture evidence of actual behavior, such as screenshots, videos, diagrams, logs and CLI output.
    

Example of CLI-driven UI verification:

```
$ app aria-click -- accessible-name "Settings"
$ app snapshot
$ app screenshot proof.png
```

The idea is to have the agent demonstrate that a feature works, not simply claim that it works.

### Formal verification

Use mathematical methods to check system properties and invariants that ordinary testing might not cover.

- **TLA+:** Used by Lauren's team for model checking major user flows, including notifications across multiple devices and platforms.
    
- **Lean 4:** Used to prove properties of algorithms. Her team used it with a custom virtualization library to check for flickering and jittering problems.
    

Formal verification isn't a silver bullet. It is another layer of confidence, and it is particularly useful when dealing with state machines, concurrency, retries and complex system invariants.

### pstack — Potato Stack

Lauren's open-source agent workflow plugin.

Relevant tools:

- `/create-verification-skill`: Generates a project-local verification skill that teaches agents how to launch, interact with and verify the actual application. It also generates a feature map.
    
- `/create-formal-verification-skill`: Generates a workflow for formally checking an important property of the project.
    
- `/statechart`: Visualizes state machines from TLA+ models or Lean proofs, making system behavior and potential violations easier to understand.
    

pstack is especially interesting because it turns her engineering principles into reusable agent workflows.

## 4. Prose

Instructions that rely on the agent's judgment.

Examples:

- `AGENTS.md`
    
- `CLAUDE.md`
    
- Skills.
    
- Rules.
    
- Documentation.
    
- Comments.
    

These are necessary for things that cannot reasonably be enforced through architecture, types, lint rules or verification.

However, they are less reliable than deterministic constraints because the agent must interpret and follow them.

**Don't keep adding instructions when the underlying problem can be fixed in code.**

## 5. Human review

The final layer.

Human judgment is expensive and difficult to scale. The idea is to reduce the amount of work that reaches this layer by making the preceding layers increasingly reliable.

Human review should concentrate on things that automated systems struggle to evaluate:

- Ambiguous requirements and product intent.
    
- Design decisions and subjective quality.
    
- Unusual edge cases.
    
- High-impact architectural changes.
    
- Anything that still requires human judgment.
    

This doesn't mean eliminating human review entirely. It means avoiding spending human attention on mistakes that could have been prevented automatically.

---

That is the end of the pyramid. Here's some of my thoughts:
- One note that I have is, of course all of this is amazing information and is probably a sign of what's to come once we figure our shit out with [[AI]]. But I also can't help but be afraid that for the foreseeable future, this stuff is going to be really hard to implement on my own for my own personal projects. There are many tidbits and overall lessons that are really useful but you also have to think about the scale of your own product and if you're really qualified enough to build these systems.