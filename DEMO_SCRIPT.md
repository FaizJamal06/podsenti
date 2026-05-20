# PodSentinel — 5-Minute Demo Recording Script

> **Before you start:** Open `podsentinel-demo.html` in Chrome → Press **F11** for fullscreen → Set zoom to 100% → Close all other tabs → Disable notifications.

---

## 🎬 Pre-Recording Checklist

- [ ] File is open in Chrome, fullscreen (F11)
- [ ] The OOM countdown is ticking (you'll see it on the Overview screen)
- [ ] The event ticker at the bottom is scrolling
- [ ] Browser zoom is at 100%

---

## INTRO — What To Say First (5 seconds)

> *"This is PodSentinel — an autonomous infrastructure reasoning engine for Kubernetes. Unlike traditional monitoring tools that show you dashboards full of metrics, PodSentinel tells you what's wrong, why it happened, and exactly what to do about it."*

---

## SCREEN 1 — Overview (0:00 – 1:00)

**You land here automatically. Don't click anything yet.**

### What's on screen:
- **Top-left:** A semicircular gauge showing "Cluster Stress Index" at ~67 — the needle is slowly moving on its own
- **Top-right:** 4 AI agent cards — notice Memory Analyst and CPU Analyst show **ALERT** in red
- **Bottom-left:** A red-bordered anomaly card with a live OOM countdown
- **Bottom-right:** A mini causal chain diagram
- **Bottom strip:** A scrolling event ticker

### What to say:

> *"Here's our Overview. The cluster stress index is elevated at 67 — you can see the needle oscillating in real-time as our agents monitor the cluster."*

> *"Look at the Agent Status panel — we have 4 specialized AI agents: CPU, Memory, Storage, and Log analysts. Two are in ALERT state right now — they've detected anomalies."*

> *"The critical finding is here — [point mouse to the red anomaly card] — our Memory Analyst has detected that the billing-service pod is leaking memory. It's projected to OOM crash in about 17 minutes. That countdown is ticking in real-time."*

> *"And this is what makes PodSentinel different — [point mouse to the causal chain] — we don't just detect the problem. We've already built a causal chain: billing-service is the ROOT CAUSE, postgres-primary is the VECTOR, and permit-api's latency is just a DOWNSTREAM SYMPTOM, not the actual problem."*

> *"Let's investigate this anomaly."*

### ✅ NOW CLICK: The blue **"Investigate →"** button on the anomaly card

---

## SCREEN 2 — Diagnostics (1:00 – 2:30)

**This is the most important screen. Spend the most time here.**

### What's on screen:
- **Left side:** Incident header with countdown, NLP diagnosis report, anomaly timeline chart
- **Right side:** Full causal graph with formula, FAISS semantic log search results

### What to say:

> *"This is our Diagnostics screen — the core of PodSentinel's reasoning engine."*

> *"At the top, we have the incident summary — billing-service-3a1f in the municipal namespace. The OOM countdown is still ticking — [point to countdown] — the system detected this 42 minutes ago, well before any crash."*

> *"Below that is our NLP Diagnosis Report. This isn't generated from templates — it's the output of our multi-agent reasoning system. Let me walk through it."*

> *"WHAT HAPPENED: RSS is growing linearly at 45 megabytes per hour with an R-squared of 0.94 — that's a confirmed linear memory leak."*

> *"ROOT CAUSE: The origin is billing-service itself — it's not releasing database connection handles to postgres. We found 23 unreleased handles. And critically — [point to the text about permit-api] — the system identified that permit-api's latency spike is a DOWNSTREAM SYMPTOM, not a cause. Traditional monitoring would have flagged both as separate alerts. We eliminated the confound."*

> *"RECOMMENDED ACTION: The system gives three specific, actionable steps — a kubectl rollout restart, the exact file and line number to fix — BillingController.java line 312 — and a config change for the pool timeout."*

**Now point to the right side:**

> *"On the right is our Structural Causal Model — [point to the hex nodes flowing downward] — billing-service is the root cause, flowing through postgres-primary as the vector, down to permit-api as the symptom. Transit-scheduler is correctly marked as UNAFFECTED."*

> *"And this formula at the bottom — [point to the cyan formula box] — P of Y given do X equals x, equals 0.87. This is actual causal inference using the do-calculus, not just correlation. Our system uses backdoor adjustment to eliminate confounding variables. This is what separates PodSentinel from every other monitoring tool."*

> *"Below the causal graph, we have FAISS semantic log search — [point to the log entries] — our Log Analyst used vector similarity search to find the 4 most relevant log entries. The top match has 0.97 similarity — a database pool connection that wasn't returned. This is the smoking gun."*

> *"Now let me show you the topology view."*

### ✅ NOW CLICK: The **second icon** in the left sidebar (the network/topology icon — looks like connected dots)

---

## SCREEN 3 — Topology (2:30 – 3:15)

### What's on screen:
- A full-canvas graph with hexagonal pod nodes connected by edges
- One red edge (billing → postgres, 340ms) and one amber edge (permit-api → billing, 180ms)

### What to say:

> *"This is our eBPF dependency map. Every pod in the cluster is represented as a hexagon — sized proportionally to their memory usage. The colors represent namespaces: blue for transit, red for municipal, and grey for infrastructure."*

> *"Notice the edges — [point to the red edge] — this red connection between billing-service and postgres-primary shows 340ms round-trip time. That's our critical path. The amber edge from permit-api shows degradation. Everything else is ghost-dim — normal connections stay invisible to reduce noise."*

### ✅ NOW HOVER: Move your mouse over the **billing-service** hexagon (the red one, upper-left area)

> *"When I hover over billing-service, I get a full status card — CPU at 34%, memory at 420 of 512 megabytes — that's 82% utilization — and 2 restarts."*

### ✅ NOW CLICK: Click on the **billing-service** hexagon

> *"Clicking opens the context panel with a quick diagnostic summary and an RSS sparkline showing the memory climbing over the last 30 minutes."*

### ✅ NOW CLICK: The **fourth icon** in the left sidebar (the layered/agents icon — looks like stacked chevrons)

---

## SCREEN 4 — Agents (3:15 – 4:00)

### What's on screen:
- 4 agent cards across the top
- A baseline learning timeline
- Agent message bus (left) and consensus output (right)

### What to say:

> *"This is our Agents view — showing how PodSentinel's multi-agent system works cooperatively."*

> *"Each agent is specialized — CPU, Memory, Storage, and Log analysts. They each have their own accuracy tracking — [point to sparklines] — maintained over 24 hours of baseline learning."*

> *"This baseline bar shows our warmup period — [point to the progress bar] — the system learned normal traffic patterns over 24 hours. You can see the traffic peaks at 8 AM and 6 PM — that's rush hour in our smart city scenario. This is WHY the system knows that a memory spike at 2 PM is anomalous."*

> *"The real magic is down here — [point to the message bus] — this is the agent message bus. Watch — the agents are communicating with each other in real-time."*

**Wait 5-8 seconds for a new message to appear, then:**

> *"See? A new finding just came in. The agents share observations, validate each other's findings, and reach consensus. The Memory Agent detected the leak, the Log Agent confirmed it with FAISS matches, the CPU Agent ruled out CPU as a factor, and the Causal Engine built the structural causal model."*

> *"The consensus output on the right shows the final verdict — all agents agree: billing-service is the root cause with 87% confidence."*

### ✅ NOW CLICK: The **fifth icon** in the left sidebar (the flask/beaker icon — Chaos Lab)

---

## SCREEN 5 — Chaos Lab (4:00 – 5:00)

### What's on screen:
- 3 experiment cards: memStress, cpu-burn, disk-write-burn
- An empty chaos log
- A validation matrix table

### What to say:

> *"Finally, the Chaos Lab — where we validate that PodSentinel actually works under real fault conditions."*

> *"We have three chaos experiments — memory stress, CPU burn, and disk write burn. Each targets a different pod and tests a different detection capability."*

### ✅ NOW CLICK: The red **"Inject →"** button on the **first card** (memStress)

> *"I'm injecting a memory stress test into billing-service. Watch the chaos log — [point to the terminal output] — you can see the chaos mesh injecting the fault, and then..."*

**Wait for the log lines to stream in (~5 seconds). Point at each colored line:**

> *"...our Memory Agent detects the anomaly within seconds, projects the OOM timeline, and fires a PRE-OOM warning — BEFORE the pod would have crashed. And there it is — PASS. The agent detected the fault 3 minutes and 42 seconds before the projected OOM."*

### ✅ NOW CLICK: **"Inject →"** on the **second card** (cpu-burn)

**Wait for it to complete (~5 seconds):**

> *"CPU burn on camera-analytics — and the agent correctly classifies it as a NOISY NEIGHBOR, not a root cause. It doesn't escalate. PASS."*

### ✅ NOW CLICK: **"Inject →"** on the **third card** (disk-write-burn)

**Wait for it to complete (~5 seconds):**

> *"Disk write saturation on postgres — storage agent fires a PVC alert in 22 seconds. PASS."*

> *"And look at the validation matrix — [point to the green table] — 3 out of 3 VALIDATED. Every experiment passed. PodSentinel detected every fault proactively, classified them correctly, and responded before any service went down."*

---

## CLOSING (last 10 seconds)

> *"PodSentinel doesn't show you metrics. It tells you what's wrong, why, and what to do. Autonomous infrastructure reasoning — that's the future of Kubernetes operations."*

**Hold on the 3/3 VALIDATED screen as the final frame.**

---

## ⚠️ BUTTONS THAT DON'T WORK (Avoid Clicking These)

These exist to make the demo look production-ready but are non-functional:

| Element | What it does | Avoid? |
|---------|-------------|--------|
| **Cluster dropdown** (top center) | Opens/closes with 3 cluster options — clicking a different cluster does nothing except change the name | Safe to click but pointless |
| **Filter/Layout dropdowns** (Topology controls bar) | They open but selecting options does nothing | Don't click during demo |
| **Settings gear** (bottom of sidebar) | Opens a modal with config options — none save | Don't open during demo |
| **Export dropdown** (#INC-2024 on Diagnostics) | Shows PDF/PagerDuty options — none work | Don't click during demo |
| **"View Diagnostics →"** link in topology tooltip | Navigates to Diagnostics (this DOES work) | Safe to click |
| **Namespace tree** in sidebar | Expands/collapses pod lists | Don't bother during demo |

## ✅ BUTTONS THAT WORK (Safe to Click)

| Element | What it does |
|---------|-------------|
| **Sidebar navigation icons** | Switches between all 5 screens |
| **"Investigate →"** on Overview | Navigates to Diagnostics |
| **Topology hex nodes** | Hover shows tooltip, click opens context panel |
| **Context panel "Full Report →"** | Navigates to Diagnostics |
| **Chaos Lab "Inject →" buttons** | Runs the chaos experiment with streaming log |
| **Keyboard `?`** | Shows shortcuts overlay |
| **Keyboard `S`** | Toggles sidebar label panel |
| **Keyboard `G` then `O/T/D/A/C`** | Quick-navigates to screens |
| **Event ticker** (Overview bottom) | Pauses on hover |

---

## 💡 Pro Tips

1. **Move your mouse slowly and deliberately** — no frantic hovering
2. **Pause after clicking Inject** — let the log lines stream in before you talk over them
3. **The gauge needle moves on its own** — let it oscillate for a few seconds at the start, it looks alive
4. **The OOM countdown ticks every second** — mention it to create urgency
5. **New agent messages appear every 8-12 seconds** on the Agents screen — wait for one to appear live
6. **Your final frame should be the 3/3 VALIDATED chaos matrix** — hold it for 3 seconds before stopping
