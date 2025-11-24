# Mastering the ZWDS Wireless Developers API: A Guided Calling Sequence

Wireless display experiences live or die by their connection lifecycle. The ZWDS (Zebra Wireless Developer Service) API for ZEC500 devices centers on a small but critical set of calls that must be orchestrated correctly to deliver a smooth “extend or mirror” secondary screen experience. This post walks through the canonical sequence, expands on each stage, and offers patterns, diagrams, and defensive practices you can adopt immediately.

---

## High-Level Lifecycle

1. Initialize the underlying device/service context.
2. Begin scanning for available wireless displays.
3. Attempt a connection to a chosen target.
4. Confirm the connection (or handle failure).
5. Stop scanning once a connection is locked.
6. Perform secondary-screen work (streaming, rendering, input relay).
7. Disconnect cleanly, releasing resources.

At first glance this looks straightforward; in production, subtle race conditions (multiple scan results, stale handles, intermittent signal, user cancellation) make disciplined sequencing essential.

---

## Core API Calls (Happy Path)

| Step | API | Purpose | Key Outputs | Common Failure Modes |
|------|-----|---------|-------------|----------------------|
| 1 | `INIT_DEV_SERVICE` | Bootstraps internal Zebra Wireless Developer Service objects, allocators, threads | Service/session handle | Misconfigured environment, missing permissions |
| 2 | `START_WIRELESS_DISPLAY_SCAN` | Enumerates nearby receiver endpoints | Async callbacks with device descriptors | Radio disabled, scan already in progress |
| 3 | `CONNECT_WIRELESS_DISPLAY` | Establishes transport channel to selected endpoint | Connection handle / state events | Timeouts, auth mismatch, target busy |
| 4 | (Check state) | Poll or event-driven verification | Connected boolean / state machine transition | Handshake failure, encryption negotiation error |
| 5 | `STOP_WIRELESS_DISPLAY_SCAN` | Halts discovery to reduce RF + CPU load | Confirmation / scan flag cleared | Scan handle lost, race with connection failure |
| 6 | (Secondary operations) | Rendering pipeline, data plane ops | Frame push / input injection | Latency spikes, QoS drops |
| 7 | `DISCONNECT_WIRELESS_DISPLAY` | Tears down connection gracefully | Resource release | Forced disconnect, leakage on error path |

---

## Expanded State Machine View

Below is a more explicit (including failure branch) than the provided success-only flow.

```mermaid
stateDiagram-v2
    [*] --> Idle

    Idle --> Initializing: INIT_DEV_SERVICE
    Initializing --> Scanning: START_WIRELESS_DISPLAY_SCAN
    Scanning --> Connecting: CONNECT_WIRELESS_DISPLAY / target chosen

    Connecting --> Connected: connection_established
    Connecting --> ScanFail: connection_failed
    ScanFail --> Scanning: retry_scan? / START_WIRELESS_DISPLAY_SCAN
    ScanFail --> Error: abort

    Connected --> ActiveSession: STOP_WIRELESS_DISPLAY_SCAN + secondary_ops_begin
    ActiveSession --> Disconnecting: DISCONNECT_WIRELESS_DISPLAY
    Disconnecting --> Idle: resources_freed

    Error --> Idle: recover_or_reinit
```


@startuml
skinparam state {
  FontName Arial
  FontSize 14
  BackgroundColor #f8f8f8
  BorderColor #444444
  Shadowing false
}

title ZWDS Wireless Display Lifecycle

[*] --> Init : start
Init : INIT_DEV_SERVICE
Init --> Scan : serviceReady\nSTART_WIRELESS_DISPLAY_SCAN
Scan --> Connect : deviceChosen\nCONNECT_WIRELESS_DISPLAY
Connect --> Connected : handshakeOK
Connect --> Scan : fail / retry
Connected : connection_established
Connected --> Active : STOP_WIRELESS_DISPLAY_SCAN
Active : secondary_ops
Active --> Disconnect : userRequest
Disconnect : DISCONNECT_WIRELESS_DISPLAY
Disconnect --> [*] : resourcesFreed
@enduml
---

## Sequence Diagram (Happy Path)

```mermaid
sequenceDiagram
    participant App
    participant Service as ZWDS (Zebra Wireless Developer Service)
    participant Radio as Radio Layer
    participant Display as Wireless Display

    App->>Service: INIT_DEV_SERVICE()
    Service-->>App: serviceHandle

    App->>Service: START_WIRELESS_DISPLAY_SCAN()
    Service->>Radio: beginScan()
    Radio-->>Service: scanResult(list)
    Service-->>App: onScanResult(devices)

    App->>Service: CONNECT_WIRELESS_DISPLAY(targetId)
    Service->>Display: negotiateTransport()
    Display-->>Service: handshakeOK
    Service-->>App: onConnectionEstablished()

    App->>Service: STOP_WIRELESS_DISPLAY_SCAN()
    Service-->>App: scanStopped

    App->>Service: pushSecondaryFrames(frameStream)
    App->>Service: sendInputEvents(...)

    App->>Service: DISCONNECT_WIRELESS_DISPLAY()
    Service->>Display: closeChannel()
    Service-->>App: disconnected
```

---

## Pseudocode Patterns

### Orchestrated Promise Chain (Async/Await)

