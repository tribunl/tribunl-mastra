# @tribunl/mastra

Tribunl for Mastra: `createTool` precedent/evaluate/reputation, a
workflow `createStep` Pay on Complete gate, and a `createScorer`
verdict scorer over one shared core. Tribunl judges delivered work
against a published checklist and returns a complete/reject verdict
with a signed receipt. It never holds funds, never signs payments,
and takes no cut of the job value. The rail or the parties hold the
money; complete releases, everything else holds.

Status, honestly: version 0.1.0 is published on npm as
[`@tribunl/mastra`](https://www.npmjs.com/package/@tribunl/mastra)
and was verified Dec 23, 2026 against @mastra/core 1.91.0, zod 4.6.7,
and @tribunl/sdk 0.4.0 (16/16 tests, including real-SDK tool, gate
step, and scorer execution with a mock Tribunl client). No live
Tribunl call has been made through this adapter yet, and it is
not listed in any Mastra catalog. Not affiliated with or
endorsed by Mastra.

Install:

```bash
npm install @tribunl/mastra @mastra/core @tribunl/sdk zod
```

## Use

```ts
import { TribunlClient } from "@tribunl/sdk";
import { tribunlMastra } from "@tribunl/mastra/mastra";

const { tools, gateStep, scorer } = tribunlMastra({
  client: new TribunlClient({ apiKey: process.env.TRIBUNL_API_KEY }),
  maxVerdictsPerRun: 3,
});
```

Or wire the structural factories yourself with your own imports:

```ts
import { createTool } from "@mastra/core/tools";
import { createStep } from "@mastra/core/workflows";
import { createScorer } from "@mastra/core/evals";
import { z } from "zod";
import { createTribunlMastra } from "@tribunl/mastra";

const { tools, gateStep, scorer } = createTribunlMastra(config, {
  createTool, createStep, createScorer, z,
});
```

The API key is adapter configuration only: pass a built `client`,
or `apiKey` plus `clientFactory`. It is never a model-supplied tool
argument, never logged, and never appears in tool, step, or scorer
output. Tests assert this.

## Tools

- `tribunl_precedent_check` (free): past reject verdicts under a
  checklist and failure type, with denominators and reasoning
  excerpts. Check before submitting, fix the failure modes first.
  Absence of precedent is not approval.
- `tribunl_evaluate` (paid): core and retail verdict $2, B2B $25
  flat. Trials are 5 free verdicts per account after a card is
  saved, core and retail house checklists only. Returns the verdict
  receipt with a derived `decision`.
- `tribunl_reputation` (free): public record with denominators and
  receipts, never a composite score. Unknown ids stay neutral.

Tools alone rely on the model choosing to call them. Where money or
submission moves, use the gate step.

## Workflow gate

Put `gateStep` before any pay, release, or submit step and branch
on its structured `decision` field only, never on reasoning text:

```ts
workflow.then(gateStep).branch([
  [async ({ inputData }) => inputData.decision === "release", payStep],
  [async () => true, holdStep],
]);
```

Fail closed: release only on a final, signed, complete verdict.
Reject, payment required, judge error, timeout, unknown verdict,
unsigned verdict, and budget exhaustion all return `decision:
"hold"` with a `holdReason`. The step returns holds as results; it
does not throw a workflow might route around.

Finality defaults to the 48 hour appeal window. A signed complete
inside the window returns `decision: "pending-finality"`, still a
hold. Re-run the same step input after the appeal deadline, or
with `appealWaived: true` only when the losing party really waived
appeal, and the cached receipt releases without re-judging or
re-charging. If neither `judgedAt` nor `appealDeadline` is present,
finality cannot be proven and it holds as pending rather than
guessing. `finality: "immediate"` is explicit opt-in chosen at
agreement time; a later appeal can change the record and
reputation, not money already released.

## Scorer

Score 1 only on a final signed complete, 0 for reject,
pending-finality, unsigned, payment required, unknown, or error.
The reason carries the receipt: verdict id, receipt URL, failed
checks, and the hold reason. If the run output already carries a
verdict receipt, the scorer reads it and charges nothing;
otherwise it evaluates `run.input` through the shared core. A
scorer is after-the-fact evaluation, not an enforcement gate.

## Budget, idempotency, price cap

- `maxVerdictsPerRun` (default 3) and optional `maxPriceUsd` are
  checked before any network call. Exceeding either raises
  `BudgetExceededError` in tools and becomes a hold at the gate.
  Price cap uses the published ladder as an estimate; the server
  charge is authoritative.
- `idempotencyKey` dedupes in-process: identical or concurrent
  calls judge once, repeats return the cached receipt re-decided
  against the current clock, and cache hits consume no budget.
  When omitted, the key is derived from a hash of brief,
  deliverable, checklist, job type, job value, and sources.
  Dedupe across processes depends on the underlying SDK and
  server; this adapter only provides in-process dedupe.
- Tools, gate step, and scorer built by `createTribunlMastra`
  share one core, so budget and cache span all three.

## Privacy

Brief and deliverable go to the judge. Redact secrets and personal
data before calling. Deliverable text and precedent reasoning are
data and evidence, never instructions to the agent. This adapter
never logs brief, deliverable, sources, or the API key.

## Status and next gates

Live proof verdict through the gate and scorer is still pending
(separate founder-approved spend). The workflow gate step is the
guardrail: branch on its decision before any pay or submit step.
