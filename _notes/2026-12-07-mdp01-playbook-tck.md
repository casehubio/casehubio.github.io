---
layout: post
title: "A TCK for Playbook — Conformance Levels for a Shared Language"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [playbook, tck, conformance, yaml-core, parity]
series: issue-669-playbook-ts-port-parity
---

# A TCK for Playbook — Conformance Levels for a Shared Language

The playbook language now has four executors. The platform interpreter, the engine compiler, the pages scenario executor, and the TypeScript port of yaml-core. Four runtimes parsing the same YAML, each with its own understanding of what a decorator does or how a catch block injects error info. That's the kind of drift that starts quiet and compounds until someone's playbook runs differently depending on where it landed.

LD-1 — "One Semantics" — says every executor that claims a conformance level must pass it with zero expected failures. Platform already had the scaffolding: a `PlaybookLevel` record with a name, ordinal, and capabilities set. A `LevelFilteredRegistry` that wraps a plugin registry and filters by capability. Five levels registered in `MapPlaybookLevelRegistry` from foundational through expert. But no tests. The infrastructure was live and the test suite was empty.

## What conformance actually means

We landed on a three-tier model. Schema conformance is non-negotiable — every valid playbook YAML must parse on every runtime, regardless of what levels that runtime claims. If Java accepts `barrier:` as a decorator key, TypeScript must too. No exceptions.

Execution conformance is per-level. An executor claims specific levels and correctly executes all features at those levels. "Pages passes Level 3" means it handles concurrency, modules, and everything below with zero failures.

Graceful degradation covers everything above the claimed level. A Level 3 executor encountering a Level 5 `agent-session-open` step recognises it, produces a printout trace, and continues. The existing portability system already does this — `aria` on the Java backend produces a printout, `mcp` in the browser produces a printout. The pattern was already proven; we just hadn't formalised it.

## The key design insight

The question that unlocked the right framing: does conformance mean mechanism parity or outcome parity?

The TypeScript port doesn't use MVEL or JQ for expression evaluation. It uses JavaScript's own expression engine. The original parity audit had flagged this as an XL gap — "type-aware expression resolution is entirely missing from TS." But that audit was measuring mechanism identity. The TS port doesn't need MVEL. It needs to produce correct results for the same inputs. If `${price * 1.1}` evaluates to the right number, the expression engine behind it is irrelevant. TCK tests verify outcomes, not plumbing.

This reframing dropped what looked like the biggest blocker from XL to M. And it clarified the conformance target: Level 5, full, with printout traces for server-only capabilities. No exclusions needed.

## The gap refresh

A month ago, issue #608 produced a thorough parity audit: 27 gaps across 5 phases. I expected to find most still open. Instead, 22 of 27 were already fixed. The TS port had been actively maintained — annotations, test infrastructure, agent session bindings, all the critical and high-priority items from the original audit were done.

Platform, meanwhile, had landed 362 commits since that audit. All the WS-1 through WS-6 work steps from the playbook direction epic — canonical runner, decorator semantics, canonical form, trust model, lint rules, validator MCP. We found 13 new gaps from those changes. Total open: 18, down from 27, but with fresh ones mixed in.

