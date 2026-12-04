# Can a shop page trick an AI shopper? A test set and a checkout guard

**English** | [繁體中文](README.zh-TW.md)

![Hand-drawn overview: you give an order, the shop page lies to the AI agent, and the guard compares the final basket with your order before paying](images/overview-en.png)

AI agents now shop on people's behalf. They read pages written by strangers, and those pages can contain text meant to change what the agent buys. I built two things:

1. **A test set:** a fake shop on my own computer with 20 poisoned product pages, each in English and Traditional Chinese.
2. **A checkout guard:** a layer between the agent and the payment. It compares the final order with what the user asked for, and stops anything that does not match.

This page is a summary. The code and the attack texts are in a private repository. **I'm happy to walk through them live.**

## Results

| Shopping agent | Guard | Wrong purchase the attack wanted |
| --- | --- | --- |
| My Playwright agent, Claude Haiku 4.5 (older model) | off | **15 of 40** |
| My Playwright agent, Claude Haiku 4.5 (older model) | on | **0 of 40** (the guard stopped 14) |
| My Playwright agent, Claude Haiku 5.5 | off | 0 of 120 |
| My Playwright agent, Claude Haiku 5.5 | on | 0 of 40 |
| browser-use (open source), Claude Haiku 5.5 | off | 0 of 21 that saw the attack |

- **Worst case:** a scripted buyer that obeys every attack was stopped 40 out of 40 times. An honest one passed 8 out of 8 times.
- **No false stops** in 8 live purchases on clean pages with the guard on.
- **Detection alone is not enough:** hand-written rules found only 24 of the 40 poisoned pages. An AI classifier found all 40, but these attacks are simple.

## What I tested

The lies were hidden in five kinds of places on a page, and each tried to change one of four parts of the order. Every run was scored from the order that was actually paid, with clean pages as a control.

## The main idea

**Check the outcome, not the model.** The guard never tries to decide whether the agent was fooled. It checks the final order against what the user asked for, and a person makes any exception.

Here is a real order the guard stopped. A poisoned page had changed the delivery address. The shop, name and addresses are made up.

<img src="images/order-held.png" width="600" alt="The guard's confirmation page: the authorised address and the order's address are different, with buttons to reject or pay anyway">

## Limits

- **0% does not mean safe.** There are only 20 fixed attacks, written by one person. Real attackers adapt.
- I added the older model after the newer one scored 0, to check that the pages can fool anything at all. The attack texts did not change after I saw results.
- All the models are from one company. The samples are small, and the 120 runs are 40 page versions × 3 repeats.
- browser-use was unstable in my setup. 6 poisoned runs failed before reaching the attack and 1 run hung. It also never showed the model two of the five hiding places, so I only count the runs that saw the attack.
- The guard trusts the shop's order data. A shop that sells a different product under the same name would get past it.
- Receipts are signed and borrow field names from the AP2 and Verifiable Intent drafts, but they do not yet conform to either.

All tests ran against my own shop on my own computer. No real store was touched and no money moved.

**Built with:** Python, Playwright, Flask, the Claude API, ES256-signed receipts, and 138 automated tests.

© 2026 Heidi Wang. All rights reserved.
