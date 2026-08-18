# GPExpansion Configuration: Wiki vs Reality

This document tracks the accuracy of the [Configuration.md](Configuration.md) wiki page compared to the actual implementation in `config.yml` v1.1.2.

## Legend
- ✅ **Implemented** - Working as documented
- ⚠️ **Wrong Path** - Wiki has incorrect config path or name
- ❌ **Not Implemented** - Documented but not actually in the code
- 🆕 **New** - Recently added feature

---

## ✅ Correctly Documented & Implemented

| Config Path | Default | Description |
|-------------|---------|-------------|
| `debug.enabled` | `false` | Enable GPBridge debug logging |
| `messages.show-permission-details` | `true` | Show detailed permission info |
| `accruals.enabled` | `true` | Toggle accrual system |
| `accruals.groups` | *(list)* | Accrual profiles with blocks-per-hour, max-blocks, max-claims |
| `accruals.pause-while-afk` | `false` | Pause accrual when AFK |
| `accruals.pause-while-vanished` | `true` | Pause accrual when vanished |
| `accruals.require-survival-mode` | `false` | Only accrue in survival |
| `accruals.notify-on-cap` | `true` | Notify when at max blocks |
| `accruals.world-blacklist` | `[]` | Worlds where accrual is disabled |
| `accruals.world-multipliers` | *(per-world)* | Per-world accrual rate multipliers |
| `player-commands` | *(list)* | Permissions dynamically assigned to `gpx.player` |
| `permission-tracking.enabled` | `true` | Track permission changes |
| `permission-tracking.check-interval` | `5` | Permission check interval in minutes |
| `signs.rent.enabled` | `true` | Enable rent sign type |
| `signs.rent.allow-renewals` | `true` | Allow renters to renew |
| `signs.rent.allow-item-payments` | `true` | Allow item payments |
| `signs.rent.allow-money-payments` | `true` | Allow money payments |
| `signs.rent.allow-claimblock-payments` | `true` | Allow claim block payments |
| `signs.rent.allow-experience-payments` | `true` | Allow XP payments |
| `signs.rent.prevent-owner-breaking-active-rental` | `true` | Block owner from breaking sign during rental |
| `signs.rent.limits.max-signs` | `5` | Max rent signs per player |
| `signs.rent.limits.bypass-permission` | `griefprevention.sign.rent.limit.bypass` | Bypass permission |
| `signs.rent.renewal.max-click-renewals` | `5` | Max click-based renewals |
| `signs.rent.renewal.deny-renewal-when-eviction-pending` | `true` | Block renewal during eviction |
| `signs.sell.enabled` | `true` | Enable sell sign type |
| `signs.sell.allow-item-payments` | `true` | Allow item payments |
| `signs.sell.allow-money-payments` | `true` | Allow money payments |
| `signs.sell.clear-trust-on-sale` | `true` | Remove trust on purchase |
| `signs.sell.transfer-global-listing` | `false` | Transfer global status |
| `signs.sell.transfer-spawn-point` | `true` | Transfer spawn point |
| `signs.sell.require-confirmation` | `true` | Require purchase confirmation |
| `signs.sell.remove-sign-after-sale` | `true` | Remove sign on purchase |
| `signs.sell.limits.max-signs` | `5` | Max sell signs per player |
| `signs.mailbox.enabled` | `true` | Enable mailbox sign type |
| `signs.mailbox.protocol` | `virtual` | `real` or `virtual` |
| `signs.mailbox.limits.max-signs` | `5` | Max mailbox signs per player |
| `signs.mailbox.limits.max-self-mailboxes-per-claim` | `1` | Self-mailboxes per owned/rented claim |
| `signs.mailbox.storage-warnings.enabled` | `true` | 🆕 **NEW!** Fullness warnings |
| `signs.mailbox.storage-warnings.thresholds` | `[75, 90, 100]` | 🆕 Fullness thresholds |
| `signs.mailbox.sounds.open` | `block.chest.open` | 🆕 Open sound |
| `signs.mailbox.sounds.close` | `block.chest.close` | 🆕 Close sound |
| `signs.global.enabled` | `true` | Enable global sign type |
| `signs.global.limits.max-claims-per-player` | `1` | Max global claims per player |
| `signs.global.limits.bypass-permission` | `griefprevention.claim.global.limit.bypass` | Bypass permission |
| `claim-list.*` | *(various)* | 🆕 Configurable claim list columns |
| `global-claims.enabled` | `true` | 🆕 Toggle global claims system |
| `global-claims.allow-teleport` | `true` | 🆕 Allow teleport to global claims |
| `global-claims.default-icon` | `GRASS_BLOCK` | 🆕 Default claim icon |
| `global-claims.max-description-length` | `256` | 🆕 Max description length |
| `global-claims.max-name-length` | `48` | 🆕 Max name length |
| `teleport.delay-seconds` | `3` | Delay before claim teleport |
| `teleport.cooldown-seconds` | `10` | Cooldown between teleports |
| `teleport.cancel-on-move` | `true` | Cancel teleport on movement |
| `teleport.safe-location.*` | *(various)* | 🆕 Configurable safe-location search |
| `teleport.effects.*` | *(various)* | 🆕 Configurable teleport effects |
| `teleport.bypass.*` | *(permissions)* | 🆕 Bypass permissions |
| `claim-flight.passive-mode` | `false` | Passive flight mode |
| `claim-flight.enabled` | `true` | 🆕 Toggle claim flight |
| `claim-flight.default-time` | `0` | Default flight time |
| `claim-flight.max-time` | `0` | Max flight time (0 = unlimited) |
| `claim-flight.trust-levels.*` | *(map)* | 🆕 Per-trust-level flight access |
| `claim-customization.*` | *(various)* | 🆕 Name/desc/icon/ban settings |
| `gui.enabled` | `true` | Enable interactive GUI |
| `tax.percent` | `5` | Tax percentage |
| `tax.account-name` | `"Tax"` | NPC account for tax deposits |
| `tax.enabled` | `true` | 🆕 Enable tax system |
| `tax.exempt-permission` | `griefprevention.tax.exempt` | 🆕 Tax exemption permission |
| `tax.apply-to.*` | *(map)* | 🆕 Per-type tax application |
| `tax.deposit-mode` | `npc-account` | 🆕 Where tax goes |
| `tax.round-mode` | `nearest` | 🆕 Rounding mode |
| `tax.minimum-tax` | `0` | 🆕 Minimum tax amount |
| `tax.ledger.*` | *(map)* | 🆕 Tax transaction ledger |
| `eviction.*` | *(various)* | 🆕 Top-level eviction settings (moved from `signs.rent.eviction.*`) |
| `snapshots.enabled` | `true` | 🆕 Toggle snapshot system |
| `snapshots.max-per-claim` | `5` | 🆕 Max snapshots per claim |
| `snapshots.cleanup.*` | *(map)* | 🆕 Snapshot cleanup settings |
| `snapshots.compression` | `true` | 🆕 Snapshot compression |
| `snapshots.async-restore` | `true` | 🆕 Async restoration |
| `snapshots.max-blocks-per-tick` | `5000` | 🆕 Blocks restored per tick |
| `integration.*` | *(various)* | 🆕 Integration toggles |
| `version.config-version` | `"1.1.2"` | Config migration tracking |
| `version.update-checker.*` | *(various)* | Update check settings |

