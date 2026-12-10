---
title: "Spot vs On-Demand for a web service: 66% cheaper, and recovery time is what decides"
description: "What my undergraduate thesis measured on AWS: two identical Terraform environments, 30 paired load runs and 22 injected Spot interruptions."
date: 2026-12-10
tags: ["AWS", "Spot instances", "Terraform", "Reliability"]
draft: false
---

Spot instances sell AWS's idle capacity at discounts of up to 90%, with one catch: AWS can take the instance back with a two-minute notice. That risk keeps a lot of teams away from Spot for anything user-facing.

For my undergraduate thesis in Information Systems at PUC Minas, I wanted a number instead of a feeling. **If the infrastructure is fully automated, how much does a stateless web service actually lose by running on Spot, and how much does it save?** Most of the related work answers this with simulations or price traces. I ran it on real infrastructure.

## The setup

Two identical environments in AWS, everything created with Terraform:

- One `c5.large` instance per environment, each in its own Auto Scaling group, behind a shared Application Load Balancer (port 80 for On-Demand, 8080 for Spot).
- A stateless Go API with a `/health` endpoint and a `/work` endpoint that burns about 5 ms of CPU.
- A separate measurement node, reached only through SSM, running k6 for load, and Prometheus with the blackbox exporter probing `/health` on both environments every 5 seconds.
- AWS Fault Injection Service to send real Spot interruptions, with the same two-minute notice AWS sends in production.
- GitHub Actions running tests and Terraform validation on every change.

When an instance disappears, nothing manual happens: the load balancer marks it unhealthy, the Auto Scaling group launches a replacement, and a boot script pulls the image from ECR and starts the container.

I deliberately ran it in `us-east-1`: among the 11 regions in a published study of Spot interruptions, it had the lowest share of instance types combining a high discount with a low interruption rate. That keeps the results conservative.

## How I tested it

Before touching Spot, I ran an **A/A test** with both environments still On-Demand. They differed by at most 0.42% in p95 latency, which told me the setup itself was not biased.

**Experiment A (performance):** 30 paired runs of 12 minutes, at 25%, 50% and 75% of measured capacity (40, 80 and 120 req/s), with both environments receiving the same open-model load at the same time. The results went through paired t-tests or Wilcoxon tests (picked with Shapiro-Wilk), with Holm correction across the 12 comparisons.

**Experiment B (availability):** 72 hours of constant low load, with 22 Spot interruptions injected at random (exponential) intervals. The recovery time of each one was measured from the first failed probe to the first successful one.

## What came out

| | On-Demand | Spot |
|---|---|---|
| Cost per hour (instance + disk + IPv4) | US$0.0909 | US$0.0309 (**66% less**) |
| p95 latency, no interruptions | 7.3–7.4 ms | 6.9–7.0 ms (5.7–5.9% lower) |
| Throughput | as requested | as requested |
| Recovery after an interruption | — | 155 s on average, 200 s worst case |

- **Cost:** Spot was 66% cheaper for the whole environment and 70.6% cheaper for the instance alone. Per million requests, that is US$0.07–0.21 on Spot against US$0.21–0.63 on On-Demand.
- **Performance:** Spot was not slower. It was slightly faster in all 30 pairs, but the A/A test suggests this comes from the physical host rather than the purchase option. Tail latency (p99) showed no significant difference either way.
- **Recovery:** the service came back on its own after all 22 interruptions.
- **Natural interruptions:** none in 169 hours of Spot exposure.

## The part that actually matters: recovery time

With one instance, every interruption is downtime, so availability comes down to a simple formula:

```
A = 1 / (1 + λ · E[RT])
```

Here `λ` is the interruption rate and `E[RT]` is the mean recovery time. With the measured 155 s and a pessimistic one interruption every six hours, the model predicts **99.29% availability**. I checked the model by splitting the events into two halves: the recovery time from one half predicted the availability of the other within 0.05 percentage points.

Flip the formula around and you get the real takeaway. At one interruption every six hours:

- a **99%** target tolerates a mean recovery of up to **218 s**, which an automated stack like this one already meets;
- a **99.9%** target requires **22 s**, which no "launch a new instance and pull a container" flow will hit.

So for stateless services, **price and performance are not what decides whether Spot is viable. Recovery time is.**

## What I would tell a team considering Spot

- Use it for stateless services with availability targets up to about 99%.
- For anything stricter, attack recovery time or remove the single point of failure: a prebuilt AMI, a warm pool, more than one instance, or a small On-Demand base capacity. My study did not test these, so measure them yourself.
- Monitor availability with short-interval probes from outside the instance.
- Test recovery on purpose with fault injection instead of waiting for AWS to do it for you.

## Limitations, honestly

- The 99.29% is a model prediction fed by measured recovery times, not a direct measurement at one interruption every six hours.
- It covers one instance type, one zone and one stateless app. Stateful services add data restoration to the recovery time.
- The health probe only proves the service answers, not that `/work` completes.

The whole experiment cost about US$41 in AWS, taxes included. The full article, with the methodology, statistics and references, is available as a [PDF](/papers/spot-vs-on-demand-thesis.pdf) (English translation; the official version is in Portuguese). The application, Terraform modules, measurement and analysis scripts and the raw data are on [GitHub](https://github.com/diogo-palhares/TCC). The thesis was advised by Prof. Maria Inês Lage de Paula.
