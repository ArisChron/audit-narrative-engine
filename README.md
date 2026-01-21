<h2>Audit Narrative Engine</h2>

A Spring Boot–based CLI that converts structured audit logs into clear, human-readable narratives for compliance reviews, incident analysis, and executive reporting.

This tool is intentionally small and opinionated.
It focuses on explaining what happened, in what order, and why it matters — without dashboards, workflows, or heavy infrastructure.

<h2>Why this exists</h2>

Audit logs are written for machines, but audits, incidents, and executive reviews are conducted by humans.

In practice, this leads to:
<ul>
<li>
engineers manually explaining logs to non-technical stakeholders
</li>

<li>inconsistent wording across audits and reports</li>

<li>lost context during incident reviews</li>

<li>unnecessary time spent translating events into narratives</li>
</ul>

This project addresses that gap by producing calm, neutral, chronological summaries from structured audit data.

<h2>What it does</h2>

<li>Reads structured audit events from a JSON file</li>
<li>Orders events chronologically</li>
<li>Generates a plain-English narrative describing:</li>
<ul>
  <li>who acted</li>
  <li>what action occurred</li>
  <li>which resource was affected</li>
  <li>when it happened</li>
</ul>
<li>Outputs text suitable for:</li>
<ul>
  <li>audit evidence</li>
  <li>incident timelines</li>
  <li>internal or external reporting</li>
</ul>
<h2>What it deliberately does not do</h2>
  <li>No dashboards</li>
  <li>No UI</li>
  <li>No real-time processing</li>
  <li>No workflow engine</li>
  <li>No vendor-specific assumptions</li>
  <li>No AI-generated “creative” language</li>
  
  The goal is <strong>clarity</strong> and <strong>trust</strong>, not verbosity.

  <h2>Example</h2>
  <h3>Input (audit-log.json)</h3>
  <code>[
  {
    "timestamp": "2025-03-12T14:32:11Z",
    "actor": {
      "type": "user",
      "id": "u_123",
      "role": "admin"
    },
    "action": "UPDATE_BILLING_DETAILS",
    "resource": {
      "type": "account",
      "id": "acc_456"
    },
    "metadata": {
      "ip": "10.1.2.3"
    }
  }
]</code>

<h3>Output</h3>
<p>
  Audit Summary – 12 March 2025

At 14:32 UTC, a user with administrative privileges updated billing details for account acc_456.
The action was performed from IP address 10.1.2.3.
No elevated system permissions were used.
</p>

<h2>Usage (v0.1)</h2>

<bash>audit-narrative \
  --input audit-log.json \
  --output narrative.txt
</bash>
Additional formats (e.g. Markdown) and templates may be added later.

<h2>Design principles</h2>
  <div><li><strong>Human-first output</strong></li>
  <p>Narratives are written for auditors, executives, and reviewers not engineers.</p></div>
    <div><li><strong>Predictable and deterministic</li></strong>
  <p>Given the same input, output is stable and reviewable.</p></div>
      <div><li><strong>Minimal surface area</li></strong>
  <p>No configuration sprawl or framework coupling.</p></div>
  <div><li><strong>Extensible by design</li></strong>
  <p>Formatters and input adapters can evolve without changing core logic.</p></div>
  
  <h2>Technology</h2>
  <li>Java (OpenJDK 21+), tested on OpenJDK 25</li>
  <li>Spring Boot (CLI application, no web layer)</li>
  <li>Jackson for JSON parsing</li>
  <li>picocli for command-line interface</li>
  <li>JUnit 5 for testing</li>
  No preview language features are required.

  <h2>Project Status</h2>

  This project is currently in <strong>early development (v0.1)</strong>.

  The initial focus is:
  <li>a stable input model</li>
  <li>a clear default narrative format</li>
  <li>correctness and readability over feature breadth</li>
  <h2>Commercial use</h2>
  This project is open-source under the Apache 2.0 license.

Commercial use, custom formats, or support options can be discussed if required.
<h2>License</h2>
Apache License 2.0
<h2>Important note (for reviewers)</h2>
This project is intentionally conservative in scope.
It is designed to demonstrate <strong>judgment</strong>, <strong>clarity</strong>, and <strong>production-oriented thinking</strong>, not feature velocity.

  

