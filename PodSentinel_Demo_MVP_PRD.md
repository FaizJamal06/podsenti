# PodSentinel — Demo MVP Product Requirements Document
**Purpose:** Screen-recordable demo for competition judges
**Output:** Single HTML file, opens in Chrome, fullscreen — no backend required
**Version:** 1.0 | May 2026

---

## 0. The Core Principle

This is not a prototype of a monitoring tool. It is a **proof of concept for a new category**: autonomous infrastructure reasoning. Every design decision, every screen, every interaction must communicate one idea:

> *"We don't show you metrics. We tell you what's wrong, why, and what to do."*

Judges will watch a 5–7 minute video. They will see other teams' dashboards — generic Grafana clones, colored bar charts, alert tables. PodSentinel must feel categorically different. It must feel like a product a senior engineer would actually want to use.

---

## 1. Design Identity

### 1.1 Aesthetic Direction

**Industrial Precision meets Cognitive Interface.**

Think: the ops center of a city infrastructure management system. Not a startup dashboard. Not a developer tool. Something that feels like it was built by people who take infrastructure seriously.

- Dark ground: `#080c12` — near-black with a blue undertone, not pure black
- Surface hierarchy: 4 levels of elevation, each exactly 6% lighter
- One hot accent only: `#00d4ff` (electric cyan) — used sparingly, max 3 places per screen
- Danger is `#ff3b3b`, not a softened red. Warning is `#ffb800`.
- No gradients on interactive elements. Flat, sharp, confident.
- Borders: `1px solid rgba(255,255,255,0.06)` — barely visible, creates depth without noise

### 1.2 Typography

**Display / Headers:** `Space Grotesk` — NO. Use `DM Mono` for all technical strings (pod names, metrics, timestamps, namespaces). Use `Epilogue` (weight 500–700) for UI labels and headings. These two together create the "precision tool" feeling.

Actually — reconsider. Use:
- **`Instrument Sans`** (Google Fonts) — variable weight, slightly condensed, feels engineered
- **`JetBrains Mono`** — for all code, metrics, pod names, log lines, timestamps
- Never mix more than these two in a single screen

### 1.3 Motion Language

Motion must feel like the system is **thinking**, not decorating.

- All data entering a panel: `opacity 0 → 1` over `280ms`, `translateY(6px) → 0`. Never bounce.
- Agent status updates: text morphs with a `0.15s` crossfade, not a flash
- Anomaly indicators: slow `2s` pulse at `opacity 0.4 → 1` — like a heartbeat monitor, not a notification badge
- Topology graph edges: draw in over `600ms` on initial load, `stroke-dashoffset` animation
- Log lines streaming in: each line fades in `60ms` after the previous — feels like live output
- The causal chain diagram: nodes appear one at a time with `80ms` stagger — makes the reasoning feel deliberate
- **No spinning loaders.** If something is loading, show a skeleton with a slow `1.5s` shimmer scan

### 1.4 Layout Philosophy

Three-column shell on desktop. Left sidebar is narrow (56px icon rail + 180px label panel = collapsed/expanded). Center is the main canvas. Right is a context panel that slides in when something is selected.

No tabs at the top. Navigation is spatial — you drill down, not sideways. Breadcrumbs show where you are.

---

## 2. Application Shell

### 2.1 Window Chrome

```
┌─────────────────────────────────────────────────────────────────────────┐
│  [PS]  PodSentinel          [cluster: smart-city-node-01 ▾]   [●●●]    │  ← 52px topbar
├────────────────────────────────────────────────────────────────────────│
│ [icon] │ [label panel]  │         MAIN CANVAS              │  CONTEXT  │
│  56px  │    180px       │         flex-1                   │   280px   │
│        │                │                                   │  (slides) │
└────────────────────────────────────────────────────────────────────────┘
```

