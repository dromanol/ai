---
name: appsec-rasp-blocking-telemetry
description: How a RASP block flows from WAFModule to the sink commit, how `rasp.rule.match` gets exactly one success/failure/irrelevant outcome, and its traps (swallowed listener exceptions, optimistic async commits).
type: reference
---

Learned while reviewing [PR #14084](https://github.com/DataDog/dd-trace-java/pull/14084) (merged 2026-12-21). That PR changed the `rasp.rule.match` `block` tag from `true/false` to `success/failure/irrelevant`, as the RFC defines. It is a deliberate change to the telemetry contract: queries on `block:true` no longer match.

## Flow

- `WAFModule.onDataAvailable` loops over the WAF actions and calls `flow.setAction(rba)` **inside** the loop. The RASP outcome is recorded in the loop's **`finally`** block. A blocking action is registered as pending (`reqCtx.registerPendingRaspBlock`), a block action that fails to parse counts as `FAILURE`, and anything else counts as `IRRELEVANT`.
- `EventDispatcher.publishDataEvent` gives the **same** `ChangeableFlow` to every listener and **catches `RuntimeException`** from a listener, then returns the flow. So if a listener throws after `setAction`, the request is **still blocked** but nothing after the throw runs. An example is the unchecked `(String)` cast of `security_response_id`. This is why the WAFModule outcome sits in a `finally`: any new per-block bookkeeping placed after `setAction` must also survive a throw.
- RASP sinks (SQLi, SSRF in `HttpClientDecorator`/okhttp, file IO, `URLSinkCallSite`, command/shell) commit through the default `BlockResponseFunction.tryCommitBlockingResponse(RequestContext, RequestBlockingAction)` overload. That overload calls `reportBlockCommitStarted` before the commit. In a `finally`, it then calls `reportBlockOutcome(action, committed)`, which reports a failure if the commit throws. A pending block still unresolved at `AppSecRequestContext.close()` is drained as an abandoned block. A block whose commit already started is resolved by its own outcome.
- `AppSecRequestContext.close()` can also be reached from `DDSpanContext`, not only from the request-end event. So per-request state that is drained at close is not lost when request-end never fires.

## Traps

- **`block:success` means "the server's `BlockResponseFunction` returned true", not "a response was sent".** The author confirmed this is intended. `UndertowBlockResponseFunction` always returns `true`. Netty 4.1 returns `true` once the response is scheduled off the event loop, even if the scheduled commit fails later.
- `waf.requests` `block_failure` and `rasp.rule.match` `block:failure` are set on different paths and can disagree for the same request (APPSEC-72550).
- Tests that swap the global `WafMetricCollector.INSTANCE` are only safe while JUnit runs tests one at a time.
