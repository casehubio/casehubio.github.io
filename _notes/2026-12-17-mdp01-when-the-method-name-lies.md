---
layout: post
title: "When the Method Name Lies"
date: 2026-12-17
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [spring-generator, drift-detection, codegen, rename]
---

# When the Method Name Lies

The spring-generator translates Quarkus CDI wiring into Spring Boot auto-configuration. Part of that translation is resolving which concrete class a `@Produces` method instantiates — a `@DefaultBean` returning `PlanModelStore` actually creates a `NoOpPlanModelStore`, and the generator needs to know that so it can write `new NoOpPlanModelStore()` in the Spring config.

The resolution heuristic was straightforward: PascalCase the method name, search for an implementor with that class name. `noOpPlanModelStore` → `NoOpPlanModelStore` → found. Clean and fast.

Until someone renames the type but not the method.

The engine's `PlanItemStore → PlanModelStore` rename updated the class and its implementors everywhere, but left one producer method as `noOpPlanItemStore`. The generator PascalCased it to `NoOpPlanItemStore`, found no such class (it's `NoOpPlanModelStore` now), and gave up. Without the concrete type, the generator couldn't produce the Spring equivalent, and the verify-drift goal flagged `PlanModelStore` as uncovered.

![Resolve concrete type fallback](images/resolve-concrete-type-fallback.svg)

The engine team fixed the immediate problem by renaming the method. But the generator's brittleness remained — any future rename that missed a method name would trigger the same failure.

We added a prefix-based fallback. When the exact PascalCase match fails, the scanner checks every concrete implementor of the return type. If an implementor's name ends with the return type's simple name (e.g., `NoOpPlanModelStore` ends with `PlanModelStore`), it extracts the prefix (`NoOp`) and checks whether the method name starts with it (case-insensitive). If exactly one implementor matches, the resolution succeeds.

```java
String typeSuffix = abstractType.simpleName();
String methodLower = methodName.toLowerCase();
for (ClassInfo impl : index.getAllKnownImplementors(abstractType.name())) {
    if (isAbstractOrInterface(impl)) continue;
    String implName = impl.simpleName();
    if (implName.endsWith(typeSuffix) && implName.length() > typeSuffix.length()) {
        String prefix = implName.substring(0, implName.length() - typeSuffix.length());
        if (methodLower.startsWith(prefix.toLowerCase())) {
            // ...
        }
    }
}
```

The "exactly one match" guard is deliberate. Multiple matching prefixes means the method name is ambiguous — returning null and falling back to manual config is the safe choice. In practice, producer methods follow the `noOp...`, `inMemory...`, `jpa...` naming convention, so collisions are unlikely.

The fix is narrow — a single fallback in one method — but it removes a class of drift failures that surface at the worst time: mid-rename, when you're touching dozens of files and the last thing you want is an unrelated verify failure blocking the build.