**Topbar (52px):**
- Left: `[PS]` logomark — two overlapping hexagons, cyan, 24px. Text "PodSentinel" in Instrument Sans 600.
- Center: Cluster selector pill — `smart-city-node-01` with a dropdown chevron. Clicking shows a static dropdown with 3 fake cluster options (makes it look production-ready).
- Right: 3 status orbs — green (cluster), yellow (anomaly active), cyan (agents online). Each with a tooltip on hover showing `K3s v1.29.2`, `2 active anomalies`, `4/4 agents online`.

**Icon Rail (56px):**
Icons only, no labels. Active state: cyan left border `3px`, icon fills to `#00d4ff`. Inactive: `rgba(255,255,255,0.3)`. Icons from Lucide:
- `LayoutDashboard` — Overview
- `Network` — Topology
- `BrainCircuit` — Agents
- `AlertTriangle` — Anomalies (badge if count > 0)
- `FlaskConical` — Chaos Lab
- `Settings` (bottom, pinned)

**Label Panel (180px):**
Appears on hover of icon rail, or click to pin. Shows icon + label + secondary info (pod count, status). Has namespace tree: transit, municipal, infra — each expandable to show pods with inline status dots.

---

## 3. Screen Specifications

### SCREEN 1 — Overview (Landing)

This is what judges see first. It must immediately communicate: *"this is not Grafana."*

**Layout: 2×2 macro grid + live feed strip at bottom**

```
┌──────────────────┬──────────────────┐
│  CLUSTER HEALTH  │  AGENT STATUS    │
│  (radial gauge)  │  (4-agent grid)  │
│                  │                  │
├──────────────────┼──────────────────┤
│  ACTIVE ANOMALY  │  CAUSAL CHAIN    │
│  (alert card)    │  (mini graph)    │
│                  │                  │
└──────────────────┴──────────────────┘
│  LIVE EVENT FEED (scrolling bottom strip)      │
└────────────────────────────────────────────────┘
```

**Cluster Health Panel (top-left):**
A radial gauge — not a donut chart, an actual semicircular gauge needle. Range 0–100 showing "cluster stress index". Currently at 67 (elevated, needle in yellow zone). Below the gauge: 3 micro-stats in a row — `6 pods`, `3 namespaces`, `1 critical`.

The gauge needle animates: it slowly oscillates ±3 units, simulating real-time reading. This is the first thing that makes the product feel alive.

**Agent Status Panel (top-right):**
4 cards in a 2×2 grid. Each agent card:
- Icon (custom SVG per agent type — not generic icons)
- Agent name: `CPU Analyst`, `Memory Analyst`, `Storage Analyst`, `Log Analyst`
- Status: `ACTIVE` in green mono, or `ALERT` pulsing in red
- Last action: e.g., `"Baseline anomaly detected — billing-service"` — this text cycles/updates
- Confidence score: small `87%` badge in cyan

Memory Analyst and CPU Analyst show `ALERT` status. Storage and Log show `ACTIVE`.

**Active Anomaly Panel (bottom-left):**
Not an alert table — a single focused card for the most critical anomaly. Large treatment:
- Red left border `4px`
- Pod name in large mono: `billing-service-3a1f`
- Namespace tag: `municipal` in a small pill
- Big stat: `OOM in ~18 min` — this number counts down in real time (decrements every 60s)
- Sub-line: `RSS growing at 45 MiB/hr · R² = 0.94`
- CTA button: `Investigate →` — clicking navigates to Diagnostics screen

**Causal Chain Panel (bottom-right):**
A miniature version of the causal graph. 3 nodes visible:
- `billing-service` (red, pulsing) — labeled ROOT CAUSE
- `postgres-primary` (orange) — labeled VECTOR
- `permit-api` (yellow) — labeled DOWNSTREAM SYMPTOM

Arrows between them, labeled with the causal relationship. This is the key differentiator visual — it tells judges immediately that this isn't just monitoring, it's reasoning.

**Live Event Feed (bottom strip, 48px):**
Horizontally scrolling ticker — auto-scrolls left, pauses on hover. Items:
```
[14:35:02] memory.agent → billing-service: OOM trajectory confirmed (91%)   ·   [14:34:44] cpu.agent → camera-analytics: throttle threshold crossed (78%)   ·   [14:33:11] ebpf → permit-api→billing: RTT spike 340ms   ·   [14:31:05] causal.engine → root cause isolated: billing-service   ·
```
Each item type has a color: red for critical, yellow for warning, cyan for info.