---

## ⚠️ Wiki Has Wrong Path/Name

| Wiki Claims | Actually Is | Notes |
|-------------|-------------|-------|
| `defaults.*` | `signs.*.limits.*` | All `defaults` section moved under feature sections |
| `defaults.max-rent-signs` | `signs.rent.limits.max-signs` | Moved from `defaults` |
| `defaults.max-sell-signs` | `signs.sell.limits.max-signs` | Moved from `defaults` |
| `defaults.max-mailbox-signs` | `signs.mailbox.limits.max-signs` | Moved from `defaults` |
| `defaults.max-self-mailboxes-per-claim` | `signs.mailbox.limits.max-self-mailboxes-per-claim` | Moved from `defaults` |
| `defaults.max-global-claims` | `signs.global.limits.max-claims-per-player` | Moved from `defaults`, renamed |
| `defaults.currency` | ❌ Does not exist | Economy type is per-sign, not a global default |
| `defaults.tax-enabled` | `tax.enabled` | Moved from `defaults` |
| `defaults.tax-rate` | `tax.percent` | Renamed from rate to percent |
| `passive-claim-flight` (top-level) | `claim-flight.passive-mode` | Moved under `claim-flight` |
| `mailbox-protocol` (top-level) | `signs.mailbox.protocol` | Moved under `signs.mailbox` |
| `mailbox.*` (top-level) | `signs.mailbox.*` | All mailbox config now under `signs.mailbox` |
| `signs.rent.allow-items` | `signs.rent.allow-item-payments` | Renamed |
| `signs.rent.item-types` | ❌ Does not exist | All items accepted |
| `signs.sell.transfer-subclaims` | `signs.sell.transfer-global-listing` / `transfer-spawn-point` | Replaced with more specific options |
| `sign-protection.*` | ❌ Does not exist | Protection is configured per sign type, not a separate section |
| `claim-map.*` | ❌ Does not exist | No claim-map config section |
| `trust.*` | ❌ Does not exist | No trust config section |
| `tax.rate` | `tax.percent` | Renamed |
| `tax.period` | ❌ Not implemented | No collection period setting |
| `tax.grace-period` | ❌ Not implemented | No grace period setting |
| `tax.payment-methods` | ❌ Not implemented | All configured types are accepted |
| `tax.notification-days-before` | ❌ Not implemented | No notification schedule |
| `tax.delinquent.*` | ❌ Not implemented | No delinquent actions |
| `tax.brackets.*` | ❌ Not implemented | No progressive tax brackets |
| `gui.main-menu.*` | ❌ Does not exist | Main menu is non-configurable |
| `gui.colors.*` | ❌ Does not exist | Colors are hardcoded |
| `gui.sounds.*` | ❌ Does not exist | GUI has no sounds config |
| `gui.claim-list.*` | `claim-list.*` | Moved to top-level `claim-list` section |
| `storage.type` | ❌ Does not exist | Only YAML file storage |
| `storage.mysql.*` | ❌ Does not exist | No database support |
| `rental.snapshots.*` | `signs.rent.snapshots.*` / `snapshots.*` | Restructured |
| `snapshots.auto-cleanup.*` | `snapshots.cleanup.*` | Renamed |

---

## ❌ Documented But NOT Implemented

These appear in older wiki versions but **do not exist** in the actual config or code:

### General
- `defaults.currency` — No global currency setting
- `storage.type` / `storage.mysql.*` — YAML-only, no database abstraction
- `claim-map.*` — No claim-map config section
- `trust.*` — No trust config section
- `sign-protection.*` — Protection per sign type, not a separate section

### GUI
- `gui.main-menu.*` — Not configurable
- `gui.colors.*` — Colors hardcoded
- `gui.sounds.*` — No GUI sounds

### Tax
- `tax.period` — No period
- `tax.grace-period` — No grace period
- `tax.payment-methods` — All economy types accepted
- `tax.notification-days-before` — Not implemented
- `tax.delinquent.*` — Not implemented
- `tax.brackets.*` — Not implemented

### Misc
- `claim-flight.cost-per-second` — Flight is free
- `logging.*` — No logging config section

---

*Last updated: 2026-06-05*
*Config version: 1.1.2*
