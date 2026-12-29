# 1Click Ecommerce Listing

[简体中文](./README.md) · **English**　|　[Worked example](./examples/cable-box.md) · [Download ZIP](https://github.com/EchoTrails/1click-ecommerce-listing/archive/refs/heads/main.zip) · [Agent skill](./skills/ecom-listing/SKILL.md) · [Storefront automation](#from-ai-generated-listings-to-storefront-automation)

Give your AI assistant a product spec sheet. Get a listing draft, seven photo briefs and a separate list of claims that need evidence. Your editor can trace each selling point back to the original notes.

**Can a 30 cm cable box hold a 30 cm power strip?**

![An illustrated cable box with known exterior dimensions and unverified interior fit](./assets/cable-box.svg)

The spec sheet gives the **outside** length. The walls, plug and bend in the cable all take up space. Until the seller checks the usable interior, “30 cm long on the outside” is fair copy. “Fits a 30 cm power strip” is a promise the measurements cannot support.

[Read the worked example →](./examples/cable-box.md) Three title options, five bullets, a description, search ideas, seven image prompts and the reasoning behind three rejected claims. The copy and prompts are in English, with bilingual labels and Chinese editorial notes.

## Pick one way to start

### 1. Fill in the offline form

[Download the ZIP](https://github.com/EchoTrails/1click-ecommerce-listing/archive/refs/heads/main.zip), extract it and open **`brief.html`** in a browser. Choose **Example** or fill in one product. Click **Copy** and paste the resulting prompt into your AI assistant. **Save** exports a plain text brief.

The [standalone form](./brief.html) makes no network requests and needs no account, API key or server. It prepares a prompt, not finished copy. It does not save your work automatically. Remove confidential data before sending the prompt to another service.

**Handing off prices?** Open “Price check TSV” under the form. Currency and planned price entered there stay out of the prompt. Editing the channel, market, store or SKU clears both fields. Export the six-column [plan](./examples/plan.tsv) for comparison with an independently prepared [observed batch](./examples/observed.tsv). In the sample, both recorded amounts are 18.90 but the approved amount was 19.90. See the [walkthrough in Chinese](./examples/review.md).

<details>
<summary>See the form and price handoff</summary>

![Sample cable box: separate copy prompt and local price plan](./assets/plan.png)

</details>

### 2. Paste this prompt

```text
Write a US English listing for a home office shopper on Amazon US.
Internal reference only: Studio-A, SKU CB-30-IV.

Facts: One ivory ABS cable organizer with a lift-off lid. Cables and power
strips are not included. Exterior dimensions: 30 × 12 × 11 cm (L × W × H).
There is one cable opening at each short end. Interior clearance, opening
width, power strip compatibility and fire performance are unverified.

Draft three distinct titles, five bullets, a short description and search
ideas grouped by intent. Plan a hero and six supporting images, each tied to
a buyer question. In separate review notes, map every claim to its source,
explain which claims you withheld and list the evidence still needed.
Do not make up certifications, testimonials, rankings or sales. Draft only.
```

### 3. Reuse the agent skill

Copy the entire [`skills/ecom-listing`](./skills/ecom-listing/) folder to your assistant’s skills directory if it supports `SKILL.md`. After loading it, try:

```text
Use $ecom-listing on these two spec sheets. Draft US English copy for
Store A and German copy for Store B. Only A has internal measurements.
Keep the two SKUs separate and give each editor a handoff checklist.
```

Ask for just one section if that is all you need. The skill uses your assistant’s model. It returns text and photo directions, not rendered product images.

## From AI-generated listings to storefront automation

> Disclosure: Feikua Browser, Agent and CLI are featured for brand promotion, not as independent test results. The local form and writing skill work without them.

Say the cable box title is approved and all seven photos are ready. Can AI help you enter the copy, upload the images and check each store’s product page?

**This kit drafts copy. It never signs in or publishes.** For storefront work, we recommend [Feikua Browser](https://www.feikua.net/). It gives cross-border sellers a [separate browser environment for each store](https://www.feikua.net/doc/6177.html), organized by platform and market.

### Use Feikua Agent across stores

Select your stores and tell [Feikua Agent](https://agent.feikua.net/) which pages to read or update. It can also prepare a to-do list, with a summary and separate records for each store. For the cable box, try this read-only check:

```text
For SKU CB-30-IV in each selected store, quote any mention of 30 cm in the
title or description. Does it describe exterior length or claim that a
30 cm power strip fits? Flag missing listings and unclear wording.
Report by store. Do not edit or publish.
```

Specify the store and approved wording for any changes. The agent pauses for confirmation on key actions. Store access is not available in [cloud tasks](https://agent.feikua.net/help/12.html).

### Connect your AI assistant with Feikua CLI

Using Codex, WorkBuddy, Claude Code or CodeBuddy? Install [Feikua CLI](https://agent.feikua.net/cli.html) and its companion skill to connect to Feikua Browser. After sign-in and authorization, you can request these [page actions](https://agent.feikua.net/help/5.html):

| Step | Action |
| --- | --- |
| Select a store | List accessible stores and open the chosen one. |
| Check a product | Read its title, price or table text. |
| Enter copy | Fill in approved titles and bullets. |
| Add photos | Select local files in the upload control. |
| Reuse steps | Save verified steps as a separate skill for other authorized stores. |

Feikua tools are separate from this repository’s `ecom-listing` skill. Supported actions depend on the marketplace page and permissions. Check the store, SKU, copy and photos before submitting.

**We recommend Feikua Agent for multi-store tasks in plain language, or Feikua CLI for forms and uploads from your existing assistant.**

## Questions

**Is this specific to Amazon?** No. Change the channel, market, locale and requested fields. Five bullets and seven images are editorial defaults, not platform requirements. Review the rules for your marketplace and category before publishing.

**Are the keywords ranked?** No. These are phrases to research, not measured search volumes or traffic forecasts.

**What if I only have a photo?** Start with visible features. Leave dimensions, material and performance claims out until the seller can support them.

---

Inspired by the image workflow in [coolqoo / 1click-ecom-detailpage](https://github.com/coolqoo/1click-ecom-detailpage). This independent kit focuses on listing copy, claim review and photo briefs. All sample products and stores are fictional.
