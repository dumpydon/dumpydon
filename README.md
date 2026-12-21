# Piyush Agarwal

I’m a software engineer in New Delhi. When I build an AI tool, I want to be able to ask it “how do you know?” and follow the evidence myself.

[Portfolio & build notes](https://piyush.dumpydon.workers.dev/) · [Résumé](https://github.com/dumpydon/ResumeCV)

## Inside [TraceLens](https://github.com/dumpydon/TraceLens#incident-lab)

A checkout fails, but which service is actually slow? In my incident lab, checkout gives up after **1 second** while the payment service is set to wait **1.8 seconds**. TraceLens isn’t told which fault I switched on. It follows the same request across both services and cites the logs behind its diagnosis.

![TraceLens lab scenario: checkout times out at 1 second, before the payment service’s configured 1.8-second delay ends.](assets/checkout-trace.svg)

[Open the live incident lab](https://tracelens-seven.vercel.app/lab) · [Read the payment runbook](https://github.com/dumpydon/TraceLens/blob/main/knowledge/runbooks/payment-latency.md)

## Two more to try

**[PathForge](https://github.com/dumpydon/PathForge)** is a playground for graph search. In Graph Lab’s **Weighted Detour**, the three-edge route costs 25; the five-edge route costs only 6. Run breadth-first search beside Dijkstra to see why they disagree. [Open PathForge](https://pathforge.dumpydon.workers.dev/)

**[Cue](https://github.com/dumpydon/cue)** is a Mac app for questions about your screen or a conversation. In a design review, you can ask which constraint someone just raised or recap the decisions afterward. [Try the interactive demo](https://cue.dumpydon.workers.dev/#product-demo) · [Watch the 38-second launch film](https://cue.dumpydon.workers.dev/#film)
