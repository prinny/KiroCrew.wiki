# Evidence — KiroCrew PR #32 — Website

Subject page: [Evidence-PR-32](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-32) · Head SHA: `eb4c9e103f0fc7c846739f2f49e8c6d4fe50da5d` · Pipeline run: 43383240065

## Claim 3: Website provider-area vitest files pass: 171 tests

**Result: MATCH.** Website provider-area vitest files pass: 171 tests

| | |
|---|---|
| Expected | exit 0, passed 171, failed 0 |
| Observed | exit 0; passed 171, failed 0, skipped 0 |

```text
$ npx vitest run src/test/AcpAdapter.contextWindow.test.ts src/test/AcpAdapter.coverage.test.ts src/test/AcpAdapter.defaults.test.ts src/test/AcpAdapter.models.test.ts src/test/AcpAdapter.usageSessionsError.test.ts src/test/Frontend5Providers.cov80.test.tsx src/test/appSdkProviderSplit.test.tsx src/test/sourceProviderSeam.test.ts src/components/commandPalette/providerLabels.test.ts src/test/useInt
(!) Your Vite config uses features that are unsupported by `configLoader: 'native'`, which is planned to become the default in a future major version of Vite:
  - `__dirname` (vite.config.ts:209:35). Use `import.meta.dirname` instead
  - import "./src/lib/vendorPaths" without a file extension (vite.config.ts:23:8). Add the file extension
  - import "./vite.shared" without a file extension (vite.config.ts:27:42). Add the file extension
Set `VITE_CONFIG_NATIVE_IGNORE_WARNING=true` to suppress this warning.
 RUN  v4.1.12 [redacted]/target-head/website
 ✓ src/test/sourceProviderSeam.test.ts (27 tests) 28ms
 ✓ src/test/AcpAdapter.models.test.ts (16 tests) 22ms
 ✓ src/test/useInteractiveModels.test.ts (25 tests) 235ms
 ✓ src/test/AcpAdapter.usageSessionsError.test.ts (10 tests) 22ms
 ✓ src/test/AcpAdapter.coverage.test.ts (16 tests) 16ms
 ✓ src/test/AcpAdapter.contextWindow.test.ts (6 tests) 23ms
stderr | src/test/appSdkProviderSplit.test.tsx
```