```typescript
async function runWirelessDisplaySession(targetSelector: (devices) => Device) {
  const service = await INIT_DEV_SERVICE();

  const scan = START_WIRELESS_DISPLAY_SCAN({
    onDeviceFound: (d) => deviceBuffer.add(d),
    onError: (e) => { throw new Error("Scan error: " + e.message); }
  });

  // Wait or apply selection logic
  const target = await waitForTarget(deviceBuffer, targetSelector);

  const connection = await CONNECT_WIRELESS_DISPLAY(service, target);

  if (!connection.isEstablished()) {
    await safeStopScan(scan);
    throw new Error("Connection failed");
  }

  await STOP_WIRELESS_DISPLAY_SCAN(scan);

  const sessionCtx = await beginSecondaryScreen(connection);

  try {
    await performRenderLoop(sessionCtx);
  } finally {
    await DISCONNECT_WIRELESS_DISPLAY(connection);
    await teardown(service);
  }
}
```

### Event-Driven Guarding

```python
def on_scan_result(devices):
    for d in devices:
        if is_preferred(d):
            connect_and_halt_scan(d)

def connect_and_halt_scan(device):
    connect_handle = CONNECT_WIRELESS_DISPLAY(device)
    if connect_handle.state == "CONNECTED":
        STOP_WIRELESS_DISPLAY_SCAN()
        start_secondary_ops(connect_handle)
    else:
        # keep scanning or apply retry/backoff
        pass
```

---

## Defensive Techniques

1. Idempotency: Guard repeated calls (e.g., multiple `STOP_WIRELESS_DISPLAY_SCAN` invocations) by tracking scan state locally.
2. Time-Bounded Connection Attempts: Use a connection deadline to avoid indefinite resource consumption.
3. Cancellation Tokens: Allow user cancellation to propagate through scan + connect tasks.
4. Backoff Strategy: On transient RF failures, exponential backoff scanning reduces contention.
5. Metrics / Telemetry:
   - Scan duration
   - Time-to-first-frame after connect
   - Disconnect reason codes
6. Resource Finalization: Always place `DISCONNECT_WIRELESS_DISPLAY` inside `finally` blocks or equivalent to avoid orphaned sessions.

---

## Error Handling Matrix

| Phase | Typical Error | Strategy | Retry? |
|-------|---------------|----------|--------|
| Init | Missing capability | Feature gate, abort early | No |
| Scan | Radio off / permission | Prompt enable, re-request perms | Conditional |
| Connect | Timeout | Increase timeout once, then fallback target | Limited |
| Active | Frame drop burst | Adaptive bitrate, lower quality tier | Yes |
| Disconnect | Channel already closed | Suppress/log | No |

---

## Performance Considerations

- Stop scanning immediately after confirmation to free RF bandwidth.
- Pre-warm frame encoders during scan phase (speculative init) if memory budget allows.
- Batch input events to reduce transport overhead.
- Monitor jitter; adjust buffering threshold dynamically.

---

## Observability Hooks (Sample)

```json
{
  "sessionId": "abc123",
  "timestamps": {
    "initStart": 1730.45,
    "scanStart": 1730.90,
    "connectAttempt": 1732.10,
    "connectEstablished": 1733.00,
    "scanStop": 1733.05,
    "firstFrameSent": 1733.40,
    "disconnect": 1800.00
  },
  "connectionQuality": {
    "avgLatencyMs": 28,
    "frameDropPct": 1.2
  },
  "disconnectReason": "user_request"
}
```

---

## Common Pitfalls

- Leaving scans running during active streaming (unnecessary battery/RF drain).
- Handling only success path; neglect partial handshake teardown.
- UI not reflecting transitional states (e.g., “Connecting…” vs “Establishing Encryption…”).
- Failing to distinguish recoverable vs terminal errors (e.g., interference vs unsupported protocol).

---

## Recommended Extensions

| Enhancement | Description | Benefit |
|-------------|-------------|---------|
| Pre-Connection Capability Probe | Query target for supported resolutions before connecting | Faster session tailoring |
| Adaptive Encoding | Switch codec parameters based on measured latency | Smoother rendering |
| Seamless Reconnect | Auto-retry last device on transient drop | Improved user experience |
| Multi-Target Round Robin | Evaluate signal strength / QoS before selecting | Optimal connection quality |

---

## Full Lifecycle Checklist

- [ ] Service initialized (version + capability verified)
- [ ] Scan started (UI feedback visible)
- [ ] Device list populated (selection logic executed)
- [ ] Connection attempt timestamped
- [ ] Connection confirmed (state event consumed)
- [ ] Scan halted
- [ ] Secondary screen pipeline started (render + input)
- [ ] Periodic health metrics published
- [ ] Disconnect requested or triggered by policy
- [ ] All handles freed / session summary logged

---

## Conclusion

The ZWDS (Zebra Wireless Developer Service) wireless display APIs reward precise sequencing and robust error handling. By treating the lifecycle as a state machine, implementing strict idempotency, and prioritizing early termination of unnecessary operations (like scanning after connect), you minimize edge-case failures and deliver a polished user experience.

Have additional API surfaces (e.g., authentication, multi-display orchestration) you’d like covered? Provide the extended docs and we can layer them into this framework in a follow-up post.

---

## Quick Reference (Cheat Sheet)

```text
INIT_DEV_SERVICE
START_WIRELESS_DISPLAY_SCAN
  => gather candidates
CONNECT_WIRELESS_DISPLAY (target)
  => verify connection_established
STOP_WIRELESS_DISPLAY_SCAN
Secondary operations (render/input)
DISCONNECT_WIRELESS_DISPLAY
```

Keep this order sacred; deviations invite subtle bugs.

---

Happy building!