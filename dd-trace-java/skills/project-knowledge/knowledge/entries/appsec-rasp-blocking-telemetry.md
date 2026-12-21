---
name: appsec-rasp-blocking-telemetry
description: How a RASP block flows from WAFModule to the sink commit, and where `rasp.rule.match` telemetry can be lost or wrong (swallowed listener exceptions, optimistic async commits).
type: reference
---

Learned while reviewing [PR #14084](https://github.com/DataDog/dd-trace-java/pull/14084) (still open as of 2026-12-21), which changed the `rasp.rule.match` `block` tag from `true/false` to `success/failure/irrelevant`.

## Flow

- `WAFModule.onDataAvailable` loops over the WAF actions and calls `flow.setAction(rba)` **inside** the loop. The `rasp.rule.match` handling runs **after** the loop.
- `EventDispatcher.publishDataEvent` gives the **same** `ChangeableFlow` to every listener and **catches `RuntimeException`** from a listener, then returns the flow. So if a listener throws after `setAction`, the request is still blocked but nothing after the throw runs. An example is the unchecked `(String)` cast of `security_response_id`. Telemetry or registration code placed after the loop is silently skipped.
- RASP sinks (SQLi, SSRF in `HttpClientDecorator`/okhttp, file IO, `URLSinkCallSite`, command/shell) commit through the default `BlockResponseFunction.tryCommitBlockingResponse(RequestContext, RequestBlockingAction)` overload. With #14084, that overload is where the commit outcome is reported back to `AppSecContext`.
- `AppSecRequestContext.close()` can also be reached from `DDSpanContext`, not only from the request-end event. So per-request state that is drained at close is not lost when request-end never fires.

## Traps

- **Async `BlockResponseFunction`s report success optimistically.** `UndertowBlockResponseFunction` always returns `true`. Netty 4.1 returns `true` once the response is scheduled off the event loop, even if the scheduled commit fails later. So "block success" means "commit attempted", not "a response was sent".
- `waf.requests` `block_failure` and `rasp.rule.match` `block:failure` are set on different paths and can disagree for the same request (APPSEC-72550).
- Tests that swap the global `WafMetricCollector.INSTANCE` are only safe while JUnit runs tests one at a time.