---

### SCREEN 2 — Topology

The eBPF dependency map. This is the "wow, I can see the whole cluster" screen.

**Full canvas Cytoscape-style graph, no sidebar initially.**

**Node design (not circles — hexagons):**
Each pod is a hexagon. Why hexagons? They tile perfectly, they feel engineered, they're visually distinct from every other monitoring tool that uses circles.
- Size proportional to memory RSS (not CPU — memory leak is the story)
- Fill color: namespace color at 20% opacity, border is namespace color at 100%
- Inner text: pod shortname, 2 lines, small mono
- Bottom of hex: small CPU% and RSS bar (2px thin bars stacked)

**Namespace colors:**
- `transit`: `#3b82f6` (blue)
- `municipal`: `#ef4444` (red) — because it's where the problem is
- `infra`: `#6b7fa3` (slate)

**Edge design:**
Directed edges. Color encodes health:
- Normal connection: `rgba(255,255,255,0.12)` — nearly invisible
- Degraded (high RTT): `#ffb800` — amber
- Critical (retransmits): `#ff3b3b` — red, slightly thicker

Edge label: RTT in ms, only shown for degraded/critical edges. Healthy edges have no label — keeps it clean.

**The `billing-service → postgres` edge is red with `340ms` label. The `permit-api → billing-service` edge is amber. Everything else is ghost-dim.**

This creates instant visual triage: your eye goes to the red cluster immediately.

**On node hover:**
A tooltip panel appears (not a browser tooltip — a styled card):
```
billing-service-3a1f        [municipal]
─────────────────────────────────────
CPU:     34% of 500m limit
Memory:  420 MiB / 512 MiB  ▓▓▓▓▓▓▓▓░░  82%
PVC:     —
Restarts: 2 (last: 14:22)
─────────────────────────────────────
[View Diagnostics →]
```

**On node click (billing-service):**
The right context panel slides in (280px, `transform: translateX(0)` over `320ms ease-out`). The panel shows a compressed version of the diagnostic — top anomaly, agent confidence, a 30-min sparkline for RSS, and a `Full Report →` link.

**Controls strip (top of topology canvas):**
```
[Filter: All namespaces ▾]  [Show: All connections ▾]  [Layout: Force ▾]   ·   Last eBPF sync: 2s ago
```
These don't need to work — they need to exist. They signal sophistication.

---

### SCREEN 3 — Diagnostics (The Money Screen)

This is the screen you spend the most time on during the video. This is where PodSentinel proves it's different.

**Breadcrumb:** `Topology / municipal / billing-service-3a1f`

**Left column (60%):**

*Section A — Incident Header*
```
┌─────────────────────────────────────────────────────┐
│  ● CRITICAL INCIDENT                    #INC-2024   │
│                                                     │
│  billing-service-3a1f                               │
│  municipal namespace · K3s node · detected 14:18    │
│                                                     │
│  Memory leak · OOM projected in 17:43  [countdown] │
│  Causal confidence: 87%                             │
└─────────────────────────────────────────────────────┘
```
The countdown `17:43` ticks down in real time. This creates urgency — judges feel the clock.

*Section B — NLP Diagnosis Report*
Three labeled sections with a clean separator between them. NOT a wall of text — use the structure:

```
WHAT HAPPENED
─────────────
The billing-service pod has been accumulating memory continuously
for 42 minutes. RSS growth rate: 45 MiB/hr, R² = 0.94 (confirmed
linear leak). Memory limit: 512 MiB. Current: 420 MiB.
Projected OOM kill: T-17:43.

ROOT CAUSE  ·  Causal confidence 87%
──────────────────────────────────────────────────────
Origin node: billing-service (X)
Vector:      postgres-primary connection pool (not released)
Evidence:    23 unreleased handles · 30s timeout not triggering

The permit-api latency spike (+340ms) is a DOWNSTREAM SYMPTOM,
not a cause. Causal adjustment score: 0.02 (confound eliminated).

No deployment event in the last 2 hours preceded this failure.

RECOMMENDED ACTION
──────────────────
→  kubectl rollout restart deployment/billing-service -n municipal
→  Review BillingController.java:L312 — finally block missing close()
→  Set db.pool.timeout=10s (currently 30s — too slow to surface leaks)
```

