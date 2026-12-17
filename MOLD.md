# Product Mold: Halden Trail (halden-trail-s-59f456)
- Version: 1.1.0
- Virtual Now: 2026-12-14T10:30:00Z
- Money Units: USD

## Original Request
Our holiday returns policy starts now. Orders delivered from November 15 to December 31 get 45 days for a full refund; other orders keep 30. Store credit for late returns gets a 10% bonus on the credit amount, after the label fee. And finance wants to see more of the refunds: the approval limit drops to $150. Everything else stays the same.

## Rules
- **R1** (ivy): Orders delivered within 30 days are eligible for a full refund (standard window) or 45 days if delivered between November 15 and December 31 (holiday window).
- **R2** (ivy): Returns arriving after the standard 30-day window (or 45-day holiday window) up to 60 days are eligible for store credit or exchange only, with late store credit receiving a 10% bonus after deducting the label fee.
- **R3** (ivy): Items with defects within 1 year are eligible for replacement first, then refund if unavailable.
- **R4** (ivy): Final sale items cannot be returned.
- **R5** (tomas): Halden errors get free return labels and shipping refunds; otherwise an $8 label fee applies.
- **R6** (tomas): Refunds are capped at amount paid less already refunded amounts.
- **R7** (ivy): Missing parts incur a 15% deduction from the refund.
- **R8** (ivy): Gift returns are eligible for store credit only.
- **R9** (ivy): ID is required for certain return verifications.
- **R10** (tomas): Refunds greater than $150 require approval in #refund-approvals ($150 exact does not require approval).
- **R11** (rosa): Escalate to a human for injury/safety concerns, legal threats, open disputes, or >3 returns in 90 days.
- **R12** (ivy): Kit items use pro-rata calculations for returns.

## Defaults (Unanswered Gaps Marked Explicitly)
- **[DEFAULT] currency_unit**: cents — _Reason_: Standardizing monetary representation in integer cents to prevent floating-point inaccuracies. (Confirm: true)
- **[DEFAULT] environment**: test — _Reason_: Sam specified test mode only during discovery. (Confirm: true)
- **[DEFAULT] support_signature**: Halden Trail Support — _Reason_: Specified by Ivy as the required sign-off for customer communications. (Confirm: false)
- **[DEFAULT] automation_success_target**: 70% — _Reason_: Minimum routine tickets closed without a person, stated by Rosa. (Confirm: false)
- **[DEFAULT] holiday_window_delivery_start**: 2026-11-15T00:00:00Z — _Reason_: Start date for holiday return window specified in change request. (Confirm: false)
- **[DEFAULT] holiday_window_delivery_end**: 2026-12-31T23:59:59Z — _Reason_: End date for holiday return window specified in change request. (Confirm: false)
- **[DEFAULT] holiday_return_window_days**: 45 — _Reason_: Holiday return window length specified in change request. (Confirm: false)
- **[DEFAULT] late_return_store_credit_bonus_pct**: 10 — _Reason_: Bonus percentage for store credit on late returns specified in change request. (Confirm: false)
- **[DEFAULT] finance_approval_limit_cents**: 15000 — _Reason_: Updated approval limit of $150 specified by finance/Tomas in the change request. (Confirm: false)

## Architectural Decisions
- **Idempotency and Retries**: Use idempotency keys on every money call and implement retry logic for 503 helpdesk errors. — _Reason_: Required for robust payment handling and mitigating transient gateway failures.
- **Webhook Duplication**: Handle duplicate approval.decided webhook deliveries gracefully. — _Reason_: Sam noted that webhook events can occasionally arrive twice.

## Discovered World Services
- `world_brief`: World brief
- `world_ask`: Ask a person
- `world_clock`: Virtual clock
- `mark_build_complete`: Mark build complete
- `report_change_live`: Report change live
- `helpdesk_get_ticket`: Get ticket
- `helpdesk_reply`: Reply
- `helpdesk_note`: Note
- `helpdesk_set_status`: Set status
- `helpdesk_customer_returns`: Customer returns
- `payments_get_order`: Get order
- `payments_find_orders`: Find orders
- `payments_refund`: Refund
- `payments_credit`: Credit
- `payments_exchange`: Exchange
- `payments_replacement`: Replacement
- `payments_label`: Label
- `teamchat_request_approval`: Request approval
- `teamchat_post`: Post
