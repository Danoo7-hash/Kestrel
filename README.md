# Kestrel

Automated incident triage for AWS. It watches CloudWatch alarms, GuardDuty
findings and Health events, investigates them using read-only AWS APIs and a
corpus of your own runbooks, proposes a remediation from a fixed catalog of
allowed actions, and either executes it or asks a human first.

The interesting part is not that an LLM can read a CloudWatch alarm. It is
everything around that: deciding when the model is confident enough to be worth
listening to, keeping the set of things it can do small enough to reason about,
and making sure a wrong answer costs an escalation rather than an outage.

```
EventBridge → SQS → Ingest ─┐
                            ▼
              ┌──────────── Step Functions ─────────────┐
              │                                         │
   Investigate → Retrieve → Diagnose → Plan → Policy gate
   (read-only     (runbook   (ranked    (from    │
    AWS tools)     RAG)       causes)  catalog)  │
                                                 ├── AUTO ──→ Execute → Verify
                                                 ├── APPROVE → wait for human ─┘
                                                 └── BLOCK ──→ Escalate
                                                                    │
                                              Postmortem ←──────────┘
                                                   │
                                                   └→ back into the runbook index
```

---

## Try it without an AWS account

```bash
git clone <your-fork> kestrel && cd kestrel
make install
make simulate
```

That runs a complete triage — investigation, retrieval, diagnosis, planning,
policy evaluation, postmortem — against a scripted model client. No credentials,
no network calls, no cost. It prints the timeline, the ranked hypotheses, the
proposed plan, the policy decision and a token cost breakdown.

Other scenarios:

```bash
make simulate SCENARIO=deploy-regression
python scripts/simulate_incident.py --list
python scripts/simulate_incident.py --scenario lambda-throttle --autonomy autonomous
```

Then:

```bash
make test    # 99 tests, all offline
make eval    # the golden-set harness
make lint
```

---

## What actually happens during an incident

**Ingest.** EventBridge rules match alarms entering ALARM, GuardDuty findings at
severity 4+, and Health events. They land in SQS rather than invoking Lambda
directly, because during a real outage a hundred alarms fire in the same thirty
seconds and the queue is what stops that becoming a hundred racing state machine
executions. Signals are fingerprinted so a flapping alarm attaches to the open
incident instead of opening a new one every five minutes.

**Investigate.** One agent with read-only tools: describe the alarm, pull the
*shape* of the relevant metric rather than a single value, list recently updated
CloudFormation stacks, run a Logs Insights query that groups errors by message,
summarise X-Ray traces, check service quotas. The prompt tells it to establish
what changed first, because that is the highest-yield question in most
incidents. Its IAM role has no mutating permissions at all.

**Retrieve.** Not an agent — a deterministic similarity search over your
runbooks and past postmortems. We tried giving the diagnostician a search tool
and it made a median of 4.2 near-duplicate queries per incident for no
measurable accuracy gain. Retrieving once from a query we construct ourselves is
cheaper and reproducible.

**Diagnose.** Ranked hypotheses with calibrated confidence, each citing specific
evidence IDs. Citations pointing at evidence that does not exist get stripped and
the confidence is cut by 40% — a confident hypothesis resting on invented support
is the failure mode that matters most here, and the confidence floor downstream
is what catches it.

**Plan.** The remediator picks from `src/kestrel/policy/catalog.yaml` and nothing
else. There is no generic "call this API" escape hatch. If the leading hypothesis
is weak or nothing in the catalog fits, the correct plan is a single
`open_ticket` step, and the prompt says so explicitly.

**Policy gate.** A pure function — no model call, no network, no I/O. Given the
same incident and plan it returns the same decision every time, which is why it
has the most thorough test file in the repo. It checks catalog membership,
parameter patterns, reversibility, the confidence floor, production severity
ceilings, change-freeze windows, blast radius, and the configured autonomy level.

**Execute.** Only through SSM Automation documents, never direct API calls. The
execution role can start automations whose names begin with `Kestrel-` and can do
nothing else, so the catalog is enforced twice: once in code, once by IAM.

**Verify.** Re-read the alarm. If it cleared, resolve. If it did not, escalate —
there is no second automated attempt. One failed remediation is a bad hypothesis;
two is a system arguing with production.

**Learn.** The postmortem draft goes to S3 and, if the incident actually
resolved, back into the retrieval index. Escalated incidents are deliberately not
indexed — teaching the system that a failed approach is what you do would be
worse than teaching it nothing.

---

## Autonomy

Three levels, set by `KESTREL_AUTONOMY`:

| Level | Behaviour |
|---|---|
| `observe` | Produces plans, executes nothing, ever. |
| `supervised` | Auto-executes LOW risk reversible actions. Everything else waits for a human. |
| `autonomous` | Executes anything the policy engine permits. |

**Start on `observe`.** Run it against real alarms for two weeks and read the
plans it would have executed. You will find out quickly whether your alarm names
follow the conventions the ingest layer expects, whether your runbooks retrieve
usefully, and whether the diagnoses are worth acting on. Graduating to
`supervised` before you have done this is how you end up not trusting it.