The mono font, the arrows, the structure — this looks like output from a real reasoning engine, not a dashboard widget.

*Section C — Anomaly Timeline*
A proper time-series chart. X-axis: last 60 minutes. Y-axis: RSS in MiB.

The chart has:
- Grey band: `mean ± 2σ` baseline envelope (from warmup period)
- The actual RSS line: starts inside the band, crosses the upper bound at the `WARN` marker, continues climbing
- Three markers on the line:
  - `14:18` — WARN (yellow dot, labeled "Threshold crossed")
  - `14:31` — CRIT (red dot, labeled "Agent escalated")
  - `now` — pulsing red dot at the current value with a projected dotted line showing OOM intercept
- A vertical red dashed line at the projected OOM time (right edge of chart)

The projected line must be visually distinct — dotted, slightly transparent, labeled `Projected OOM`.

**Right column (40%):**

*Section D — Causal Chain Graph (full)*
The full causal graph, not the mini version. Nodes are larger, labels are readable.

Node layout (vertical, top to bottom — reads like causation flows down):
```
[billing-service]  ← ROOT CAUSE (X)
        │
        │ "unreleased db connections"
        ▼
[postgres-primary]  ← VECTOR (Z)
        │
        │ "connection pool exhaustion → query delays"
        ▼
[permit-api]        ← DOWNSTREAM SYMPTOM (Y)
        
        +→ [transit-scheduler] ← UNAFFECTED (greyed)
```

Each node: hex shape, color by severity. The ROOT CAUSE node has a subtle pulsing glow. Edges have labels.

Below the graph: `P(Y | do(X=x)) = 0.87` displayed as a formula — this one detail signals that the system is using actual causal inference, not heuristics.

*Section E — FAISS Log Matches*
Styled like a real terminal output, but with structure:

```
FAISS SEMANTIC LOG SEARCH
4 matches · similarity threshold 0.82 · window: last 60min
─────────────────────────────────────────────────────────

  14:18:32  ERROR  database.pool
  Connection was not returned to pool after 30s (handle #4421)
  similarity: 0.97

  14:21:05  WARN   billing.service
  Retry attempt 3/3 for tx_9938 — backing off 500ms
  similarity: 0.91

  14:29:44  WARN   billing.service
  GC overhead approaching limit — heap at 87%
  similarity: 0.88

  14:35:11  ERROR  billing.service
  java.lang.OutOfMemoryError: Java heap space
  similarity: 0.84
```

The similarity scores make it feel like actual vector search output. Log levels are color-coded. The code font makes it read as real logs.

---

### SCREEN 4 — Agents View

Shows the multi-agent system working. This screen exists to explain the architecture visually.

**Layout: Agent cards across the top, shared reasoning feed below.**

**4 Agent Cards (horizontal strip):**
Each card (25% width) shows:
- Agent name and icon
- Status: ACTIVE / ALERT / LEARNING
- Current focus: `"Monitoring: billing-service"` 
- Last inference: a one-line output from the agent, timestamp
- Accuracy: small sparkline showing the agent's detection accuracy over the last 24h (fake data, looks real)

**Baseline Warmup Indicator:**
A horizontal timeline showing the 24-hour warmup period:
```
Baseline Learning Period ────────────────────────── Live Analysis
[████████████████████████████████████████████████] Complete · 24h
```
Time-of-day buckets (0h to 23h) shown as thin vertical bars, colored by traffic pattern (transit peaks at 8am and 6pm are visually obvious). This explains WHY the system knows that a spike at 2am is anomalous.

