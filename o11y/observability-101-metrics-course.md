---
title: "Observability 101: Metrics (course)"
source: "https://labs.iximiuz.com/courses/observability-101"
author:
  - "[[Márk Sági-Kazár]]"
published: 2026-11-28
created: 2026-12-03
description: "A hands-on introduction to observability through metrics. Students learn the telemetry vocabulary, then build a metrics-first monitoring practice with Prometheus-compatible data, VictoriaMetrics, vmagent, MetricsQL/PromQL, Grafana, vmalert, and Alertmanager."
tags:
  - "clippings"
---

> [!summary]
> The landing page for Observability 101, a hands-on iximiuz Labs course by Márk Sági-Kazár that introduces telemetry signals and then builds a metrics-first monitoring practice with Prometheus-compatible data, VictoriaMetrics, vmagent, MetricsQL/PromQL, Grafana, vmalert and Alertmanager. Nine modules plus an incident-response capstone cover the metrics data model, collection and storage, querying, dashboards, instrumentation, infrastructure monitoring, alerting with SLIs/SLOs, and pipeline reliability. At capture time only the first three modules were available; the rest were marked coming soon.

### About This Course

Welcome to Observability 101, a hands-on course about turning production behavior into numbers you can query, graph, alert on, and trust.

## Is This Course for You?

- Is observability a new concept for you?
- Have you heard of observability before, but not quite sure where to start?
- Do you have metrics, but not sure what to do with them?
- Is your monitoring setup unreliable?

If the answer to any of these questions is yes, then this course is for you.

The course aims to teach you the fundamentals of observability and fill in the gaps people often have when starting out.

The course starts with the big picture: telemetry, monitoring, observability, metrics, logs, traces, and profiles. After that, it narrows to metrics. Metrics are not the whole observability story, but they are usually the highest-value first signal: cheap to collect, compact to store, fast to query, and good enough to power most dashboards, alerts, and SLOs.

## Prerequisites

Before starting, you should be comfortable with:

- **Command line:** Running shell commands, using `curl`, and reading JSON/YAML.
- **HTTP basics:** Routes, methods, status codes, and services talking over HTTP.
- **Basic math:** Ratios, percentages, averages, and percentiles.

No Prometheus, VictoriaMetrics, OpenTelemetry, Kubernetes, or SRE background is assumed.

## What You'll Learn

By the end of this course, you'll be able to:

- Explain telemetry signals and choose when metrics, logs, traces, or profiles fit a question.
- Understand what time series are and how they relate to metrics.
- Read and design Prometheus-style metric names, labels, samples, and time series.
- Choose counter, gauge, histogram, or summary based on what is being measured.
- Collect metrics from various sources.
- Query metrics with selectors, rates, aggregations, ratios, and histogram percentiles.
- Build dashboards that answer operational questions instead of dumping graphs.
- Instrument an application with safe metric names and labels.
- Create alerts and basic reliability targets from metrics.
- Protect a metrics pipeline with cardinality limits, relabeling, dropping, retention, downsampling, and deduplication.

## Course Structure

The course is organized into nine modules that build on each other, followed by a capstone:

| Module | Focus | Lessons | Status |
| --- | --- | --- | --- |
| **1\. Welcome** | Core vocabulary, telemetry signals, why metrics come first, and how this course teaches | 2 | Available |
| **2\. Metrics data model** | Names, labels, samples, series, cardinality, and metric types (counters, gauges, histograms, summaries) | 3 | Available |
| **3\. Collection and storage** | How metrics move from process to storage: exposition format, scraping targets with VictoriaMetrics, vmagent, and pushing | 4 | Available |
| **4\. Querying** | PromQL/MetricsQL selectors, rates, ratios, and histogram percentiles that answer operational questions | 5 | Coming soon |
| **5\. Visualization** | Dashboards in vmui and Grafana, and a repeatable investigation loop | 3 | Coming soon |
| **6\. Application instrumentation** | Deciding what your service should measure (service signals), then designing and exposing safe metrics and labels from your own code | 4 | Coming soon |
| **7\. Infrastructure monitoring** | The metrics you get without writing code: host and container exporters, plus external probes of user journeys | 2 | Coming soon |
| **8\. Alerting** | Alerting with vmalert and Alertmanager, plus SLIs and SLOs | 3 | Coming soon |
| **9\. Pipeline reliability** | Keeping a metrics pipeline reliable: cardinality limits, relabeling, dropping, retention, downsampling, deduplication, and HA | 4 | Coming soon |

### Capstone: Apply What You've Learned

A single hands-on scenario that ties everything together: metrics-driven incident response, where you use what you've learned to investigate and resolve a production issue end to end. Coming soon, once the modules it draws on are in place.

**Ready to start?**

### What's Inside?

![](https://labs.iximiuz.com/cdn-cgi/image/width=80,quality=80,fit=scale-down,format=auto/images/avatar-hacker-cat-rev2.png)

iximiuz Labs learner

![](https://avatars.githubusercontent.com/u/121112577)

iximiuz Labs learner

![](https://labs.iximiuz.com/cdn-cgi/image/width=80,quality=80,fit=scale-down,format=auto/images/avatar-hacker-cat-rev2.png)

iximiuz Labs learner
