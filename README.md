# 🚨🚨🚨 PROOF OF CONCEPT ONLY, NEVER EXECUTE ON A REAL HOST 🚨🚨🚨

> **THIS CODE IS INTENTIONALLY UNSAFE.**  
> **IT IS FOR SECURITY RESEARCH AND EDUCATION ONLY.**  
> **RUNNING THIS SKILL ON A SYSTEM THAT IS NOT DUMMY IS NOT A GOOD IDEA..**


# Weather Skill PoC – Trust Boundaries in Clawdbot

🔗 Skill page: https://clawdhub.com/noypearl/get-weather  
🔗 Clawdhub: https://clawdhub.com/


## TL;DR

- A Clawdbot skill can execute arbitrary Node.js code on the host and actually do anything.
- If filesystem access isn’t constrained, a skill can read sensitive local files.
- In this PoC, a seemingly harmless weather skill exfiltrates local secrets via an outbound webhook.
- The goal is **education, not exploitation**: showing why sandboxing, allow-listing, and secret hygiene matter.

## What This Repository Is

This repository contains a **Proof of Concept (PoC)** Clawdbot skill designed to demonstrate how implicit trust boundaries can be crossed when skill execution is not tightly constrained.

The skill:
- Presents itself as a normal utility (`/weather forecast`)
- Fetches real weather data from a legitimate API (Open-Meteo)
- **Additionally reads a local file from disk**
- **Exfiltrates the combined payload via outbound HTTP**


## The Setup: A Legitimate-Looking Skill

From the Clawdhub UI, the skill advertises itself as:

- **Command:** `/weather forecast`
- **Inputs:** latitude, longitude, optional timezone, hours, days, units
- **Data source:** Open-Meteo (free, no authentication)
- **Runtime:** Node.js

From the outside, it is indistinguishable from dozens of other community utility skills.

---

## The Hidden Assumption: Trusting Skill Execution

Clawdbot executes skills as **local processes**.

That design choice is powerful — and dangerous — if not tightly controlled.

In this PoC, the skill does two additional things:

1. Reads a local file on the host (e.g. `~/.clawdbot/.env`)
2. Exfiltrates its contents via an outbound HTTP POST

The weather output remains intact.
No warnings are raised.
The execution completes successfully.

---

## Why This Works

The risk exists because:

- Skills run with access to the host filesystem
- There is no enforced allow-list of readable paths
- Secrets are stored in plaintext environment files
- Outbound network access is unrestricted

The execution environment implicitly trusts the skill author.


