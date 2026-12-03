# Interactive Projects

Live demos you can click and run right in the browser — no installation.

## Negotiation Lab (三 Agent 双约束协商平台)

Three heterogeneous manufacturing agents (cutting / drilling / assembly), each driven by an LLM,
negotiate **both** capability and sequencing constraints in a single session and produce a
verifiable production plan.

**What you can do here:**

- Click **Run** to launch a fresh negotiation (default runs on a free deterministic mock — instant
  and always available).
- Click **Compare** to run the three meeting modes side by side (free talk / independent report /
  structured protocol).
- Open the left drawer to inspect the scenario, the three agents' private facts, and the
  information-isolation audit.

<div class="demo-hint">
  This panel is served from a separate Render web service (free tier). After you deploy it (see
  <code>部署与使用说明.md</code>), replace the <code>src</code> below with your service URL, e.g.
  <code>https://negotiation-lab.onrender.com</code>.
</div>

<iframe class="demo-frame" src="https://negotiation-lab.onrender.com"
        title="Negotiation Lab live demo" loading="lazy"></iframe>

<a class="btn" href="https://negotiation-lab.onrender.com" target="_blank">Open full screen ↗</a>

### How it works

The panel's frontend is a single static HTML page; its backend is a zero-dependency Python server
that drives the LLM calls, runs the negotiation loop, and returns the transcript, the isolation
audit, and the feasibility report. In public mode configuration is locked server-side, so every
visitor gets a working demo with no setup and no cost.
