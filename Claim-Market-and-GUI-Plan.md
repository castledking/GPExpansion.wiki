# Claim GUI, Listings, and Market Plan

This document tracks the larger GUI/listing work that should not be half-wired into the current bugfix pass.

## Goals

- Keep `/claimlist` and the My Claims GUI as the player's private claim management surface.
- Add a Claim Market GUI for public rent/sell/mailbox listings created from signs.
- Let players manage their own active rentals, bought claims, mailbox listings, and market listings without mixing that state into the existing Global Claims GUI.
- Keep Global Claims and Claim Market linked through claim/listing metadata, but visually and behaviorally separate.

## My Claims GUI

The My Claims menu should absorb Trusted Claims instead of having a separate top-level branch.

- Default view: owned claims.
- Bottom-right emerald button: toggles/filter-switches to trusted claims.
- Trusted view gets a back button that returns to the owned-claims view.
- Hopper/filter button should include:
  - Owned claims
  - Trusted claims
  - Rented claims
  - Bought claims
  - Mailboxes
  - Listed claims

`listed` means any claim where the player created an active rent, sell, or mailbox sign.

## Rented Claims

Rented claims need a cancel action.

- Command: `/claim cancelrent [claimId]`
- Permissions:
  - `griefprevention.claim.cancelrent` default true
  - `griefprevention.claim.cancelrent.anywhere` default true
  - `griefprevention.claim.cancelrent.other` default op
- GUI action: add a cancel-rent button to the rented-claims view.
- Cancel behavior:
  - Clears active rental data.
  - Clears pending eviction for the rental.
  - Removes renter trust from the claim.
  - Resets the rental sign when the active rental stored a sign location.

## Listed Claims

Rent, sell, and mailbox signs should create listing metadata that appears in My Claims under `listed`.

- Listings are globally discoverable data but do not appear in the Global Claims GUI.
- Listing metadata should include:
  - Claim id
  - Listing type: rent, sell, mailbox
  - Sign location
  - Price kind and amount
  - Owner id
  - Created time
  - Active/expired state
- Existing sign PDC is not enough for a market GUI because it is hard to query globally and depends on chunks/signs being loaded.

## Claim Market GUI

Add a new Claim Market button in the main menu.

- Uses a Global Claims-style list UI.
- Shows active rent/sell/mailbox listings.
- Clicking a listing opens a purchase/rent/mailbox confirmation.
- Config option should control whether GUI purchases are enabled.
  - Enabled: perform purchase/rent/mailbox action from the GUI.
  - Disabled: show listing location info only.
- After GUI purchase:
  - If player has `griefprevention.claim.teleport`, teleport them to the listed area.
  - Otherwise show world/x/y/z travel instructions.

## Global Claims Relationship

Listing visibility and Global Claim visibility are separate.

- Global Claims GUI remains for public claims/global teleport/navigation.
- Claim Market GUI is for commerce listings from signs.
- A listed claim may also be global, but editing market listing visibility should not edit the Global Claims GUI visibility.
- Shared data should be carefully named to avoid confusing `publicListed` with market/listing state.

## Sign Format Config Follow-Up

Future config shape:

- `signs.<type>.sign-formats.inputs`: accepted regular sign headers.
- `signs.<type>.sign-formats.outputs.header`: regular sign output header.
- `signs.<type>.sign-formats.outputs.display-claim-id`: true uses claim id, false uses owner/player display where possible.
- `signs.<type>.sign-formats.hanging-sign-formats.inputs`: accepted hanging sign headers.
- `signs.<type>.sign-formats.hanging-sign-formats.outputs.header`: hanging sign output header, limited to 10 visible characters.
- `display-claim-id` should remain effectively true for hanging signs when player names cannot fit reliably.

Lang follow-up:

- Add translatable money/xp/claimblocks/item display fragments.
- Sign output lines 3 and 4 should use those fragments instead of hardcoded `XP`, `blocks`, and item fallback names.

## Claim Map Follow-Up

Claim map edits should respect GP3D shaped-claim availability.

- If GP3D shaped claims are disabled, map edits must not call shaped update paths.
- Basic mode may merge a tile into the selected claim only when the union remains a single rectangle.
- If a new adjacent tile would produce more than four basic corners, create a separate basic claim instead.
- Do not merge detached claims by deleting/absorbing claim files in basic mode.