**Agent Reasoning Feed:**
Below the cards, a two-column layout:
- Left: shared message bus — agents posting findings to each other (like a chat, but for agents)
- Right: consensus output — the final combined verdict after agents confer

The message bus looks like:
```
[14:35:02]  memory.agent   →  all
"billing-service RSS: 420MiB, slope: +0.75 MiB/min, R²=0.94
 OOM projected: T-18min. Escalating."

[14:35:03]  log.agent   →  memory.agent
"FAISS match: 4 logs, highest similarity 0.97
 Confirmed: db connection pool not releasing handles."

[14:35:04]  cpu.agent   →  all
"billing-service CPU stable at 34%. Not CPU-bound.
 Memory leak confirmed as primary vector."

[14:35:05]  causal.engine   →  all
"SCM constructed. Backdoor adjustment complete.
 Root cause: billing-service (conf: 0.87)
 Downstream: permit-api (symptom, not cause)"
```

This is the most technically impressive screen. Judges see how the agents collaborate, how findings are shared, how consensus is reached. No other tool shows this.

---

### SCREEN 5 — Chaos Lab

The validation screen. Shows PodSentinel is tested, not just claimed to work.

**Layout: 3 experiment cards + live chaos log + results matrix**

**Experiment Cards (3 columns):**
Each card is wider and more detailed than the simple button from before:
- Experiment name, type badge (`STRESS` / `NETWORK` / `DISK`)
- Target pod and namespace
- What it tests (one sentence)
- Expected agent response (what SHOULD happen if PodSentinel works)
- Status: `READY` / `RUNNING` / `PASSED` / `FAILED`
- Inject button — only active in READY state

On `RUNNING` state, the card shows a progress bar and a live metric reading that climbs (e.g., RSS creeping up during memStress).

**Chaos Log:**
Full-width, terminal-style, dark background, monospaced. Lines stream in when an experiment runs. Color-coded by type. The key lines are:
- `[chaos-mesh]` lines in dim white — injector activity
- `[agent]` lines in cyan — agent detecting
- `[ALERT]` lines in red — agent firing alert
- `[✓ PASS]` lines in green — validation success

The timing matters: the agent detects the fault and fires BEFORE the pod would have actually crashed. This is the proof that PodSentinel is proactive, not reactive.

**Validation Matrix:**
A table that fills in as experiments complete:
```
┌──────────────────┬─────────────────────┬──────────────────────┬────────────┬─────────┐
│ Experiment       │ Target              │ Metric               │ AI Response│ Result  │
├──────────────────┼─────────────────────┼──────────────────────┼────────────┼─────────┤
│ memStress        │ billing-service     │ container_memory_rss │ Pre-OOM    │ ✓ PASS  │
│ cpu-burn         │ camera-analytics    │ cpu_throttled_time   │ Noisy-nbr  │ ✓ PASS  │
│ disk-write-burn  │ postgres-primary    │ disk_write_latency   │ PVC alert  │ ✓ PASS  │
└──────────────────┴─────────────────────┴──────────────────────┴────────────┴─────────┘
```

Rows are grey until that experiment passes. Then they fade to green. After all three pass: a subtle celebration — the table border pulses cyan once, a `3/3 VALIDATED` badge appears.

---

## 4. Navigation & Interaction Flow

### 4.1 The Demo Script Path

The screen recording follows this exact path. Every transition must be smooth.

```
START
  │
  ▼
[Overview] ← 60 seconds here
  Explain: cluster stress gauge, agent status, the countdown, the mini causal chain
  │
  ▼  click "Investigate →" on anomaly card
[Topology] ← 60 seconds here
  Explain: eBPF dependency mapping, the red edge, hover over billing-service node
  │
  ▼  click billing-service node → "Full Report →"
[Diagnostics] ← 90 seconds here (the core of the demo)
  Explain: NLP report, causal chain, the formula, FAISS log matches, the countdown
  │
  ▼  click "Agents" in sidebar
[Agents] ← 45 seconds here
  Explain: cooperative agents, message bus, baseline learning
  │
  ▼  click "Chaos Lab" in sidebar
[Chaos Lab] ← 60 seconds here
  Run all 3 experiments live, watch the log, watch the matrix fill in green
  │
  ▼
END — show the 3/3 VALIDATED screen as final frame
```