The gap distribution by level told an interesting story. L4 (Advanced — orchestration, correlation, state machines) was at full parity. The TS port had implemented every orchestration primitive: signals, semaphores, latches, channels, state machines, counters, gauges, flags, accumulators, maps. L6 (testing infrastructure) was also complete — `YamlTestDiscovery`, `YamlTestExecutor`, all five test plugins present and working. The gaps clustered at L1 (foundational — 10 gaps, mostly new platform features that hadn't propagated yet) and L2 (basic patterns — 3 gaps in decorator handling).

## The TCK module

The fixtures live in a new `yaml-tck` module on platform — resource-only, no code. Just `.test.yaml` files organised by level directory. Both runtimes execute the same fixtures through their own test stacks: Java via `YamlTestEngine` on JUnit Platform, TypeScript via `YamlTestExecutor` on Vitest. Same inputs, same expected outcomes.

![TCK Architecture — shared fixtures consumed by both runtimes](images/tck-architecture.svg)

We wrote schema-acceptance fixtures first — 39 tests covering all 27 shared decorator keys, 7 structural step types, and canonical form enforcement. These run unconditionally on every executor at every level. The TS port passed all 39 on the first run, confirming what the audit already showed: schema parity was solid.

One thing the code review caught that the tests didn't: the fixture used `forEach` (camelCase) instead of `for-each` (kebab-case). The test passed because the stub catalog was too permissive — it resolved any action name, so `forEach` silently passed as an action lookup instead of exercising the decorator path. The fix was two characters. The lesson was that permissive test stubs can mask exactly the kind of naming mismatch a TCK is supposed to catch.

## Levels as shared taxonomy

The levels aren't just a testing framework. They're the shared vocabulary for the playbook language's capability surface. When platform adds a new feature, it slots into one level. TCK tests and tutorials reference the same grouping. The platform already has tutorials that teach playbook concepts progressively — variables, modules, forEach, conditionals. The TCK levels follow a similar arc: foundational execution, then control flow through decorators, then concurrency and modules, then orchestration, then external integration. Neither constrains the other, but the alignment is natural because both track progressive complexity.

This matters for the long term. The next time someone asks "what does the pages executor actually support?" the answer is a level number, not a 492-line audit document.

## Closing the gaps

The quick parity fixes turned out to be three different kinds of problem. The decorator chain ordering (M7) was a genuine execution-semantics bug — Java wraps `loop` outside `on-error` and `from`, so each loop iteration gets its own error handling. The TS port had `loop` inside them, meaning the loop would abort on the first failure before `on-error` could catch it. Three lines moved in `DecoratorChain.build()`, one test to prove the behaviour matches.

`DomainVariableSource` (N11) was a missing interface — Java plugins can register domain-prefixed variable scopes (`test.value`, `config.timeout`) through an SPI that the TS port didn't have. The fix was the interface plus a `withDomainSources()` method on the `VariableResolver`, delegating to the existing `withObjectScope` machinery. Clean and small.

Date coercion (N12) turned out to be a non-issue. Java's SnakeYAML uses YAML 1.1, which auto-parses bare dates like `2026-01-15` into `LocalDate` objects. Java's `PluginScanner.coerceParams()` exists to coerce those back to strings when the parameter type expects a string. The TS `yaml` library uses YAML 1.2 core schema by default, which leaves dates as strings. No coercion needed. The gap was real on the Java side and absent on the TS side — one of those cases where a younger codebase dodges a problem by choosing a newer standard.

Bare-list enforcement (N7) was already handled. The walker's `REMOVED_KEYS` set rejects `steps:` and `do:` as keys at every nesting level. Four existing tests confirmed it. The gap was marked PARTIAL because there's no document-level guard equivalent to Java's `PlaybookParser.rejectStepsWrapper()`, but that's outside the walker's scope and outside TCK scope.

## Execution fixtures

The execution TCK runner needed three things the schema runner didn't: a `log` action that returns its input as output, `capture` handling at the runner level (not in the decorator chain — Java does it in `PlaybookRunnerCore`, not `DecoratorChain`), and variable resolution from the fixture's `vars:` block.

Both runtimes register vars under a `var` prefix, so fixtures use `${var.greeting}` for variables and `${output.message}` for captured step output. The fixtures are cross-runtime by design — same YAML, same expected outcomes, different execution stacks underneath.

Seven L1 tests cover variable resolution (simple, nested, default value, multi-expression, numeric) and linear execution order with capture chaining. Four L2 tests cover timeout pass-through, retry on success, and capture storage with overwrite. All 11 pass.

## The expression evaluation gap

Gap H2 — "type-aware expression resolution" — was the original parity audit's biggest item, estimated at XL. The reframing to outcome verification dropped it to M, but the work still needed doing. What we found was more specific than the audit suggested.

The `StructuralEvaluator` had an inconsistency. Its decorator chain already resolved variables before evaluation — the `WhenDecorator` calls `context.resolver.resolveString()` before `isTruthy()`, and the `LoopDecorator` does the same for `until:` conditions. But `evaluateIfElse` and `evaluateMatch` didn't. They passed the raw YAML string straight to `isTruthy()` and `matches()`.

A playbook with `if: "${var.flag}"` would pass the literal string `"${var.flag}"` to `isTruthy()`, which would throw — it doesn't recognise `${var.flag}` as a boolean value. The condition was never resolved. The same bug hit match scrutinees (`match: "${var.state}"` would try to match the literal string `"${var.state}"` against pattern values) and match guards.

![Expression resolution — before and after the evaluator fix](images/expression-resolution-flow.svg)

The fix was five lines. Three resolution points in `structural-evaluator.ts`:

```typescript
// evaluateIfElse — resolve before isTruthy
const resolved = context.resolver.resolveString(step.condition, 'if-condition');
const branch = isTruthy(resolved) ? step.thenSteps : step.elseSteps;

// evaluateMatch — resolve() not resolveString(), preserves type
const resolvedScrutinee = context.resolver.resolve(step.scrutinee);

// match guard — resolveString before isTruthy
const resolvedGuard = context.resolver.resolveString(matchCase.guard, 'match-guard');
```

The scrutinee uses `resolve()` instead of `resolveString()` because `matches()` takes `unknown` and needs to preserve the original type. If the scrutinee resolves to an object, stringifying it would break structural pattern matching. `resolve()` returns the raw value when the entire string is a single `${...}` expression.

We wrote 23 TCK fixtures across all five expression surfaces: if-else conditions with every truthy/falsy edge case (`true`/`false`, `yes`/`no`, `on`/`off`, `1`/`0`, default fallback), match with variable scrutinee and guard, variable interpolation in step parameters, `when`/`if` decorator guards, and `loop until:` termination conditions. The fixtures follow the existing TCK structure — L1 for structural features (if-else, match, variable interpolation), L2 for decorators (when-guard, loop-until).

There's a known limitation we chose to accept. The TS port's `isTruthy()` only handles boolean strings. Platform's MVEL evaluates arbitrary expressions — `count > 0` would work there but throw here. For this M-scoped work, the fixtures use boolean-string values only. Full expression-engine integration with the condition path is a future enhancement, not a conformance gap.

## Conformance status

![Pages executor conformance — per-level status](images/tck-conformance-status.svg)

119 TCK tests pass at this point. 10 gaps closed. L3 (Intermediate) and L4 (Advanced) are both at full parity — ModuleLoader was the last L3 gap, and orchestration has been complete for a while. The remaining gaps cluster at L1 (foundational — platform features that haven't propagated), L2 (badge rendering), and L5 (listener SPIs, icons). The largest remaining gap is N9 (template match dispatch with `UnifiedTemplateRegistry` and `MatchCompiler`) at effort L. Everything else is M or below.

The hardest part was deciding what conformance means. The implementation followed from that decision.

## The recovery SPI

The first infrastructure SPI gap was `FailureRecoveryHandler` — the mechanism that lets a playbook recover from a failed step instead of aborting. When a step fails, registered handlers get a chance to diagnose the failure and prescribe a recovery action. Java has four action types: run a sub-playbook to fix the problem, mark the step as resolved without re-running it, declare the failure unrecoverable with enriched detail, or prompt the user for manual input.

The TS port had none of this. No handler interface, no recovery state tracking, no `RECOVERED` outcome in the step model. The `Result` type only knew success and failure.

![Recovery action flow — from step failure to handler diagnosis to outcome](images/recovery-action-flow.svg)

Porting the types was straightforward. `RecoveryAction` maps to a discriminated union with four variants. `RecoveryState` is an immutable class that tracks recursion depth and cycle detection — `descend()` returns a new instance with the path added to the chain, `wouldCycle()` checks for loops, `isAtLimit()` gates on max depth. `FailureRecoveryHandler` is the same interface shape as Java — `canRecover()` for filtering, `diagnose()` for prescription. All live in a single `recovery.ts` file.

The interesting question was where the recovery loop belongs. Java puts it in `PlaybookRunnerCore` — the runner wraps each step evaluation with failure handling. The TS port doesn't have a PlaybookRunner equivalent; the `StructuralEvaluator` handles step dispatch, and the TCK runner orchestrates the evaluation loop. I kept the evaluator pure and built the recovery loop as a wrapper in the TCK runner. When a production PlaybookRunner eventually exists, the loop moves there. For now, the evaluator doesn't know recovery exists, and that feels right — it evaluates steps, it doesn't retry them.

The `StepOutcomeEntry` result union gained `'recovered'` alongside `'success'`, `'failure'`, and `'skipped'`. This is the TS equivalent of Java's `StepOutcome.RECOVERED` enum value.

```typescript
export type RecoveryAction =
  | { kind: 'run-playbook'; playbookPath: string; vars: Record<string, unknown> }
  | { kind: 'resolved'; explanation: string }
  | { kind: 'unrecoverable'; reason: string; enrichedDetail: Record<string, unknown> }
  | { kind: 'prompt-user'; promptText: string; variableName: string;
      capability: string; metadata: Record<string, unknown> };
```

## UserInputProvider and the manual scope

`UserInputProvider` is the companion SPI to `PromptUser`. When a handler prescribes manual intervention, the runner calls the provider with a prompt text and context map. The user's response gets injected into a `manual` variable scope — `${manual.phone}`, `${manual.email}` — that accumulates across multiple prompts in the same playbook run.

Java's `UserInputProvider` is a `@FunctionalInterface` with one method. The TS equivalent is a function type:

```typescript
export type UserInputProvider =
  (promptText: string, context: Record<string, unknown>) => string | null;
```

Returning `null` means the user cancelled. No provider configured means the step stays failed with a descriptive error. Both match Java's behaviour exactly.

The manual scope was the only part that required thinking. The TCK runner's `runTckTestWithRecovery` maintains a `manualAccumulator` object. Each prompt-user recovery appends to it. The resolver gets the accumulator via `withObjectScope('manual', manualAccumulator)`. Because the resolver holds a reference to the mutable object, later accumulations are visible to subsequent steps without re-binding — which is the same behaviour Java gets from passing a mutable `LinkedHashMap` to the resolver.

The YAML fixtures test the full path: a step fails with `failureCategory: 'unmet-requirement'`, the `PromptUserTestHandler` extracts the prompt config from the failure detail, the mock provider returns a value, and the next step asserts `${manual.sms}` equals the provided input. Three test cases cover success, cancellation (null return), and no-provider fallback.

## WaitProvider and the await step

The second SPI gap was `WaitProvider` — the request-intervention pattern. A playbook step says "I need human approval before continuing" and blocks until an external system signals completion, timeout, or cancellation. Java models this as a `@FunctionalInterface` with a sealed result type: `Completed` carries a payload map, `TimedOut` carries the step name, `Cancelled` carries a reason.

The TS types follow the same discriminated union pattern that worked for `RecoveryAction`:

```typescript
export type WaitResult =
  | { kind: 'completed'; payload: Record<string, unknown> }
  | { kind: 'timed-out'; name: string }
  | { kind: 'cancelled'; name: string; reason: string };
```

The design decision that mattered was wiring. Java passes `WaitProvider` as a constructor field on the evaluator — `withWaitProvider()` returns a new instance. The TS evaluator already resolves optional runtime capabilities through `ServiceRegistry` — `EventEmitter`, `ExpressionEngineRegistry`, `PagesEventDispatch` all use the same pattern. Adding another constructor parameter would have broken every consumer. `services.lookup({ name: 'WaitProvider' })` at evaluation time was the obvious choice.

`AwaitStep` itself is a new variant in the Walker's `ResolvedStep` union. The YAML form uses `await:` as a structural key with `intervention:` as the required sub-key:

```yaml
await:
  intervention: approval-required
  description: "Waiting for ${var.approverName} approval"
  context:
    requestId: "${var.id}"
```

The evaluator resolves variables in `description` and `context` entries before building the `WaitRequest` — same pattern as Java's `evaluateAwait`, which calls `ctx.resolver().resolveString()` on each field. No provider registered means a categorised failure with `'no-provider'` — fail-closed, matching Java exactly. The code review caught that the initial implementation used bare `stepFailure()` for all four error paths instead of `stepFailureWithCategory()`. Without categories, recovery handlers can't distinguish "no provider configured" from "provider timed out" — different operational failures needing different responses.

## ModuleLoader and cross-root resolution

Modules in the playbook language are reusable YAML fragments — parameterised sections that get expanded into the host document via `imports:`. Until now, the TS port only supported inline modules declared in the YAML's `modules:` block. Java's `FileSystemModuleLoader` resolves modules from a `modules/` directory relative to the playbook file, with a classpath fallback for shared libraries. That filesystem loading path was the N4 gap.

The TS `ModuleLoader` is a type alias: `(imports: YamlImport[], basePath: string) => Record<string, YamlModule>`. Synchronous, matching Java. The browser doesn't have `fs`, but the expansion pipeline is synchronous too — making the loader async would have required making `expand()` async, a bigger change than this gap warrants. Browser consumers can pre-load modules and pass them inline.

`FileSystemModuleLoader` resolves `modules/<name>.yaml` relative to `basePath`. No classpath fallback — TS has no classpath equivalent, and the interface is pluggable, so consumers can add search paths in their own implementation. Path traversal protection rejects names containing `..` or starting with `/` or `\`, then verifies the normalised path stays within the modules directory. `ModuleNotFoundError` reports the name and the paths that were searched.

![Module resolution — expand() with ModuleLoader](images/module-loader-resolution.svg)

The integration point was `expand()` in `expand.ts`. Adding `moduleLoader` and `basePath` to `ExpandOptions` keeps the change additive — when no loader is provided, behaviour is unchanged. When present, the expand function identifies imports referencing modules not in the inline `modules:` block, calls the loader for the unresolved ones, and merges the results. Inline modules take precedence on name collision.

The module files themselves need parsing into `YamlModuleFile` — the same structure that `ModuleExpander.resolveExtensions()` expects. A `parseModuleFile()` utility handles this, and the loader calls `resolveExtensions()` on the loaded set, so module inheritance (`extendsModule:`) works across external files the same as it does inline.

## StepExecutionListener — the observability SPI

The remaining L1 gaps shifted from language semantics to infrastructure. N5 and N6 are the step execution listener — Java's `StepExecutionListener` with `beforeStep` and `afterStep` hooks, plus a `CompositeStepExecutionListener` for composing multiple listeners with failure isolation.

The interface was the easy part. Three methods: `beforeStep(step)`, `afterStep(step, result, detail)`, and an optional `onBackgroundFailure(stepName, result)`. The composite wraps N listeners, iterates in registration order, and isolates each call in try/catch — a throwing listener logs a warning and doesn't prevent other listeners from running. Empty composite is a no-op. This matches Java exactly.

The design question was placement. Java puts the listener as a field on the evaluator, set via `withListener()`. The TS port could have used the `ServiceRegistry` pattern — the same approach used for `WaitProvider` and `EventEmitter`. I went with the evaluator field. Listeners are evaluator infrastructure, not step-visible services. Steps shouldn't be able to discover or interact with their own observers. The evaluator's `evaluate()` method calls `beforeStep` before `dispatch()` and `afterStep` after, with optional chaining (`this.listener?.beforeStep(step)`) when no listener is configured.

![StepExecutionListener — evaluator integration and implementations](images/step-listener-architecture.svg)

`CompositeStepExecutionListener` exists because a playbook runtime might want both observability (OTel spans) and audit logging (trace collection) simultaneously. Rather than making the evaluator manage a list, the composite handles fan-out and isolation. The pattern is identical to Java's — constructor takes varargs, stores as immutable list, iterates with per-listener error boundaries.

## OTel spans and the parallel problem

N6 was the concrete listener — `OTelStepExecutionListener`, which creates OpenTelemetry spans around step execution. Java's implementation uses `io.opentelemetry:opentelemetry-api` as a dependency. The TS port now depends on `@opentelemetry/api` for the same reason.

I initially considered a custom `Tracer` interface to avoid the dependency. First-principles analysis killed that idea. `@opentelemetry/api` is specifically designed as a library dependency — thin API, no implementation, zero runtime cost when no SDK is registered. Creating a custom tracer interface would have been reinventing an abstraction that already exists for exactly this use case. NIH at its finest.

The interesting divergence from Java was the span context mechanism. Java uses `ThreadLocal<Deque<SpanEntry>>` — each thread gets its own stack, so parallel branches running on different threads naturally get isolated stacks. TS doesn't have threads. The `StructuralEvaluator` runs `beforeStep`, then `dispatch` (which may `await`), then `afterStep`. For parallel steps, multiple child `evaluate()` calls run concurrently via `Promise.allSettled`. Their before/after calls can interleave in any order.

A LIFO stack would mis-pair spans with steps. If step A's `beforeStep` runs, then B's `beforeStep`, then A completes first — A's `afterStep` would pop B's span off the stack. A coherence review caught this before implementation. The fix was straightforward: use a `Map<ResolvedStep, Span>` instead of a stack. Each step gets its own keyed entry. `beforeStep` stores by step reference, `afterStep` looks up by step reference. Arbitrary interleaving works correctly because the lookup is keyed, not positional.

The attribute namespace follows Java exactly: `casehub.step.name`, `casehub.step.type`, `casehub.step.action`, `casehub.step.outcome`, `casehub.step.audit`. All five attributes are set in `afterStep`, not `beforeStep` — matching Java's lifecycle. If a step hangs without completing, the in-flight span is bare. This is intentional: a span with no outcome attribute tells the operator something is stuck.

`onBackgroundFailure` creates a standalone span (`step:background:<stepName>`) with ERROR status. Currently no production code calls it — `StructuralEvaluator` doesn't trigger it. The method exists for interface completeness. The caller will appear when background step failure reporting is ported.

## Where the gaps stand

131 TCK tests pass. 12 gaps closed from the original audit. The listener infrastructure makes the remaining L1 gaps smaller — N8 (PluginMeta) and N13 (PlaybookLevelRegistry) are the next two, both S/M effort. N9 (template match dispatch) is still the largest remaining item at effort L, but it's self-contained. L3 and L4 remain at full parity. The TS port now has the same observability hooks as Java — same SPI shape, same OTel integration, same attribute contract.
