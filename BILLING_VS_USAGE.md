# Claude Billing vs. Usage: Understanding the Two Systems

## Overview

Anthropic has two separate products with **independent billing systems**. Credits or balances in one do not affect the other.

## 1. Claude Console (platform.claude.com) — API Platform

- **URL**: https://platform.claude.com/settings/billing
- **Who uses it**: Developers making API calls, using Claude Code with an API key, or using the Workbench
- **Billing model**: Prepaid credits (pay-as-you-go). You buy credits upfront and they are consumed as you make API calls.
- **How to add funds**: Click "Buy credits" on the Billing page or set up auto-reload thresholds.
- **Usage tracking**: Found under the "Usage", "Cost", and "Logs" sections in the Console sidebar.

## 2. Claude App (claude.ai) — Consumer Chat Product

- **URL**: https://claude.ai (Settings > Usage)
- **Who uses it**: Anyone using the Claude chat interface (Free, Pro, or Team plans)
- **Billing model**: Subscription-based. Your monthly plan includes usage limits that reset periodically.
- **Key concepts**:
  - **Session limits**: Reset every few hours. Controls how much you can use Claude in a single session.
  - **Weekly limits**: Reset weekly. Controls total usage across the week.
  - **Extra usage**: An optional prepaid balance that kicks in when you exceed your plan limits. This is separate from API credits.

## Common Points of Confusion

| Question | Answer |
|----------|--------|
| Do API credits affect my claude.ai usage? | **No.** They are completely separate. |
| Does my Pro subscription give me API access? | **No.** API access requires buying credits on platform.claude.com separately. |
| What is the "Extra usage" balance on claude.ai? | A prepaid balance used only when you exceed your claude.ai plan limits. It is not API credits. |
| I have credits on the API but claude.ai says I'm rate-limited. Why? | Because they are separate systems. Your API credits only apply to API/Workbench/Claude Code (API key) usage. |
| I have a Pro subscription but platform.claude.com says I need to buy credits. | Correct — the Pro subscription only covers claude.ai chat usage. API usage requires its own credits. |
