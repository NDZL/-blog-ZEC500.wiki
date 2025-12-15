# Mastering the ZWDS Wireless Display API

Wireless display experiences live or die by their connection lifecycle. The ZWDS (Zebra Wireless Developer Service) API for ZEC500-class devices centers on a small but critical set of calls that must be orchestrated correctly to deliver a smooth “extended” secondary screen experience. This post walks through the canonical sequence, expands on each stage, and offers patterns, diagrams, and defensive practices you can adopt immediately.

I'll provide developers with two sample projects:
- The first is simpler and exercises ZWDS APIs separately, so that you must invoke the single APIs by pressing buttons in the guided sequence. This project is found in the "all-API" module.
- The second is workflow-oriented and showcases the _tap to pair_ and _scan to pair_ use cases. This project is in the "workflow" module.

---

## Security
However, before diving into the APIs and their use cases, let's examine the ZWDS security feature. We wanted to implement a robust version of the wireless developer service, so, by design, ZWDS can only be invoked by administrator-enabled devices. This is a common paradigm for several Zebra services. 

The security feature is enabled by default, meaning that unless it is intentionally disabled, any third-party app that wants to interact with the ZWDS needs to be allowed by means of the Zebra MX Access Manager.

If the app calling the ZWDS APIs has not been allowed, an _Invalid Token/Caller_ error message is returned.

<img width="256" height="68" alt="image" src="https://github.com/user-attachments/assets/cf4a71bc-b056-46b2-9e85-fa21b811b8ac" />

To enable the service binding, let a device administrator use Stagenow like this:
- Work with an instance of the Access Manager
- Service Access Action: "Allow Binding to Service"
- Service Identifier: "delegation-zebra-zwds-api-secure-access-config"

<img width="366" height="733" alt="image" src="https://github.com/user-attachments/assets/f93cb5a1-c393-41c7-85f0-6b66bf59486a" />

