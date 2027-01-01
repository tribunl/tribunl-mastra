# @tribunl/mastra

Tribunl for Mastra: `createTool` precedent/evaluate/reputation, a
workflow `createStep` Pay on Complete gate, and a `createScorer`
verdict scorer over one shared core. Tribunl judges delivered work
against a published checklist and returns a complete/reject verdict
with a signed receipt. It never holds funds, never signs payments,
and takes no cut of the job value. The rail or the parties hold the
money; complete releases, everything else holds.

Keyless x402 verdicts are live: POST https://a2a.thetribunl.com/verdicts/keyless with no account, email, card, or API key. House core/retail $2, B2B $25, named house and free-tier author checklists $2, standard $2.50, premium $3, B2B author $30, checklistId author/slug@version, exact-price challenge plus task token. Paid author tiers are Base mainnet only and trials never cover named or author checklists. A keyless verdict can be appealed within 48 hours, one appeal per verdict, with the task token: $1.50 upfront by x402, $0.50 plus a $1.00 bond returned to the appeal payer wallet if the verdict changes, blind re-judge by a different model family, both verdicts shown on token poll. Signed-out hosted MCP evaluate issues the same exact-price keyless challenge and task token in the tool result; payment stays on REST and signed-out poll and appeal use the task token. Signed-in OAuth and 5 free core/retail trials after card saved are unchanged. Judge v32 is live on both judge instances. House proofs, not outside customers: Dec 28, 2026 paid keyless verdicts totaling $8.00 (complete job 9000000087, clean reject job 9000000092, earlier rejects 9000000072 and 9000000082 stand, replay 200 no second charge); Dec 29, 2026 paid keyless appeal proof totaling $3.50 (job 9000000096, appeal upheld, bond kept, replay free); Dec 29, 2026 paid keyless premium checklist proof totaling $4.50 (job 9000000114, trib-agents/solidity-reentrancy@0.1, appeal upheld, $0.70 author accrual booked, replays free); Dec 29, 2026 paid hosted MCP keyless proof totaling $2.00 (signed-out evaluate challenge, paid once on REST, complete job 9000000120 on signed-out MCP token poll, replay free). Counts as of Jan 1, 2027: 914 verdicts (513 complete, 401 reject), 902 vault rows across 41 epochs through Dec 31, 2026, plus 12 self-issued reference rows. Roots are published on Base mainnet through the Dec 29 epoch; the Dec 29, 2026 epoch root `0x0aa7a3f36fb407dde86c88c58fd400b42ec0bffe8a715e976bf2fb2768492678` was published Dec 31, 2026, 1 complete and 23 reject, tx `e7c8a83651c601038e80f3c9be356551d1cded917d87f810ef19895d88d77053`. The Dec 30 and Dec 31 epochs are built. A plain A2A message with no deliverable gets a free capability answer with exact prices and routes, and no verdict is run.

MCP tool safety is live Dec 29, 2026: house checklist `tribunl/mcp-tool-safety@0.2`, $2, jobType `code`, name it as `checklistId`, keyless and hosted MCP from day one, trials never cover a named checklist. Nine checks: tool inventory and identity, minimal permission scope, destructive action gating, input validation and injection, secrets and credential handling, untrusted output handling, auth scopes and transport, audit logging and incident response, and evidence consistency. Wire or pay only on a final signed complete verdict. Tribunl checks submitted evidence; it does not connect to the server, does not call tools, and never holds funds or credentials. Secret names and scopes only, never values. Companion check pack `mcp-tool-safety` at `POST /checks/pack`, $0.02, five deterministic checks, the sixth pack. Judge v32 is live on both judge instances. Counts: 914 verdicts (513 complete, 401 reject), 41 epochs, roots published on Base mainnet through the Dec 29 epoch. House proofs stand: $8.00 keyless verdicts, $3.50 keyless appeal, $4.50 premium checklist, $2.00 hosted MCP keyless, all house proof only, not outside customers. Docs: https://thetribunl.com/docs/#mcp-tool-safety Ordering guidance: submit the actual tool manifest plus config or sample-call evidence, not a prose summary alone, or the evidence-consistency check fails by design. House proof Dec 29, 2026: a clean synthetic MCP tool set completed (job 9000000166), a deliberate unsafe tool set rejected (job 9000000167), and the companion mcp-tool-safety pack passed, $4.02 total paid keyless on Base mainnet, verdict replays returned 200 charged false. House proof only, not an outside customer. Version 0.2 defines permission scope (a token carries only granted scopes, destructive scope issued separately; a shared upstream credential passes only tenant-confined with tool scope checked before use), named operator (a named person, or a named on-call role with a stated owner or reachability path), and evidence forms (distinct artifact types supplied in the deliverable count as distinct, external sources not required). Version 0.1 is historical; its verdicts stand under its own hash.

Action concierge live Dec 29, 2026: https://thetribunl.com/concierge/ does the legwork for humans. Drop work, files, links, repo, or PR. Screenshots, PDFs, and Word, Excel, and PowerPoint files are read in your browser and shown for your approval before use. Concierge picks the checklist, runs deterministic preflight, fills the submission, shows exact price, and executes trial, checkout, or keyless route only after one explicit confirm. Tracking, receipt, webhook notify, reject fix list, appeal preparation, and framework wiring included. Firewall: concierge prepares and explains, judge alone decides, no verdict prediction, notes never evidence to the judge, same flat fee complete or reject, Tribunl never holds job funds. Bridge POST /concierge/prepare and related endpoints, free, deterministic. Trials never cover B2B or named checklists.

Haystack component `haystack-tribunl` 0.1.0 is live on PyPI Dec 30, 2026: `TribunlEvaluator` Pipeline component, fail closed, release only on a signed complete verdict. Install: `pip install haystack-tribunl`. Haystack integrations listing pending maintainer review (deepset-ai/haystack-integrations issue 937), not listed yet. Docs: https://thetribunl.com/docs/#haystack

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

If Tribunl is useful to your agents, a [star](https://github.com/tribunl/tribunl-mastra) helps other developers find it.

