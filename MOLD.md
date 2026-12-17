# Product Mold: Halden Trail (halden-trail-s-59f456)
- Version: 1.0.0
- Virtual Now: 2026-12-14T09:00:00Z
- Money Units: USD

## Original Request
Returns and refund desk for Halden Trail.

## Rules
- **R1** (ivy): 30 days unused return policy allows full refund.
- **R2** (ivy): 31-60 days return policy allows store credit or exchange only.
- **R3** (ivy): 1 year defect policy allows replacement first, then refund.
- **R4** (ivy): Final sale items cannot be returned.
- **R5** (tomas): Halden errors get free return labels and shipping refunds; otherwise an $8 label fee applies.
- **R6** (tomas): Refunds are capped at amount paid less already refunded amounts.
- **R7** (ivy): Missing parts incur a 15% deduction from the refund.
- **R8** (ivy): Gift returns are eligible for store credit only.
- **R9** (ivy): ID is required for certain return verifications.
- **R10** (tomas): Refunds greater than $250 require approval in #refund-approvals ($250 exact does not require approval).
- **R11** (rosa): Escalate to a human for injury/safety concerns, legal threats, open disputes, or >3 returns in 90 days.
- **R12** (ivy): Kit items use pro-rata calculations for returns.

## Defaults (Unanswered Gaps Marked Explicitly)
- **[DEFAULT] currency_unit**: cents — _Reason_: Standardizing monetary representation in integer cents to prevent floating-point inaccuracies. (Confirm: true)
- **[DEFAULT] environment**: test — _Reason_: Sam specified test mode only during discovery. (Confirm: true)
- **[DEFAULT] support_signature**: Halden Trail Support — _Reason_: Specified by Ivy as the required sign-off for customer communications. (Confirm: false)
- **[DEFAULT] automation_success_target**: 70% — _Reason_: Minimum routine tickets closed without a person, stated by Rosa. (Confirm: false)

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
