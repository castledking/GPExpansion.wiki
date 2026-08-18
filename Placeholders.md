# PlaceholderAPI Placeholders

GPExpansion supports [PlaceholderAPI](https://api.extendedclip.com/content/all-placeholders/) placeholders in GUI menus and provides its own placeholders for use in scoreboards, chat plugins, and other PlaceholderAPI-compatible plugins.

## Integration Toggle

PlaceholderAPI integration is optional. Toggle in `config.yml`:

```yaml
integrations:
  placeholderapi: true
```

Placeholders will not be parsed if PlaceholderAPI is not installed on the server.

## GUI Menus

All GUI elements (titles, item names, item lore) support both internal `{bracket}` placeholders and PlaceholderAPI `%percent%` placeholders.

### Internal Placeholders

These are replaced automatically when the GUI renders:

| Placeholder | Description |
|---|---|
| `{id}` | Claim ID |
| `{name}` | Claim custom name |
| `{owner}` | Claim owner name |
| `{area}` | Claim area in blocks |
| `{location}` | Claim center location |
| `{children}` | Number of subdivisions |
| `{count}` | Current count |
| `{amount}` | Purchase amount |
| `{cost}` | Single item cost |
| `{totalCost}` | Total cost |

### PlaceholderAPI in GUIs

Any `%placeholder%` syntax from PlaceholderAPI or other plugins works in GUI YAML files:

```yaml
title: "&6Welcome %player_name%"
lore:
  - "&7Your balance: %vault_eco_balance%"
  - "&7Claims: %gpx_currentclaim_claimid%"
```

## Plugin Placeholders

These placeholders are provided by GPExpansion for use in scoreboards, chat plugins, and other PlaceholderAPI-compatible contexts.

All placeholders use the `gpx_` prefix. Example usage: `%gpx_claim_flight%`

### Claim Flight

| Placeholder | Returns | Description |
|---|---|---|
| `%gpx_claim_flight%` | `yes` / `no` | Whether the player has claim flight time remaining |
| `%gpx_claim_flight_time%` | Duration string (e.g. `2h 30m`) | Remaining claim flight time in the player's bank |

### Current Claim Info

These placeholders return information about the claim the player is currently standing in. Returns empty string if the player is not in a claim or is offline.

| Placeholder | Returns | Description |
|---|---|---|
| `%gpx_in_claim%` | `yes` / `no` | Whether the player is standing inside a claim |
| `%gpx_currentclaim_claimid%` | Claim ID string | The GriefPrevention claim ID at the player's location |
| `%gpx_currentclaim_claimname%` | Custom name or empty | The subdivision's name, inherited from its nearest named parent while unnamed |

### Migrating from `%griefprevention_*%`

Earlier builds registered these under the `griefprevention` identifier, which
**shadowed the eCloud GriefPrevention expansion** — placeholders like
`%griefprevention_currentclaim_ownername%` stopped resolving and showed up raw.
The identifier is now `gpx`, so both expansions can be installed side by side.

| Old | New |
|---|---|
| `%griefprevention_in_claim%` | `%gpx_in_claim%` |
| `%griefprevention_currentclaim_claimid%` | `%gpx_currentclaim_claimid%` |
| `%griefprevention_currentclaim_claimname%` | `%gpx_currentclaim_claimname%` |
| `%griefprevention_claim_flight%` | `%gpx_claim_flight%` |
| `%griefprevention_claim_flight_time%` | `%gpx_claim_flight_time%` |

Everything else under `%griefprevention_*%` (including
`%griefprevention_currentclaim_ownername%`) belongs to the eCloud expansion —
install it with `/papi ecloud download GriefPrevention` and `/papi reload`.

## lang.yml Messages

The `lang.yml` file supports internal `{bracket}` placeholders only. PlaceholderAPI placeholders are **not** automatically resolved in lang.yml messages.

```yaml
claim:
  teleport-success: "&aTeleported to claim &6{id}&a."
```

Use `{bracket}` placeholders in lang.yml and pass values at the call site.