Total: ~6 minutes. Tight, purposeful, no dead air.

### 4.2 Interaction Requirements

Every interaction must feel **instantaneous** (< 50ms visual response) even if the actual animation takes 300ms.

| Interaction | Response |
|---|---|
| Click nav item | Active state immediately, content crossfades 200ms |
| Hover topology node | Tooltip appears 150ms delay (not instant — feels intentional) |
| Click topology node | Context panel slides in 320ms, node gets selection ring |
| Click "Investigate →" | Navigate to Diagnostics, breadcrumb updates |
| Click chaos inject | Button state changes immediately, log starts 400ms later |
| Hover agent card | Card lifts 2px, border brightens — subtle |

### 4.3 States That Must Work

- The OOM countdown must tick in real time (every second)
- The topology edges must have one degraded edge visible on load (not requiring an action)
- The chaos log must stream convincingly (staggered line appearances)
- The agent message bus must show new messages periodically (every 8-12s a new line appears)
- The cluster stress gauge needle must oscillate slowly

---

## 5. Demo-Specific Believability Details

These details separate a student demo from something that looks like a real product:

### 5.1 Things That Must Exist But Don't Need to "Work"

- **Cluster selector dropdown** — 3 clusters: `smart-city-node-01` (active), `university-lab-k3s`, `industrial-edge-02`. Clicking opens it, selecting one closes it — no data changes. Judges see multi-cluster support.
- **Settings gear icon** — clicking opens a modal with realistic config options: scrape interval, warmup period, alert thresholds, Ollama model selector (shows `llama3:8b-instruct-q4_K_M` selected). None of these need to save.
- **Export button** on Diagnostics — shows a dropdown: `Export PDF Report`, `Copy incident ID`, `Send to PagerDuty`. None work. They signal integration capability.
- **Refresh indicator** in topbar — shows `Last sync: 3s ago` and increments. Resets to 0 every 15 seconds (simulates polling).
- **Keyboard shortcut hint** — pressing `?` anywhere shows a shortcut overlay. `G T` for topology, `G D` for diagnostics, etc. This is the single most "real product" signal a judge can see.

### 5.2 Data That Must Feel Real

- Pod names must look like real Kubernetes pod names: `billing-service-3a1f`, `camera-analytics-7d9fb`, `postgres-primary-5c2b4`. Not `pod-1`, `pod-2`.
- Metrics must have realistic values: CPU 82% not 100%, memory 420/512 MiB not 500/512.
- Timestamps must be in the past 1 hour and consistent. If it's 14:36 now, the anomaly started at 14:18. The timeline chart matches.
- Log lines must look like real application logs — include class names, transaction IDs, Java stack trace fragments.
- The causal confidence of 87% must be explained, not just displayed: `"P(Y | do(X=x)) = 0.87"`.
- eBPF tracepoint names must appear somewhere: `sys_enter_connect`, `inet_sock_set_state` — in the topology panel's technical detail section.

### 5.3 The One Thing That Must Be Visually Unforgettable

The **causal chain diagram on the Diagnostics screen** needs to be the visual centrepiece. When the judge sees:

```
[billing-service]  ← ROOT CAUSE
         ↓
[postgres-primary] ← VECTOR
         ↓
[permit-api]       ← SYMPTOM
```

...with a formula `P(Y | do(X=x)) = 0.87` below it, they understand instantly that this system doesn't just detect — it *reasons*. No other tool in this competition will show a causal inference formula in the UI. This is the moment the judge says "oh, that's actually different."

---

## 6. Technical Build Specification

### 6.1 File Structure

Single `podsentinel-demo.html` file. Everything inline: CSS in `<style>`, JS in `<script>`, SVGs inline. No external dependencies except CDN:
- `https://fonts.googleapis.com` — Instrument Sans + JetBrains Mono
- `https://cdnjs.cloudflare.com/ajax/libs/d3/7.8.5/d3.min.js` — topology graph only

