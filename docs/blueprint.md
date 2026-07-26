# Crypto Watchlist Alerts Bot — Bot specification

**Archetype:** custom

**Voice:** professional and concise — write every user-facing message, button label, error, and empty state in this voice.

A private Telegram bot for tracking crypto prices with customizable alerts, on-demand price checks, and daily summaries. Users manage watchlists with threshold/percentage alerts while the owner receives anonymized usage metrics.

> This is the complete contract for the bot. Implement EVERY entry point, flow, feature, integration, and edge case below. The completeness review checks the bot against this document after each build pass.

## Primary audience

- individual crypto investors
- Telegram power users
- price alert subscribers

## Success criteria

- users can add/remove coins to private watchlists
- alert rules trigger accurate notifications
- morning summaries deliver at configured times
- owner receives anonymized analytics dashboard

## Entry points

Every feature must be reachable from the bot's command/button surface (button-first; only /start and /help are slash commands).

- **/start** (command, actor: user, command: /start) — Open onboarding menu with quick-add buttons for popular coins
- **Manage Watchlist** (button, actor: user, callback: watchlist:main) — Open watchlist management interface
  - inputs: ticker symbol, alert rules
  - outputs: current price data, alert confirmation
- **/price** (command, actor: user, command: /price) — Request current price for specific or all watchlist coins

## Flows

### onboarding_flow
_Trigger:_ /start

1. display quick-add buttons
2. save user profile defaults
3. explain core features

_Data touched:_ user_profile

### alert_management
_Trigger:_ watchlist:main

1. show current watchlist
2. display price data
3. present alert configuration options

_Data touched:_ watchlist_entry

### price_check
_Trigger:_ /price

1. validate ticker parameter
2. fetch current price
3. calculate changes vs last known price

_Data touched:_ watchlist_entry

### morning_summary
_Trigger:_ scheduled_daily

1. check user timezone
2. verify quiet hours window
3. compile summary of price changes

_Data touched:_ user_profile, alert_event

## Data entities

Durable data (must survive a restart) uses the toolkit's persistent store, never in-memory maps.

- **user_profile** _(retention: persistent)_ — User preferences and settings
  - fields: chat_id, timezone, quiet_hours_start, quiet_hours_end, summary_time, cooldown_length
- **watchlist_entry** _(retention: persistent)_ — Monitored cryptocurrency with alert rules
  - fields: user_id, ticker, friendly_name, alert_rules, enabled, last_alert_timestamp, last_alert_price
- **alert_event** _(retention: persistent)_ — Recorded alert triggers for analytics
  - fields: user_id, ticker, old_price, new_price, percent_change, timestamp, rule_triggered

## Integrations

- **Telegram** (required) — Bot API messaging
- **Crypto Price Feed** (required) — Real-time price data
Call external APIs against their real contract (correct endpoints, ids, params); credentials from env. Do not fake responses.

## Owner controls

- view anonymized user count
- see top 10 alerting tickers
- configure default cooldown period

## Notifications

- Direct price alerts with change percentages
- Daily morning summary with price movements
- Alert rule configuration confirmations

## Permissions & privacy

- All user data encrypted at rest
- No third-party data sharing
- Alert history stored for 30 days

## Edge cases

- Price feed outages with automatic retries
- Timezone conversion during DST transitions
- Multiple alerts triggering simultaneously

## Required tests

- End-to-end alert triggering with price thresholds
- Morning summary delivery during quiet hours
- Fuzzy ticker name correction handling

## Assumptions

- 1-hour default cooldown for alert deduplication
- Price feed handles retries on failures
- Morning summaries skip quiet hours
