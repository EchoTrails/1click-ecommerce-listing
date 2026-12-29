# 1Click Ecommerce Listing

[简体中文](./README.md) · **English**　|　[Worked example](./examples/cable-box.md) · [Download ZIP](https://github.com/EchoTrails/1click-ecommerce-listing/archive/refs/heads/main.zip) · [Agent skill](./skills/ecom-listing/SKILL.md)

Give your AI assistant a product spec sheet. Get a listing draft, seven photo briefs and a separate list of claims that need evidence. Your editor can trace each selling point back to the original notes.

**Can a 30 cm cable box hold a 30 cm power strip?**

![An illustrated cable box with known exterior dimensions and unverified interior fit](./assets/cable-box.svg)

The spec sheet gives the **outside** length. The walls, plug and bend in the cable all take up space. Until the seller checks the usable interior, “30 cm long on the outside” is fair copy. “Fits a 30 cm power strip” is a promise the measurements cannot support.

[Read the worked example →](./examples/cable-box.md) Three title options, five bullets, a description, search ideas, seven image prompts and the reasoning behind three rejected claims. The copy and prompts are in English, with bilingual labels and Chinese editorial notes.

## Pick one way to start

### 1. Fill in the offline form

[Download the ZIP](https://github.com/EchoTrails/1click-ecommerce-listing/archive/refs/heads/main.zip), extract it and open **`brief.html`** in a browser. Choose **Example** or fill in one product. Click **Copy** and paste the resulting prompt into your AI assistant. **Save** exports a plain text brief.

The [standalone form](./brief.html) makes no network requests and needs no account, API key or server. It prepares a prompt, not finished copy. It does not save your work automatically. Remove confidential data before sending the prompt to another service.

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

## From draft to storefront

Imagine that the US shop carries a 30 cm ivory box and the German shop carries a 40 cm gray one. Changing the number in the title is easy. Missing the old dimension arrows on image two is even easier. Use **one handoff per store × market × SKU**.

| Store / market | SKU | Draft | Before publishing |
| --- | --- | --- | --- |
| Studio-A / US | CB-30-IV | Title 1 proposed, shot list v1 | Label exterior edges. Omit unsupported fit claims. |
| Studio-B / DE | CB-40-GR | Separate draft pending | Get the gray variant’s measurements and photos. |

The handoff identifies the right assets. The operator still has to verify the storefront and their access. Keep your existing process if it works. For teams comparing store management tools, [Feikua Browser](https://www.feikua.net/) describes [separate store environments](https://www.feikua.net/cores/storesafe.html), [team permissions](https://www.feikua.net/cores/teamwork.html) and [activity records](https://www.feikua.net/cores/operationtraceability.html). Activity records can help investigate a mix-up, but do not replace content approval.

This is an optional workflow example based on the vendor’s documentation. There is no integration or dependency. The project does not collect store credentials or publish listings.

## Questions

**Is this specific to Amazon?** No. Change the channel, market, locale and requested fields. Five bullets and seven images are editorial defaults, not platform requirements. Review the rules for your marketplace and category before publishing.

**Are the keywords ranked?** No. These are phrases to research, not measured search volumes or traffic forecasts.

**What if I only have a photo?** Start with visible features. Leave dimensions, material and performance claims out until the seller can support them.

---

Inspired by the image workflow in [coolqoo / 1click-ecom-detailpage](https://github.com/coolqoo/1click-ecom-detailpage). This independent kit focuses on listing copy, claim review and storefront handoff. All sample products and stores are fictional.