No React, no bundler, no build step. Open in Chrome, F11, record.

### 6.2 State Machine

The app has one global state object. All UI reads from it. Timers mutate it.

```javascript
const STATE = {
  currentView: 'overview',        // overview | topology | diagnostics | agents | chaos
  selectedPod: null,              // pod id string or null
  oomCountdown: 1063,             // seconds, decrements every second
  clusterStressIndex: 67,         // oscillates ±3
  refreshTimer: 0,                // increments, resets at 15
  agentMessages: [],              // agent bus messages, new one added every 8-12s
  chaosResults: {                 // mem | cpu | disk: null | 'running' | 'passed'
    mem: null, cpu: null, disk: null
  }
}
```

Every `setInterval` mutates STATE and then calls `render()` for the relevant component. No spaghetti DOM mutations — clean, predictable updates.

### 6.3 Component Structure

```
app()
├── renderTopbar()
├── renderSidebar()
└── renderMain()
    ├── renderOverview()        ← STATE.currentView === 'overview'
    │   ├── renderStressGauge()
    │   ├── renderAgentGrid()
    │   ├── renderAnomalyCard()
    │   ├── renderMiniCausalChain()
    │   └── renderEventTicker()
    ├── renderTopology()        ← STATE.currentView === 'topology'
    │   ├── drawHexGraph()     ← D3
    │   └── renderContextPanel() ← if STATE.selectedPod
    ├── renderDiagnostics()     ← STATE.currentView === 'diagnostics'
    │   ├── renderIncidentHeader()
    │   ├── renderNLPReport()
    │   ├── renderAnomalyChart() ← D3 line chart
    │   ├── renderCausalGraph() ← D3 DAG
    │   └── renderFAISSLogs()
    ├── renderAgents()          ← STATE.currentView === 'agents'
    │   ├── renderAgentCards()
    │   ├── renderBaselineTimeline()
    │   └── renderAgentBus()
    └── renderChaosLab()        ← STATE.currentView === 'chaos'
        ├── renderExperimentCards()
        ├── renderChaosLog()
        └── renderValidationMatrix()
```

### 6.4 Performance Requirements

- Initial render < 200ms on any modern laptop
- Topology graph with 6 nodes and 4 edges: no jank, 60fps hover
- Font load: preconnect to Google Fonts, use `font-display: swap`
- D3 topology: draw on `DOMContentLoaded`, not on `window.load`
- All intervals: store references, clear on view change to prevent accumulation

### 6.5 Screen Recording Checklist

Before recording:
- [ ] Open in Chrome (not Firefox — better font rendering)
- [ ] F11 fullscreen
- [ ] Browser zoom: 100% (default)
- [ ] Disable browser notifications
- [ ] Close all other tabs
- [ ] Disable OS notifications
- [ ] Check the OOM countdown is running (it starts from 17:43 on load)
- [ ] Check the event ticker is scrolling
- [ ] Check agent bus shows new messages every ~10s

During recording:
- Start on Overview, don't rush — let the gauge needle oscillate visibly for 5 seconds
- Move mouse slowly and deliberately — no frantic hovering
- When clicking Inject on Chaos Lab, pause and let the log lines fully stream in before talking
- The final frame: show the 3/3 VALIDATED state with chaos matrix fully green

---

## 7. What Judges Will Remember

In priority order:

1. **The causal formula on the Diagnostics screen.** No one else will show this.
2. **The OOM countdown.** It's ticking. The system detected this before it happened.
3. **The agent message bus.** Four specialized AI agents collaborating and reaching consensus in real time.
4. **The topology hexagons with namespace color coding and weighted edges.** It looks like infrastructure, not a SaaS analytics dashboard.
5. **The chaos matrix filling in green.** Quantified, validated proof of correctness.

If the video communicates these five things clearly, it wins.

---

*Demo MVP PRD v1.0 — PodSentinel*
*Build target: single HTML file, Chrome fullscreen, screen-recordable*