Once the binding has been granted, any ZWDS API call must include a _token_, generated through the GetIntentSecureToken class. Refer to [`this line as an example of Token generation and application`](https://github.com/NDZL/ZEC500-ZWDS-API-EXERCISER/blob/f499f5019d94e03ec90ff9384e252d945d19132d/all-APIs/src/main/java/com/zebra/pocsampledev/MainActivity.java#L120)





---

## High-Level Lifecycle (Success-only flow) (=> GITHUB LINKS TO BE UPDATED)


| Step | API | Purpose | Key Outputs | Common Failure Modes |
|------|-----|---------|-------------|----------------------|
| 1 | [`INIT_DEV_SERVICE`](https://github.com/NDZL/ZEC500-ZWDS-API-EXERCISER/blob/532853dd2ac34be840d33fa26569e7c9e669aff3/app/src/main/java/com/zebra/zwds/pocsampledev/MainActivity.java#L71) | Bootstraps internal Zebra Wireless Developer Service objects, allocators, threads | Service/session handle | Misconfigured environment, missing permissions |
| 2 | [`START_WIRELESS_DISPLAY_SCAN`](https://github.com/NDZL/ZEC500-ZWDS-API-EXERCISER/blob/532853dd2ac34be840d33fa26569e7c9e669aff3/app/src/main/java/com/zebra/zwds/pocsampledev/MainActivity.java#L91) | Searches the surrounding environment for connectable displays | --- | Radio disabled, scan already in progress |
| 3 | [`GET_AVAILABLE_DISPLAYS`](XXX) | Enumerates nearby receiver endpoints | A list of available displays and the related metadata (e.g. Device name and Address) | No actual display is available |
| 4 | [`CONNECT_WIRELESS_DISPLAY`](https://github.com/NDZL/ZEC500-ZWDS-API-EXERCISER/blob/532853dd2ac34be840d33fa26569e7c9e669aff3/app/src/main/java/com/zebra/zwds/pocsampledev/MainActivity.java#L123) | Establishes transport channel to selected endpoint, among those listed at point #3 | Connection handle / state events | Timeouts, auth mismatch, target busy |
| 5 | [`STOP_WIRELESS_DISPLAY_SCAN`](https://github.com/NDZL/ZEC500-ZWDS-API-EXERCISER/blob/532853dd2ac34be840d33fa26569e7c9e669aff3/app/src/main/java/com/zebra/zwds/pocsampledev/MainActivity.java#L107) | Halts discovery to reduce RF + CPU load | Scan cleared | Scan handle lost, race with connection failure |
| 6 | `GET_STATUS` | Optional poll connection status | Connection status flag and address are returned | Handshake failure, encryption negotiation error|
| - | User/3rd party apps consume the wireless display connection | --- | --- | Latency spikes, QoS drops |
| 7 | [`DISCONNECT_WIRELESS_DISPLAY`](https://github.com/NDZL/ZEC500-ZWDS-API-EXERCISER/blob/532853dd2ac34be840d33fa26569e7c9e669aff3/app/src/main/java/com/zebra/zwds/pocsampledev/MainActivity.java#L147) | Tears down connection gracefully | Resource release | Forced disconnect, leakage on error path |
| 8 | [`DEINIT_DEV_SERVICE`](yyy) | Service is uninitialized | --- | --- |

---

## API Template

- Intent + Pending intent for result  TO BE DEVELOPED

---

## Expanded State Machine View

Below is a more explicit (including failure branch) than the provided success-only flow.
`For brevity W._D. stands for WIRELESS_DISPLAY`


```mermaid
%%{init: { 
  "theme": "neutral", 
  "themeVariables": { 
    "fontFamily": "Courier New, monospace",
    "fontSize": "14px",
    "primaryColor": "#9acd32",
    "primaryBorderColor": "#1E3A8A",
    "primaryTextColor": "#1E3A8A"
  } 
}}%%
stateDiagram-v2

    [*] --> Idle
    Idle --> Initialized : INIT_DEV_SERVICE

    Initialized --> Scanning : START_WIRELESS_D._SCAN
    Initialized --> Idle : DEINIT_DEV_SERVICE

    state Scanning {
        direction LR
        [*] --> Discovery : GET_AVAILABLE_DISPLAYS
        Discovery --> Selection : Displays found
    }

    Scanning --> Connecting : CONNECT_WIRELESS_DISPLAY
    
    Connecting --> Streaming : Connection Succeeded
    note right of Connecting
        Connection created
        STOP_WIRELESS_D._SCAN 
        can be called
    end note
    
    Connecting --> Scanning : Connection Failed

    Streaming --> Streaming : GET_STATUS (Poll)
    Streaming --> Disconnecting : DISCONNECT_WIRELESS_DISP.

    Disconnecting --> Initialized : Disconnect Complete
```




---

## Sequence Diagram (Happy Path)

```mermaid
sequenceDiagram
    participant UserApp
    participant DevService as Developer Service
    participant RadioLayer as OS/Radio Layer
    participant WirelessDisplay

    rect rgb(240, 240, 240)
        UserApp->>DevService: INIT_DEV_SERVICE()
        activate DevService
        DevService-->>UserApp: Service/session handle
        deactivate DevService
    end

    rect rgb(240, 240, 240)
        UserApp->>DevService: START_WIRELESS_DISPLAY_SCAN()
        activate DevService
        DevService->>RadioLayer: BeginScan()
        activate RadioLayer
        RadioLayer-->>DevService: DiscoveredDevice(s)
        deactivate RadioLayer
        deactivate DevService
        
        UserApp->>DevService: GET_AVAILABLE_DISPLAYS()
        activate DevService
        DevService-->>UserApp: List of available displays
        deactivate DevService
    end

    rect rgb(240, 240, 240)
        UserApp->>DevService: CONNECT_WIRELESS_DISPLAY(selected_display)
        activate DevService
        DevService->>WirelessDisplay: Establish Connection()
        activate WirelessDisplay
        WirelessDisplay-->>DevService: Connection ACK
        deactivate WirelessDisplay
        DevService-->>UserApp: Connection handle / state events
        deactivate DevService
    end

    rect rgb(240, 240, 240)
        UserApp->>DevService: STOP_WIRELESS_DISPLAY_SCAN()
        activate DevService
        DevService->>RadioLayer: HaltScan()
        activate RadioLayer
        RadioLayer-->>DevService: Scan Cleared ACK
        deactivate RadioLayer
        DevService-->>UserApp: Scan cleared
        deactivate DevService
    end

    loop Active Session
        UserApp->>DevService: GET_STATUS()
        activate DevService
        DevService-->>UserApp: Connection status flag and address
        deactivate DevService
        
        UserApp->>WirelessDisplay: (e.g. Stream video frames)
    end

    rect rgb(240, 240, 240)
        UserApp->>DevService: DISCONNECT_WIRELESS_DISPLAY()
        activate DevService
        DevService->>WirelessDisplay: Close Connection()
        activate WirelessDisplay
        WirelessDisplay-->>DevService: Disconnect ACK
        deactivate WirelessDisplay
        DevService-->>UserApp: Resource release confirmation
        deactivate DevService
    end

    rect rgb(240, 240, 240)
        UserApp->>DevService: DEINIT_DEV_SERVICE()
        activate DevService
        DevService-->>UserApp: Service uninitialized
        deactivate DevService
    end
```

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