# AppliedReferralCodeStatus

Whether an AppliedReferralCode has a customer yet.  PENDING: queued on an orphaned order (no customer_id yet) - waiting for     link_customer_to_order to either activate or drop it. APPLIED: a customer is known and the code has passed full applicability     checks.

## Enum

* `PENDING` (value: `'pending'`)

* `APPLIED` (value: `'applied'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


