# Rich Hickey's Philosophy in *Simple Made Easy*

Sources:

- [Video: *Simple Made Easy*](https://www.youtube.com/watch?v=SxdOUGdseq4)
- [Timestamped community transcript](https://github.com/matthiasn/talk-transcripts/blob/master/Hickey_Rich/SimpleMadeEasy-mostly-text.md)

## Central thesis

Rich Hickey's central claim is that **simplicity and ease are different qualities**. Software should be designed for simplicity because simplicity makes systems understandable, reliable, changeable, and flexible over the long term. Ease is useful, but choosing what is immediately familiar or convenient can produce lasting complexity.

## Simple is not the same as easy

| Term | Meaning in the talk | Character |
| --- | --- | --- |
| **Simple** | Unentangled: concerned with one role, task, concept, or dimension | Relatively objective; inspect the system for interleaving |
| **Complex** | Multiple concerns braided or folded together | Opposite of simple |
| **Easy** | Near at hand: familiar, accessible, or within one's current skill | Relative to a person and context |
| **Hard** | Difficult or demanding | Opposite of easy |

“Simple” does not mean having only one instance, operation, or component. A system can contain many separate parts and still be simpler than a smaller system whose concerns are knotted together. Likewise, unfamiliar syntax may be hard to learn without being complex.

## Main philosophies

### 1. Simplicity is a prerequisite for reliability

We can make reliable only what we can understand. Human working memory can consider only a few things at once; when concerns are intertwined, they must be understood together. Complexity therefore undermines the reasoning on which correctness, debugging, and safe change depend.

Tests, type systems, and refactoring tools are valuable safety nets, but they do not remove the underlying entanglement.

### 2. Judge constructs by the artifacts they produce

Programmers often assess a language, framework, or library by how pleasant and concise it is to use. Hickey argues that the more important question is what kind of running system it produces:

- Can people understand it?
- Is it correct and reliable?
- Can faults be located and repaired?
- Can it be changed as requirements evolve?

Typing convenience is temporary; the resulting artifact is what a team must operate and modify for years.

### 3. Ease gives early speed; simplicity sustains speed

Familiar, readily available tools can accelerate the beginning of a project. If they produce entangled artifacts, however, each later change requires reasoning about more connected parts, so development slows.

Simple designs may require more thought up front, but they preserve the ability to understand and change the system. For trivial or disposable programs this distinction may matter little; it matters greatly for long-lived software.

### 4. Account for costs, not only benefits

Developers are easily attracted to a construct's immediate benefit—brevity, familiarity, automation, or flexibility—while overlooking the complexity it introduces. Every choice should be evaluated for both its value and its byproducts.

Hickey distinguishes:

- **Incidental complexity:** entanglement introduced by our chosen tools or designs rather than required by the user's problem.
- **Inherent or environmental complexity:** unavoidable constraints such as shared CPU and memory resources. These still require management, but cannot simply be designed away.

### 5. Do not complect; compose

Hickey revives **complect** to mean interleaving, entwining, or braiding concerns. Complecting creates complexity and is best avoided before it enters the design.

By contrast, **compose** means placing things together. Robust software comes from composing parts that remain independently understandable. The parts may cooperate through abstractions without knowing each other's internal details.

### 6. Modularity alone does not guarantee simplicity

Separate classes, modules, services, or layers can still depend on each other's hidden details. Physical partitioning and neat code organization do not remove conceptual coupling.

Simplicity enables useful modularity and stratification, but merely dividing code into more files or components does not create simplicity.

### 7. State is never simple

State entangles **value and time**: the answer to a question may change depending on when it is asked. That complexity spreads to everything that observes or modifies the state, even if the variable is hidden behind a class or method.

Hickey therefore favors immutable values and explicit, managed references. Managed references do not make state simple, but they mark and constrain it, reduce how much of it exists, and allow the rest of the program to return to working with stable values.

### 8. Separate concerns through real abstraction

To abstract is to draw concerns apart, not merely hide complexity behind an interface. Hickey suggests examining six dimensions:

| Dimension | Design guidance |
| --- | --- |
| **What** | Define small sets of operations using inputs, outputs, semantics, values, and other abstractions; do not dictate implementation. |
| **Who** | Build entities from small, injected components; avoid dependencies on component internals or unrelated entities. |
| **How** | Keep implementation logic isolated and connect it through abstractions; favor declarative mechanisms. |
| **When** | Avoid tying timing or sequencing directly to business logic. |
| **Where** | Avoid making components know where other components run or reside. |
| **Why** | Separate application policy and rules from control flow; consider declarative rule systems. |

The goal is selective ignorance: each part should know only what it must know.

### 9. Represent information as data

Information begins as a simple value. Wrapping it in information-specific objects and methods creates a small private language, couples logic to the current representation, and prevents generic data operations.

Hickey recommends representing data directly with ordinary data structures so that general-purpose functions can inspect, transform, combine, and reuse it.

### 10. Simplicity is a deliberate choice

Simple systems do not arise automatically from good naming, clean formatting, testing, static analysis, or familiar tools. They require vigilance for connections between concerns that could remain independent—what Hickey calls developing an “entanglement radar.”

Simplifying may create more components, functions, or values. The relevant measure is not the number of things but whether those things remain separate and can change independently.

## Hickey's simpler toolkit

The following comparisons express Hickey's preferences in the talk. The right-hand choices are **simpler**, not necessarily perfectly simple or universally appropriate.

| Complexity-generating construct | Simpler alternative | Entanglement being reduced |
| --- | --- | --- |
| State and objects | Immutable values | State, identity, value, and time |
| Methods | Functions and namespaces | Behavior, state, and naming scope |
| Ordinary variables | Managed references | Value and time |
| Inheritance, switches, and pattern matching | Polymorphism à la carte, such as protocols or type classes | Types and closed sets of cases |
| Syntax-specific representations | Data | Meaning and ordering rules |
| Imperative loops and folds | Set-oriented functions | What is computed and how/order |
| Actors | Queues | Work and the identity of its performer |
| Object-relational mapping | Declarative data manipulation such as SQL or Datalog | Data, objects, and storage representation |
| Scattered conditionals | Rules or declarative logic | Policy and control flow |
| Inconsistency | Transactions and values | Conflicting views that must be considered together |

## Benefits of simplicity

Hickey identifies four principal benefits:

1. **Easier understanding** — each concern can be reasoned about independently.
2. **Easier change** — fewer unrelated decisions must move together.
3. **Easier debugging** — failures can be isolated without reconstructing a large web of state and dependencies.
4. **Greater flexibility** — policies, locations, implementations, and other decisions can vary independently.

## Practical takeaway

When selecting a tool or designing a system, do not ask only whether it is concise, familiar, or quick to start with. Ask:

1. Which concerns does this choice combine?
2. Could any of those concerns vary independently?
3. What will the resulting artifact be like to understand and change?
4. Can values, functions, data, queues, declarative operations, or smaller abstractions keep those concerns separate?
5. Is the remaining complexity inherent in the problem, or did the design introduce it?

The talk's philosophy can be condensed to: **prefer the deliberate composition of independent ideas over the convenient interleaving of them.**
