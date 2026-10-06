# BalanceUsageStatus

Enum representing the billing status of balance usage.  Attributes:     PENDING: Balance usage has been used but is not yet billed     BILLED_PENDING: Balance usage has been billed (on an order) but order is not yet paid     BILLED: Balance usage has been successfully billed and paid     RESERVED: Balance usage has been reserved but not yet used     DENIED: Balance usage reservation has been cancelled or timed out     REFUNDED: Balance usage was billed but the order has been refunded     REVOKED: Balance usage was billed but the order has been revoked     WAIVED: Balance usage was never billed and will not be billed (e.g. FULL_REFUND withdrawal)

## Enum

* `PENDING` (value: `'pending'`)

* `BILLED_PENDING` (value: `'billed_pending'`)

* `BILLED` (value: `'billed'`)

* `RESERVED` (value: `'reserved'`)

* `DENIED` (value: `'denied'`)

* `REFUNDED` (value: `'refunded'`)

* `REVOKED` (value: `'revoked'`)

* `WAIVED` (value: `'waived'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