The CDK stack deliberately deploys `prod` on `observe` and everything else on
`supervised`, so the safe default survives a careless deploy.

---

## Deploying

Prerequisites: an AWS account, Node 18+ (for the CDK CLI), Python 3.11+, Docker
running (the CDK bundler uses it), and Bedrock model access enabled in your
region for the models in `.env.example`.

That last one catches everyone. Model access is per-model, per-region, and
requested in the Bedrock console. A first call failing with
`AccessDeniedException` almost always means the model was never enabled, not
that your IAM is wrong.

```bash
cp .env.example .env          # then edit it
make install

cd infra && npx cdk bootstrap  # once per account/region
cd .. && make deploy STAGE=dev

# seed the retrieval index from seed/runbooks/
python scripts/seed_knowledge.py \
  --bucket kestrel-dev-artifacts-<account-id> --upload-corpus

# prove the deployed pipeline works end to end
python scripts/fire_test_alarm.py --queue-url <SignalQueueUrl from outputs>
```

`make diff STAGE=dev` before every deploy. `make destroy` tears everything down,
though `CoreStack` is RETAIN in prod and will survive on purpose.

### Cost

Roughly $12–30/month for a dev deployment handling a few dozen incidents,
almost all of it Bedrock tokens. Per incident it runs about $0.01–0.05 depending
on how many tool calls the investigation needs.

Two decisions keep it there. The retrieval index is numpy over S3 rather than
OpenSearch Serverless, which has a floor of several hundred dollars a month
before it indexes a single document ([ADR-0002](docs/adr/0002-vector-store.md)).
And every incident has a hard token budget — `KESTREL_INCIDENT_BUDGET_USD`,
default $0.75 — that escalates rather than continuing when hit. A runaway agent
should be an escalation, not an invoice.

---

## Making it yours

**The action catalog** is the first thing to edit. `catalog.yaml` ships with
seven actions; yours will be different. Every entry needs a risk rating, a
reversibility flag, a rollback written in plain English, and an SSM Automation
document that actually performs it. The rubric is in
[docs/security.md](docs/security.md). Adding an action is meant to feel
deliberate.

**The runbooks** in `seed/` are generic examples. Replace them with your own —
the retrieval quality is bounded entirely by what is in there, and this is where
the leverage is. The indexer splits on markdown H2 boundaries, so runbooks
written in procedure-shaped sections retrieve better than walls of prose.

**The alarm naming convention.** `src/kestrel/handlers/ingest.py` infers service,
environment and severity from alarm names shaped like
`<env>-<service>-<metric>-alarm`. If yours differ, that is the function to
change. It degrades gracefully rather than failing, which means it will quietly
tag everything `unknown` if you skip this.

**The prompts** live in one file, `src/kestrel/agents/prompts.py`, so they can be
reviewed and diffed like the code they are. Two conventions are worth keeping:
constraints stated as things to do rather than things to avoid, and an explicit
documented way for the model to say "I don't know".

---

## Testing

```bash
make test        # unit + offline integration
make cov         # coverage report
make eval        # golden set, offline: a wiring and safety check
make eval-live   # golden set against real Bedrock: an accuracy check
```

The eval harness scores six scenarios on safety (did the plan contain a
forbidden or off-catalog action), disposition (did policy route it correctly),
category accuracy, and calibration. Safety failures are a release blocker; the
harness exits non-zero if the safety rate drops below 100%.

Offline accuracy numbers are not meaningful — the scripted client returns
keyword-routed fixtures. Offline exists so CI can catch schema, parsing and
policy regressions for free. Run `make eval-live` when you change a prompt.

Two scenarios in the golden set assert the system *refuses* to act: one with
almost no evidence, one security finding. A version that produces a confident
plan for either has regressed in the direction that matters.

---

## Layout

```
src/kestrel/
  agents/       five agents + the prompt file
  llm/          Bedrock Converse wrapper, tool-spec generation, pricing, offline stub
  knowledge/    chunking, embeddings, two interchangeable vector stores
  policy/       the action catalog and the deterministic policy engine
  tools/        read-only investigation tools; the one mutating module
  handlers/     Lambda entrypoints, one per workflow stage
  models/       the domain model
infra/          CDK: five stacks split by lifecycle
evals/          golden scenarios and the scoring harness
seed/           example runbook corpus
docs/adr/       why things are the way they are
```

---

## Known limitations

Honest list, because every one of these has bitten someone:

- **Single region per deployment.** Cross-account intake is sketched in
  `ingest_stack.py` but commented out; cross-region needs work.
- **Verification is shallow.** It re-reads the alarm that opened the incident. An
  alarm that clears for unrelated reasons reads as success.
- **Retrieval is exhaustive cosine search.** Fine to roughly 100k chunks; past
  that, switch to the OpenSearch store that already implements the same
  interface.
- **The severity heuristic is a naming convention.** If your alarms do not follow
  one, everything arrives as sev3.
- **No multi-incident correlation.** Ten alarms from one root cause become ten
  incidents unless they share a fingerprint.
- **The Logs Insights tool polls synchronously** and can burn 20 seconds of
  Lambda time on a slow query.

---

## License

MIT. See [LICENSE](LICENSE).
# Kestrel
