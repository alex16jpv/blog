---
title: "How Netflix Sandboxes AI Agents with Bubblewrap, Seatbelt and a MITM Proxy"
date: "2026-12-16T14:05:00.000Z"
description: "Netflix shared how it isolates, observes and controls AI agents on developer laptops and servers using OS sandboxes, a MITM proxy and central policy."
---

## What Happened?

On **December 15, 2026**, the Netflix Technology Blog published *"Isolating, observing and controlling AI agents"*, written by Alex Burnos, Ian Haken, Josh Leder, Justice Cassel and Scott Behrens. It describes how Netflix put a security layer around the AI agents its engineers use every day, from coding assistants like Claude Code to non-coding agents, without forcing everyone onto a single tool or runtime.

There is no new product or open-source release here. What makes the post worth reading is that it is an honest report from a large engineering organization about what worked, what failed, and why. If you are responsible for letting agents loose on your company's laptops, CI runners or servers, this is a design you can learn from.

### The Problem: Agents Inherit Your Trust, Not Your Judgment

Netflix lets developers pick their own agent harnesses and models. That is great for productivity, but it means the attack surface is, in Netflix's words, "effectively unbounded". Every framework has its own way of handling permissions, so building security controls into each one would never end.

The core issue is simple: **an agent running as you has your access, but not your judgment.** It can read your SSH keys, call internal APIs and reach the internet, and a prompt injection or a bad tool call can turn that access against you.

Netflix defines a "secure agent" with three properties:

- **A unique identity**, so the agent can be authorized narrowly, separate from the human who launched it.
- **Fleetwide observability** of the agent's connections, requests and policy decisions.
- **Fleetwide enforcement** of critical policies from one place.

The team also rejected the obvious answer of moving all agents into one managed runtime. Agents already run on VMs, Kubernetes pods and laptops, and migrating all of them would take far too long.

### The Architecture

The design, which Netflix says was inspired by Anthropic's sandbox runtime for Claude, has three parts.

**1. An OS-native sandbox around the agent process.** The agent's original binary is launched inside the sandbox rather than rewritten:

- On **Linux**, it uses **bubblewrap** to create new network, filesystem and procfs namespaces.
- On **macOS**, it uses a restricted **seatbelt** profile.

**2. A MITM proxy outside the sandbox.** All of the agent's traffic (L4/L7, TLS and DNS) goes through a proxy that can inspect it and enforce network policy. The key trick: **the agent itself holds no valid credentials.** The proxy attaches the agent's unique identity to outgoing requests, including brokering **mTLS certificates**, which Netflix notes few external sandboxes support.

**3. A management server and control plane.** It coordinates the sandbox, the proxy and the distribution of policies. Policies use a custom **protobuf schema**, written as YAML or JSON, and can be very specific, for example:

- allow only one HTTP method or path on a service,
- allow only a single GraphQL mutation,
- or terminate the agent entirely.

Activity is sent to a central collector, so security teams can see what agents are doing across the whole fleet.

To get this in front of developers, Netflix ships tools like Claude Code through a **wrapper script** that runs the integration steps before starting the real binary, and it added sandbox startup to all major entry points. OS-level isolation is the default; **full VMs** are reserved for higher-risk cases.

### Why Not Just Use a VM or the Harness's Own Sandbox?

Two design decisions stand out:

- **Agents run on the developer's own machine by default.** Many real tasks need the host: debugging `launchd` or `systemd`, custom laptop toolchains, or iOS and native macOS builds that cannot run in a Linux container. Netflix calls this "meeting agents where they are".
- **Harness-native sandboxes were not enough.** The built-in sandboxes in Claude Code and Codex are tied to one tool, don't plug into Netflix's authentication and authorization, and lack central policy and observability. Open-source options such as NVIDIA OpenShell have a similar design but were immature when the project began and lack mTLS brokering. Netflix says migrating to one later "remains a possibility".

### What Didn't Work

This is the most useful part of the post:

- **Deny-by-default with prompts failed.** Asking developers to approve each new connection led to **approval fatigue** and "an ever-expanding allowlist". A "learn mode" that recorded traffic first did not fix it.
- **Command-level "zones" were mostly abandoned.** Netflix tried zones such as `networkless` and `full_network`, with a sudo-like escalation command (`sandbox escalate --zone=<zone> <command>`). Agents used them inconsistently, and the zones were as hard to define as network policy.
- **Default isolation broke some workflows** at first, such as access to SSH keys.

Netflix rolled out with an **opt-out** instead of rollbacks, collected the reasons people opted out, and added knobs or exceptions for those cases. That kept most agents inside the sandbox while the team learned. Policy ownership also moved from individual teams to the platform, and only controls that proved useful were rolled out fleetwide.

### What It Means for Developers

Even if you are not running a fleet of thousands of agents, there are practical takeaways:

1. **Don't give agents your credentials.** Inject identity at a proxy or gateway so a leaked environment has nothing worth stealing. After this year's supply chain attacks on AI tooling, this matters more than ever.
2. **Use OS primitives you already have.** Bubblewrap and seatbelt are lightweight, free and work with any agent binary.
3. **Control the network, not the prompt.** A proxy that can allow one method on one path is a much stronger boundary than instructions in a system prompt.
4. **Avoid prompt-heavy approval flows.** If users click "allow" fifty times a day, the security value is close to zero.
5. **Treat the sandbox as one layer.** As Netflix puts it, "No single mechanism provides perfect isolation", so pair it with detection and monitoring.

### Conclusion

Netflix's write-up is a practical blueprint for running AI agents safely without slowing developers down: wrap the existing process in an OS sandbox, route all traffic through a proxy that owns the credentials, and manage policy and telemetry centrally. Its candid list of failed approaches, especially approval prompts and command zones, may save other teams months of work. As agents become standard on every developer machine, this kind of agent-aware infrastructure is quickly becoming a baseline requirement.

### Sources

- [Netflix Technology Blog: Isolating, observing and controlling AI agents](https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7)
- [FOSSWire: Netflix details bubblewrap and seatbelt agent sandbox with MITM proxy for fleetwide policy](https://fosswire.org/news/netflix-details-bubblewrap-and-seatbelt-agent-sandbox-with-m)
- [Saturday Admin: How Netflix sandboxes AI agents without slowing developers down](https://saturdayadmin.com/news/tue-15-de-isolating-observing-and-controlling-ai-agents)
