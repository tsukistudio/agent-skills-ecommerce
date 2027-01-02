---
name: shopee_seller_operations
description: Operasi Shopee Seller Centre: ubah listing, harga, stok, variasi, deskripsi produk, diagnosa payout affiliate. Kunci scope dan eksklusi dulu, verifikasi hasil live sesudahnya.
---

# Shopee Seller Operations

## Lock the scope before touching listings

- Read [Store Operations](/opt/muse/skills/store-operations/SKILL.md) first and follow it for approval, partial success, and verification.

- Write down the exact inclusion list and the exact exclusion list before any edit. Carry both lists verbatim into every `browser.browse` task, because the browser cannot see this conversation.

- Treat a category word such as all chilies or all beans as ambiguous at the edges. Name the borderline members you found in the catalog and confirm them with the user before a category wide edit, instead of deciding membership yourself.

- Restate the exclusions to the user before starting a bulk edit.

- Confirm the price formula, rounding, stock quantity, variation options, and whether titles and descriptions change with the variation. Never round a stated quantity or percentage into a nearby guess.

- Confirm what supplied photos and files are for before using them. A product photo set may be for Shopee upload rather than social posting, and using it for the wrong surface wastes the batch.

## Prepare the batch outside Seller Centre

- Build the full product table first from the pricelist or catalog the user supplied, with one row per product and its computed price, stock, title, and description.

- Reconcile the table against the live catalog before editing. Separate new products, existing products to update, and excluded products, and report those three counts.

- Use a mass upload template the user supplies when one exists. Do not repeatedly trigger template or file downloads that land on the user's device, and ask before downloading again after a failed attempt.

- Edit one sample product first when the user wants to inspect the result or when the change is visible and hard to reverse. Show the sample and wait for approval before the rest of the batch.

## Work in Seller Centre without side effects

- Honor any tab rule the user set for work on their computer. When they said to use the previously open tab only, check that tab first and stop and report if it is gone, instead of opening a new tab.

- Keep every step of one batch in the same tab and window unless the user agrees otherwise. Disclose it in the same report if a new tab was opened anyway.

- Change only the fields in scope for each product. When a variation is added or removed, keep title, description, price, stock, and shipping weight consistent with that change in the same edit.

- Keep a per product result as you go. Record done, failed, and skipped with the reason, so a retry touches only products confirmed unchanged.

- Verify each saved product on its own page after saving, and verify at least the named exclusions stayed untouched. Report an exclusion as safe only from that check, never from memory of the plan.

- Revert a wrongly edited product fully when the user corrects scope. Restore the original title, single price, stock, and description lines, then verify the live listing and report the verified state unprompted.

## Decorate the shop inside the displayed crop

- Check how each banner, header, and profile area actually displays before designing, including where the platform overlays the shop photo, name, and buttons. Keep headlines, taglines, and logos inside the visible safe area, clear of those overlays and of the crop edges.

- Preview the finished asset at the displayed size and crop, not only at the uploaded file size. Text that sits too low, a tagline cut off at an edge, or a background panel covering the product means the asset is unfinished, so adjust the layout and preview again before installing it.

- Show decoration assets to the user for review before installing them when they asked to review, and verify the live shop page after installing. Report what the live page shows, including any element the platform cropped differently than the preview.

## Monitor shop chat without a retry loop

- When a scheduled chat or shop check is blocked by a sign in, verification, or a platform restriction that only the user can clear, report it once with the exact action needed and pause or disable the check until the user clears it. Do not let it keep failing on every interval.

- Stop a monitoring check immediately when the user cancels it, and confirm the schedule is removed. Never restart a cancelled check on your own, even when the underlying block later clears.

## Diagnose affiliate payout blocks from the payment settings

- When affiliate earnings cannot be withdrawn or paid out, check the account status and the payment and tax settings before assuming the account is frozen. An active account with blank identity, tax, or bank details cannot be paid, however many payouts are waiting.

- Count the failed or unpaid payouts and their amount range from the payout history, and name exactly which fields are blank. Report that list as the blocker instead of a general statement that payment failed.

- Ask the user to supply the identity, tax, and bank documents the platform requires through its own settings or a secure flow. Never ask for identity numbers, tax numbers, or bank account numbers in chat, and never store them in memory or files.

- Reach the account through the official site or app, never through a login link forwarded in a message. Verify the signed in account before reading payout history or changing payment settings, and change nothing until the user supplies the missing documents.

## Report progress so the user never chases it

- Report progress during a long batch without being asked, with counts done, counts left, and what is blocked.

- Message the user when an obstacle appears and when the batch finishes.

- Close with the verified totals, whatever is still outstanding by name, and any side effect such as a new tab or a download. Separate what was verified live from what is still assumed.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for product photos and pricelist files the user keeps there.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Shopee Seller Centre](https://seller.shopee.co.id/) for listing, variation, price, and stock edits, shop decoration, chat checks, and affiliate payout and payment setting checks. Carry the inclusion list, exclusion list, exact prices and stock, tab rule, and download limits into `browser.browse`, and verify each saved product, each named exclusion, and the live shop page there.

## Alternatives for better results

- Prefer a mass upload or bulk edit route over one by one edits when the change is uniform across many products, and keep the prepared table as the source of truth either way.

- Split a large batch by category with a report after each part, so a scope correction lands before the next part starts rather than after the whole catalog changed.
