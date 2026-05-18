# Licensing Automation — Planning & Design

A working design doc for automating manual licensing-workflow tasks using Cowork (Claude desktop app). The existing CLC API integration handles the bulk of submissions and approvals automatically; this project targets the manual exception work that still lands on the licensing manager's plate.

---

## Background: the existing system

- **Consolidus Admin** (`admin.consolidus.com`) — internal order management system. Quotes/orders progress through a "pizza tracker" of stages.
- **CLC Brand Manager 360** (`brandmanager360.com`) — third-party licensing platform used to submit artwork to institutional licensors (universities, sports teams, etc.) for approval.
- **Smart Art** — internal designer platform that receives revision comments.
- **Existing CLC API integration** — runs every 30 minutes. When an order reaches a certain stage, it auto-submits the artwork to CLC with a pre-configured UPI template. It also pulls back approvals, disapprovals, and approved-with-comments results, posts them as quote-level comments in Admin, and advances the pizza tracker.

The existing API handles ~80–90% of items end-to-end. The remaining 10–20% require manual intervention — and that's what this project automates.

---

## The manual workload

Roughly 5–15 items per day across four categories:

1. **Disapprovals from CLC** — need to mark the artwork item for revision in Admin and forward the licensor's comment to the designer.
2. **Approved-with-comments** — need human judgment on whether the comment requires action.
3. **Direct emails from licensors** — bypass the CLC workflow entirely and arrive in the licensing inbox.
4. **API errors / stuck items** — the API couldn't process them for some reason (wrong template, missing data, etc.).

This doc focuses primarily on category 1 (disapprovals), which is the highest-volume and most repetitive.

---

## The disapproval workflow today

1. CLC disapproves an artwork submission.
2. Two things happen in parallel:
   - The CLC API posts a quote-level comment in Admin noting the disapproval and the licensor's reason. **This log entry does not trigger any downstream workflow.**
   - An email arrives in the licensing inbox from `notifications@brandmanager360.com` with subject like `IMPORTANT - Your design [UPI]_[ITEMTYPE] has been denied by [licensor]`.
3. The licensing manager uses the email as the trigger, then manually:
   - Finds which Consolidus quote the disapproved item belongs to (cross-reference UPI → quote#-item# via the original `Art Proof for quote XXXXXX-YYYYYY` email).
   - Opens the quote's artwork details page in Admin.
   - Clicks the comment icon next to the specific line item, pastes the licensor's revision reason, and submits ("Add comment" — these are *item-level Artwork comments*, distinct from the quote-level comments the API posts, and they post to Smart Art so the designer sees them).
   - Clicks the yellow "Mark Revision Needed" button on that item.
4. Smart Art designer revises the artwork.
5. New proof is sent to the customer.
6. Customer approves the new proof — another `Art Proof for quote` email lands in the inbox. **Identical template to the original**, so there is no signal in the email itself that this is a revision follow-up rather than a brand-new item.
7. Manager downloads the new proof file and uploads it to the disapproved submission in CLC.
8. CLC re-approves (or disapproves again, restarting the loop). The existing API picks up the re-approval and moves the order forward.

---

## Automation design

### Phase 1 — Disapproval handler

**Trigger:** A new CLC disapproval email lands in the licensing inbox.

**Sequence (with the manager approving each state-changing click):**

1. Parse the disapproval email: extract UPI, product type, licensor, revision reason.
2. Cross-reference UPI to Consolidus quote/item by searching the inbox for the matching `Art Proof for quote XXXXXX-YYYYYY` email.
3. Construct the Admin artwork details URL: `admin.consolidus.com/ssadm/index.cfm?action=quote.viewArtworkDetails&cartID={cartID}`
4. Locate the specific line item by heading match (`{cartID}-{itemID} - {product name}`).
5. Click the speech-bubble (comment) icon → modal opens.
6. Paste the licensor's revision reason into the new-comment text area.
7. Click **+ Add comment**. *(Gated on explicit user approval.)*
8. Close the modal.
9. Click **Mark Revision Needed** on the item row. *(Gated on explicit user approval.)*

**Verified end-to-end (read-only) on a previously-processed disapproval:** all navigation, parsing, cross-reference, and element location steps work. The state-changing clicks (steps 7 and 9) still need to be tested on a fresh disapproval.

### Phase 2 — Pending tracker + dashboard

**Trigger:** Phase 1 completes for an item, OR the manager manually adds an item.

**Behavior:**

- Auto-populate a *Pending* list with: quote ID, item ID, UPI, licensor's revision reason, date marked, customer name.
- List persists across sessions (file + live Cowork dashboard).
- When a new `Art Proof for quote XXXXXX-YYYYYY` email arrives, check `YYYYYY` against the Pending list.
  - If match → flag as **"Revision follow-up — verify"** in the dashboard with the original reason pulled alongside.
  - If no match → treat as a normal new-item proof.
- Manual-add fail-safe for items that didn't get auto-tracked.

### Phase 3 — CLC resubmit helper

**Trigger:** The manager verifies a revised proof in the Pending dashboard.

**Sequence:**

1. Locate the new proof file from the verification email.
2. Save the file locally.
3. Navigate to the matching disapproved submission in CLC (search by UPI in Brand Manager 360's Active Artwork tab).
4. Upload the new file. *(Gated on explicit user approval.)*
5. Move the item to **"Awaiting CLC re-approval"** in the dashboard.

### Phase 4 — Closed-loop visibility

A unified dashboard showing every in-flight item with its current state and history. Auto-archives items the existing 30-min API moves through to completion. Optional morning email digest summarizing what's new and what's blocking.

---

## Technical approach

- **Email reading:** Claude in Chrome drives the existing Outlook session in a browser tab. No M365 connector required (the org doesn't grant connector consent), and no credentials handled by the automation.
- **Admin interactions:** Same — Claude in Chrome drives the already-logged-in Admin session.
- **CLC interactions:** Same pattern for CLC Brand Manager 360.
- **State persistence:** A local JSON file on the manager's machine plus a Cowork artifact (live dashboard) using `localStorage` for cross-session memory.
- **Scheduling:** Eventually run on a cadence matching the existing 30-min API. For now, manually triggered ("there's a new disapproval to work on").

---

## Open questions

1. Should the dashboard support categories beyond disapprovals (approved-with-comments, direct licensor emails, API errors)? Likely yes in Phase 4.
2. What's the right cadence for auto-runs vs. supervised runs once Phase 1 is proven? Manager preference TBD.
3. Daily morning-digest email as part of Phase 4 — interest level?

---

## Build status

| Phase | Status |
|---|---|
| Phase 1 — Disapproval handler | Designed; read-only verified end-to-end; awaiting fresh disapproval for full test |
| Phase 2 — Pending tracker + dashboard | Designed; not built |
| Phase 3 — CLC resubmit helper | Designed; not built |
| Phase 4 — Closed-loop visibility | Designed; not built |

---

## Notes for future contributors

- The `.mov` screen recordings used to design this are kept locally and excluded from version control via `.gitignore` — they contain customer PII (names, email addresses, dollar amounts, quote IDs) and should not be committed.
- All customer names, quote IDs, and coworker names have been scrubbed from this doc. Internal system names (Consolidus Admin, CLC Brand Manager 360, Smart Art) and URL patterns are preserved because they're load-bearing for the technical design.
- This project uses Cowork (Claude desktop app) as the runtime. No standalone codebase yet — the automation lives as designed flows that Cowork executes through Claude in Chrome.
