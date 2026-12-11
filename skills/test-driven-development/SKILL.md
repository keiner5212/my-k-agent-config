---
name: test-driven-development
description: >-
  Write the test first, watch it fail, write minimal code to pass, then refactor. Use for any
  feature, bug fix, refactor, or behavior change before implementation code, and when a test
  feels weak, tautological, or flaky.
source: >-
  Adapted from obra/superpowers test-driven-development (MIT) and its writing-good-tests
  reference. Changes: reformatted to the house structure, reference split into a companion file.
---

# Test-Driven Development

## Mental model

Write the test first. Watch it fail. Write minimal code to pass.

The core principle: if you did not watch the test fail, you do not know that it tests the
right thing. Violating the letter of the rules is violating the spirit of the rules.

## When to use

Always, for new features, bug fixes, refactors, and behavior changes.

Exceptions, and only with the user's explicit approval: throwaway prototypes, generated code,
configuration files.

## The iron law

```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

Write code before the test? Delete it and start over. Do not keep it as a reference, do not
adapt it while writing the tests, do not look at it. Implement fresh from the tests.

## Red, green, refactor

### Red: write the failing test

One minimal test showing what should happen.

```typescript
// good: one behavior, clear name, real code
test('retries failed operations 3 times', async () => {
  let attempts = 0;
  const operation = () => {
    attempts++;
    if (attempts < 3) throw new Error('fail');
    return 'success';
  };

  const result = await retryOperation(operation);

  expect(result).toBe('success');
  expect(attempts).toBe(3);
});
```

```typescript
// bad: vague name, tests the mock instead of the code
test('retry works', async () => {
  const mock = jest.fn()
    .mockRejectedValueOnce(new Error())
    .mockRejectedValueOnce(new Error())
    .mockResolvedValueOnce('success');
  await retryOperation(mock);
  expect(mock).toHaveBeenCalledTimes(3);
});
```

Requirements: one behavior, a name that describes the behavior, and real code. Mock only when
the dependency is genuinely slow or external.

### Verify red: watch it fail

Mandatory. Never skip.

```bash
npm test path/to/test.test.ts
```

Confirm the test fails, that it fails rather than errors, that the failure message is the
expected one, and that it fails because the feature is missing rather than because of a typo.

A test that passes immediately is testing existing behavior. A test that errors means the
setup is broken. Fix the setup and re-run until the test fails for the right reason.

### Green: minimal code

Write the simplest code that passes the test.

```typescript
async function retryOperation<T>(fn: () => Promise<T>): Promise<T> {
  for (let i = 0; i < 3; i++) {
    try {
      return await fn();
    } catch (e) {
      if (i === 2) throw e;
    }
  }
  throw new Error('unreachable');
}
```

Do not add features, refactor other code, or improve beyond what the test demands.

### Verify green: watch it pass

Mandatory.

```bash
npm test
```

Confirm the new test passes, the other tests still pass, and the output is pristine, with no
errors or warnings.

"Other tests" means the project suite, not only your file. Before calling the change done, run
the project's test command (bare `pytest`, `npm test`, `cargo test`) even when the task named a
single test file. A scope statement in the task bounds the deliverable, not the verification.
Any failure that run shows, including one you did not cause, belongs in your report by name.

### Refactor: clean up

Only while green. Remove duplication, improve names, extract helpers. Keep the tests green and
add no behavior.

### Repeat

Next failing test, next feature.

## Good tests

| Quality | Good | Bad |
|---|---|---|
| Minimal | One thing. "and" in the name means split it. | `test('validates email and domain and whitespace')` |
| Clear | The name describes the behavior. | `test('test1')` |
| Shows intent | The test demonstrates the desired API. | Obscures what the code should do |

When writing or changing a test, read [writing-good-tests.md](writing-good-tests.md). It holds
the rules that keep a test honest: name the break it catches, and exercise the real thing.

## Common rationalizations

| Excuse | Reality |
|---|---|
| "Too simple to test" | Simple code breaks. The test takes 30 seconds. |
| "I'll test after" | Tests written after pass immediately, which proves nothing. You never watched it fail, so you never proved it catches the bug. |
| "Tests after achieve the same goals" | Tests-after answer what the code does. Tests-first answer what the code should do, so they find the cases you did not remember. |
| "Already manually tested" | Manual testing is ad-hoc. It leaves no record and cannot be re-run when the code changes. |
| "Deleting my work is wasteful" | Sunk cost. Keeping code you cannot trust is the waste. Write tests first. |
| "Keep it as a reference" | That is testing after. Delete means delete. |
| "Test hard means the design is unclear" | Listen to the test. Hard to test means hard to use. |
| "TDD slows me down" | TDD is the pragmatic path. Shortcuts mean debugging in production. |
| "Existing code has no tests" | You are improving it. Add the test for the behavior you are changing. |

## Red flags: stop and start over

- Code before test.
- Test written after the implementation.
- A test that passes immediately.
- A failure you cannot explain.
- Tests added "later".
- Rationalizing "just this once".
- "I already manually tested it".
- "Keep it as reference" or "adapt the existing code".
- "This is different because".

All of these mean: delete the code and start over.

## Example: bug fix

Bug: an empty email is accepted.

Red:

```typescript
test('rejects empty email', async () => {
  const result = await submitForm({ email: '' });
  expect(result.error).toBe('Email required');
});
```

Verify red:

```
FAIL: expected 'Email required', got undefined
```

Green:

```typescript
function submitForm(data) {
  if (!data.email?.trim()) {
    return { error: 'Email required' };
  }
  // ...
}
```

Verify green:

```
PASS
```

Refactor: extract the validation for multiple fields if it now repeats.

## Verification checklist

- [ ] Every new function or method has a test.
- [ ] Each test was watched to fail before the implementation.
- [ ] Each test failed for the expected reason, not a typo.
- [ ] Minimal code was written to pass each test.
- [ ] The whole suite passes, not only the new file.
- [ ] The output is pristine, with no errors or warnings.
- [ ] The tests use real code, mocking only what is unavoidable.
- [ ] Edge cases and error paths are covered.

## When stuck

| Problem | Solution |
|---|---|
| You do not know how to test it | Write the wished-for API. Write the assertion first. Ask the user. |
| The test is too complicated | The design is too complicated. Simplify the interface. |
| Everything must be mocked | The code is too coupled. Introduce dependency injection. |
| Setup is huge | Extract helpers. The test is still too complex. |

## Debugging integration

When a bug is found, write the failing test that reproduces it, then follow the cycle. The test
proves the fix and prevents the regression. Never fix a bug without a test.

## Final rule

```
Production code -> a test exists and failed first
Otherwise -> not TDD
```

No exceptions without the user's permission.

## Refs

- https://github.com/obra/superpowers/tree/main/skills/test-driven-development
- https://martinfowler.com/articles/mocksArentStubs.html
